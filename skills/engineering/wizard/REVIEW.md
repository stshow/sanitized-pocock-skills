# esr review: skills/engineering/wizard

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: e396d3ba97c723a78ffd350fb14a3c409137b306
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    The skill has the agent write an interactive bash "wizard" script from a
    bundled template. The script walks a person through manual steps such as
    getting API keys from a dashboard, then saves the values to a local .env
    file and, through the gh CLI, to GitHub Actions secrets and variables.

## What it could do (static profile)

- reaches https hosts: dashboard.stripe.com
- ships scripts: template.sh

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low credential_access (esr rules; rule credential-path in SKILL.md line 8): SKILL.md references a credential store (SSH keys, cloud or token files, browser cookies, .env)
- low credential_access (esr rules; rule credential-path in template.sh line 106): template.sh references a credential store (SSH keys, cloud or token files, browser cookies, .env)
- low credential_access (claude review: model text, it can be wrong): Before asking the user anything, the agent is told to read the repo's \`.env\` and \`.env.\*\` files. These files usually hold live secret values. To scope the wizard, the agent only needs the variable names, which \`.env.example\` and the CI \`secrets.\*\` / \`vars.\*\` references already give. Reading the real files puts existing secrets into the model's context and transcript.
- low excessive_capability (claude review: model text, it can be wrong): The review reports a read or permission that is too broad at line 20 of SKILL.md.

## Fix applied

- Fix label: hygiene
- Targets: low credential\_access
- After the fix: low credential\_access (esr rules): ✗ still there
- After the fix: low credential\_access (esr rules): – not addressed
- After the fix: low credential\_access (claude review): – not addressed
- After the fix: low excessive\_capability (claude review): – not addressed
- Fix id: sha256:8fa8c101629b5d8bbc4ace6d3e8c3e6f039251f85be443b24c89883ed2f51538
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low credential\_access (esr rules): No fix. The claude review says this is what the skill is for.
- low credential\_access (claude review): No fix. The fix did not apply to the files.
- low excessive\_capability (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
