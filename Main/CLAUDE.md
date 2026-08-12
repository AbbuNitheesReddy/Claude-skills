# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What This Repo Is

A collection of 38 **Claude Code skills** — not an application. There is no build, no test suite, and no entry point. Each top-level directory is one self-contained skill that gets installed by copying it into `~/.claude/skills/`.

This is the curated set. The sibling `All/` folder is the full 65-skill library with its own `CLAUDE.md` / `README.md`. `Main/` is currently a **strict subset** — every skill here also exists in `All/`, byte-identical today, but as an independent copy: editing one does not update the other. Say which copy you changed, or change both deliberately. Do not modify `All/` when working here unless explicitly asked.

## Layout

```
<skill-name>/
├── SKILL.md          # required — YAML frontmatter + instructions
├── README.md         # optional — human-facing docs (caveman* skills only)
├── scripts/          # optional — helper code (caveman-compress, ui-ux-pro-max)
├── data/             # optional — CSV datasets (ui-ux-pro-max only)
└── references/       # optional — diagram-maker templates
```

Other companion files: `caveman-compress/SECURITY.md`, `frontend-slides/STYLE_PRESETS.md`, `stitch-design-taste/DESIGN.md` (a reference output, not config). Most skills — including all 8 `gsap-*`, every design-taste and imagegen skill, and everything under Engineering Practice — are a lone `SKILL.md`.

`learned/` is an empty directory, not a skill: no `SKILL.md`, excluded from the count.

Skills with executable helpers:
- `caveman-compress/scripts/` — Python package, run as `python3 -m scripts <filepath>` from the skill dir
- `ui-ux-pro-max/scripts/search.py` — CSV search CLI over `ui-ux-pro-max/data/`

## SKILL.md Conventions

Every `SKILL.md` starts with YAML frontmatter:

```yaml
---
name: <kebab-case, must match directory name>
description: <one line; this is what Claude matches against to auto-trigger the skill>
origin: ECC | community        # optional
license: MIT                   # optional
metadata: {author, version}    # optional
---
```

Rules observed across the repo:
- `name` **must** equal the directory name.
- `description` is the trigger surface. Skills that should auto-activate list explicit trigger phrases; several (`prompt-optimizer`, `caveman`) also list *DO NOT TRIGGER* cases. Keep that pattern when editing.
- Body structure is consistently: `# Title` → short overview → `## When to Use` / `## When to Activate` → content → anti-patterns.
- Markdown only, no code execution assumed unless the skill ships `scripts/`.

## Working In This Repo

- **Editing a skill**: change only the skill directory in question. Skills are independent; there are no cross-imports.
- **Adding a skill**: create `<name>/SKILL.md` with valid frontmatter, then update `README.md` in **two** places — a row in the "Skills at a Glance" table (with a `[name](#name)` anchor) and a `### name` section under the matching category. Table order and section order must stay in sync.
- **Changing a description**: this changes when the skill fires. Treat it as a behavioral change, not a docs tweak.
- **Style**: match the surrounding skill's tone. `caveman*` skills are deliberately terse and ungrammatical — that is the feature, do not "fix" the prose.

## Verification

No automated checks exist. Before finishing a change:

1. Frontmatter parses and `name` matches the directory → `head -6 <skill>/SKILL.md`
2. Any Python touched still imports → `python3 -m py_compile <file>`
3. `README.md` table lists every top-level skill directory

## Known Notes

- `ui-ux-pro-max/scripts/__pycache__/` is checked in. Not currently gitignored.
- `caveman-compress` requires Python 3 on PATH; `ui-ux-pro-max/scripts/search.py` does too.
- `browser-testing-with-devtools` requires the `chrome-devtools` MCP server; the skill is inert without it.
- `gsap-frameworks/SKILL.md` points at `examples/vue/`, but no `examples/` directory ships with the skill. Either the examples are missing or the reference is stale.
