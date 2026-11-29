# esr review: skills/in-progress/software-factory

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 6562f61d6af157b109e7e1f61f670966d62218de
- Date: 2026-11-29
- Choice: keep

## What it does (claude review, model text)

    A documentation-only skill that gives the agent a shared vocabulary and a
    design method for planning a 'software factory' (agents that turn tickets,
    PRs and schedules into merged code). It also ships reference surveys of
    ticket trackers, git hosts, runners and observability platforms. It contains
    no scripts or commands, and the frontmatter limits it to explicit
    invocation.

## What it could do (static profile)

- reaches https hosts: about.gitea.com, about.gitlab.com, airtable.com, asana.com, aws.amazon.com, blog.tangled.org, clickup.com, code.claude.com, code.storage, cursor.com, developer.atlassian.com, developers.openai.com, developers.plane.so, docs.fly.io, docs.github.com, docs.gitlab.com, docs.litellm.ai, e2b.dev, forgejo.org, github.com and 26 more

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- none

## Fix applied

- none
- Fix offered: none
- No fix needed. esr found no weakness to fix.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
