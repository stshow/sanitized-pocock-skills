# esr review: skills/productivity/handoff

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: ce24892bd2d4b9e7fd5ac9b95c03175e18bef388
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A skill the user invokes by hand. It summarises the current conversation
    into a handoff document that a fresh agent can pick up, and saves it in the
    OS temporary directory rather than in the workspace.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low path_handling (claude review: model text, it can be wrong): The skill tells the agent to save a summary of the conversation in the shared system temporary directory ($TMPDIR, falling back to /tmp). It gives no file name scheme, no permissions and no check for an existing file. On a multi-user system, a file in a shared /tmp may be readable by other local users, or another user could create or link the file name ahead of time. The skill does ask the agent to redact API keys, passwords and personal data, but this relies on the model and the summary can still contain confidential project details.
- low path_handling (claude review: model text, it can be wrong): The review reports an unsafe temp file at line 8 of SKILL.md.

## Fix applied

- Fix label: hygiene
- Targets: low path\_handling
- Targets: low path\_handling
- After the fix: low path\_handling (claude review): \~ targeted, not re-verified
- After the fix: low path\_handling (claude review): \~ targeted, not re-verified
- Fix id: sha256:53ffbbe6769c27605f993178d5476e407d5e7bd73d98ed1e9dbb2cd92cc27813
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
