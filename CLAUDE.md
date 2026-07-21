# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What This Repo Is

A collection of 16 **Claude Code skills** — not an application. There is no build, no test suite, and no entry point. Each top-level directory is one self-contained skill that gets installed by copying it into `~/.claude/skills/`.

## Layout

```
<skill-name>/
├── SKILL.md          # required — YAML frontmatter + instructions
├── README.md         # optional — human-facing docs (caveman* skills only)
├── scripts/          # optional — helper code (caveman-compress, ui-ux-pro-max)
└── data/             # optional — CSV datasets (ui-ux-pro-max only)
```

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
- **Adding a skill**: create `<name>/SKILL.md` with valid frontmatter, then add a row to the skills table in `README.md`. The README table is the index — keep it in sync.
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
