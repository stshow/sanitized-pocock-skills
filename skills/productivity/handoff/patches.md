# esr Patch log: skills/productivity/handoff

Every change made to this Upstream skill on this branch, in the order esr applies them to the Upstream text. Written by esr; esr reads the block at the end on the next run, and asks about any entry it did not record itself.

The lines an entry replaces are kept only as a hash, never as text. To see a whole change, run git diff from the entry's Upstream commit to this branch, limited to this skill's folder.

## 1. fix (hygiene)

- Id: sha256:45fc2a476304167b665cc75c3d62a99c3161ccd743a3e1e9b17f370d7aa5cffa
- Reason: Model-proposed fix for l1-fnd-0106dada6490af69eb5d6b1c, l1-fnd-e56991ba19bcaa6217e1fcc6
- Upstream commit: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Resolves: rule Output location is a shared temp directory with no unique name or restrictive permissions in SKILL.md
- Resolves: rule raised weakness unsafe\_temp\_file in SKILL.md

Changes SKILL.md: 1 line(s) removed and 1 line(s) added, in 1 place(s).

Added:

    +Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace. Create it as a new, uniquely named file readable only by the user (e.g. `mktemp`), never reusing or overwriting an existing file.

```esr-patches
{"entries":[{"entry":{"changes":[{"hunks":[{"edits":[{"add":"Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace. Create it as a new, uniquely named file readable only by the user (e.g. `mktemp`), never reusing or overwriting an existing file.\n","at":3,"remove":1}],"old_bytes":385,"old_digest":"sha256:07044b39412bfe615c631be3613df88f6a4a0879632f35bd24cff088bae87d06","old_lines":7}],"old_bytes":null,"old_digest":null,"op":"change","path":"SKILL.md"}],"kind":"fix (hygiene)","reason":"Model-proposed fix for l1-fnd-0106dada6490af69eb5d6b1c, l1-fnd-e56991ba19bcaa6217e1fcc6","resolved":[{"file":"SKILL.md","rule":"Output location is a shared temp directory with no unique name or restrictive permissions"},{"file":"SKILL.md","rule":"raised weakness unsafe_temp_file"}],"upstream_commit":"255351f0a1d3a3a1b6fcf87200c1110f5e8c5777"},"id":"sha256:45fc2a476304167b665cc75c3d62a99c3161ccd743a3e1e9b17f370d7aa5cffa"}],"skill":"skills/productivity/handoff","version":1}
```
