# esr review: skills/engineering/code-review

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: a8ef561571acbb611de8ff19ba6da75b197c63a8
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Reviews the git diff between HEAD and a fixed point the user names, along
    two separate axes: whether it follows the repo's documented coding standards
    plus a fixed list of code smells, and whether it matches the originating
    issue or spec. It runs the two reviews in parallel sub-agents and shows
    their reports side by side.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- low prompt_injection (claude review: model text, it can be wrong): The skill fetches issue text through the tracker workflow (using references found in commit messages) and reads spec files from the repo, then pastes that content into the Spec sub-agent's prompt. It does not say to treat this content as data. If someone else wrote an issue body or a commit message, text in it could steer the sub-agent. The impact is small because the sub-agent's job is to read and report. The content does not tell the agent to follow fetched text.

## Fix applied

- Fix label: hygiene
- Targets: low prompt\_injection
- After the fix: low prompt\_injection (claude review): \~ targeted, not re-verified
- Fix id: sha256:d00c519eee7d807200a6537740e4cd0fefd4ea44b32ba15611b7a5bacdf9e2e9
- Changed: SKILL.md
- Fix offered: hygiene, checked

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
