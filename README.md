# Claude Skills

Two [Claude Code](https://claude.com/claude-code) skill libraries in one repo — `Main/`, the curated 16 kept installed day-to-day, and `All/`, the full 37-skill catalogue.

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
| [Main/](#main--16-skills) | 16 | Curated set for daily use — practice, architecture, design, decisions, token efficiency | [Main/README.md](Main/README.md) |
| [All/](#all--37-skills) | 37 | Full catalogue — adds stack patterns, deployment, research, data, video, dashboards | [All/README.md](All/README.md) |

**They are not nested sets.** `All/` is not a superset of `Main/`. Six skills live only in `Main/`: `api-and-interface-design`, `browser-testing-with-devtools`, `debugging-and-error-recovery`, `documentation-and-adrs`, `karpathy-guidelines`, `security-and-hardening`. Check both folders before concluding a skill doesn't exist.

---

## Main — 16 Skills

The set worth keeping installed permanently. Start here: every installed skill costs context on every session, so fewer is usually better.

```bash
cp -r ~/.claude/skills-repo/Main/* ~/.claude/skills/
```

| Skill | What it does | How to trigger |
|---|---|---|
| [karpathy-guidelines](Main/README.md#karpathy-guidelines) | Stops Claude from overengineering | `/karpathy-guidelines` |
| [android-clean-architecture](Main/README.md#android-clean-architecture) | Android/KMP layered architecture | Auto on Android/Kotlin work |
| [api-and-interface-design](Main/README.md#api-and-interface-design) | Stable, hard-to-misuse interfaces | Auto on API design |
| [frontend-patterns](Main/README.md#frontend-patterns) | React/Next.js patterns | Auto on React work |
| [ui-ux-pro-max](Main/README.md#ui-ux-pro-max) | Design system generator + searchable DB | Auto on UI work, or run the CLI |
| [frontend-slides](Main/README.md#frontend-slides) | HTML presentations, zero deps | "make me a deck" |
| [security-and-hardening](Main/README.md#security-and-hardening) | Threat model + hardening | Auto on auth/input/secrets |
| [debugging-and-error-recovery](Main/README.md#debugging-and-error-recovery) | Root-cause debugging process | Auto on test/build failure |
| [documentation-and-adrs](Main/README.md#documentation-and-adrs) | ADRs and decision records | Auto on architectural decisions |
| [browser-testing-with-devtools](Main/README.md#browser-testing-with-devtools) | Real-browser verification | Auto on browser work (needs MCP) |
| [council](Main/README.md#council) | Four-voice debate for hard calls | `/council <decision>` |
| [team-builder](Main/README.md#team-builder) | Compose + dispatch parallel agents | `/team-builder` |
| [prompt-optimizer](Main/README.md#prompt-optimizer) | Rewrites your prompt, doesn't run it | `/prompt-optimizer <draft>` |
| [caveman](Main/README.md#caveman) | ~75% fewer output tokens | `/caveman [level]` |
| [caveman-review](Main/README.md#caveman-review) | One-line-per-finding code review | `/caveman-review` |
| [caveman-compress](Main/README.md#caveman-compress) | Shrinks CLAUDE.md to save input tokens | `/caveman-compress <file>` |

---

## All — 37 Skills

The complete library. Use it when you want the whole catalogue and will prune it yourself, or to cherry-pick a skill `Main/` doesn't carry.

```bash
cp -r ~/.claude/skills-repo/All/* ~/.claude/skills/
```

| Skill | What it does | How to trigger |
|---|---|---|
| [agentic-engineering](All/README.md#agentic-engineering) | Eval-first loop, decomposition, model routing | Auto on agent workflow design |
| [agent-eval](All/README.md#agent-eval) | Benchmarks coding agents head-to-head | `/agent-eval` |
| [cavecrew](All/README.md#cavecrew) | When to spawn compressed subagents | "delegate to subagent" |
| [council](All/README.md#council) | Four-voice debate for hard calls | `/council <decision>` |
| [team-builder](All/README.md#team-builder) | Compose + dispatch parallel agents | `/team-builder` |
| [product-capability](All/README.md#product-capability) | PRD intent → capability contract | Auto on PRD/roadmap work |
| [continuous-learning](All/README.md#continuous-learning) | ⚠️ Deprecated — use v2 | Do not invoke |
| [caveman](All/README.md#caveman) | ~75% fewer output tokens | `/caveman [level]` |
| [caveman-review](All/README.md#caveman-review) | One-line-per-finding code review | `/caveman-review` |
| [caveman-compress](All/README.md#caveman-compress) | Shrinks CLAUDE.md to save input tokens | `/caveman-compress <file>` |
| [context-budget](All/README.md#context-budget) | Audits what's eating your context window | `/context-budget` |
| [token-budget-advisor](All/README.md#token-budget-advisor) | Offers a depth choice before answering | "short version" / "token budget" |
| [cost-aware-llm-pipeline](All/README.md#cost-aware-llm-pipeline) | Model routing + budget caps in your own app | Auto on LLM API code |
| [prompt-optimizer](All/README.md#prompt-optimizer) | Rewrites your prompt, doesn't run it | `/prompt-optimizer <draft>` |
| [python-patterns](All/README.md#python-patterns) | Pythonic idioms, PEP 8, type hints | Auto on Python work |
| [python-testing](All/README.md#python-testing) | pytest, fixtures, mocking, coverage | Auto on Python tests |
| [tdd-workflow](All/README.md#tdd-workflow) | Enforces tests-first at 80%+ coverage | Auto on new features/bugfixes |
| [backend-patterns](All/README.md#backend-patterns) | Node/Express/Next.js API layers, DB tuning | Auto on backend work |
| [nestjs-patterns](All/README.md#nestjs-patterns) | Modules, guards, interceptors, DTOs | Auto on NestJS work |
| [api-design](All/README.md#api-design) | REST naming, pagination, errors, versioning | Auto on endpoint design |
| [frontend-patterns](All/README.md#frontend-patterns) | React/Next.js patterns | Auto on React work |
| [android-clean-architecture](All/README.md#android-clean-architecture) | Android/KMP layered architecture | Auto on Android/Kotlin work |
| [git-workflow](All/README.md#git-workflow) | Branching, commits, merge vs rebase | Auto on Git strategy questions |
| [ui-ux-pro-max](All/README.md#ui-ux-pro-max) | Design system generator + searchable DB | Auto on UI work, or run the CLI |
| [design-system](All/README.md#design-system) | Generates or audits a design system | Auto on styling PRs |
| [liquid-glass-design](All/README.md#liquid-glass-design) | iOS 26 Liquid Glass material | Auto on SwiftUI/iOS 26 work |
| [frontend-slides](All/README.md#frontend-slides) | HTML presentations, zero deps | "make me a deck" |
| [remotion-video-creation](All/README.md#remotion-video-creation) | Video in React — 29 domain rules | Auto on Remotion code |
| [dashboard-builder](All/README.md#dashboard-builder) | Operator-first Grafana/SigNoz dashboards | "build a dashboard for..." |
| [deployment-patterns](All/README.md#deployment-patterns) | CI/CD, Docker, rollback, readiness | Auto on deploy work |
| [api-connector-builder](All/README.md#api-connector-builder) | New integration matching the repo's pattern | "build a Jira connector" |
| [automation-audit-ops](All/README.md#automation-audit-ops) | Inventories what automation is live/broken | "what automations do I have" |
| [llm-trading-agent-security](All/README.md#llm-trading-agent-security) | Guardrails for agents with wallet authority | Auto on trading-agent work |
| [deep-research](All/README.md#deep-research) | Cited multi-source research reports | `/deep-research <topic>` (needs MCP) |
| [market-research](All/README.md#market-research) | Market sizing, competitors, diligence | Auto on market questions |
| [lead-intelligence](All/README.md#lead-intelligence) | Lead scoring, warm paths, outreach drafts | "find leads" (needs MCP) |
| [data-scraper-agent](All/README.md#data-scraper-agent) | Scheduled scraper + LLM enrichment | "monitor X for me" |

---

## Invoking a Skill

Invocation is identical regardless of which folder a skill came from — the folder decides what you installed, not how you call it.

```
/karpathy-guidelines refactor the auth middleware
/council should we migrate to a monorepo before the Q3 hiring wave?
/caveman-compress ~/.claude/CLAUDE.md
```

Most skills also fire automatically when your request matches their `description` — `frontend-patterns` loads on React work without being named. Each folder's README lists the exact trigger for every skill in its "Skills at a Glance" table.

Two skills need **Python 3** on your PATH: `caveman-compress` and `ui-ux-pro-max`. Four skills in `All/` need MCP servers — see [All/README.md](All/README.md#installation).

---

## Working In This Repo

`Main/CLAUDE.md` and `All/CLAUDE.md` document the conventions for each folder — frontmatter rules, what to update when adding a skill, and how to verify a change. Read the one for the folder you're editing, and don't modify the other unless that's the task.

---

## License

Individual skills carry their own license where declared (`karpathy-guidelines` is MIT). Skills marked `origin: ECC` come from the Everything Claude Code ecosystem; `origin: community` skills credit their authors in frontmatter.
