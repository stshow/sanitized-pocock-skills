# esr review: skills/misc/migrate-to-shoehorn

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 0aea91a3599a4bf7aeec17e3262d4cbcfcbeec23
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    The skill helps the agent migrate TypeScript test files from `as` type
    assertions to the @total-typescript/shoehorn helpers (fromPartial, fromAny,
    fromExact). It installs the npm package, finds test files with grep,
    rewrites the assertions and runs a type check.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low mutable_dependency (claude review: model text, it can be wrong): The review reports an unpinned dependency or hash at line 23 of SKILL.md.
- info mutable_dependency (claude review: model text, it can be wrong): The skill tells the agent to run \`npm i @total-typescript/shoehorn\` with no version pin. Whatever version is current in the registry at run time gets installed, and its install scripts run. That fits the stated purpose, but the result can change over time.

## Fix applied

- Fix label: hygiene
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: info mutable\_dependency (claude review): – not addressed
- Fix id: sha256:f76b4ab85e930af5a917d781d6f4d44f383cd707c1f32d8603ab11bf5fc2a0cc
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- info mutable\_dependency (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
