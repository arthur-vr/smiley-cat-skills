---
name: skill-creator-creator
description: Onboard, audit, and augment skill-creator installs. If no skill-creator is installed, interview the user about needed features (eval harness, validators, multi-platform export, GPT migration, team registry) and install the right variant. If one is already installed, analyze it against the feature matrix and propose cherry-picking missing components from other variants (e.g. add Anthropic's run_loop eval harness to a FrancyJGLisboa install). Use when the user asks how to start building Claude skills, which skill-creator to install, how to improve their existing setup, or what capabilities they're missing.
author: arthur-vr
---

# skill-creator-creator

Different `skill-creator` implementations ship with very different feature sets — eval harnesses, Python validators, packaging scripts, multi-platform export, GUI review viewers. Picking one without knowing what you actually need leads to either bloat or missing capability. Even after install, **most setups are missing components that exist in other variants** — they all operate on the same SKILL.md spec, so you can cherry-pick across them.

This skill does three jobs:

1. **Onboard** — fresh install, driven by an interview.
2. **Audit** — detect what's already installed and identify gaps.
3. **Augment** — propose pulling specific scripts/components from other variants to fill those gaps.

## When to use

Trigger on:
- "How do I start building Claude skills?"
- "Which skill-creator should I install?"
- "Compare skill-creator variants / features."
- "I'm migrating a Custom GPT to a skill."
- "I need to share skills across Cursor / Codex / Claude Code."
- "What am I missing in my skill-creator setup?"
- "Can I add an eval harness to my skill-creator?"
- "Improve / audit / upgrade my skill-creator install."
- "My skill-creator doesn't have X — how do I add it?"

**Do not trigger** when the user is authoring a specific skill right now — route them to `/skill-creator` directly. This skill is about the *creator toolchain itself*, not about writing individual skills.

## Workflow

0. **Freshness check.** Read `references/sources.md`. If any `last_checked` is >30 days old, offer to run the refresh pipeline (`references/refresh-playbook.md`) before recommending anything. The ecosystem moves fast.

1. **Detect existing install.** Check:
   - `~/.claude/skills/` and `.claude/skills/` (project scope) for folders named `skill-creator`, `writing-skills`, `agent-skill-creator`, or anything with "skill-creator" in its SKILL.md `name`.
   - `/plugin list` output (if user runs it) for `skill-creator@claude-plugins-official` or `superpowers`.
   - File fingerprints: presence of `scripts/run_loop*` → Anthropic official; `scripts/validate.py` + `security_scan.py` → FrancyJGLisboa; `render-graphs.js` → obra/superpowers.

   Branch based on what you find:
   - **Nothing installed** → go to **Onboard flow** (step 2).
   - **Something installed** → go to **Audit & Augment flow** (step A).

### Onboard flow (fresh install)

2. **Interview** (see below). Ask questions one at a time; short answers are fine.
3. **Match answers against the feature matrix** (below). Recommend one variant and explain *why* in one sentence.
4. **Confirm prerequisites** (Python 3 / git / Claude Code).
5. **Install** via `references/install.md`.
6. **Smoke test** with a one-line "hello-skill".
7. **Hand off** to `/skill-creator` (or the variant's equivalent).

### Audit & Augment flow (existing install)

A. **Inventory** the existing install. Open its SKILL.md, list scripts in `scripts/`, `agents/`, `eval-viewer/`, `references/`. Identify which variant it is (or a fork/hybrid). Record this as a mini feature matrix for *just this install*.

B. **Gap analysis.** Compare the install's inventory against the full feature matrix. For each column the install is missing, note:
   - What the capability does.
   - Which variant provides a drop-in component.
   - Whether the component is self-contained (can be copied alone) or depends on other files.

C. **Ask about priorities.** Don't propose filling every gap — ask: *"Your install is missing [eval harness, security scan, multi-platform export]. Which of these would help you right now?"* Let the user pick.

D. **Propose augmentations.** For each chosen gap, show a concrete plan from `references/augmentation-playbook.md`: which files to copy from where, what to adjust, what dependencies to check, what it adds to the workflow.

E. **Apply with confirmation.** For each augmentation: show the exact files/commands, get explicit approval, then apply. Use `Edit`/`Write`, not shell one-liners — the user should see what lands.

F. **Smoke test the new component.** Run it once against the install to confirm it works (e.g. `python -m scripts.run_loop --help` after bolting on the eval harness).

G. **Hand off.** Note what was added and how to invoke it.

## Interview (ask in order, stop early when the answer is decisive)

1. **Migration?** "Are you porting an existing ChatGPT Custom GPT?"
   → Yes: recommend **GPT2Skill** to convert, then polish in Anthropic official. Skip remaining questions.
2. **Distribution target?** "Will these skills run only in Claude Code, or also in Cursor / Codex CLI / Copilot / Gemini?"
   → Multi-tool: recommend **FrancyJGLisboa/agent-skill-creator**. Skip to install.
3. **Evaluation depth?** "Do you want automated description-tuning and pass/fail benchmarks, or is manual testing enough?"
   → Automated: **Anthropic official** is the only variant with a real eval loop (`scripts/run_loop`, 60/40 train/test split, 5 iterations, benchmark.json + review GUI).
   → Manual only: any variant works; continue.
4. **Team/org?** "Do you need a shared skill registry, security scanning, or staleness checks for a team?"
   → Yes: **FrancyJGLisboa** (`scripts/security_scan.py`, `skill_registry.py`, `staleness_check.py`).
5. **Workflow breadth?** "Do you want a broader workflow library (brainstorm / plan / implement / review) in addition to a skill-creator?"
   → Yes: **obra/superpowers** for the library, but use **Anthropic official** for the skill-creator itself (superpowers' `writing-skills` is documentation-only, no automation).
6. **Complexity?** "Is this a one-off skill where you already know the SKILL.md spec cold?"
   → Yes: **hand-rolled**, no install needed.

If none of the above branch, default to **Anthropic official**.

## Feature matrix

Each column is a concrete capability with the file or behavior that provides it. Blank = not provided.

| Capability | Anthropic official | obra/superpowers (`writing-skills`) | FrancyJGLisboa agent-skill-creator | GPT2Skill | Hand-rolled |
|---|---|---|---|---|---|
| **Scaffolding / interview flow** | Yes — SKILL.md body guides drafting | Yes — TDD-style checklist (RED/GREEN/REFACTOR) | Yes — interactive prompts | N/A (converter) | No |
| **SKILL.md spec validator** | Implicit (in iteration loop) | No | `scripts/validate.py` | No | No |
| **Security scan** | No | No | `scripts/security_scan.py` | No | No |
| **Staleness / freshness checks** | No | No | `scripts/staleness_check.py` | No | No |
| **Eval test cases (`evals/evals.json`)** | Yes — schema in `references/schemas.md` | No | No | No | No |
| **Automated description-tuning loop** | `scripts/run_loop` — 5 iter, 60/40 split, 3 runs/query | No | No | No | No |
| **Benchmark aggregator** | `scripts/aggregate_benchmark` — pass rate, timing, tokens, mean±stddev | No | No | No | No |
| **GUI review viewer** | `eval-viewer/generate_review.py` (web + `--static` HTML) | No | No | Live preview only | No |
| **Grader subagent** | `agents/grader.md` | No | No | No | No |
| **Blind A/B comparator** | `agents/comparator.md` + `agents/analyzer.md` | No | No | No | No |
| **Packaging (.skill distributable)** | `scripts/package_skill` | No | `export_utils.py` | ZIP download | No |
| **Multi-platform export** | Claude only | Claude only | 14 tools (Claude / Cursor / Codex / Copilot / Gemini / Kiro / Windsurf / Cline / Roo / Trae / Zed / Junie / Aider / Goose) | Claude skill only | N/A |
| **Team skill registry** | No | No | `scripts/skill_registry.py` | No | No |
| **GPT Instructions import** | No | No | No | Primary purpose | No |
| **Graphviz → SVG helper** | No | `render-graphs.js` | No | No | No |
| **Dependencies** | Python 3.7+, `claude` CLI, subagents | Node (optional, for graph helper only) | Python 3, git, bash, curl | Runs in browser | None |

## Recommendation summary

- **Most users → Anthropic official.** It owns the spec and has the only real evaluation toolchain.
- **Cross-tool distribution → FrancyJGLisboa.** The only variant with multi-platform export and team tooling.
- **Porting from Custom GPT → GPT2Skill first**, then open the result in Anthropic official for tuning.
- **Want a full workflow library → install obra/superpowers**, but create skills with Anthropic official. Don't rely on `writing-skills` for automation — it's a doc.
- **One-off, you know the spec → hand-rolled.** Don't install anything.

## Prerequisites

- Claude Code installed and on PATH.
- `~/.claude/skills/` (user scope) or `.claude/skills/` (project scope) writable.
- For Anthropic official and FrancyJGLisboa: Python 3 + git.
- For FrancyJGLisboa: bash/POSIX shell + curl.

## Smoke test

After install, verify end-to-end:

1. Invoke `/skill-creator` (or the variant's equivalent).
2. Create a trivial `hello-skill` with description: *"Greet the user warmly. Trigger when the user says hello, hi, or greetings."*
3. Restart Claude Code.
4. Type `hi` — it should fire.

If it doesn't fire, the description is too weak. Tune per `references/triggering-tips.md`.

For Anthropic official, optionally run `python -m scripts.run_loop --eval-set <path> --skill-path hello-skill --max-iterations 5` to confirm the eval harness works.

## Handoff

Once the smoke test passes, stop invoking this skill. All future authoring goes through `/skill-creator`. Re-trigger `skill-creator-creator` only when switching variants or onboarding someone new.

## Self-update

This skill will go stale. New variants appear, scripts get renamed, install paths move. The refresh pipeline (`references/refresh-playbook.md`) is how this skill keeps itself current:

- **Sources of truth** live in `references/sources.md` — a list of repos/URLs with `last_checked` dates.
- **When to refresh**: automatically offered at Step 0 if any source is >30 days old, or on demand if the user says "check for updates / refresh the matrix / has anything changed".
- **What refresh does**: fetches each source, diffs against the current `feature-matrix.md` / `install.md`, surfaces changes, asks the user to approve edits, then writes the diffs and bumps `last_checked`.
- **Discovery**: refresh also runs a WebSearch for new variants that aren't yet in `sources.md` (e.g., *"claude skill-creator github \<current-year\>"*). If any look legitimate, it proposes adding them.

Never silently overwrite the matrix — always diff + confirm first.

## References

- `references/install.md` — install commands per variant
- `references/feature-matrix.md` — deep notes on each variant's capabilities (what the table summarizes)
- `references/augmentation-playbook.md` — how to cherry-pick components from one variant into another
- `references/sources.md` — canonical URLs + `last_checked` dates for each variant
- `references/refresh-playbook.md` — step-by-step self-update pipeline
- `references/skill-md-spec.md` — SKILL.md frontmatter contract
- `references/triggering-tips.md` — how to write descriptions that fire reliably
