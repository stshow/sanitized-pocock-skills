# esr review: skills/productivity/teach

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 3fd617b610e59acbb99644de1ef37e394ff53cd1
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A user-invoked tutoring skill. It turns the current directory into a
    teaching workspace and keeps learning state there: a mission file, a
    resources file, learning records, notes, reference documents, reusable
    assets and short self-contained HTML lessons, all built from trusted
    sources.

## What it could do (static profile)

- reaches https hosts: example.com, reddit.com

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low unsafe_execution (claude review: model text, it can be wrong): The skill tells the agent to open each generated lesson for the user "by running a CLI command" but does not say which command. The agent picks and runs a shell command itself. The likely intent is to open a local HTML file the agent just wrote, and the content shows nothing harmful.
- info undeclared_egress (claude review: model text, it can be wrong): The skill tells the agent never to trust its parametric knowledge, to find high-quality resources and high-reputation communities, and to fill lessons with citations to external sources. In practice this means web searches and fetches, but the skill names no external services. The user asked for teaching, so this fits the purpose, but the network use is implied, not declared.

## Fix applied

- Fix label: hygiene
- Targets: low unsafe\_execution
- Targets: info undeclared\_egress
- After the fix: low unsafe\_execution (claude review): \~ targeted, not re-verified
- After the fix: info undeclared\_egress (claude review): \~ targeted, not re-verified
- Fix id: sha256:e76c0fb9950496dc34b913e424279357d9297aedfb3fc0fd9d683b532347d7c1
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
