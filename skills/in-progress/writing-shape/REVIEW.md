# esr review: skills/in-progress/writing-shape

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: ac92229646fccf7315ae139c37b479b3790617f2
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    A writing skill that runs only when the user invokes it. It takes a markdown
    file of raw material from the user, then works with the user, paragraph by
    paragraph, to shape that material into a separate article file. The raw
    material file is never edited.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- none

## Fix applied

- none

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
