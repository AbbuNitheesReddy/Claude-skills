# Claude Skills

Two [Claude Code](https://claude.com/claude-code) skill libraries in one repo — `Main/`, the curated 38 kept installed day-to-day, and `All/`, the full 65-skill catalogue.

A **skill** is a folder containing a `SKILL.md` file. Claude reads the skill's `description` and loads the full instructions automatically when your request matches — or you can invoke it explicitly with `/skill-name`.

---

## Installation

Clone the repo, then copy **one** of the two folders into your global skills directory:

```bash
git clone https://github.com/<your-username>/Claude-skills.git ~/.claude/skills-repo
cp -r ~/.claude/skills-repo/Main/* ~/.claude/skills/     # curated set
cp -r ~/.claude/skills-repo/All/*  ~/.claude/skills/     # full library
```

On Windows PowerShell:

```powershell
git clone https://github.com/<your-username>/Claude-skills.git $HOME\.claude\skills-repo
Copy-Item -Recurse $HOME\.claude\skills-repo\Main\* $HOME\.claude\skills\
```

Or install a single skill from either folder:

```bash
cp -r Claude-skills/Main/karpathy-guidelines ~/.claude/skills/
```

Project-local install (skill available only inside one repo):

```bash
cp -r Claude-skills/All/python-testing /path/to/project/.claude/skills/
```

Verify Claude picked them up:

```bash
claude
> /help          # skills appear in the slash-command list
```

Don't copy `README.md` or `CLAUDE.md` into `~/.claude/skills/` — only the skill folders.

---

## The Two Libraries at a Glance

| Folder | Skills | What it is | Its README |
|---|---|---|---|
| [Main/](#main--38-skills) | 38 | Curated set for daily use — practice, architecture, design taste, image generation, GSAP, decisions, token efficiency | [Main/README.md](Main/README.md) |
| [All/](#all--65-skills) | 65 | Full catalogue — adds agentic workflow, stack patterns, deployment, research, data, video, dashboards | [All/README.md](All/README.md) |

`Main/` is a **strict subset** of `All/` — every skill in `Main/` also exists in `All/`, with 27 more that live only there. Install one folder or the other, not both.

Each folder's README carries the authoritative skill table with per-skill triggers and descriptions. This page is the map, not the index — it deliberately doesn't duplicate those rows.

---

## Main — 38 Skills

The set worth keeping installed permanently. Start here: every installed skill costs context on every session, so fewer is usually better.

```bash
cp -r ~/.claude/skills-repo/Main/* ~/.claude/skills/
```

| Category | Count | Skills |
|---|---|---|
| [Engineering Practice](Main/README.md#engineering-practice) | 6 | karpathy-guidelines, debugging-and-error-recovery, security-and-hardening, api-and-interface-design, documentation-and-adrs, full-output-enforcement |
| [Architecture & Frontend](Main/README.md#architecture--frontend) | 5 | android-clean-architecture, frontend-patterns, ui-ux-pro-max, frontend-slides, browser-testing-with-devtools |
| [Design Taste & Visual Systems](Main/README.md#design-taste--visual-systems) | 9 | design-taste-frontend, design-taste-frontend-v1, gpt-taste, high-end-visual-design, minimalist-ui, industrial-brutalist-ui, stitch-design-taste, redesign-existing-projects, diagram-maker |
| [Image Generation & Image-to-Code](Main/README.md#image-generation--image-to-code) | 4 | brandkit, imagegen-frontend-web, imagegen-frontend-mobile, image-to-code |
| [GSAP Animation](Main/README.md#gsap-animation) | 8 | gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-react, gsap-frameworks, gsap-plugins, gsap-utils, gsap-performance |
| [Decision-Making & Orchestration](Main/README.md#decision-making--orchestration) | 3 | council, team-builder, prompt-optimizer |
| [Token Efficiency](Main/README.md#token-efficiency) | 3 | caveman, caveman-review, caveman-compress |

Per-skill triggers and descriptions: [Main/README.md](Main/README.md#skills-at-a-glance).

---

## All — 65 Skills

The complete library. Use it when you want the whole catalogue and will prune it yourself, or to cherry-pick a skill `Main/` doesn't carry.

```bash
cp -r ~/.claude/skills-repo/All/* ~/.claude/skills/
```

| Category | Count | Adds beyond `Main/` |
|---|---|---|
| [Engineering Practice](All/README.md#engineering-practice) | 7 | — (same set, plus browser-testing lives here too) |
| [Agentic Workflow & Orchestration](All/README.md#agentic-workflow--orchestration) | 7 | agentic-engineering, agent-eval, cavecrew, product-capability, continuous-learning (deprecated) |
| [Token Efficiency](All/README.md#token-efficiency) | 7 | context-budget, token-budget-advisor, cost-aware-llm-pipeline |
| [Language & Framework Patterns](All/README.md#language--framework-patterns) | 9 | python-patterns, python-testing, tdd-workflow, backend-patterns, nestjs-patterns, api-design, git-workflow |
| [Design & Visual Output](All/README.md#design--visual-output) | 15 | design-system, liquid-glass-design, remotion-video-creation, dashboard-builder |
| [Image Generation & Image-to-Code](All/README.md#image-generation--image-to-code) | 4 | — |
| [GSAP Animation](All/README.md#gsap-animation) | 8 | — |
| [Integration, Deployment & Security](All/README.md#integration-deployment--security) | 4 | deployment-patterns, api-connector-builder, automation-audit-ops, llm-trading-agent-security |
| [Research & Data](All/README.md#research--data) | 4 | deep-research, market-research, lead-intelligence, data-scraper-agent |

That "adds beyond `Main/`" column is the full 27-skill delta. Per-skill triggers and descriptions: [All/README.md](All/README.md#skills-at-a-glance).

---

## Invoking a Skill

Invocation is identical regardless of which folder a skill came from — the folder decides what you installed, not how you call it.

```
/karpathy-guidelines refactor the auth middleware
/council should we migrate to a monorepo before the Q3 hiring wave?
/caveman-compress ~/.claude/CLAUDE.md
```

Most skills also fire automatically when your request matches their `description` — `frontend-patterns` loads on React work without being named. Each folder's README lists the exact trigger for every skill in its "Skills at a Glance" table.

Two skills need **Python 3** on your PATH: `caveman-compress` and `ui-ux-pro-max`. `browser-testing-with-devtools` needs the `chrome-devtools` MCP server in either folder; four more skills in `All/` need MCP servers — see [All/README.md](All/README.md#installation).

---

## Working In This Repo

`Main/CLAUDE.md` and `All/CLAUDE.md` document the conventions for each folder — frontmatter rules, what to update when adding a skill, and how to verify a change. Read the one for the folder you're editing, and don't modify the other unless that's the task.

---

## License

Individual skills carry their own license where declared (`karpathy-guidelines` is MIT). Skills marked `origin: ECC` come from the Everything Claude Code ecosystem; `origin: community` skills credit their authors in frontmatter.
