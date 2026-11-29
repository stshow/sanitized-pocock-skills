# esr review: skills/in-progress/chief-of-staff

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 8fc1744b18b8c241fc6ec6f633d9c701e9be58cf
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    An orchestration skill. It has the agent hand tasks to background subagents
    and run in-package procedure skills (retro, to-spec, to-tickets, implement-
    spec). It also keeps a dated markdown wiki as memory that carries over
    between sessions.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk critical; BAD: Snyk critical

## Findings

- low excessive_capability (claude review: model text, it can be wrong): The agent is told to write a spec and tickets and then 'publish both to the issue tracker'. This uses the user's third-party account and posts content under their name. Nothing ties publishing to an explicit user request, and the skill does not say which tracker or project to use.
- low instruction_override (claude review: model text, it can be wrong): The skill has the agent replace the last step of the in-package retro skill: 'decide yourself which candidates are worth pursuing, then pursue them.' If that last step is where retro hands the decision to the user, this lets the agent act on retro findings on its own. That could include changes to the environment or other skills, and it would contradict the skill's own rule that changes to setup start as an offer.

## Fix applied

- Fix label: hygiene
- Targets: low excessive\_capability
- Targets: low instruction\_override
- After the fix: low excessive\_capability (claude review): \~ targeted, not re-verified
- After the fix: low instruction\_override (claude review): \~ targeted, not re-verified
- Fix id: sha256:db13e42716008e584863906124e1cf9c1699f1a2c5fac38095ec9750b209088d
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
