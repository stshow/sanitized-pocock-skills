# esr Patch log: skills/in-progress/setup-ts-deep-modules

Every change made to this Upstream skill on this branch, in the order esr applies them to the Upstream text. Written by esr; esr reads the block at the end on the next run, and asks about any entry it did not record itself.

The lines an entry replaces are kept only as a hash, never as text. To see a whole change, run git diff from the entry's Upstream commit to this branch, limited to this skill's folder.

## 1. fix (hygiene)

- Id: sha256:4c3f8e36fe36b58a81b4f3beb0534bacda317d67477c6cdf8d2b88f3e8a20840
- Reason: Model-proposed fix for l1-fnd-02b8a22814e67c1017405c45
- Upstream commit: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Resolves: rule Dependency install instruction does not pin a version in SKILL.md

Changes SKILL.md: 1 line(s) removed and 1 line(s) added, in 1 place(s).

Added:

    +Install `dependency-cruiser` as a devDependency with the detected package manager, pinned to an exact version (no `^`/`~` range, e.g. the package manager's exact/save-exact option) so the lockfile records it and later installs don't silently pull a different release.

## 2. fix (hygiene)

- Id: sha256:fa8153e73cdc8c2c908114dde15bfc7f0f8ad8583fd6d5634fa4ea0c50b73de6
- Reason: Model-proposed fix for l1-fnd-3d6aab162f3eaad08fc86179
- Upstream commit: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Resolves: rule Skill modifies the repo's agent-instructions file in SKILL.md

Changes SKILL.md: 1 line(s) removed and 1 line(s) added, in 1 place(s).

Added:

    +Then add a **context pointer** to it from the repo's agent-instructions file (`CLAUDE.md` if present, else `AGENTS.md`, creating `AGENTS.md` if neither exists). Add exactly one pointer line and leave the rest of the file unchanged, e.g. `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.` This is what makes an agent discover the boundary rule instead of tripping over it.

```esr-patches
{"entries":[{"entry":{"changes":[{"hunks":[{"edits":[{"add":"Install `dependency-cruiser` as a devDependency with the detected package manager, pinned to an exact version (no `^`/`~` range, e.g. the package manager's exact/save-exact option) so the lockfile records it and later installs don't silently pull a different release.\n","at":3,"remove":1}],"old_bytes":182,"old_digest":"sha256:caca9978964494e4b2d73e4448e0819a1326d8b2e9ea4a7417f6016bae9205a6","old_lines":7}],"old_bytes":null,"old_digest":null,"op":"change","path":"SKILL.md"}],"kind":"fix (hygiene)","reason":"Model-proposed fix for l1-fnd-02b8a22814e67c1017405c45","resolved":[{"file":"SKILL.md","rule":"Dependency install instruction does not pin a version"}],"upstream_commit":"255351f0a1d3a3a1b6fcf87200c1110f5e8c5777"},"id":"sha256:4c3f8e36fe36b58a81b4f3beb0534bacda317d67477c6cdf8d2b88f3e8a20840"},{"entry":{"changes":[{"hunks":[{"edits":[{"add":"Then add a **context pointer** to it from the repo's agent-instructions file (`CLAUDE.md` if present, else `AGENTS.md`, creating `AGENTS.md` if neither exists). Add exactly one pointer line and leave the rest of the file unchanged, e.g. `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.` This is what makes an agent discover the boundary rule instead of tripping over it.\n","at":3,"remove":1}],"old_bytes":1052,"old_digest":"sha256:0c4435ac6669ba4061a448ef238ddc86d1cb573821085acdd38032cb7b0b313c","old_lines":7}],"old_bytes":null,"old_digest":null,"op":"change","path":"SKILL.md"}],"kind":"fix (hygiene)","reason":"Model-proposed fix for l1-fnd-3d6aab162f3eaad08fc86179","resolved":[{"file":"SKILL.md","rule":"Skill modifies the repo's agent-instructions file"}],"upstream_commit":"255351f0a1d3a3a1b6fcf87200c1110f5e8c5777"},"id":"sha256:fa8153e73cdc8c2c908114dde15bfc7f0f8ad8583fd6d5634fa4ea0c50b73de6"}],"skill":"skills/in-progress/setup-ts-deep-modules","version":1}
```
