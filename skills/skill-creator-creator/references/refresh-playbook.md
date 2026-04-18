# Refresh playbook

How this skill keeps itself current. Follow these steps exactly when the user says yes at Step 0, or when they ask to "check for updates / refresh the matrix / see what's new".

Treat this as a script Claude executes — verify with web access, diff against current state, **never silently overwrite**, and always confirm edits with the user before writing.

---

## Prerequisites

- Web access (`WebFetch` and `WebSearch` available).
- Today's date — use it to set `last_checked`.

If web access is blocked, stop and tell the user: refresh can't run, fall back to the current matrix and note it may be stale.

---

## Step 1 — Fetch each known source

Read `references/sources.md`. For every variant, run `WebFetch` against its canonical URL with a prompt like:

> "List every script, feature, installer command, and dependency this skill-creator ships today. Name concrete files. Note anything that changed recently (new scripts, deprecated flags, renamed paths)."

Parallelize the fetches — one `WebFetch` per variant in a single tool-call batch.

Capture for each variant:

- New/removed/renamed scripts in `scripts/`
- Changed install commands or repo paths
- New or deprecated features (eval harness, validator, etc.)
- New dependencies
- Archival / deprecation notices

---

## Step 1b — Discover new variants

Run the discovery queries from `sources.md` via `WebSearch` (replacing `<YEAR>` with the current year). Parallelize.

For each hit that looks like a plausible new skill-creator:

1. Check repo age, stars, last commit — filter out dead/abandoned projects.
2. Verify it's actually a skill-creator (not just a skill collection).
3. Surface to the user as *"Found a new candidate: `<repo>`. Add it? (y/N)"*

Don't auto-add. The user decides.

---

## Step 2 — Diff against current state

For each variant, compare the fetched data against:

- `references/feature-matrix.md` (the per-variant deep notes)
- `SKILL.md` (the summary table)
- `references/install.md` (install commands)

Produce a short change-set per variant:

```
## FrancyJGLisboa/agent-skill-creator
- NEW: scripts/lint.py (lints SKILL.md body for style)
- CHANGED: bootstrap.sh URL moved to raw.githubusercontent.com/.../v2/bootstrap.sh
- REMOVED: skill_registry.py (merged into export_utils.py)
```

If nothing changed for a variant, just note "no changes" and move on.

---

## Step 3 — Present the change-set to the user

Show the full diff summary in one message. Format:

```
Refresh results (<today>):

Anthropic official: no changes
obra/superpowers:   no changes
FrancyJGLisboa:     3 changes (see above)
GPT2Skill:          1 change — now supports Web Search via tool shim
NEW CANDIDATE:      acmeco/claude-skill-forge — 1.2k stars, active — add?

Apply all / pick / skip?
```

---

## Step 4 — Apply approved edits

For each approved change:

1. Edit `references/feature-matrix.md` (the deep notes).
2. Edit the summary table in `SKILL.md` if a column changed.
3. Edit `references/install.md` if install commands moved.
4. Bump `last_checked: <today>` in `references/sources.md` for that entry.

For new variants:

1. Add a new block to `references/feature-matrix.md`.
2. Add a new row to the SKILL.md table.
3. Add install commands to `references/install.md`.
4. Add a new source block to `references/sources.md`.

For deprecated/dead variants:

1. Mark them `[DEPRECATED]` in the table rather than deleting — users may still encounter them in the wild.
2. Note the deprecation reason and what to use instead.

Use `Edit`, not `Write`, for targeted changes. Reserve full rewrites for when a variant's entry needs restructuring.

---

## Step 5 — Verify

After edits:

- Re-read `SKILL.md` — confirm the table still parses (all rows have the same column count).
- Confirm every variant referenced in the table has an entry in `feature-matrix.md` and `sources.md`.
- Confirm `last_checked` dates are today for the variants that were touched.

---

## Step 6 — Commit note

If the repo is under git, suggest a commit message to the user:

```
refresh: skill-creator matrix as of <today>

- <variant>: <short change>
- <variant>: <short change>
- new: <variant added>
```

Don't commit without explicit approval.

---

## Failure modes to watch

- **Rate limits / 404s** — if a WebFetch fails, don't assume the variant is dead. Retry once, then mark as "not verified this refresh" and leave `last_checked` unchanged.
- **Hallucinated changes** — always quote the actual fetched text (file names, commands) in the change-set so the user can sanity-check.
- **Drift between table and deep notes** — fix both or neither. An inconsistent matrix is worse than a stale one.
- **New variant that duplicates an existing one** — some repos are forks; don't list both unless they diverge meaningfully.

---

## When *not* to refresh

- User is in a hurry and just wants an install recommendation.
- Last refresh was within 30 days and nothing seems off.
- No web access available.

In those cases, skip Step 0 and proceed with the current matrix. Tell the user the matrix is as of `last_checked` and offer refresh later.
