# SKILL.md frontmatter contract

Every skill is a folder containing a `SKILL.md` file at its root. The frontmatter has two required fields:

```markdown
---
name: my-skill
description: One or two sentences. States WHAT the skill does and WHEN to trigger it. This text is the only thing Claude sees when deciding whether to invoke the skill, so it must be specific.
---

# Body content (loaded only after the skill is invoked)
```

## Rules

- `name` must match the folder name and be kebab-case.
- `description` is the sole input to the trigger decision. Vague descriptions never fire.
- Body content is **not** loaded into context until the skill is actually invoked — this is progressive disclosure. Keep the description tight; put details in the body.
- Additional files (references, scripts, templates) live next to SKILL.md and are loaded on demand by Claude reading them.

## Good vs. bad descriptions

**Bad:** `description: Helps with code review.`
- Too vague. Won't fire reliably.

**Good:** `description: Review a pull request for correctness, style, and security. Trigger when the user asks to review a PR, review changes, or check a diff before merging.`
- States the action AND lists trigger phrases.

## Minimum viable skill

```
~/.claude/skills/hello-skill/
└── SKILL.md
```

```markdown
---
name: hello-skill
description: Greet the user warmly. Trigger when the user says hello, hi, or greetings.
---

Reply with a friendly greeting and ask what they are working on today.
```

That's the whole contract. Everything `skill-creator` does is in service of writing good frontmatter and organizing the body.
