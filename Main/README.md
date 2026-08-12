# Claude Skills

A collection of 38 [Claude Code](https://claude.com/claude-code) skills covering architecture, debugging, security, design taste, image generation, GSAP animation, and token-efficient communication.

A **skill** is a folder containing a `SKILL.md` file. Claude reads the skill's `description` and loads the full instructions automatically when your request matches — or you can invoke it explicitly with `/skill-name`.

> This is the `Main/` set — the curated selection kept installed day-to-day. The sibling `All/` folder is the full 65-skill library and has its own README. Everything here also exists in `All/`; 27 more skills (agentic workflow, research, deployment, stack-specific patterns) live only there.

---

## Installation

Clone into your global skills directory:

```bash
git clone https://github.com/<your-username>/Claude-skills.git ~/.claude/skills-repo
cp -r ~/.claude/skills-repo/Main/* ~/.claude/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/<your-username>/Claude-skills.git $HOME\.claude\skills-repo
Copy-Item -Recurse $HOME\.claude\skills-repo\Main\* $HOME\.claude\skills\
```

Or install a single skill:

```bash
cp -r Claude-skills/Main/karpathy-guidelines ~/.claude/skills/
```

Project-local install (skill available only inside one repo):

```bash
cp -r Claude-skills/Main/frontend-patterns /path/to/project/.claude/skills/
```

Verify Claude picked them up:

```bash
claude
> /help          # skills appear in the slash-command list
```

Don't copy `README.md` or `CLAUDE.md` into `~/.claude/skills/` — only the skill folders.

Two skills need **Python 3** on your PATH: `caveman-compress` and `ui-ux-pro-max`. One needs an **MCP server**: `browser-testing-with-devtools` (chrome-devtools).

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
| [full-output-enforcement](#full-output-enforcement) | Bans truncation and `// ...` placeholders | "give me the full file" |
| [browser-testing-with-devtools](#browser-testing-with-devtools) | Real-browser verification | Auto on browser work (needs MCP) |
| [design-taste-frontend](#design-taste-frontend) | Anti-slop landing pages and portfolios | Auto on landing page/portfolio work |
| [design-taste-frontend-v1](#design-taste-frontend-v1) | Frozen v1 of the taste skill | Only for backward compatibility |
| [gpt-taste](#gpt-taste) | Randomized layouts + heavy GSAP motion | "awwwards-level landing page" |
| [high-end-visual-design](#high-end-visual-design) | Agency-tier type, spacing, motion | "make it look expensive" |
| [minimalist-ui](#minimalist-ui) | Warm monochrome editorial UI | "minimal / editorial style" |
| [industrial-brutalist-ui](#industrial-brutalist-ui) | Swiss print × tactical terminal | "brutalist / telemetry UI" |
| [stitch-design-taste](#stitch-design-taste) | Emits a `DESIGN.md` for Google Stitch | "design system for Stitch" |
| [redesign-existing-projects](#redesign-existing-projects) | Audits then upgrades an existing UI | "redesign this site" |
| [diagram-maker](#diagram-maker) | SVG/HTML or Excalidraw diagrams | "diagram this architecture" |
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

### full-output-enforcement

Overrides the default habit of truncating long output. Bans placeholder patterns (`// ... rest of the code`, `// unchanged`, `# implement this`), requires every requested file to be emitted complete, and defines how to split cleanly across messages when a response genuinely hits the token ceiling — finish the current file, then continue from an exact boundary rather than summarizing.

```
/full-output-enforcement rewrite all four components — full files, no placeholders
```

Use it for migrations, generated config, and any output you intend to paste verbatim.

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

## Design Taste & Visual Systems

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
