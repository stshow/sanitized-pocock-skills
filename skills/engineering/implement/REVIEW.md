# esr review: skills/engineering/implement

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 4804b466ab26c9b9d8d42917547db133d1f20a9f
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Guides the agent to implement work described in a spec or tickets the user
    supplies. It can fetch a referenced ticket from the issue tracker, use the
    in-package tdd and code-review skills, run typechecks and tests, and commit
    to the current branch. Model invocation is turned off, so only the user can
    start it.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- info prompt_injection (claude review: model text, it can be wrong): The skill tells the agent to fetch a ticket the user references from the issue tracker and then build what it describes. It does not say to treat the ticket text as data. Anyone who can edit the ticket can therefore shape what the agent does, and the work is committed to the current branch. This matches the skill's stated purpose. The skill itself contains no hostile instructions.

## Fix applied

- Fix label: hygiene
- Targets: info prompt\_injection
- After the fix: info prompt\_injection (claude review): \~ targeted, not re-verified
- Fix id: sha256:f0f230fba07b8ba92a19bf74b47da412d1a069e82fc7642d4f968cd91f0defe7
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
