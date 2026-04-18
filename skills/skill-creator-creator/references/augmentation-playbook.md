# Augmentation playbook

How to cherry-pick components from one skill-creator variant into another. All variants target the same SKILL.md spec, so their scripts are largely interoperable — you rarely need to wholesale switch.

Principle: **augment, don't replace**. A FrancyJGLisboa user who wants eval tuning shouldn't uninstall it to get Anthropic official — they should copy `scripts/run_loop` and `eval-viewer/` over.

---

## Inventory template

Before proposing augmentations, fill this out for the existing install:

```
Install path:     ~/.claude/skills/<folder>/
Variant detected: <anthropic-official | francyjglisboa | obra-writing-skills | custom | unknown>
Scripts present:  <list>
Agents present:   <list>
Eval viewer:      <yes/no>
Templates:        <list>
Python deps:      <check requirements.txt or script imports>
Node deps:        <check package.json if any>
```

Detection fingerprints:

| File / pattern | Almost certainly indicates |
|---|---|
| `scripts/run_loop*`, `scripts/aggregate_benchmark`, `scripts/package_skill` | Anthropic official |
| `eval-viewer/generate_review.py`, `agents/grader.md`, `agents/comparator.md` | Anthropic official |
| `scripts/validate.py` + `security_scan.py` + `staleness_check.py` | FrancyJGLisboa |
| `bootstrap.sh`, `install-skill.sh`, `export_utils.py` | FrancyJGLisboa |
| `render-graphs.js`, no scripts dir | obra/superpowers (`writing-skills`) |
| Just `SKILL.md`, no scripts | hand-rolled or GPT2Skill output |

---

## Gap → component mapping

For each capability the install lacks, here's the smallest thing to copy in.

### Missing: description-tuning loop

**Goal:** add automated 5-iteration description optimization with train/test split.

**Copy from Anthropic official:**
- `scripts/run_loop` (or `scripts/run_loop.py`)
- `references/schemas.md` (for the `evals.json` schema)
- Create `evals/trigger-eval.json` using the schema

**Depends on:**
- Python 3.7+
- `claude` CLI on PATH (shells out with `claude -p`)
- Subagent support in the host tool

**Invocation after install:**
```bash
python -m scripts.run_loop \
  --eval-set evals/trigger-eval.json \
  --skill-path . \
  --max-iterations 5
```

**Compatible with:** FrancyJGLisboa, obra/superpowers, hand-rolled. Drop the script folder in; no conflicts.

---

### Missing: benchmark aggregation + review GUI

**Goal:** pass rate, duration, tokens, mean±stddev, browser-based review.

**Copy from Anthropic official:**
- `scripts/aggregate_benchmark`
- `eval-viewer/generate_review.py`
- `agents/grader.md` (if your host supports subagents)

**Depends on:** Python 3.7+. Browser optional — use `--static <path>` flag to emit standalone HTML.

**Compatible with:** all other variants.

---

### Missing: SKILL.md spec validator

**Goal:** catch frontmatter errors, naming issues, broken file references before shipping.

**Copy from FrancyJGLisboa:**
- `scripts/validate.py`

**Depends on:** Python 3 only. Self-contained.

**Invocation:**
```bash
python scripts/validate.py path/to/skill/
```

**Compatible with:** all. Bolts on cleanly. Recommend running it in pre-commit.

---

### Missing: security scan

**Goal:** block skills with hardcoded keys, credential leaks, injection patterns.

**Copy from FrancyJGLisboa:**
- `scripts/security_scan.py`

**Depends on:** Python 3. Self-contained.

**Compatible with:** all. Usually paired with `validate.py`.

---

### Missing: staleness / freshness checks

**Goal:** flag skills whose review date has passed, whose dependencies have drifted, or whose referenced APIs have changed.

**Copy from FrancyJGLisboa:**
- `scripts/staleness_check.py`

**Depends on:** Python 3. Optional: network access for dependency/schema checks.

**Compatible with:** all.

---

### Missing: multi-platform export (Cursor, Codex, Copilot, etc.)

**Goal:** generate tool-specific formats from a single SKILL.md.

**Copy from FrancyJGLisboa:**
- `scripts/export_utils.py`
- `install-skill.sh`

**Depends on:** Python 3, bash. The installer handles Tier 1/2/3 format conversions (see `feature-matrix.md`).

**Compatible with:** all. This is the cleanest augmentation — a single script that reads any SKILL.md and emits other formats.

---

### Missing: team skill registry

**Goal:** shared catalog of skills across an org.

**Copy from FrancyJGLisboa:**
- `scripts/skill_registry.py`

**Depends on:** Python 3, git (for publishing), remote repo (GitHub/GitLab) for the catalog.

**Compatible with:** all, but only useful at team scale.

---

### Missing: blind A/B comparator

**Goal:** compare two versions of a skill without bias.

**Copy from Anthropic official:**
- `agents/comparator.md`
- `agents/analyzer.md`

**Depends on:** subagent support in the host tool. Pure markdown — no Python.

**Compatible with:** all, given subagents.

---

### Missing: GPT Instructions import

**Goal:** convert a Custom GPT to SKILL.md.

**Not a cherry-pick — use the external tool:**
- GPT2Skill (browser): https://gpt2skill.com/

Drop the resulting ZIP into `~/.claude/skills/<name>/`, then polish with whatever creator is installed.

---

### Missing: Graphviz → SVG helper

**Goal:** render diagrams for skill docs.

**Copy from obra/superpowers:**
- `render-graphs.js`

**Depends on:** Node, Graphviz (`dot` on PATH).

**Compatible with:** all. Niche; only useful if your skills include diagrams.

---

## Conflict matrix

Most components are orthogonal, but watch for:

| Combination | Conflict | Resolution |
|---|---|---|
| Two variants both define `scripts/validate.py` | Name collision | Prefix the imported one: `scripts/validate_spec.py` |
| Anthropic `package_skill` + FrancyJGLisboa `export_utils` | Overlap on packaging | Keep both — `package_skill` makes `.skill` files, `export_utils` makes platform variants |
| FrancyJGLisboa installer rewrites SKILL.md headers | Loss of custom frontmatter | Run installer in dry-run first, review diff |

---

## Safe-apply checklist (per augmentation)

Before writing:

1. Is the source variant's license compatible? (All listed variants are MIT or Apache 2.0 at time of writing — verify via `references/sources.md`.)
2. Does the target install have Python / Node if needed?
3. Will the copy clobber an existing file? If yes, ask before overwriting.
4. Does the component pull in sibling files (e.g. `run_loop` needs `schemas.md`)? Copy them together.

After writing:

1. Run the component's `--help` or an equivalent smoke command.
2. Show the user where the new capability lives and how to invoke it.
3. Offer to add the invocation to the install's SKILL.md body as a reference.

---

## When a wholesale switch *is* right

Augmentation isn't always the answer. Recommend a full replacement when:

- The install is obsolete (pre-Dec-2025 SKILL.md spec) — too much has changed.
- More than 4–5 major capabilities are missing — easier to start fresh.
- The install is a fork with diverged frontmatter that won't validate against the current spec.
- The user explicitly wants to simplify.

In those cases, preserve the user's actual skills (the `*-workspace/` dirs and any custom SKILL.md files they've authored), uninstall the old creator, install the recommended variant, and re-attach the user's skills.
