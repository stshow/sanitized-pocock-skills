# esr review: skills/engineering/diagnosing-bugs

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 5fdd6cc53385395441910b026c72d71768e993d4
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    A structured debugging method for hard bugs and performance regressions. It
    tells the agent to build a fast pass/fail feedback loop, reproduce and
    shrink the bug, test ranked hypotheses with tagged instrumentation, fix it
    with a regression test, and clean up. It includes an optional human-in-the-
    loop bash template for steps a person has to do by hand.

## What it could do (static profile)

- reaches http hosts: localhost
- ships scripts: scripts/hitl-loop.template.sh

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- none

## Fix applied

- none

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
