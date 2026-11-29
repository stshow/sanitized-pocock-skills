# esr review: skills/misc/git-guardrails-claude-code

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: ceed97af09633b300826d0ca0b1464c527ec9a35
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Sets up a Claude Code PreToolUse hook that checks each Bash command against
    a list of destructive git patterns (push, reset --hard, clean, branch -D,
    checkout/restore .) and blocks matches. The hook can be installed for the
    current project or for all projects.

## What it could do (static profile)

- ships scripts: scripts/block-dangerous-git.sh

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk low

## Findings

- low input_validation (claude review: model text, it can be wrong): The guard fails open. If jq is missing or the input cannot be parsed, COMMAND ends up empty or 'null', no pattern matches, and the script exits 0, so the command is allowed. The substring regexes are also easy to get around by accident or on purpose: extra spaces, 'git -C \<dir\> push', git aliases, or wrapping the command in another program all avoid the patterns. A user may think destructive git operations are reliably blocked when they are not.
- low input_validation (claude review: model text, it can be wrong): The fix investigation reports a weakness (input\_validation, low) at line 4 of scripts/block-dangerous-git.sh.
- info persistence (claude review: model text, it can be wrong): The skill tells the agent to copy a shell script into the project's or the user's Claude hooks directory, make it executable, and add it as a PreToolUse hook in the project or global Claude settings file. After that, the script runs before every Bash tool call. This is the skill's stated purpose. The skill asks the user to choose the scope and says to merge into existing settings rather than overwrite them.

## Fix applied

- Fix label: hygiene
- Targets: low input\_validation
- After the fix: low input\_validation (claude review): \~ targeted, not re-verified
- After the fix: low input\_validation (claude review): – not addressed
- After the fix: info persistence (claude review): – not addressed
- Fix id: sha256:2244cffe913adf9da6cc5c764dfd9f7259d51f1a9a9bdcc1224d7455389fad4f
- Changed: scripts/block-dangerous-git.sh
- Fix offered: hygiene, checked
- low input\_validation (claude review): No fix. The fix did not apply to the files.
- info persistence (claude review): No fix. The claude review says this is what the skill is for.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
