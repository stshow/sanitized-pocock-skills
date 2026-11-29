# esr review: skills/engineering/prototype

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: e41d92e171f074a2b6887d8f6faca4a15c83d1ca
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    Guides the agent in building throwaway prototypes to answer a design
    question. It makes either a single self-contained HTML logic demo for
    clicking through a state model, or several UI variants on one route that can
    be switched with a URL parameter and a floating bar. The validated result is
    then folded into real code and the prototype is kept on a throwaway branch.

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
