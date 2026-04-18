# Triggering tips

A skill only helps if Claude invokes it at the right moment. The `description` field is the entire signal. Tune it.

## Pattern: action + trigger phrases + anti-triggers

```
description: <what the skill does in one clause>. Trigger when <specific user intents / phrases>. Do NOT trigger when <adjacent-but-wrong cases>.
```

The anti-trigger clause is what separates reliable skills from flaky ones. It tells Claude what **not** to match on.

## Examples

**Reliable:**
> Review a pull request for correctness and security. Trigger when the user asks to review a PR, review changes, or audit a diff. Do not trigger for general code questions or when the user is writing new code.

**Flaky:**
> Code review helper.

## Iterate with the smoke test loop

1. Write the description.
2. Restart Claude Code.
3. Type 3–5 phrases a real user might use. Count how many trigger the skill.
4. Type 3–5 adjacent phrases that should **not** trigger. Count false positives.
5. If recall < 80% or precision < 80%, edit the description and repeat.

## Common failure modes

- **Too generic** ("helps with X") → low recall.
- **Too narrow** (only matches one exact phrase) → low recall on paraphrases.
- **Overlaps another skill** → Claude picks the wrong one. Fix by adding anti-triggers to both.
- **Describes implementation, not intent** ("uses regex to parse…") → Claude can't match user language to it.

## Rule of thumb

Read your description out loud. If you can't tell from it alone **what the skill does** and **what a triggering user message sounds like**, it's not specific enough yet.
