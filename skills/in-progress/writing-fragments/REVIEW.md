# esr review: skills/in-progress/writing-fragments

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 98e500e0097ec80f52f6a024c5a2ff6d15235bdb
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    A writing aid the user invokes explicitly. It interviews the user about a
    topic they want to write about and appends the raw text fragments that come
    up to a single markdown file at a path the user chooses, without imposing
    any structure.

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
