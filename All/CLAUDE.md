# CLAUDE.md

Guidance for Claude Code when working in this directory.

## What This Is

A library of 65 **Claude Code skills** — not an application. There is no build, no test suite, no entry point, no package manifest. Each subdirectory is one self-contained skill, installed by copying the folder into `~/.claude/skills/`.

Skills are independent. There are no cross-imports between them.

## Layout

```
<skill-name>/
├── SKILL.md      # required — YAML frontmatter + instructions
├── README.md     # optional — human docs (caveman, caveman-compress, caveman-review)
├── scripts/      # optional — caveman-compress (Python pkg), ui-ux-pro-max
├── data/         # optional — ui-ux-pro-max CSV datasets
├── rules/        # optional — remotion-video-creation (29 rule files + .tsx assets)
├── references/   # optional — diagram-maker (SVG template, Excalidraw patterns)
└── agents/       # optional — lead-intelligence (4 subagent definitions)
```

Other one-off companion files: `caveman-compress/SECURITY.md`, `frontend-slides/STYLE_PRESETS.md`, `stitch-design-taste/DESIGN.md` (a reference output, not config), `continuous-learning/config.json` + `evaluate-session.sh` (deprecated skill).

Most skills are a lone `SKILL.md` — the 8 `gsap-*` skills, all the design-taste and imagegen skills, and everything in Engineering Practice.

Executable helpers:
- `caveman-compress/scripts/` — Python package. Run as `python3 -m scripts <absolute_filepath>` **from the skill directory**.
- `ui-ux-pro-max/scripts/search.py` — CSV search CLI over `ui-ux-pro-max/data/`.

## SKILL.md Conventions

```yaml
---
name: <kebab-case, must match directory name>
description: <trigger surface — what Claude matches against to auto-load the skill>
origin: ECC | community        # optional
license: MIT                   # optional
metadata: {author, version}    # optional
---
```

Rules that hold across the whole directory:

- **`name` must equal the directory name.** No exceptions currently.
- **`description` is the trigger surface, not a summary.** It's the only part of a skill that's always in context. Skills meant to auto-activate list the literal phrases a user would say. Skills that are easy to misfire also list `DO NOT TRIGGER` cases — see `prompt-optimizer` (distinguishes "optimize prompt" from "optimize code") and `token-budget-advisor` (distinguishes response tokens from auth tokens). Preserve that pattern when editing.
- Multi-line descriptions use YAML block scalars (`>` or `>-`). Several skills do; keep the style already in the file.
- Body structure is consistently: `# Title` → short overview → `## When to Use` / `## When to Activate` → content → anti-patterns.
- Markdown only. Assume no code execution unless the skill ships `scripts/`.

## Working Here

- **Editing a skill**: touch only that skill's directory.
- **Adding a skill**: create `<name>/SKILL.md` with valid frontmatter, then update `README.md` in **two** places — a row in the "Skills at a Glance" table (with a `[name](#name)` anchor) and a `### name` section under the matching category. Table order and section order must stay in sync.
- **Changing a `description`**: this changes *when the skill fires*. It is a behavioral change, not a docs tweak. Say so.
- **Style**: match the surrounding skill. The `caveman*` skills are deliberately terse and ungrammatical — that is the feature. Do not "fix" their prose.
- **Deprecated skills**: `continuous-learning` declares itself deprecated in its own description. Leave it alone unless asked.

## Verification

No automated checks exist. Before finishing a change:

1. Frontmatter parses and `name` matches the directory:
   `for d in */; do awk -F': *' '/^name:/{print FILENAME, $2; exit}' "$d/SKILL.md"; done`
2. Any Python touched still compiles: `python3 -m py_compile <file>`
3. `README.md` lists every skill directory present.

## Repo Context

This directory (`All/`) is one of two skill folders in the repo. The sibling `Main/` is the curated subset the user keeps installed day-to-day and has its own `CLAUDE.md` / `README.md`.

`Main/` is currently a **strict subset** of `All/` — all 38 of its skills exist here, and 27 exist only here. The shared 38 are byte-identical today (`diff -rq Main All` reports only the `README.md` / `CLAUDE.md` pair), but they are independent copies: editing one does not update the other. When asked to change a skill that lives in both, say which copy you changed, or change both deliberately.

Do not modify `Main/` when working here unless explicitly asked.

## Known Notes

- `ui-ux-pro-max/scripts/__pycache__/` is present and there is **no `.gitignore`** anywhere in the repo — compiled `.pyc` files will be committed. Worth adding one.
- `learned/` is an empty directory (the output target of the deprecated `continuous-learning` skill). It has no `SKILL.md`, is not a skill, and is excluded from the README count.
- `gsap-frameworks/SKILL.md` points at `examples/vue/`, but no `examples/` directory ships with the skill. Either the examples are missing or the reference is stale.
- Git currently tracks an older flat layout (skills at repo root), so `git status` reports the pre-restructure files as deleted. The `All/` and `Main/` directories are untracked. Expect a large first commit.
- `caveman-compress` and `ui-ux-pro-max` both require Python 3 on PATH.
