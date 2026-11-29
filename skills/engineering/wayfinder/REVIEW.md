# esr review: skills/engineering/wayfinder

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 25da74eadc3e388b2f2a2cc716f3d44b2fb9dfe0
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Wayfinder plans a large effort as a map issue with child decision tickets on
    the repo's issue tracker. It then works through those tickets one per
    session by delegating to in-package skills such as grilling, domain-
    modeling, research and prototype.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- medium excessive_capability (claude review: model text, it can be wrong): 'Task' tickets can be run by the agent alone (AFK). The examples include signing up for a service, provisioning access and moving data. The resolution comment then records the resulting facts, including where credentials are kept. So, with no human step, an agent could use the user's identity or third-party accounts and write credential-related details into issue-tracker comments that may be shared.
- low prompt_injection (claude review: model text, it can be wrong): The review reports fetched text used as instructions at line 124 of SKILL.md.
- low prompt_injection (claude review: model text, it can be wrong): Each session loads the map's Notes section from the issue tracker. The agent is told to call whichever skills Notes names, and Notes can override the plan-only default so the map carries out execution. Anyone who can edit the map issue, such as collaborators or, on a public tracker, others, can therefore steer later agent sessions.

## Fix applied

- Fix label: hygiene
- Targets: low prompt\_injection
- After the fix: medium excessive\_capability (claude review): – not addressed
- After the fix: low prompt\_injection (claude review): \~ targeted, not re-verified
- After the fix: low prompt\_injection (claude review): – not addressed
- Fix id: sha256:b5f20f6fba5320cb2a33df5e9db437d48087d44c021cc3ff68a43c128092d4a2
- Changed: SKILL.md
- Fix offered: hygiene, checked
- medium excessive\_capability (claude review): No fix. The fix did not apply to the files.
- low prompt\_injection (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
