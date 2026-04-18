# Sources of truth

Each variant tracked by this skill has canonical URLs and a `last_checked` date. The refresh pipeline reads this file, fetches each source, and bumps the date after confirming no change (or after applying changes).

When a new variant is discovered via search, add a new block here with `last_checked: <today>`.

---

## Anthropic official

- **Repo:** https://github.com/anthropics/skills
- **Skill path:** `skills/skill-creator/SKILL.md`
- **Plugin repo:** https://github.com/anthropics/claude-plugins-official
- **Plugin path:** `plugins/skill-creator/skills/skill-creator/SKILL.md`
- **Docs:** https://code.claude.com/docs/en/skills
- **API docs:** https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- `last_checked: 2026-04-18`

## obra/superpowers

- **Repo:** https://github.com/obra/superpowers
- **Skill path:** `skills/writing-skills/SKILL.md`
- `last_checked: 2026-04-18`

## FrancyJGLisboa/agent-skill-creator

- **Repo:** https://github.com/FrancyJGLisboa/agent-skill-creator
- **Scripts:** `scripts/validate.py`, `security_scan.py`, `staleness_check.py`, `skill_registry.py`, `export_utils.py`
- **Installers:** `bootstrap.sh`, `install.sh`, `install-skill.sh`
- `last_checked: 2026-04-18`

## GPT2Skill

- **Site:** https://gpt2skill.com/
- **Alternative:** https://customgpt-to-skill.manus.space/
- `last_checked: 2026-04-18`

## Spec / standard references (for context, not a variant)

- **Agent Skills open standard (Dec 2025):** co-adopted by Anthropic and OpenAI.
- **Skills marketplace / index (community):** https://skillsmp.com
- **Awesome list:** https://github.com/travisvn/awesome-claude-skills
- `last_checked: 2026-04-18`

## Discovery queries (for refresh Step 1b — new-variant search)

These are the queries the refresh pipeline runs to find variants not yet in this file. Update the year placeholder each refresh.

- `claude skill-creator github <YEAR>`
- `SKILL.md open standard <YEAR>`
- `custom GPT to claude skill converter <YEAR>`
- `claude skills multi-platform export <YEAR>`
- `agent skill-creator plugin claude-code`
