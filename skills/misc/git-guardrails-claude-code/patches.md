# esr Patch log: skills/misc/git-guardrails-claude-code

Every change made to this Upstream skill on this branch, in the order esr applies them to the Upstream text. Written by esr; esr reads the block at the end on the next run, and asks about any entry it did not record itself.

The lines an entry replaces are kept only as a hash, never as text. To see a whole change, run git diff from the entry's Upstream commit to this branch, limited to this skill's folder.

## 1. fix (hygiene)

- Id: sha256:a12b077d691ab60b54750e89d857b1a20121242462df8ab049994c9d6696c39b
- Reason: Model-proposed fix for l1-fnd-2d46a085b605621072fec2ae
- Upstream commit: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Resolves: rule Regex denylist on raw command text with no fail-closed handling in scripts/block-dangerous-git.sh

Changes scripts/block-dangerous-git.sh: 1 line(s) removed and 5 line(s) added, in 1 place(s).

Added:

    +if ! COMMAND=$(printf '%s' "$INPUT" | jq -er '.tool_input.command | strings'); then
    +  echo "BLOCKED: could not parse hook input (is jq installed?). Refusing to run the command." >&2
    +  exit 2
    +fi
    +COMMAND=$(printf '%s' "$COMMAND" | tr -s '[:space:]' ' ')

```esr-patches
{"entries":[{"entry":{"changes":[{"hunks":[{"edits":[{"add":"if ! COMMAND=$(printf '%s' \"$INPUT\" | jq -er '.tool_input.command | strings'); then\n  echo \"BLOCKED: could not parse hook input (is jq installed?). Refusing to run the command.\" >&2\n  exit 2\nfi\nCOMMAND=$(printf '%s' \"$COMMAND\" | tr -s '[:space:]' ' ')\n","at":3,"remove":1}],"old_bytes":116,"old_digest":"sha256:22787ef6cd6b3feb7185981723a8a8d530b371eca51e5c09b7dcb7fd19d1a78e","old_lines":7}],"old_bytes":null,"old_digest":null,"op":"change","path":"scripts/block-dangerous-git.sh"}],"kind":"fix (hygiene)","reason":"Model-proposed fix for l1-fnd-2d46a085b605621072fec2ae","resolved":[{"file":"scripts/block-dangerous-git.sh","rule":"Regex denylist on raw command text with no fail-closed handling"}],"upstream_commit":"255351f0a1d3a3a1b6fcf87200c1110f5e8c5777"},"id":"sha256:a12b077d691ab60b54750e89d857b1a20121242462df8ab049994c9d6696c39b"}],"skill":"skills/misc/git-guardrails-claude-code","version":1}
```
