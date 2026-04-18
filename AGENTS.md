## Skills

| Skill | Purpose |
|-------|---------|
| `skill-creator-creator` | Bootstrap new agent skills |
| `commit-with-emoji` | Split the diff into fine-grained, emoji-prefixed commits |

See `skills/*` for details.

## Commit policy

Whenever the user asks to commit (e.g. "commit this", "make a commit"), **always use the `commit-with-emoji` skill**. NEVER fall back to a plain `git commit` — follow the skill's workflow: survey the diff, plan a single-concern split, show the plan, get approval, then commit each with `<emoji> <prefix>(<scope>)?: <title>` per the 1-to-1 emoji/prefix table in `skills/commit-with-emoji/SKILL.md`.
