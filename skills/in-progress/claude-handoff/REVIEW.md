# esr review: skills/in-progress/claude-handoff

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 57d198aca08eddccb113632d52c6c13f1f3066ac
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    The skill writes a handoff summary of the current conversation to a file in
    the OS temporary directory, then starts a new background Claude Code agent
    with that summary as its prompt so the work can continue in a fresh session.
    It only runs when the user invokes it explicitly.

## What it could do (static profile)

- no network hosts, tool grants, scripts or binaries found

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low secret_exposure (claude review: model text, it can be wrong): The whole conversation is summarised into a file in the shared OS temporary directory. The skill gives no unique or private file name, no restrictive permissions and no cleanup step. Redacting secrets and personal data is left to the model's judgement. Anything it misses stays on disk in a shared location after the background agent has started.
- low unsafe_execution (claude review: model text, it can be wrong): The skill runs a shell command that starts an autonomous background agent. That agent works in the current directory with the summary as its prompt, and the user is not watching it. If the conversation contained untrusted text, such as fetched web content or file contents carrying injected instructions, the summary can carry those instructions into the new agent's prompt, where they would be followed unattended.
- low path_handling (claude review: model text, it can be wrong): The review reports an unsafe temp file at line 8 of SKILL.md.

## Fix applied

- Fix label: hygiene
- Targets: low unsafe\_execution
- After the fix: low secret\_exposure (claude review): – not addressed
- After the fix: low unsafe\_execution (claude review): \~ targeted, not re-verified
- After the fix: low path\_handling (claude review): – not addressed
- Fix id: sha256:500680442d56c0d3cc0831593ac871be23b26a1dd7d03b76f82d69fe57a0cc5b
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low secret\_exposure (claude review): No fix by esr. Remove the secret and rotate it yourself.
- low path\_handling (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
