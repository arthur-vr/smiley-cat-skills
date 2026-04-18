---
name: commit-with-emoji
description: 'Split the current working-tree diff into fine-grained, single-concern commits with messages in the form `<emoji> <type>(<scope>)?: <title>`. Every message combines a gitmoji-style emoji with a Conventional-Commits type prefix (feat, fix, docs, refactor, etc), in English. Use when the user asks to commit changes with emoji, commit in gitmoji style, split a big diff into small commits, or asks for "emoji commits".'
author: arthur-vr
---

# commit-with-emoji

Takes whatever is currently uncommitted and turns it into a series of small, focused commits — each one about a single concern, each message prefixed with a gitmoji-style emoji.

## When to use

Trigger on:
- "Commit with emoji / gitmoji"
- "Split the diff into commits"
- "Commit these changes, one concern per commit"
- "Emoji commits please"

Do not trigger when the user just wants one quick commit without structure — use the normal commit flow.

## Workflow

1. **Survey.** Run in parallel:
   - `git status` (no `-uall`)
   - `git diff` (unstaged)
   - `git diff --staged` (already staged)
   - `git log -n 5 --oneline` (pick up the repo's commit-message style — emoji-heavy or plain)
2. **Plan the split.** Group hunks by concern. One concern = one commit. Common splits:
   - New feature vs. refactor touching the same file
   - Docs changes vs. code changes
   - Config / dependency changes vs. behavior changes
   - Test additions vs. implementation (unless genuinely coupled)
   - Renames/moves vs. content edits
3. **Show the plan first.** Print the planned commits as a numbered list — emoji + title + files — and get user approval before committing anything. Do not commit without confirmation.
4. **For each approved commit:**
   - Stage only the relevant files/hunks (`git add <paths>` or `git add -p` if hunks within a file need splitting).
   - Commit with the emoji-prefixed message (see Rules).
5. **Verify.** `git status` at the end should be clean (or only have what the user intentionally left unstaged).

If there are no changes, stop and say so — do not create empty commits.

## Rules

- **Every message has both an emoji AND a Conventional-Commits type prefix.** Format: `<emoji> <type>(<scope>)?: <title>`. No exceptions.
  - The emoji comes first (raw unicode, not `:sparkles:` shortcode).
  - Then the CC type (see table) and optional scope in parens.
  - Then a colon, space, and the imperative title.
- **Messages are in English**, even if the conversation is in another language.
- **One concern per commit.** If a commit message needs "and" joining two unrelated changes, split it.
- **Title ≤ 72 chars**, imperative mood ("add X", not "added X" or "adds X"). No trailing period.
- **Body optional**, used when the *why* isn't obvious from the diff. Keep it brief.
- **Emoji and prefix are 1-to-1** — each emoji in the table has exactly one prefix. Never substitute. `🐛 fix:` is correct; `🐛 feat:` or `🐛 patch:` is wrong.
- **Pick the most specific emoji**, not the most generic. Prefer ✨ over 🎉 for a new feature; prefer 🐛 over ♻️ when fixing a bug even if the fix looks like a refactor.
- **Scope** is optional but useful — the filename, module, or component touched: `✨ feat(auth): add OAuth login`.
- **Don't mix** `--amend`, `--no-verify`, or force-push into this flow. If a hook fails, fix and make a NEW commit.

## Emoji + prefix table (1-to-1)

Each emoji maps to exactly one unique prefix. No sharing. If the change doesn't match a row cleanly, split it until each piece fits a single row.

| Emoji | Prefix | Use for |
|---|---|---|
| ✨ | `feat` | New feature |
| 🐛 | `fix` | Bug fix (general) |
| 📝 | `docs` | Documentation (README, comments, docstrings) |
| 🎨 | `style` | Code formatting, whitespace (no behavior change) |
| ♻️ | `refactor` | Refactor in place (no behavior change) |
| ⚡️ | `perf` | Performance improvement |
| 🔥 | `remove` | Remove code or files |
| ✅ | `test` | Add or update passing tests |
| 💚 | `ci-fix` | Fix broken CI |
| 🔧 | `config` | Config files (tsconfig, eslint, prettier) |
| 🔨 | `build` | Dev scripts / build tooling |
| 📦 | `pkg` | Packaging, bundling, compiled output |
| ⬆️ | `deps-up` | Upgrade dependency |
| ⬇️ | `deps-down` | Downgrade dependency |
| ➕ | `deps-add` | Add dependency |
| ➖ | `deps-rm` | Remove dependency |
| 🔒 | `sec` | Security fix |
| 🚑 | `hotfix` | Critical hotfix (prod-breaking) |
| 🚧 | `wip` | Work-in-progress commit |
| 🚚 | `move` | Move or rename files/paths |
| 🏷️ | `types` | Type definitions, type annotations |
| 💄 | `ui` | UI / visual styling |
| 🌐 | `i18n` | Internationalization / localization |
| 🔊 | `log-add` | Add logs |
| 🔇 | `log-rm` | Remove logs |
| 🎉 | `init` | Initial commit / project kickoff |
| 🚀 | `deploy` | Deploy |
| 🔖 | `release` | Release / version tag |
| 🩹 | `patch` | Simple, non-critical fix |
| 🗃️ | `db` | Database / schema changes |
| 👷 | `ci` | CI config (not a fix) |
| 🔀 | `merge` | Merge branches |
| ⏪ | `revert` | Revert changes |
| 🧪 | `test-fail` | Add a deliberately failing test |
| 🥅 | `errors` | Error handling |
| 📈 | `analytics` | Analytics / tracking |
| 🔐 | `auth` | Secrets / auth |
| 🙈 | `ignore` | `.gitignore` changes |

Fall back to full gitmoji (https://gitmoji.dev) only when no row fits — if you add a new emoji, assign it a unique prefix too.

## Message format

```
<emoji> <type>(<scope>)?: <imperative title ≤72 chars>

<optional body explaining why, wrapped at ~72 chars>
```

`<scope>` is optional. Everything else is required. Examples below.

## Examples

Good:
- `✨ feat(settings): add dark-mode toggle to preferences panel`
- `🐛 fix(pagination): correct off-by-one in page offset calculation`
- `♻️ refactor(auth): extract user-validation into its own module`
- `📝 docs(retry): document the exponential-backoff algorithm`
- `⬆️ deps-up: upgrade react to 19.2.0`
- `🔥 remove(auth): drop unused legacy helpers`
- `🔒 sec(search): escape user input in query builder`
- `🚚 move: rename utils/ to lib/`
- `✅ test(payments): cover refund edge cases`
- `🔧 config: switch eslint to flat config`
- `🔇 log-rm(ingest): drop per-row debug logs`

Bad:
- `Update code` — no emoji, no prefix, vague
- `✨ add dark-mode toggle` — missing `feat:` prefix
- `feat: add dark-mode toggle` — missing emoji
- `✨ feat: add feature and fix bug` — two concerns
- `🎉 init: various improvements` — wrong emoji, vague title
- `✨ feat: Added new feature.` — past tense, trailing period
- `🐛 feat: fix the thing` — emoji/prefix disagree (🐛 → `fix` only)
- `🔥 chore: remove old helpers` — wrong prefix (🔥 → `remove`, not `chore`)
- `⬆️ deps: upgrade react` — wrong prefix (⬆️ → `deps-up`, not `deps`)

## Splitting heuristics (when the diff is big)

- If a file has both feature code and unrelated formatting fixes, stage hunks separately: one `✨` commit for the feature, one `🎨` commit for the formatting.
- Dependency bumps (`package.json`, `requirements.txt`, lock files) go in their own `⬆️` / `➕` / `➖` commit.
- New files + their tests can be one `✨` commit if they're the same feature; split into `✨` + `✅` only if tests were added separately to existing code.
- Config churn (tsconfig, eslint, prettier) is its own `🔧` commit — don't bundle with feature work.
- Renames go in a `🚚` commit *before* the commit that edits the renamed file's contents, so `git log --follow` stays clean.

## Safety

- Never `git add -A` or `git add .` blindly. Stage by path.
- Never commit `.env`, `credentials*`, `*.pem`, or anything that looks like a secret — warn the user and skip.
- Never force-push. Never amend without explicit user request.
- If a pre-commit hook fails, diagnose it — don't bypass with `--no-verify`.
