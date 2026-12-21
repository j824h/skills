---
name: codex-workspace-rebind
description: Rebind Codex global state and saved thread metadata after a project directory moves or is renamed. Use when Codex reports a missing working directory, a known project moves to a new absolute path, or existing threads still resolve to an old workspace root.
---

# Codex Workspace Rebind

Quit Codex and other writers. Set `OLD_PATH` and `NEW_PATH` to canonical
absolute paths. If the user requested a move and `NEW_PATH` does not exist,
run this from outside the old workspace.

```bash
mv "$OLD_PATH" "$NEW_PATH"
```

The rebind updates global roots and labels, plus active sessions whose
startup cwd matches `OLD_PATH` exactly. [Codex resumes from the latest
settings owned by the thread](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/app-server/src/request_processors/thread_processor.rs#L4511-L4566),
so the script updates those settings using the header's thread `id`.
Historical entries retain their original paths.

Preview in Bash with jq 1.6+. Both directories may exist. Review the targets,
then rerun with `APPLY=1` to apply.

```bash
(
set -euo pipefail
old=${OLD_PATH:?}; new=${NEW_PATH:?}
home=${CODEX_HOME:-"$HOME/.codex"}
fail() { echo "$*" >&2; exit 1; }
for path in "$old" "$new"; do
  [[ $path == /* && $path != */ && ! -L $path ]] || fail "invalid path: $path"
done
[[ $old != "$new" && $new != "$old"/* && $old != "$new"/* ]] || fail "overlapping paths"
[[ -d $new ]] || fail "NEW_PATH must be an existing directory"
[[ -d $home && $home == /* && ! -L $home/sessions ]] || fail "check CODEX_HOME"

work=$(mktemp -d "${TMPDIR:-/tmp}/rebind.XXXXXXXX")
tmp=
trap 'if [[ -n $tmp ]]; then rm -f "$tmp"; fi; rm -rf "$work"' EXIT
args=(--arg old "$old" --arg new "$new")
filters='
  def roots:
    if . == null then .
    elif type != "array" or any(.[]; type != "string") then error("invalid roots")
    else index($old) as $i |
      (if $i != null and index($new) == null then .[$i] = $new else . end) |
      map(select(. != $old)) end;
  def binding:
    (if .cwd == $old then .cwd = $new else . end) |
    if has("runtime_workspace_roots") then .runtime_workspace_roots |= roots else . end;
'
global=.codex-global-state.json
(
  cd "$home"
  if [[ -f $global ]]; then printf '%s\0' "$global"; fi
  if [[ -d sessions ]]; then find sessions -name '*.jsonl' -print0; fi
) > "$work/files"

targets=()
while IFS= read -r -d '' rel; do
  f="$home/$rel"
  [[ -f $f && ! -L $f ]] || fail "invalid file: $f"
  out="$work/${#targets[@]}"
  if [[ $rel == "$global" ]]; then
    jq -s "${args[@]}" "$filters"'
      if length != 1 or (.[0]|type) != "object" then error("invalid state") else . end |
      .[0] | . as $before |
      reduce ["electron-saved-workspace-roots","active-workspace-roots"][] as $k
        (.; if has($k) then .[$k] |= roots else . end) |
      (if has("local-projects") then .["local-projects"][] |=
        (if has("rootPaths") then .rootPaths |= roots else . end) else . end) |
      "electron-workspace-root-labels" as $k |
      (if (.[$k] // {} | has($old)) then
         if (.[$k]|has($new)) and .[$k][$new] != .[$k][$old]
         then error("conflicting labels") else . end |
         .[$k][$new] = .[$k][$old] | del(.[$k][$old])
       else . end) | select(. != $before)
    ' "$f" > "$out"
    [[ -s $out ]] || continue
  else
    # Count physical lines, retaining just the header and last owned update.
    jq -Rn "${args[@]}" "$filters"'
      reduce inputs as $raw ({n:0};
        .n += 1 | ($raw | fromjson) as $r |
        if .n == 1 then
          if $r.type != "session_meta" then error("missing header") else . end |
          if $r.payload.cwd != $old then halt else . end |
          .header = $r | .owner = $r.payload.id
        elif $r.type == "session_meta" then error("multiple headers")
        elif $r.type == "event_msg" and $r.payload.type == "thread_settings_applied"
             and (.owner|type) == "string" and .owner != "" and $r.payload.thread_id == .owner
        then .latest = $r | .line = (.n|tostring)
        else . end) |
      select(.header) | {"1": (.header | .payload |= binding)} +
      (if .latest then (.latest | .payload.thread_settings |= binding) as $updated |
         if $updated != .latest then {(.line): $updated} else {} end
       else {} end)
    ' "$f" > "$work/edits"
    [[ -s $work/edits ]] || continue
    # Pass every other line through raw, including CRLF and missing final LF.
    jq -Rjn --slurpfile edits "$work/edits" '
      foreach inputs as $raw (0; .+1;
        (if . > 1 then "\n" else empty end),
        ($edits[0][tostring] as $edit | if $edit then
           ($edit|tojson), (if $raw|endswith("\r") then "\r" else empty end)
         else $raw end))
    ' "$f" > "$out"
    if [[ -z $(tail -c 1 "$f") ]]; then printf '\n' >> "$out"; fi
    jq -Rne --slurpfile edits "$work/edits" '
      reduce inputs as $raw ({n:0, left:$edits[0]};
        .n += 1 | (.n|tostring) as $i |
        if .left[$i] == ($raw|fromjson) then del(.left[$i]) else . end) |
      .left == {}
    ' "$out" >/dev/null
  fi
  if command -v lsof >/dev/null && lsof -t "$f" >/dev/null; then fail "open: $f"; fi
  cksum < "$f" > "$out.sum"
  targets+=("$rel")
  printf 'target: %s\n' "$f"
done < "$work/files"

echo "targets: ${#targets[@]}"
[[ ${APPLY:-0} == 1 && ${#targets[@]} -gt 0 ]] || exit 0

backup=$(mktemp -d "${TMPDIR:-/tmp}/codex-rebind-XXXXXXXX")
echo "backup: $backup"
for ((i=0; i<${#targets[@]}; i++)); do
  rel=${targets[$i]}
  mkdir -p "$(dirname "$backup/$rel")"
  cp -p "$home/$rel" "$backup/$rel"
  cksum < "$backup/$rel" | cmp "$work/$i.sum" -
done

for ((i=0; i<${#targets[@]}; i++)); do
  rel=${targets[$i]}
  f="$home/$rel"
  cmp "$backup/$rel" "$f"
  tmp=$(mktemp "$f.XXXXXXXX")
  cp -p "$f" "$tmp"
  cat "$work/$i" > "$tmp"
  mv "$tmp" "$f"
  tmp=
  cmp "$work/$i" "$f"
done
echo "workspace rebind completed and verified"
)
```

Keep the backup until you restart Codex and verify the reopened thread's
cwd and roots. If interrupted, close Codex and restore affected files from
their relative paths in the backup. Never edit SQLite, delete sessions or
change Git state.
