# esr review: skills/engineering/triage

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 4cb951d62ecccaed601cdc5f9a1b7b3d8a799635
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A maintainer-invoked workflow for triaging issues and external pull requests
    on a project issue tracker. It applies category and state labels, checks the
    codebase for existing implementations and past rejections, reproduces
    claims, posts AI-labelled comments and agent briefs, and keeps a .out-of-
    scope/ record of rejected feature requests.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen medium, Socket safe (0 alerts), Snyk medium; BAD: Gen medium, Snyk medium

## Findings

- medium unsafe_execution (claude review: model text, it can be wrong): To verify a pull request, the agent is told to check out the diff and run the relevant tests or commands. Bugs are verified by following the reporter's reproduction steps. Discovery deliberately targets external contributors' PRs. So the agent runs code and commands written by untrusted third parties on the maintainer's machine. It works with the maintainer's local credentials and environment, and the skill names no sandbox or isolation. A malicious PR could change test scripts, build hooks or package manifests to run arbitrary code when the tests run.
- low prompt_injection (claude review: model text, it can be wrong): The agent reads the full issue or PR body, comments and diff from external reporters. It then writes agent briefs that AGENT-BRIEF.md calls the authoritative specification for an AFK agent. The skill never says to treat issue, comment or diff text as data and not as instructions. Text planted in an issue could steer the triage agent, for example into running commands, changing labels or files, or getting attacker-chosen instructions into a brief that a later unattended agent follows.

## Fix applied

- Fix label: security
- Targets: medium unsafe\_execution
- Targets: low prompt\_injection
- After the fix: medium unsafe\_execution (claude review): \~ targeted, not re-verified
- After the fix: low prompt\_injection (claude review): \~ targeted, not re-verified
- Fix id: sha256:797d609d91fafa5957f48b88f3c122fff7ca1000e51d4924452f6a2a8b04deb8
- Changed: SKILL.md
- Fix offered: security, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
