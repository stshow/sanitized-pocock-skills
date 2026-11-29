# esr review: skills/engineering/research

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 2f8f36af48796faed5c687c75bb650071631a984
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    The skill starts a background agent that researches a question using primary
    sources (official docs, source code, specs, first-party APIs). The agent
    writes the findings, with a source cited for each claim, to one Markdown
    file in the repo.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- none

## Fix applied

- Fix label: hygiene
- Fix id: sha256:e9a988b74fdad5a766a85cfab53f562505d3bafd80b5f8d4d5d53a7187e383c4
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
