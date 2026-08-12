# Claude Skills

A collection of 65 [Claude Code](https://claude.com/claude-code) skills covering engineering practice, agentic workflow, token efficiency, stack-specific code patterns, design taste, image generation, GSAP animation, deployment, security, and research.

A **skill** is a folder containing a `SKILL.md` file. Claude reads the skill's `description` and loads the full instructions automatically when your request matches — or you can invoke it explicitly with `/skill-name`.

> This is the `All/` library. The sibling `Main/` folder is the curated subset kept installed day-to-day and has its own README. `Main/` is currently a **strict subset** — all 38 of its skills also live here, and 27 skills exist only in `All/`.

---

## Installation

Clone into your global skills directory:

```bash
git clone https://github.com/<your-username>/Claude-skills.git ~/.claude/skills-repo
cp -r ~/.claude/skills-repo/All/* ~/.claude/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/<your-username>/Claude-skills.git $HOME\.claude\skills-repo
Copy-Item -Recurse $HOME\.claude\skills-repo\All\* $HOME\.claude\skills\
```

Or install a single skill:

```bash
cp -r Claude-skills/All/caveman ~/.claude/skills/
```

Project-local install (skill available only inside one repo):

```bash
cp -r Claude-skills/All/frontend-patterns /path/to/project/.claude/skills/
```

Verify Claude picked them up:

```bash
claude
> /help          # skills appear in the slash-command list
```

Don't copy `README.md` or `CLAUDE.md` into `~/.claude/skills/` — only the skill folders.

Two skills need **Python 3** on your PATH: `caveman-compress` and `ui-ux-pro-max`. Five need **MCP servers**: `browser-testing-with-devtools` (chrome-devtools), `deep-research` (firecrawl and/or exa), `lead-intelligence` (Exa + X API), `ui-ux-pro-max` (shadcn/ui, optional), `design-system` (a browser MCP, optional).

---

## Skills at a Glance

| Skill | What it does | How to trigger |
|---|---|---|
| [karpathy-guidelines](#karpathy-guidelines) | Stops Claude from overengineering | `/karpathy-guidelines` |
| [debugging-and-error-recovery](#debugging-and-error-recovery) | Root-cause debugging process | Auto on test/build failure |
| [security-and-hardening](#security-and-hardening) | Threat model + hardening | Auto on auth/input/secrets |
| [api-and-interface-design](#api-and-interface-design) | Stable, hard-to-misuse interfaces | Auto on API design |
| [documentation-and-adrs](#documentation-and-adrs) | ADRs and decision records | Auto on architectural decisions |
| [browser-testing-with-devtools](#browser-testing-with-devtools) | Real-browser verification | Auto on browser work (needs MCP) |
| [full-output-enforcement](#full-output-enforcement) | Bans truncation and `// ...` placeholders | "give me the full file" |
| [agentic-engineering](#agentic-engineering) | Eval-first loop, decomposition, model routing | Auto on agent workflow design |
| [agent-eval](#agent-eval) | Benchmarks coding agents head-to-head | `/agent-eval` |
| [cavecrew](#cavecrew) | When to spawn compressed subagents | "delegate to subagent" |
| [council](#council) | Four-voice debate for hard calls | `/council <decision>` |
| [team-builder](#team-builder) | Compose + dispatch parallel agents | `/team-builder` |
| [product-capability](#product-capability) | PRD intent → capability contract | Auto on PRD/roadmap work |
| [continuous-learning](#continuous-learning) | ⚠️ Deprecated — use v2 | Do not invoke |
| [caveman](#caveman) | ~75% fewer output tokens | `/caveman [level]` |
| [caveman-review](#caveman-review) | One-line-per-finding code review | `/caveman-review` |
| [caveman-compress](#caveman-compress) | Shrinks CLAUDE.md to save input tokens | `/caveman-compress <file>` |
| [context-budget](#context-budget) | Audits what's eating your context window | `/context-budget` |
| [token-budget-advisor](#token-budget-advisor) | Offers a depth choice before answering | "short version" / "token budget" |
| [cost-aware-llm-pipeline](#cost-aware-llm-pipeline) | Model routing + budget caps in your own app | Auto on LLM API code |
| [prompt-optimizer](#prompt-optimizer) | Rewrites your prompt, doesn't run it | `/prompt-optimizer <draft>` |
| [python-patterns](#python-patterns) | Pythonic idioms, PEP 8, type hints | Auto on Python work |
| [python-testing](#python-testing) | pytest, fixtures, mocking, coverage | Auto on Python tests |
| [tdd-workflow](#tdd-workflow) | Enforces tests-first at 80%+ coverage | Auto on new features/bugfixes |
| [backend-patterns](#backend-patterns) | Node/Express/Next.js API layers, DB tuning | Auto on backend work |
| [nestjs-patterns](#nestjs-patterns) | Modules, guards, interceptors, DTOs | Auto on NestJS work |
| [api-design](#api-design) | REST naming, pagination, errors, versioning | Auto on endpoint design |
| [frontend-patterns](#frontend-patterns) | React/Next.js patterns | Auto on React work |
| [android-clean-architecture](#android-clean-architecture) | Android/KMP layered architecture | Auto on Android/Kotlin work |
| [git-workflow](#git-workflow) | Branching, commits, merge vs rebase | Auto on Git strategy questions |
| [ui-ux-pro-max](#ui-ux-pro-max) | Design system generator + searchable DB | Auto on UI work, or run the CLI |
| [design-system](#design-system) | Generates or audits a design system | Auto on styling PRs |
| [design-taste-frontend](#design-taste-frontend) | Anti-slop landing pages and portfolios | Auto on landing page/portfolio work |
| [design-taste-frontend-v1](#design-taste-frontend-v1) | Frozen v1 of the taste skill | Only for backward compatibility |
| [gpt-taste](#gpt-taste) | Randomized layouts + heavy GSAP motion | "awwwards-level landing page" |
| [high-end-visual-design](#high-end-visual-design) | Agency-tier type, spacing, motion | "make it look expensive" |
| [minimalist-ui](#minimalist-ui) | Warm monochrome editorial UI | "minimal / editorial style" |
| [industrial-brutalist-ui](#industrial-brutalist-ui) | Swiss print × tactical terminal | "brutalist / telemetry UI" |
| [stitch-design-taste](#stitch-design-taste) | Emits a `DESIGN.md` for Google Stitch | "design system for Stitch" |
| [redesign-existing-projects](#redesign-existing-projects) | Audits then upgrades an existing UI | "redesign this site" |
| [diagram-maker](#diagram-maker) | SVG/HTML or Excalidraw diagrams | "diagram this architecture" |
| [liquid-glass-design](#liquid-glass-design) | iOS 26 Liquid Glass material | Auto on SwiftUI/iOS 26 work |
| [frontend-slides](#frontend-slides) | HTML presentations, zero deps | "make me a deck" |
| [remotion-video-creation](#remotion-video-creation) | Video in React — 29 domain rules | Auto on Remotion code |
| [dashboard-builder](#dashboard-builder) | Operator-first Grafana/SigNoz dashboards | "build a dashboard for..." |
| [brandkit](#brandkit) | Brand-guideline boards and logo systems | "generate a brand kit" |
| [imagegen-frontend-web](#imagegen-frontend-web) | One design image per page section | "design references for a landing page" |
| [imagegen-frontend-mobile](#imagegen-frontend-mobile) | App screen concepts in device mockups | "mobile app screens" |
| [image-to-code](#image-to-code) | Generate the design image, then build it | Auto on visual web builds |
| [gsap-core](#gsap-core) | Tweens, easing, stagger, matchMedia | Auto on GSAP work |
| [gsap-timeline](#gsap-timeline) | Sequencing and the position parameter | "sequence these animations" |
| [gsap-scrolltrigger](#gsap-scrolltrigger) | Scroll-linked animation, pinning, scrub | "parallax / pinned section" |
| [gsap-react](#gsap-react) | `useGSAP`, refs, cleanup on unmount | Auto on GSAP in React/Next.js |
| [gsap-frameworks](#gsap-frameworks) | Vue, Nuxt, Svelte lifecycle + cleanup | Auto on GSAP in Vue/Svelte |
| [gsap-plugins](#gsap-plugins) | Flip, Draggable, SplitText, SVG, physics | "GSAP plugin" |
| [gsap-utils](#gsap-utils) | clamp, mapRange, snap, wrap, toArray | "gsap.utils" |
| [gsap-performance](#gsap-performance) | Transforms over layout, 60fps, batching | "animation is janky" |
| [deployment-patterns](#deployment-patterns) | CI/CD, Docker, rollback, readiness | Auto on deploy work |
| [api-connector-builder](#api-connector-builder) | New integration matching the repo's pattern | "build a Jira connector" |
| [automation-audit-ops](#automation-audit-ops) | Inventories what automation is live/broken | "what automations do I have" |
| [llm-trading-agent-security](#llm-trading-agent-security) | Guardrails for agents with wallet authority | Auto on trading-agent work |
| [deep-research](#deep-research) | Cited multi-source research reports | `/deep-research <topic>` (needs MCP) |
| [market-research](#market-research) | Market sizing, competitors, diligence | Auto on market questions |
| [lead-intelligence](#lead-intelligence) | Lead scoring, warm paths, outreach drafts | "find leads" (needs MCP) |
| [data-scraper-agent](#data-scraper-agent) | Scheduled scraper + LLM enrichment | "monitor X for me" |

---

## Engineering Practice

### karpathy-guidelines

Behavioral guardrails derived from [Andrej Karpathy's notes](https://x.com/karpathy/status/2015883857489522876) on how LLMs write bad code. Four rules: state assumptions before coding, write the minimum code that solves the problem, make surgical edits that don't touch adjacent code, and turn vague tasks into verifiable success criteria.

```
/karpathy-guidelines refactor the auth middleware
```

**Tradeoff:** biases toward caution over speed. Skip it for trivial one-liners.

---

### debugging-and-error-recovery

Enforces a stop-the-line debugging process: stop adding features → preserve evidence → run the triage checklist → fix the *root cause* → add a guard against recurrence → resume. Prevents the guess-and-retry loop where Claude patches symptoms until tests go green.

Fires automatically when a test fails, a build breaks, or behavior doesn't match expectations.

```
/debugging-and-error-recovery the login test started failing after my last commit
```

---

### security-and-hardening

Threat-model-first security review. Maps trust boundaries, then applies controls for injection, authn/authz, secrets handling, file uploads, webhooks, and PII. Fires automatically when you build auth, accept user input, store sensitive data, or integrate a third-party API.

```
/security-and-hardening review the file upload endpoint
```

---

### api-and-interface-design

Designs interfaces that are hard to misuse — REST endpoints, GraphQL schemas, module boundaries, component props, type contracts. Built around Hyrum's Law: every observable behavior becomes a contract, so decide deliberately what you expose.

Overlaps with [api-design](#api-design), which is narrower — REST conventions specifically (naming, status codes, pagination, versioning). Use this one for boundaries between modules, services, or teams.

```
/api-and-interface-design define the contract between the web app and the sync service
```

---

### documentation-and-adrs

Writes Architecture Decision Records — the *why*, the constraints, and the alternatives rejected. Use after a significant technical decision, a public API change, or when you notice you've explained the same thing three times.

```
/documentation-and-adrs write an ADR for choosing Postgres over DynamoDB
```

Explicitly **not** for restating what the code already says.

---

### browser-testing-with-devtools

Gives Claude eyes in the browser through the Chrome DevTools MCP server — inspect the live DOM, read console errors, examine network requests, profile Core Web Vitals, and screenshot the result. Turns "this should work" into verified behavior.

**Requires** the `chrome-devtools` MCP server configured in your Claude Code settings.

```
/browser-testing-with-devtools the modal closes on mobile but not desktop — find out why
```

Not for backend-only or CLI work.

---

### full-output-enforcement

Overrides the default habit of truncating long output. Bans placeholder patterns (`// ... rest of the code`, `// unchanged`, `# implement this`), requires every requested file to be emitted complete, and defines how to split cleanly across messages when a response genuinely hits the token ceiling — finish the current file, then continue from an exact boundary rather than summarizing.

```
/full-output-enforcement rewrite all four components — full files, no placeholders
```

Use it for migrations, generated config, and any output you intend to paste verbatim.

---

## Agentic Workflow & Orchestration

### agentic-engineering

Operating model for workflows where agents do most of the implementation and you enforce quality gates. Four principles: define completion criteria before execution, decompose into agent-sized units, route model tiers by complexity, and measure with evals rather than impressions. Includes the eval-first loop (baseline → capture failure signatures → implement → compare deltas) and the 15-minute unit rule — each unit independently verifiable, one dominant risk, a clear done condition.

Model routing guidance: Haiku for classification and narrow edits, Sonnet for implementation and refactors, Opus for architecture, root-cause analysis, and multi-file invariants.

```
/agentic-engineering plan the migration off the legacy billing service
```

---

### agent-eval

Head-to-head benchmarking of coding agents — Claude Code, Aider, Codex — on your own codebase instead of vibes. Tasks are declared in YAML (what to do, which files to touch, how to judge success) and the runner reports pass rate, cost, time, and consistency across repeated runs.

Use it before adopting a new tool, or as a regression check when an agent ships a model update.

```
/agent-eval compare Claude Code and Aider on our retry-logic task
```

The skill notes that the runner is installed from its own repository — review the source before running it.

---

### cavecrew

Decision guide for delegating to three caveman-compressed subagent presets: `cavecrew-investigator` (locate code), `cavecrew-builder` (surgical edit, ≤2 files), `cavecrew-reviewer` (diff review). Same jobs as the vanilla `Explore` / edit / review agents — the difference is the tool result injected back into main context is roughly 60% smaller.

The rationale is concrete: subagent output lands in main context verbatim, so a vanilla `Explore` returning 2k tokens of prose costs 2k tokens of budget every time. The same finding from `cavecrew-investigator` costs ~700. Across 20 delegations that's the gap between running out of context and finishing.

Rule of thumb baked into the skill: **if you'd want the output in 1/3 the tokens, pick cavecrew. If you'd want prose, pick vanilla.**

```
> use cavecrew to find every caller of the auth middleware
```

---

### council

Convenes four voices on an ambiguous decision — the in-context Claude voice plus Skeptic, Pragmatist, and Critic subagents. The other three run in parallel so they don't anchor on the first position, then everything is synthesized into a compact verdict.

For decisions with multiple credible paths — monorepo vs polyrepo, ship now vs polish, feature flag vs full rollout, simplify scope vs keep breadth.

```
/council should we migrate to a monorepo before the Q3 hiring wave?
```

Not for code review, implementation planning, or factual questions — it will tell you to just answer directly.

---

### team-builder

Interactive picker for your agent collection. Discovers agent markdown files, groups them into domains, shows a menu, then spawns your selection in parallel on one task. The first `# Heading` in each file becomes the agent name and the first paragraph its description.

```
/team-builder
> Available agent domains:
> 1. Engineering — Software Architect, Security Engineer
> 2. Marketing — SEO Specialist
> Pick domains or name specific agents:  security + seo
> What should they work on?  audit the public API surface
```

Supports both subdirectory (`agents/engineering/*.md`) and flat layouts.

---

### product-capability

Turns product intent into explicit engineering constraints. Use it when the gap isn't "what should we build?" but "what exactly must be true before implementation starts?" — surfacing constraints, invariants, interfaces, and unresolved decisions before multi-service work begins.

Fires when a feature crosses services or teams, when architecture and data implications are still fuzzy, or when senior engineers keep restating the same hidden assumptions in review.

```
/product-capability turn this PRD into a capability contract before we split the work
```

Writes into an existing durable product-context file (`PRODUCT.md`, `docs/product/`) when one exists rather than starting a parallel planning stack.

---

### continuous-learning

⚠️ **Deprecated as of 2026-04-28** in its own frontmatter — superseded by `continuous-learning-v2`, which is described as a strict superset (PreToolUse/PostToolUse observation instead of Stop-hook, atomic instincts with confidence scoring instead of full skills, project-scoped storage with global promotion).

The v1 flow ran as a Stop hook: evaluate the session if it had enough messages, detect extractable patterns, save them to `~/.claude/skills/learned/`. Kept for archival reference and backward compatibility with existing installs. Don't invoke it for new work.

---

## Token Efficiency

### caveman

Cuts output tokens roughly 75% by dropping articles, filler, pleasantries, and hedging while keeping every technical detail exact. Code blocks and error strings pass through untouched. Stays active across turns until you turn it off.

```
/caveman              # full — the default
/caveman lite         # gentler compression
/caveman ultra        # maximum
/caveman wenyan-full  # classical Chinese variant (also lite / ultra)
```

Turn off with `stop caveman` or `normal mode`.

Before: *"Sure! I'd be happy to help. The issue you're experiencing is likely caused by…"*
After: *"Bug in auth middleware. Token expiry not checked. Add check line 42."*

---

### caveman-review

Applies the same compression to code review. Every finding is one line: `L<line>: <problem>. <fix>.` — or `<file>:L<line>: …` on multi-file diffs. Optional severity prefixes: 🔴 `bug:` (will cause an incident), 🟡 `risk:` (fragile), 🔵 `nit:` (ignorable), ❓ `q:` (genuine question).

```
/caveman-review
```

Drops "I noticed that…", "you might want to consider…", per-comment praise, and restatements of what the diff already shows.

---

### caveman-compress

Compresses a memory file — `CLAUDE.md`, todos, preferences — into caveman format to cut the **input** tokens paid on every single turn. Preserves code, URLs, and structure. Overwrites the original and saves a readable backup at `<filename>.original.md`.

```
/caveman-compress ~/.claude/CLAUDE.md
```

Or run the pipeline directly (from inside the skill directory):

```bash
cd caveman-compress
python3 -m scripts /absolute/path/to/CLAUDE.md
```

The pipeline detects file type, compresses, validates the output, and cherry-picks fixes for validation errors rather than recompressing from scratch. See `caveman-compress/SECURITY.md` before pointing it at anything sensitive.

---

### context-budget

Audits token overhead across every loaded component in a session — agents, skills, MCP servers, rules — and produces prioritized savings recommendations. Estimates tokens per file (`words × 1.3` for prose, `chars / 4` for code), then flags the bloat: agents over 200 lines, `SKILL.md` files over 400 lines, rule files over 100 lines, descriptions over 30 words, and content overlap between rules in the same module. Skips duplicate skill copies so nothing is double-counted.

```
/context-budget
```

Use it when output quality is degrading, after adding a batch of skills or MCP servers, or before adding more.

---

### token-budget-advisor

Interrupts *before* answering to offer you a depth choice, rather than guessing how long a response you wanted. Estimates the input tokens, classifies prompt complexity, applies a multiplier range to project the full response size, and presents the options.

```
> give me the short version of how our auth flow works
> /token-budget-advisor
```

Shares the calibration heuristics with [context-budget](#context-budget). Deliberately does **not** trigger when you've already set a level this session (it holds that level silently), when the answer is trivially one line, or when "token" means an auth/session/payment token.

---

### cost-aware-llm-pipeline

Patterns for controlling LLM API spend **in applications you build** — not for Claude Code itself. Composes four pieces: model routing by task complexity (cheap model for simple items, expensive one reserved for hard ones, with character- and item-count thresholds), budget tracking, retry logic, and prompt caching.

```
/cost-aware-llm-pipeline this batch job is burning $40/day — route it properly
```

Note: the example code pins specific model IDs that may be behind current releases — check them against the latest before copying.

---

### prompt-optimizer

**Advisory only — it never runs your task.** It takes a rough prompt, identifies the real intent, names the gaps, matches it against available skills/commands/agents, and hands back a finished prompt you can paste and run.

```
/prompt-optimizer make my app faster
```

Deliberately does *not* trigger on "optimize this code" or "optimize performance" — those are refactoring tasks, not prompt work. Also triggers on Chinese phrasings (`优化prompt`, `改进prompt`).

---

## Language & Framework Patterns

### python-patterns

Idiomatic Python: PEP 8, type hints, comprehensions over loops, clear naming, and the readability-first principle. Fires when writing, reviewing, or refactoring Python, and when designing package/module layout.

```
/python-patterns review this module for un-Pythonic code
```

---

### python-testing

pytest strategy and mechanics — fixtures, mocking, parametrization, and coverage requirements — built around the red/green/refactor TDD cycle. Fires when writing new Python, designing a test suite, reviewing coverage, or setting up test infrastructure.

```
/python-testing write the test suite for the payments module
```

---

### tdd-workflow

Language-agnostic enforcement of tests-first with a hard 80% minimum across unit, integration, and E2E — plus edge cases, error scenarios, and boundary conditions. Where `python-testing` is about pytest mechanics, this is about the discipline.

```
/tdd-workflow add the refund endpoint
```

Fires on new features, bug fixes, refactors, new endpoints, and new components.

---

### backend-patterns

Node.js, Express, and Next.js API routes: resource-based REST structure, repository/service/controller layering, database optimization (N+1, indexing, connection pooling), caching (Redis, in-memory, HTTP cache headers), background jobs, and middleware for auth, logging, and rate limiting.

```
/backend-patterns this endpoint does 40 queries per request — fix the N+1
```

---

### nestjs-patterns

Production-grade NestJS for modular TypeScript backends: module/controller/provider structure, DTO validation, guards, interceptors, exception filters, environment-aware config, and testing units and HTTP endpoints. Includes the canonical `src/` layout with `common/filters`, `common/guards`, `common/interceptors`, `common/pipes`, and `config/`.

```
/nestjs-patterns add a role-based guard to the admin module
```

---

### api-design

REST contract conventions: resources as plural lowercase nouns, sub-resources for relationships, correct status codes, pagination, filtering and sorting, consistent error response shapes, versioning strategy, and rate limiting. For public and partner-facing APIs as much as internal ones.

```
/api-design design the endpoints for a multi-tenant billing service
```

---

### frontend-patterns

React and Next.js patterns: composition over inheritance, state management (`useState` / `useReducer` / Zustand / Context), data fetching (SWR, React Query, server components), performance (memoization, virtualization, code splitting), forms with Zod, and accessible responsive UI.

```
/frontend-patterns this dashboard re-renders on every keystroke — fix it
```

---

### android-clean-architecture

Clean Architecture for Android and Kotlin Multiplatform: module layout (`app` / `core` / `domain` / `data` / `presentation` / `design-system` / `feature`), dependency-inversion rules, UseCases, Repository patterns, and data-layer design with Room, SQLDelight, and Ktor. Includes DI wiring for Koin and Hilt.

```
/android-clean-architecture add an offline-first sync layer for the workouts feature
```

---

### git-workflow

Branching strategies (GitHub Flow, GitFlow, trunk-based) with guidance on which fits your team size and deploy cadence, plus commit conventions, PR descriptions, merge vs rebase, conflict resolution, and release tagging.

```
/git-workflow we're 8 engineers deploying twice a day — what branching model?
```

---

## Design & Visual Output

### ui-ux-pro-max

The largest skill here: a searchable design database of 67 styles, 96 color palettes, 57 font pairings, UX guidelines, and 25 chart types across 13 stacks (React, Next.js, Vue, Svelte, Astro, Nuxt, Nuxt UI, SwiftUI, React Native, Flutter, Jetpack Compose, Tailwind, shadcn/ui). Recommendations are ranked by priority — accessibility and touch targets are CRITICAL, chart selection is LOW.

Conversational use:

```
/ui-ux-pro-max design a landing page for a wellness spa
```

Direct CLI use — generate a full design system for a project:

```bash
python3 ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
```

Persist it so later sessions reuse the same tokens:

```bash
python3 ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system --persist -p "CoinDesk"
```

Search one domain instead of generating a system:

```bash
python3 ui-ux-pro-max/scripts/search.py "animation accessibility" --domain ux
python3 ui-ux-pro-max/scripts/search.py "elegant luxury serif" --domain typography
python3 ui-ux-pro-max/scripts/search.py "layout responsive form" --stack html-tailwind
```

Flags: `--design-system`, `--persist`, `-p <project>`, `--page <name>`, `--domain <ux|typography|style|chart|landing|product>`, `--stack <name>`, `-n <max results>`.

---

### design-system

Two modes. **Generate**: scans your CSS/Tailwind/styled-components for existing patterns, extracts colors, typography, spacing, radii, shadows, and breakpoints, researches competitor sites for inspiration, then emits `DESIGN.md` + `design-tokens.json` + a self-contained `design-preview.html`. **Audit**: checks an existing codebase for visual inconsistency.

```
/design-system audit this codebase — the UI looks off and I can't say why
```

Competitor research uses a browser MCP; without one, generation still works from your codebase alone.

---

### design-taste-frontend

Anti-slop skill for landing pages, portfolios, and redesigns — explicitly **not** dashboards, data tables, or multi-step product UI. It reads the brief first, prints a one-line "Design Read", then sets three dials (design variance, motion intensity, visual density) before writing anything. Ambiguous brief → it asks one question instead of guessing.

Reaches for a real design system (official packages) when the brief implies one, and treats the brief as pure aesthetic direction when it doesn't. On redesigns it audits before touching code.

```
/design-taste-frontend build a landing page for a solo audio-plugin studio
```

---

### design-taste-frontend-v1

The frozen original of the above, kept for projects that depend on its exact behavior. Same three-dial model (`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` on 1–10 scales) plus an explicit AI-tells blocklist covering CSS, typography, layout, and spacing.

Use `design-taste-frontend` for new work; install this only for backward compatibility.

---

### gpt-taste

Awwwards-oriented landing-page engineering with a hard anti-repetition mechanic: before writing UI code it must simulate a Python RNG in a `<design_plan>` block and follow that output, so hero layout, component set, GSAP animations, and fonts don't collapse to the same default twice. Also enforces AIDA section order, wide editorial typography (bans 6-line text wraps), gapless bento grids, and scroll pinning/stacking/scrubbing via ScrollTrigger.

```
/gpt-taste build the marketing site for a motion-design studio
```

Heavy motion by default — pair with [gsap-performance](#gsap-performance) if the result feels janky.

---

### high-end-visual-design

Defines what makes a page read as expensive rather than generated: exact font choices, spacing rhythm, shadow and bezel construction ("double-bezel" nested surfaces, island buttons), magnetic hover physics, and fluid nav reveals. Ships an "Absolute Zero" list of banned defaults and a variance engine that forces one vibe archetype plus one layout archetype per build.

```
/high-end-visual-design this page looks AI-generated — raise it to agency tier
```

---

### minimalist-ui

Warm monochrome editorial interfaces: typographic contrast, flat bento grids, muted pastel accents, restrained micro-motion. Bans gradients, heavy shadows, and glassmorphism outright.

```
/minimalist-ui build the docs homepage in a quiet editorial style
```

---

### industrial-brutalist-ui

Swiss typographic print fused with military terminal aesthetics — rigid grids, extreme type-scale contrast, utilitarian color, analog degradation (scanlines, CRT decay). Two archetypes: Swiss Industrial Print (light) and Tactical Telemetry (dark), each with its own palette rules.

```
/industrial-brutalist-ui build a telemetry dashboard that looks declassified
```

Best for data-heavy dashboards, portfolios, and editorial sites; wrong for consumer onboarding.

---

### stitch-design-taste

Generates an agent-friendly `DESIGN.md` for Google Stitch — atmosphere, palette, typography rules, hero definition, component styling, layout and responsive principles, motion philosophy, and an explicit AI-tells anti-pattern list. Output is the spec another agent builds from, not the UI itself. Ships a reference `DESIGN.md` alongside the skill.

```
/stitch-design-taste write the design system for a fintech dashboard
```

---

### redesign-existing-projects

Audit-first upgrade path for a UI that already exists and already works. Runs a structured audit (typography, color and surfaces, layout, interactive states, content, component patterns, iconography, code quality, plus the details AI builds typically omit), then applies upgrades without breaking behavior. Framework-agnostic — Tailwind, CSS modules, styled-components, or vanilla.

```
/redesign-existing-projects modernize the marketing site without touching the checkout flow
```

---

### diagram-maker

Produces a diagram file, not a description of one. Three output modes: `clean-svg` (concepts, processes, lifecycles), `architecture-svg` (services, databases, queues, trust zones), `excalidraw` (editable hand-drawn whiteboard). Picks layout before drawing, caps at 5–9 main elements, and emits a single standalone `.html` with inline CSS/SVG — no external fonts, JS, or remote assets.

```
/diagram-maker diagram the request path from CDN to database
```

Templates live in `diagram-maker/references/`.

---

### liquid-glass-design

Apple's iOS 26 Liquid Glass material — a surface that blurs content behind it, reflects color and light from its surroundings, and reacts to touch and pointer. Covers SwiftUI, UIKit, and WidgetKit, including glass buttons, cards, toolbars, containers, and morphing transitions between glass elements.

```
/liquid-glass-design migrate our blur effects to the new glass API
```

Also covers migrating existing blur/material effects rather than starting fresh.

---

### frontend-slides

Builds animation-rich HTML presentations, or converts an existing `.ppt`/`.pptx` into one. Non-negotiables baked in: zero dependencies (one self-contained HTML file), every slide fits one viewport with no internal scrolling, style chosen by showing you visual previews rather than abstract design questions, and no generic purple-gradient template decks.

```
/frontend-slides build a 10-slide pitch deck for a developer tools startup
/frontend-slides convert ./quarterly-review.pptx to HTML
```

See `frontend-slides/STYLE_PRESETS.md` for the viewport-safe CSS base, density limits, and preset catalog.

---

### remotion-video-creation

Video creation in React via Remotion, organized as 29 domain rule files in `rules/` that Claude reads on demand rather than loading upfront. Covers 3D (Three.js / React Three Fiber), animations, sequencing and timing, audio, captions (display, import SRT, transcribe), charts, compositions and dynamic metadata, fonts, GIFs, Lottie, transitions, trimming, DOM/text measurement, and Mediabunny helpers for decoding and extracting frames.

```
> add a typewriter title animation to this Remotion composition
```

Ships example components in `rules/assets/` (bar chart, typewriter, word highlight).

---

### dashboard-builder

Builds dashboards people can actually operate from. Starts from four operator questions — is it healthy? where is the bottleneck? what changed? what action should someone take? — rather than from visual layout. Targets Grafana, SigNoz, and similar.

```
/dashboard-builder build a Kafka monitoring dashboard
```

Guardrails: don't include every metric just because it exists, don't mix health/throughput/resource panels without structure, and don't ship panels without titles, units, and sane thresholds.

---

## Image Generation & Image-to-Code

### brandkit

Generates brand-guideline boards, logo systems, and identity decks as images — the output a small identity studio would present, not a moodboard. Default is a 3×3 panel board on dark charcoal with wide gutters and sparse type. Logos are concepted deliberately through five named methods (monogram + meaning, product action, metaphor fusion, negative space, construction geometry) rather than sampled at random.

```
/brandkit build the identity board for a security startup called Ledgerline
```

Generates images only — it does not write code.

---

### imagegen-frontend-web

Design references for websites, with one hard rule: **one horizontal image per section**. An 8-section landing page produces 8 images — never a single compressed board. Enforces composition variety (not always left-text/right-image), varied hero scale (giant / mid / minimalist), varied CTAs, a narrative spine across sections, and one consistent palette throughout, so a developer or coding model can rebuild the page accurately.

```
/imagegen-frontend-web design references for a 7-section developer-tool landing page
```

---

### imagegen-frontend-mobile

The mobile counterpart: premium app-native screen concepts and flows for iOS, Android, or cross-platform neutral, each with its own platform mode. Enforces multi-screen consistency through an app design bible, logical flow order between screens, comfortably readable text, and by default frames each screen inside a subtle phone mockup while keeping the app content the focus.

```
/imagegen-frontend-mobile design the onboarding and home screens for a running app
```

Generates images only — it does not write code.

---

### image-to-code

Image-first build loop for visually important web work: generate the design image, analyze it deeply, then implement the site to match. Built for Codex-style constraints — prefers large, readable, section-specific images over tiny compressed boards, regenerates fresh standalone images instead of cropping old ones, and forbids lazy under-generation.

```
/image-to-code build the homepage — design it visually first, then implement
```

Guardrails: no cards-inside-cards-inside-cards, and the hero must stay clean, spacious, and fully visible on a small laptop.

---

## GSAP Animation

Eight official [GSAP](https://gsap.com) skills, split so only the relevant one loads. All are MIT-licensed. Every GSAP plugin is now free, including formerly Club-only ones — install everything from the public `gsap` package.

### gsap-core

The core engine: `gsap.to()` / `from()` / `fromTo()`, easing, duration, stagger, defaults, and `gsap.matchMedia()` for responsive and `prefers-reduced-motion` variants. The default entry point when someone asks for "a JavaScript animation library" without naming one.

```
> animate these cards in with a stagger
```

---

### gsap-timeline

`gsap.timeline()` — sequencing, the position parameter, nesting timelines, and playback control. Tweens append by default; the position parameter is what places them absolutely or relative to the previous one.

```
> sequence the hero headline, subhead, and CTA
```

---

### gsap-scrolltrigger

Scroll-linked animation: triggers, `scrub`, pinning, and parallax. Covers plugin registration and the trigger/start/end model.

```
> pin this section and scrub the animation to scroll
```

---

### gsap-react

GSAP in React and Next.js via the `useGSAP()` hook (`npm install @gsap/react`) — refs over selectors, scoped contexts, automatic cleanup on unmount, and avoiding SSR issues.

```
> add a GSAP intro animation to this Next.js component
```

---

### gsap-frameworks

The same lifecycle discipline for Vue/Nuxt and Svelte/SvelteKit: create tweens after mount, kill or revert them on unmount, scope selectors to the component root.

```
> animate this Vue component on mount and clean up properly
```

---

### gsap-plugins

Plugin registration plus the catalog: ScrollToPlugin, ScrollSmoother, Flip, Draggable, Inertia, Observer, SplitText, ScrambleText, the SVG plugins (DrawSVG, MorphSVG, MotionPath), physics, CustomEase / CustomWiggle / CustomBounce, and GSDevTools.

Explicitly corrects outdated advice: no GreenSock auth token, no private registry, no Club membership required.

```
> morph this SVG icon into the next one
```

---

### gsap-utils

`gsap.utils` helpers — `clamp`, `mapRange`, `normalize`, `interpolate`, `random`, `snap`, `toArray`, `wrap`, `pipe`. Omitting the final value argument returns a reusable function, which is the form you want inside mousemove or ScrollTrigger callbacks (`random()` is the exception — pass `true`).

```
> map scroll progress to a rotation between -15 and 15 degrees
```

---

### gsap-performance

Keeping animation at 60fps: prefer `x`/`y`/`scale`/`rotation`/`opacity` over `width`/`height`/`top`/`left`, avoid layout thrashing, use `will-change` deliberately, and batch reads and writes.

```
> this scroll animation drops frames on mobile — fix it
```

---

## Integration, Deployment & Security

### deployment-patterns

Production deployment and CI/CD: rolling, blue-green, and canary strategies with the tradeoffs of each, Docker containerization, health checks and readiness probes, rollback plans, environment-specific config, and a production readiness checklist.

```
/deployment-patterns set up a canary rollout for the API
```

---

### api-connector-builder

Adds a new integration by matching the host repo's existing connector pattern — layout, config schema, auth model, error handling, test style, and registration/discovery wiring — instead of inventing a second architecture alongside the first.

```
/api-connector-builder build a Jira connector for this project
```

Guardrails: start from existing in-repo connectors rather than vendor docs, don't stop at transport code when the repo expects registry wiring and tests, and don't cargo-cult an old connector when a newer pattern exists.

---

### automation-audit-ops

Evidence-first inventory of what automation is actually live: cron jobs, GitHub Actions, local hooks, MCP servers, connectors, wrappers, app integrations. Sorts everything into configured / authenticated / recently verified / stale-or-broken, then produces keep / merge / cut / fix-next recommendations.

```
/automation-audit-ops what automations do I have and which ones are broken?
```

Starts read-only unless you explicitly ask for fixes. Useful when a workspace has accumulated three ways to do the same thing.

---

### llm-trading-agent-security

Security for agents that hold wallet or transaction authority, where a prompt injection converts directly into asset loss. Layers independent controls: injection detection, spend limits, pre-send simulation, execution circuit breakers, MEV protection, and wallet key isolation.

```
/llm-trading-agent-security audit this bot before we give it signing keys
```

The stated principle is that no single check is sufficient — prompt hygiene, spend policy, simulation, execution limits, and key handling each have to hold on their own.

---

## Research & Data

### deep-research

Multi-source web research producing cited reports with source attribution. Opens with one or two clarifying questions about your goal (learning, deciding, or writing) before searching, so the depth matches the use.

**Requires** at least one of: **firecrawl** (`firecrawl_search`, `firecrawl_scrape`, `firecrawl_crawl`) or **exa** (`web_search_exa`, `web_search_advanced_exa`, `crawling_exa`). Both together give the best coverage.

```
/deep-research what's the current state of on-device speech recognition?
```

---

### market-research

Market sizing (TAM/SAM/SOM), competitor comparisons, investor and fund diligence, and technology scans — aimed at supporting a decision rather than producing research theater. Standards enforced: every important claim carries a source, stale data is called out, contrarian evidence and downside cases are included, and fact / inference / recommendation stay visibly separate.

```
/market-research size the market for developer-tools observability
```

---

### lead-intelligence

Agent-powered lead pipeline positioned against Apollo, Clay, and ZoomInfo: signal scoring, mutual ranking, warm-path discovery through social graph analysis, source-derived voice modeling, and channel-specific outreach drafts for email, LinkedIn, and X. Ships four subagents in `agents/` — enrichment, mutual mapper, outreach drafter, signal scorer.

**Requires** Exa MCP and an X API bearer token (plus write credentials for posting context). Optional: LinkedIn, Apollo/Clay, GitHub MCP, Apple Mail.

```
/lead-intelligence find 20 leads for our infra product and map warm intros
```

Drafts email without sending automatically.

---

### data-scraper-agent

Scaffolds a complete scheduled data-collection agent for any public source — jobs, prices, news, GitHub, sports, listings. Three layers: COLLECT (scraper on a schedule) → ENRICH (LLM scores, summarizes, classifies) → STORE (Notion, Sheets, or Supabase). Learns from your accept/reject decisions over time.

```
/data-scraper-agent build a bot that tracks remote Rust jobs daily
```

Stack is Python + Gemini Flash + GitHub Actions, chosen so the whole thing runs on free tiers.

---

## Writing Your Own Skill

Create a directory with a `SKILL.md`:

```markdown
---
name: my-skill
description: One line. This is what Claude matches against to decide when to load the skill — be specific about triggers.
---

# My Skill

## When to Use
- ...

## Instructions
- ...
```

`name` must match the directory name. The `description` is the entire trigger surface, so name concrete phrases — and, if the skill is easy to confuse with another, say what should *not* trigger it (see `prompt-optimizer` and `token-budget-advisor` for that pattern). Then add a row to the glance table above and a section in the matching category. See `CLAUDE.md` for repo conventions.

---

## License

Individual skills carry their own license where declared. Skills marked `origin: ECC` come from the Everything Claude Code ecosystem; `origin: community` skills credit their authors in frontmatter.
