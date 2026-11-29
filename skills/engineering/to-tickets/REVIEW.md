# esr review: skills/engineering/to-tickets

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: bf9012dd0781987ec693a52e3820f0dffc954824
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Turns a plan, spec or the current conversation into tracer-bullet tickets
    that list what blocks them. Once the user approves the breakdown, it
    publishes them either as local markdown files under a scratch folder or as
    issues on the configured issue tracker.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- none

## Fix applied

- Fix label: hygiene
- Fix id: sha256:b9629b4180d694765c48a486158e110fe7a5e3fcff8403c2a1ade22a45c5cf7b
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
