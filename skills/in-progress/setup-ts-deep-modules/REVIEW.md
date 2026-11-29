# esr review: skills/in-progress/setup-ts-deep-modules

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: b32508a8a7d62c07d32d7c5cff84d357719def7f
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    A user-invoked skill that installs dependency-cruiser in a TypeScript repo
    and adds a config so each package under the packages root can only be
    imported through its root entry-point files. It also adds a lint script,
    scaffolds an example package, checks that the rules catch a violation, and
    documents the convention.

## What it could do (static profile)

- reaches https hosts: github.com
- ships scripts: dependency-cruiser.config.cjs

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low mutable_dependency (claude review: model text, it can be wrong): Step 2 tells the agent to install dependency-cruiser as a devDependency with no version or range. Whatever version the registry serves at install time gets added, and later lint runs execute it. This fits the stated purpose, but the version is not pinned.
- low mutable_dependency (claude review: model text, it can be wrong): The review reports an unpinned dependency or hash at line 49 of SKILL.md.
- info persistence (claude review: model text, it can be wrong): Step 7 adds a line to the repo's agent-instructions file (CLAUDE.md, or AGENTS.md, which it creates if neither file exists). The line points future agent sessions to the packages README. The added text is a harmless documentation pointer, but it is a lasting change to the instructions that future agents read.

## Fix applied

- Fix label: hygiene
- Targets: info persistence
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: info persistence (claude review): \~ targeted, not re-verified
- Fix id: sha256:d46c7493d24e8f72a2d46fa8719ccf60f831f959144d9ba282da2afb5cef0f4e
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
