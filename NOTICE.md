# NOTICE

This is a modified copy of Vercel's `web-design-guidelines` skill.

## Sources
- Skill: https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md (version 1.0.0, author: vercel). The agent-skills README states "License: MIT"; no LICENSE file was found at that repository's root on 2026-11-01.
- Rules: https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md, MIT License, Copyright (c) 2025 Vercel Labs (full text in LICENSE). Downloaded 2026-11-02, SHA-256 d246b026f4f29b5823a9cc857f9edf3d2507002e055e32040cadeaf3b38e0234 (same file as on 2026-11-01).

## Changes (2026-11-02)
1. Rules are stored locally in `references/guidelines.md`; the skill no longer downloads and obeys a remote file on each run.
2. Description narrowed to a final code-level audit, with "not for" cases so it does not compete with ui-ux-pro-max, pro-web-studio or frontend-design.
3. Added steps for non-React stacks, French text, skipped folders, a fixes-only-on-request rule, a safety section, and a manual update procedure.
4. `references/guidelines.md`: removed the slash-command frontmatter and the `$ARGUMENTS` line; rule text unchanged.

Changed 2026-11-10 (1.0.0-local.2): description shortened to under 450 characters with the same scope, so that it fits Claude's skill listing budget; the main use case comes first and 'Not for' names only the nearest skills.
