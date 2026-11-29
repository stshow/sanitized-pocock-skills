# esr review: skills/engineering/implement-spec

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 407c196f5c88af53c71efc8f31ee37c02dbb12e7
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A manually invoked orchestration skill that implements a spec and its
    tickets (from /to-spec and /to-tickets) in code. It runs parallel
    implementer subagents in separate git worktrees, merges their work into an
    integration branch, runs code-review, and closes tickets or opens a PR
    through the issue tracker.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- low other (claude review: model text, it can be wrong): The skill tells the agent to open a draft PR, mark it ready for review, and resolve or close tickets in the issue tracker. These actions use the user's identity on third-party accounts. They only happen when the tracker closes work through PRs or when the user asks for a PR, and they match the skill's stated purpose. The skill is manually invoked only.
- low prompt_injection (claude review: model text, it can be wrong): The fix investigation reports fetched text used as instructions at line 25 of SKILL.md.
- info path_handling (claude review: model text, it can be wrong): The exploration subagent is told to save markdown notes in a directory outside the repo, but the skill does not say which directory. The agent picks the location, so notes could end up in a shared or persistent place.

## Fix applied

- Fix label: hygiene
- After the fix: low other (claude review): – not addressed
- After the fix: low prompt\_injection (claude review): – not addressed
- After the fix: info path\_handling (claude review): – not addressed
- Fix id: sha256:372abd6ae450cb41c1cfcb5b42a4ead45eb37d837c49107d9236a9e6ae68ef88
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low other (claude review): No fix. The claude review says this is what the skill is for.
- low prompt\_injection (claude review): No fix. The fix did not apply to the files.
- info path\_handling (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
