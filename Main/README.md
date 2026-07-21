# Claude Skills

A collection of 16 [Claude Code](https://claude.com/claude-code) skills covering architecture, debugging, security, design, code review, and token-efficient communication.

A **skill** is a folder containing a `SKILL.md` file. Claude reads the skill's `description` and loads the full instructions automatically when your request matches — or you can invoke it explicitly with `/skill-name`.

---

## Installation

Clone into your global skills directory:

```bash
git clone https://github.com/<your-username>/Claude-skills.git ~/.claude/skills-repo
cp -r ~/.claude/skills-repo/* ~/.claude/skills/
```

Or install a single skill:

```bash
cp -r Claude-skills/karpathy-guidelines ~/.claude/skills/
```

Project-local install (skill available only inside one repo):

```bash
cp -r Claude-skills/frontend-patterns /path/to/project/.claude/skills/
```

Verify Claude picked them up:

```bash
claude
> /help          # skills appear in the slash-command list
```

Two skills need **Python 3** on your PATH: `caveman-compress` and `ui-ux-pro-max`.

---

## Skills at a Glance

| Skill | What it does | How to trigger |
|---|---|---|
| [karpathy-guidelines](#karpathy-guidelines) | Stops Claude from overengineering | `/karpathy-guidelines` |
| [android-clean-architecture](#android-clean-architecture) | Android/KMP layered architecture | Auto on Android/Kotlin work |
| [api-and-interface-design](#api-and-interface-design) | Stable, hard-to-misuse interfaces | Auto on API design |
| [frontend-patterns](#frontend-patterns) | React/Next.js patterns | Auto on React work |
| [ui-ux-pro-max](#ui-ux-pro-max) | Design system generator + searchable DB | Auto on UI work, or run the CLI |
| [frontend-slides](#frontend-slides) | HTML presentations, zero deps | "make me a deck" |
| [security-and-hardening](#security-and-hardening) | Threat model + hardening | Auto on auth/input/secrets |
| [debugging-and-error-recovery](#debugging-and-error-recovery) | Root-cause debugging process | Auto on test/build failure |
| [documentation-and-adrs](#documentation-and-adrs) | ADRs and decision records | Auto on architectural decisions |
| [browser-testing-with-devtools](#browser-testing-with-devtools) | Real-browser verification | Auto on browser work (needs MCP) |
| [council](#council) | Four-voice debate for hard calls | `/council <decision>` |
| [team-builder](#team-builder) | Compose + dispatch parallel agents | `/team-builder` |
| [prompt-optimizer](#prompt-optimizer) | Rewrites your prompt, doesn't run it | `/prompt-optimizer <draft>` |
| [caveman](#caveman) | ~75% fewer output tokens | `/caveman [level]` |
| [caveman-review](#caveman-review) | One-line-per-finding code review | `/caveman-review` |
| [caveman-compress](#caveman-compress) | Shrinks CLAUDE.md to save input tokens | `/caveman-compress <file>` |

---

## Engineering Practice

### karpathy-guidelines

Behavioral guardrails derived from [Andrej Karpathy's notes](https://x.com/karpathy/status/2015883857489522876) on how LLMs write bad code. Four rules: state assumptions before coding, write the minimum code that solves the problem, make surgical edits that don't touch adjacent code, and turn vague tasks into verifiable success criteria.

Use it when you want Claude to push back and stay narrow instead of producing 200 speculative lines.

```
/karpathy-guidelines refactor the auth middleware
```

**Tradeoff:** biases toward caution over speed. Skip it for trivial one-liners.

---

### debugging-and-error-recovery

Enforces a stop-the-line debugging process: stop adding features → preserve evidence → run the triage checklist → fix the *root cause* → add a guard against recurrence → resume. Prevents the guess-and-retry loop where Claude patches symptoms until tests go green.

Fires automatically when a test fails, a build breaks, or behavior doesn't match expectations. Invoke explicitly to force the process:

```
/debugging-and-error-recovery the login test started failing after my last commit
```

---

### security-and-hardening

Threat-model-first security review. Maps trust boundaries, then applies controls for injection, authn/authz, secrets handling, file uploads, webhooks, and PII. Covers what to check *before* shipping a feature that touches untrusted data.

Fires automatically when you build auth, accept user input, store sensitive data, or integrate a third-party API.

```
/security-and-hardening review the file upload endpoint
```

---

### api-and-interface-design

Designs interfaces that are hard to misuse — REST endpoints, GraphQL schemas, module boundaries, component props, type contracts. Built around Hyrum's Law: every observable behavior becomes a contract, so decide deliberately what you expose.

```
/api-and-interface-design design the endpoints for a multi-tenant billing service
```

---

### documentation-and-adrs

Writes Architecture Decision Records — the *why*, the constraints, and the alternatives rejected. Use after a significant technical decision, a public API change, or when you notice you've explained the same thing three times.

```
/documentation-and-adrs write an ADR for choosing Postgres over DynamoDB
```

Explicitly **not** for restating what the code already says.

---

## Architecture & Frontend

### android-clean-architecture

Clean Architecture for Android and Kotlin Multiplatform: module layout (`app` / `core` / `domain` / `data` / `presentation`), dependency-inversion rules, `operator fun invoke` UseCases, Repository patterns, and data-layer design with Room, SQLDelight, and Ktor. Includes DI wiring for Koin and Hilt.

```
/android-clean-architecture add an offline-first sync layer for the workouts feature
```

---

### frontend-patterns

React and Next.js patterns: composition over inheritance, state management (`useState` / `useReducer` / Zustand / Context), data fetching (SWR, React Query, server components), performance (memoization, virtualization, code splitting), forms with Zod, and accessible UI patterns.

```
/frontend-patterns this dashboard re-renders on every keystroke — fix it
```

---

### ui-ux-pro-max

The largest skill in the repo: a searchable design database of 67 styles, 96 color palettes, 57 font pairings, 99 UX guidelines, and 25 chart types across 13 stacks (React, Next.js, Vue, Svelte, Astro, SwiftUI, React Native, Flutter, Jetpack Compose, Tailwind, shadcn/ui, Nuxt). It ranks recommendations by priority — accessibility and touch targets are CRITICAL, chart selection is LOW.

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

Flags: `--design-system`, `--persist`, `-p <project>`, `--page <name>`, `--domain <ux|typography|color|style|product|chart>`, `--stack <name>`, `-n <max results>`, `-f markdown`.

---

### frontend-slides

Builds animation-rich HTML presentations, or converts an existing `.ppt`/`.pptx` into one. Non-negotiables baked in: zero dependencies (one self-contained HTML file), every slide fits one viewport with no internal scrolling, and style is chosen by showing you visual previews rather than asking abstract design questions.

```
/frontend-slides build a 10-slide pitch deck for a developer tools startup
/frontend-slides convert ./quarterly-review.pptx to HTML
```

See `frontend-slides/STYLE_PRESETS.md` for the built-in looks.

---

### browser-testing-with-devtools

Gives Claude eyes in the browser through the Chrome DevTools MCP server — inspect the live DOM, read console errors, examine network requests, profile Core Web Vitals, and screenshot the result. Turns "this should work" into verified behavior.

**Requires** the `chrome-devtools` MCP server configured in your Claude Code settings.

```
/browser-testing-with-devtools the modal closes on mobile but not desktop — find out why
```

Not for backend-only or CLI work.

---

## Decision-Making & Orchestration

### council

Convenes four voices on an ambiguous decision — Architect (correctness, long-term), Skeptic (challenges the premise), Pragmatist (shipping speed, ops reality), Critic (edge cases, failure modes). The Architect position forms first, then the other three run as parallel subagents so they don't anchor on it, then everything is synthesized into a compact verdict.

For decisions with multiple credible paths — monorepo vs polyrepo, ship now vs polish, feature flag vs full rollout.

```
/council should we migrate to a monorepo before the Q3 hiring wave?
```

Not for code review, implementation planning, or factual questions — it will tell you to just answer directly.

---

### team-builder

Interactive picker for your agent collection. Discovers agents via `claude agents` (covers user, plugin, and marketplace agents) plus markdown files in `./agents/` and `~/.claude/agents/`, groups them into domains, shows a menu, then spawns your selection in parallel on one task. Caps at 5 agents.

```
/team-builder
> Available agent domains:
> 1. Engineering — Software Architect, Security Engineer
> 2. Marketing — SEO Specialist
> Pick domains or name specific agents:  security + seo
> What should they work on?  audit the public API surface
```

Supports both subdirectory (`agents/engineering/*.md`) and flat (`agents/engineering-*.md`) layouts.

---

### prompt-optimizer

**Advisory only — it never runs your task.** It takes a rough prompt, identifies the real intent, names the gaps, matches it against available skills/commands/agents, and hands back a finished prompt you can paste and run.

```
/prompt-optimizer make my app faster
```

Deliberately does *not* trigger on "optimize this code" or "optimize performance" — those are refactoring tasks, not prompt work. Also triggers on Chinese phrasings (`优化prompt`, `改进prompt`).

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

Applies the same compression to code review. Every finding is one line: `L<line>: <problem>. <fix>.` Optional severity prefixes — 🔴 `bug:` (will cause an incident), 🟡 `risk:` (fragile), 🔵 `nit:` (ignorable), ❓ `q:` (genuine question).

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

The pipeline detects file type, compresses, validates the output, and cherry-picks fixes for any validation errors — retrying up to 2 times rather than recompressing from scratch. See `caveman-compress/SECURITY.md` before pointing it at anything sensitive.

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

`name` must match the directory name. The `description` is the entire trigger surface, so name concrete phrases — and, if the skill is easy to confuse with another, say what should *not* trigger it. See `CLAUDE.md` for repo conventions.

---

## License

Individual skills carry their own license where declared (`karpathy-guidelines` is MIT). Skills marked `origin: ECC` come from the Everything Claude Code ecosystem; `origin: community` skills credit their authors in frontmatter.
