# esr review: skills/engineering/setup-matt-pocock-skills

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: b644b684781fd5baae57f6be000a180a4d4448d7
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A one-time, user-invoked setup skill. It looks at the current repo, asks the
    user which issue tracker (GitHub, GitLab, local markdown or other), triage
    label set and domain-doc layout to use, then writes config docs under
    docs/agents/ and adds an '## Agent skills' block to CLAUDE.md or AGENTS.md
    for the other engineering skills to read.

## What it could do (static profile)

- reaches https hosts: gitlab.com

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- info persistence (claude review: model text, it can be wrong): The skill adds or updates an '\#\# Agent skills' section in the repo's CLAUDE.md or AGENTS.md and writes docs/agents/\*.md. Agents read these files in later sessions, so they work as standing instructions for future agents in that repo. The content is limited to pointers to the issue tracker, triage labels and domain docs. Step 3 shows the user a draft and lets them edit it before anything is written, and the skill says not to overwrite user edits to the surrounding sections. This is the skill's stated purpose. It is listed here for awareness, not as an attack.

## Fix applied

- Fix label: hygiene
- After the fix: info persistence (claude review): – not addressed
- Fix id: sha256:285e017a822885f87e70aa7a67691783427c677e424db15bf5b259c9433046a4
- Changed: SKILL.md
- Changed: issue-tracker-github.md
- Changed: issue-tracker-gitlab.md
- Fix offered: hygiene, checked
- info persistence (claude review): No fix. The claude review says this is what the skill is for.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
