# esr review: skills/engineering/grill-with-docs

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: eedaf2562c83155115e9c649fa3ecaac2e10e81d
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    A user-invoked skill that runs a tough interview to sharpen a plan or design
    and writes docs (ADRs and a glossary) along the way. It does this by calling
    two other skills from the same package, "grilling" and "domain-modeling".

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- none

## Fix applied

- none
- Fix offered: none
- No fix needed. esr found no weakness to fix.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
