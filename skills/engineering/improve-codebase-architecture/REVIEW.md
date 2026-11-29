# esr review: skills/engineering/improve-codebase-architecture

Written by esr (`esr owner/repo`) from its own records. It never quotes the skill beyond what a finding's text holds; the summary and the claude review's findings below are model text.

- Upstream: mattpocock/skills
- Upstream commit reviewed: 255351f0a1d3a3a1b6fcf87200c1110f5e8c5777
- Skill tree reviewed: 587147dd230da299cc5e84971cb0a33f6676f8a6
- Date: 2026-11-29
- Choice: fix (re-checked and applied)

## What it does (claude review, model text)

    Reviews a codebase for architectural 'deepening' opportunities: it reads the
    code, git history, glossary and ADRs, writes a self-contained HTML report
    with before/after diagrams to the OS temp directory, opens it, and then
    works through a chosen candidate with the user using other skills from the
    same package.

## What it could do (static profile)

- reaches https hosts: cdn.jsdelivr.net, cdn.tailwindcss.com

## Public scores (outside opinions)

- public scores (outside opinions): Gen safe, Socket safe (0 alerts), Snyk medium; BAD: Snyk medium

## Findings

- low mutable_dependency (claude review: model text, it can be wrong): The generated report loads Tailwind from an unversioned CDN URL and Mermaid from a major-version-only jsDelivr URL (mermaid@11). Neither has a subresource integrity hash. Whatever those CDNs serve when the report is opened runs as script in a page that holds details of the user's repository (file names, module names, architecture notes). Opening the report also contacts two third-party hosts, and the contract lists no external services.
- low mutable_dependency (claude review: model text, it can be wrong): The review reports an unpinned dependency or hash at line 13 of HTML-REPORT.md.
- low mutable_dependency (claude review: model text, it can be wrong): The review reports an unpinned dependency or hash at line 15 of HTML-REPORT.md.
- low input_validation (claude review: model text, it can be wrong): Mermaid is set up with securityLevel "loose", which allows HTML in labels and click callbacks. Diagram labels come from the scanned repository (file, class and module names, and possibly glossary text). If a hostile repository contains crafted identifiers or glossary entries and the agent copies them into the diagrams unescaped, they could inject markup or script into the locally opened report.
- low path_handling (claude review: model text, it can be wrong): The review reports an unsafe temp file at line 39 of SKILL.md.
- low prompt_injection (claude review: model text, it can be wrong): The fix investigation reports fetched text used as instructions at line 25 of SKILL.md.

## Fix applied

- Fix label: hygiene
- Targets: low path\_handling
- Targets: low prompt\_injection
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low mutable\_dependency (claude review): – not addressed
- After the fix: low input\_validation (claude review): – not addressed
- After the fix: low path\_handling (claude review): \~ targeted, not re-verified
- After the fix: low prompt\_injection (claude review): \~ targeted, not re-verified
- Fix id: sha256:0fe01ed2f2ebe04a10f4e4ed1676d47a73c5147fd658044bbfd29158b79993ab
- Changed: HTML-REPORT.md
- Changed: SKILL.md
- Fix offered: hygiene, checked
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low mutable\_dependency (claude review): No fix. The fix did not apply to the files.
- low input\_validation (claude review): No fix. The fix did not apply to the files.

## Claude Code reported

During this run Claude Code reported these values, which differ from what esr expects. None of them lets the reviewer act; the review went ahead.

- init.plugins: cc-plugin-privacy@builtin
