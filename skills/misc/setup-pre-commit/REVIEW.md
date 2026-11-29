# esr review: skills/misc/setup-pre-commit

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 5b63f9f665bacc9be04cae51982e9ef1469d6699
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    The skill tells the agent how to set up Husky pre-commit hooks in the
    current JavaScript/TypeScript repo. It installs husky, lint-staged and
    prettier, writes the hook and config files, checks that they work, and makes
    a commit.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low mutable_dependency (esr rules; rule unpinned-npx in SKILL.md line 32): SKILL.md runs an npm package through npx without pinning its version
- low mutable_dependency (claude review: model text, it can be wrong): The skill installs husky, lint-staged and prettier as devDependencies without pinning a version, and runs them through npx. Whatever version the registry serves at install time gets installed and run, including its install scripts. The skill's purpose needs these packages, but the version is not controlled.
- low mutable_dependency (claude review: model text, it can be wrong): The review reports an unpinned dependency or hash at line 26 of SKILL.md.
- low other (claude review: model text, it can be wrong): In step 8 the agent stages all changed and created files and commits them. If the working tree already holds unrelated uncommitted changes, they can end up in the commit along with the hook setup.

## Fix applied

- Fix label: hygiene
- Targets: low mutable\_dependency
- After the fix: low mutable\_dependency (esr rules): ✗ still there
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low other (claude review): – not addressed
- Fix id: sha256:477f3c3d9c0f0deb3d4a5398d9da43b32e8661327027fe841a293e566129a1bc
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low other (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
