# Install commands per variant

All examples default to **user scope** (`~/.claude/skills/`). Swap to `.claude/skills/` inside a project for **project scope**. Restart Claude Code after any install so the skill is discovered.

## Anthropic official (default recommendation)

Most installs of Claude Code already have it. Verify:

```bash
claude
> /skill-creator
```

If not listed, clone the reference repo and copy the folder:

```bash
git clone https://github.com/anthropics/skills ~/src/anthropic-skills
mkdir -p ~/.claude/skills
cp -r ~/src/anthropic-skills/skills/skill-creator ~/.claude/skills/
```

Plugin-style install (newer path):

```bash
# inside claude
> /plugin install skill-creator@claude-plugins-official
```

**Python setup** (needed for eval harness, benchmarks, review viewer):

```bash
# Python 3.7+ required. The scripts are invoked as modules:
python -m scripts.run_loop --help
python -m scripts.aggregate_benchmark --help
python -m scripts.package_skill --help
```

No pip install — the scripts live inside the skill folder and are run from there. `claude` CLI must be on PATH for `run_loop` (it shells out with `claude -p`).

## FrancyJGLisboa/agent-skill-creator

Multi-platform (14+ tools) with validation, security, registry scripts.

```bash
# One-liner bootstrap
curl -fsSL https://raw.githubusercontent.com/FrancyJGLisboa/agent-skill-creator/main/bootstrap.sh | bash
```

Or manual:

```bash
git clone https://github.com/FrancyJGLisboa/agent-skill-creator ~/src/agent-skill-creator
cd ~/src/agent-skill-creator
./install.sh
```

Individual skill install (from any git URL or local path):

```bash
./install-skill.sh <git-url-or-path>
```

Requires Python 3, git, bash, curl.

## obra/superpowers (workflow library, not a creator)

```bash
# inside claude
> /plugin install superpowers@claude-plugins-official
```

For Cursor / Gemini see the repo's platform-specific commands. `skills/writing-skills/` is documentation only — use Anthropic official to actually scaffold skills.

## GPT2Skill (Custom GPT migration)

Browser-only, no install:

1. Open <https://gpt2skill.com/>.
2. Go to `chatgpt.com/gpts/mine`, open your GPT, copy: Name, Description, Instructions, Conversation Starters.
3. Paste into the GPT2Skill form, upload any knowledge files.
4. Download the ZIP.
5. Extract into `~/.claude/skills/<your-skill-name>/`.
6. Restart Claude Code; open in Anthropic official skill-creator to add evals and tune the description.

Limitations: no Web Search, Code Interpreter, DALL·E, or Actions (API integrations) — these don't port.

## Hand-rolled (no install)

```bash
mkdir -p ~/.claude/skills/my-skill
$EDITOR ~/.claude/skills/my-skill/SKILL.md
```

Use the frontmatter contract in `skill-md-spec.md`. Restart Claude Code.

## Verify any install

```bash
ls ~/.claude/skills/
# target skill folder should be present

claude
> /help
# the skill-creator (or equivalent) should appear
```
