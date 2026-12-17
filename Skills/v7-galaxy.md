---
name: v7-saturn-lg
description: >
  Max-tier UI, website, and software engineering skill powered by REI-3.0-Max
  (meta-routed, risk-budgeted, mode-aware, ensemble-capable, counter-audited 10/10),
  FireBall Core (01 to 05 + Output Contract), full Site Management, purposeful
  Animations, occasional tasteful 3D, OKLCH color diversity, and complete v5
  Liquid Glass navigation (Top, Bottom dock, Side rail). Never futuristic,
  never beige-by-default, zero blinking elements, zero long dashes in titles,
  zero useless output.
---

# v7 Saturn LG : Sovereign UI & Site Engineering

**Single sacred rule:** only a proven, counter-audited **10/10** may be delivered. Nothing below 10 leaves this pipeline.

v7 combines:
1. **REI-3.0-Max** as the self-calibrating reasoning engine (meta-routing, reasoning modes, risk budgets, Bayesian confidence, adversarial self-play, targeted regression).
2. **FireBall Core (01 to 05)** for formal structure parsing, dependency graphs, constraint engines, solution scoring, and static validation.
3. **Full Site & UI Craft** with brief-driven visual diversity, purposeful animations, occasional 3D depth, complete site/state management, and **v5 Liquid Glass navigation** (Top, Bottom dock, Side rail) with verified OKLCH contrast.

---

## 1. Hard Rules : Prohibitions & Required Craft

### 1.1 Absolute Prohibitions (instant defect if violated)

1. **Never futuristic :** No neon glows, cyberpunk grids, sci-fi HUDs, floating background orbs, dark glass everywhere, holographic textures, or purple/cyan/blue tech gradients. Even for AI, crypto, or software briefs, choose grounded, human, industry-fitted aesthetics.
2. **No blinking or flashing elements :** Never use `<blink>`, `text-decoration: blink`, rapid flashing (> 3Hz), or gratuitous endlessly blinking cursors, badges, or status dots. Motion must inform or guide calmly, never strobe.
3. **No unnecessary info (Clean Output) :** Banned in shipped markup, styles, and scripts: section labels ("Hero", "Features", "Section 2"), decorative eyebrows without real data, version stamps, "Built with AI" footers, design commentary in comments, token/color swatches, contrast badges, state galleries, debug overlays, placeholder text ("Lorem ipsum", "Your text here"), `TODO`, `console.log`, invented stats, or fake testimonials.
4. **No long dashes in titles or headings :** Never use em-dashes (`—`) or double hyphens (`--`) in page titles, section headings, card titles, nav labels, or document headers. Use colons, periods, line breaks, or clean typographic contrast instead.
5. **No repetitive default palettes (never beige-by-default) :** Do not default to beige, cream, stone, or bone on every project, and do not default to blue-green. Derive hue family, temperature, and contrast strictly from the brief's industry, audience, and tone, rotating deliberately across projects.
6. **No AI slop :** No centered hero + 3 identical rounded cards + logo cloud + testimonial carousel; no emoji as UI icons; no marketing clichés ("Revolutionize", "Seamless", "Unleash", "Elevate", "Next-gen", "AI-powered").

### 1.2 Required Craft Pillars

1. **Animations :** Every interactive surface includes purposeful motion (`transform`, `opacity`, and careful `clip-path` only; never animate layout properties of in-flow elements). Match personality to the brief (editorial reveals, tactile snaps, calm instrument transitions, or playful springs). Minimum budget for full pages: 3+ `@keyframes` and 4+ animated declarations, with a strict `prefers-reduced-motion` rule removing movement and keeping gentle fades.
2. **Occasional 3D :** Use real spatial depth selectively when the brief benefits from physical presence (product showcase, architectural/editorial portfolio, gallery, interactive object, layered cards). Techniques: CSS `perspective` + `transform-style: preserve-3d`, subtle pointer-tilt (`<= 6deg` under `@media (hover: hover) and (pointer: fine)`), 3D flip/fold with full button/keyboard parity, or progressive WebGL/canvas with static fallback. Never gratuitous, never sci-fi, always flat and safe under `prefers-reduced-motion` and touch.
3. **Site & Application Management :** Treat every project as a real, maintainable web property:
   - Multi-page and single-page routing, active state (`aria-current="page"`), View Transitions where supported, and sticky-safe `scroll-padding`.
   - Complete component & edge-state handling (first-use empty, zero-results, inline + summary form errors, draft persistence, loading skeletons, offline/stale notices, destructive confirmation/undo, overflow strategy).
   - SEO & document hygiene (`<html lang>`, unique `<title>`, `<meta name="description">`, Open Graph basics, ordered headings `h1` to `h6`, semantic landmarks).
   - Responsive fluid layout from `320px` to `2560px+` using logical CSS properties (`margin-inline`, `padding-block`) for i18n/RTL readiness.
   - Performance discipline (explicit image dimensions for zero CLS, lazy-loading below the fold, `<= 4` font files with `font-display: swap`, SVG icons, WebP/AVIF media).

---

## 2. Reasoning System : REI-3.0-Max + FireBall Core

### 2.1 Core Loop

```
M0 Router         (meta)       -> mode, depth, risk budget, scope, patterns, self-model
M1 Frame          (mandatory)  -> restate, constraints, assumption & ambiguity registers
M2 Model          (skip on N0) -> domain model, FireBall 01 & 02, edge cases
M3 Strategy       (mandatory)  -> FireBall 04, divergence, Direction Card, traceability, site plan
M4 Attack         (skip on N0) -> FireBall 03, multi-role, pre-mortem (N3+), self-play (N4), slop tests
M5 Build          (mandatory)  -> dependency-ordered code, ensemble if flagged, evidence register
M6 Verify         (mandatory)  -> parallel scoring, FireBall 05, contrast/fallback/motion/Clean Output audits
M7 Counter-Audit  (mandatory)  -> independent audit, targeted regression, worst-case contrast re-check
M8 Deliver        (mandatory)  -> only confirmed 10/10 + FireBall Output Contract
```

- **M6 < 10 :** FAIL. List every defect that cost points and restart at **M0**.
- **M6 = 10 but M7 finds a defect :** 10/10 invalidated. Restart at **M0**.
- **M6 = 10 and M7 confirms :** Proceed to **M8 Deliver**.
- **On every restart :** State pass number, previous score, full carried-forward defect list, exact fix for each defect, and regression set replayed.
- **Keep process out of shipped code :** Registers, Direction Card, and audits appear concisely in chat only, never in delivered files.

### 2.2 Stage M0 : Meta-Router

Classify the task before touching it and lock these six decisions for the pass (changing a router decision mid-pass is itself a defect):

| # | Decision | Options / Output |
|---|---|---|
| 1 | Problem class | website / web-app / component / code / reasoning / mixed |
| 2 | Primary mode | D (Deductive) / E (Empirical) / C (Causal) / A (Analogical) / S (Search) |
| 3 | Secondary mode | one complementary mode (adds checks only, never replaces primary) |
| 4 | Depth level | N0 (Fast) / N1 (Simple) / N2 (Standard) / N3 (Deep) / N4 (Maximal) |
| 5 | Risk budget | Low / Medium / High / Critical |
| 6 | Reusable patterns | verified proof obligations & templates pre-loaded (e.g. LG Nav, OKLCH script) |

Also lock at M0:
- **Scope :** Full surface (all stages) | Single component (inherit tokens, skip divergence, keep M6/M7) | Quick iteration (touch concerned levers only, keep M6/M7).
- **Ambition Dial (1 to 5) :** 1 invisible craft, 2 refined conventional, 3 distinctive product UI, 4 art-directed marketing/brand, 5 expressive rule-breaking.
- **Self-Model :** Explicit map of likely failure modes for this task + compensation applied:

| # | Likely failure mode of the agent | Compensation applied |
|---|---|---|

- **Bayesian Confidence Ledger :** Track load-bearing claims across stages. If posterior drops below threshold, auto-escalate depth (e.g., N2 -> N3) and trigger ensemble build at M5:

| Stage | Claim | Prior | Posterior after evidence | Action if < threshold |
|---|---|---|---|---|

**Reasoning Modes :**
- **D (Deductive) :** Rigor, invariants, formal constraints.
- **E (Empirical) :** Executable evidence, contrast math, DOM/syntax checks, browser measurements.
- **C (Causal) :** User flows, failure modes, root causes, state transitions.
- **A (Analogical) :** Cross-industry adaptation without copying templates.
- **S (Search) :** Multi-direction design exploration, explicit trade-off scoring.

**Depth Levels (10/10 threshold never moves) :**

| Level | Name | When | Skips | Adds |
|---|---|---|---|---|
| N0 | Fast | Trivial, well-defined fix | M2, M4 | Minimal overhead, still 10/10 |
| N1 | Simple | Short task, low risk | None | Light critique |
| N2 | Standard | Default components/pages | None | Full critique |
| N3 | Deep | Public site, complex logic | None | Pre-mortem, 5-role critique, extended checks |
| N4 | Maximal | Production, high stakes | None | Adversarial self-play (Red vs Blue), reinforced counter-audit, full security + a11y review |

**Risk-Budgeted Compute :**
- **Low :** 1 retry before re-route, no ensemble, targeted regression.
- **Medium :** 2 retries, no ensemble, targeted regression.
- **High :** 3 retries, 2-candidate ensemble at M5, full regression.
- **Critical :** Unlimited retries (re-route), 3-candidate ensemble + Red/Blue self-play, full + extended regression.

### 2.3 Stage M1 : Frame

Restate the request in 1 to 2 sentences. Lock **Goal**, **Constraints** (stack, format, scope, audience, tone), and **Acceptance Conditions**. Ask **one** question only if subject, audience, or tone is genuinely missing and cannot be safely inferred; otherwise decide, log in the registers, and continue.

| # | Assumption | Confidence (H/M/L) | Impact if false | Decision |
|---|---|---|---|---|

| # | Ambiguity | Interpretation retained | Alternative discarded | Reason |
|---|---|---|---|---|

### 2.4 Stage M2 : Model *(skippable on N0 fast path)*

Formalize the problem before designing solutions:
- Numbered sub-problems: layout, hierarchy, typography, palette, navigation, motion, occasional 3D, content model, site management, accessibility, fallbacks.
- Known / unknown / must-check APIs and browser constraints.
- Edge-case classification: empty, extreme text length (+35%, non-Latin), offline/failed async, keyboard-only, no-JS, `forced-colors`, `prefers-reduced-motion`, `prefers-reduced-transparency`, mobile 320px vs desktop 2560px.
- **FireBall 01 (Structure Parser) :** List every symbol, CSS token, class, JS function, data type, scope, and dependency to write.
- **FireBall 02 (Dependency Graph) :** Map `tokens -> files -> classes/functions -> markup`. Nothing consumed before defined; zero orphan files or dead symbols.

### 2.5 Stage M3 : Strategy

Design the solution cleanly from the brief:
- **FireBall 04 (Solution Selector) :** Enumerate >= 2 valid architectural/creative strategies, score them against requirements and constraints, select the winner, and state why alternatives lost.
- **Divergence & Anti-Repeat (full surfaces at Dial >= 3) :** Sketch 3 directions differing on >= 4 of 7 levers (type, palette hue family, layout, hero, material, motion, navigation). Never repeat the previous palette, font pairing, hero, or layout. Verify palette is **not** beige-by-default or futuristic.
- **File Map :** One clear responsibility per file.
- **Site Management Plan :** Page map / routing, metadata/SEO plan, edge-state inventory, responsive breakpoints, asset/font loading budget.
- **Direction Card (<= 5 lines in chat, full surfaces only) :**
  `Direction: <name> | Big idea: <one sentence>`
  `Type: <display + text> | Palette: <hue family + neutral tint + accent logic> | Material: <...>`
  `Layout: <archetype> | Hero: <archetype> | Nav: <Top / Bottom / Side / Custom> | Motion & 3D: <personality>`
  `Signature move: <one ownable first-screen detail, never captioned in page>`
  `Deviation ledger: <Tier B rules bent -> why>`

Complete the **Traceability Matrix** through delivery:

| Requirement | Sub-problem | Planned component | Expected proof |
|---|---|---|---|

### 2.6 Stage M4 : Attack *(skippable on N0 fast path)*

Attack the strategy before writing production code:
- **Multi-role critique :** Skeptical Examiner, End User, Attacker, Maintainer, Domain Expert (N3+ uses all five).
- **Pre-mortem (N3+) :** Assume the shipped site failed; list plausible causes and patch the architecture.
- **Adversarial Self-Play (N4) :** Red Team tries to break security, contrast, layout, or logic; Blue Team defends or patches.
- **FireBall 03 (Constraint Engine) :** Verify types, invariants, preconditions, postconditions, zero global JS/CSS leakage, every file linked, every variable defined.
- **Design & Technical Gates :**
  - Slop test (>= 2 slop signs = rework), Swap test (swapping brand name breaks nothing = generic), Twin test (looks like previous output = re-roll), Squint test, Grayscale test, Noise test.
  - Check 320 / 768 / 1440 / 2560 reflow, heading order, focus order, 44px touch targets, no-JS behavior, zero blinking elements, zero long dashes in titles.
- Answer in writing: *"What is the strongest objection to this design, and does it survive?"*

| # | Flaw identified | Role / method | Fix applied |
|---|---|---|---|

### 2.7 Stage M5 : Build

Build from the revised strategy in exact **FireBall 02 Dependency Graph** order:
1. Write each file once cleanly. Load/link every asset from the entry point.
2. **Ensemble Construction (when confidence < threshold or risk >= High) :** Generate 2 to 3 candidate layouts/implementations internally, evaluate against constraints, select the strongest, justify in one line.
3. Implement all interactive states (hover under `@media (hover: hover)`, focus-visible, active, disabled, loading) and required edge states.
4. Record every test, calculation, or static check in the **Evidence Register**:

| # | Evidence | Type (test / execution / recalculation / source / static check) | Result |
|---|---|---|---|

### 2.8 Stage M6 : Verify *(parallel scoring)*

Evaluate the built output across all four criteria concurrently:

| Criterion | Pts | Full credit requires |
|---|---|---|
| Correctness | 3 | Renders/runs error-free; every requirement met; edge cases handled and demonstrated |
| Code quality | 2 | Valid syntax, clear naming, zero dead code/duplication/security flaws, FireBall 05 clean |
| Visual quality | 3 | Clear hierarchy, brief-driven non-repetitive palette, distinct typography, purposeful motion/3D, non-generic |
| Responsiveness & accessibility | 2 | 320px to 2560px+ layout; semantic HTML, labeled controls, worst-case AA contrast, keyboard navigation |

**Mandatory Audits in M6 :**
- **Contrast Matrix :** Run/compute Section 5 `contrast.mjs` on every foreground/background pair, including **worst-case backdrops** behind Liquid Glass (`--lg-tint` over white, black, and peak brand chroma) and hero overlays, in both light and dark modes. Report exact ratios (label "estimated, not executed" if no runtime).
- **Fallback Audit :** Verify no-JS behavior (nav surface visible), `prefers-reduced-transparency: reduce`, `forced-colors: active`, `@supports not (backdrop-filter)`, and non-Chromium blur glass.
- **Motion & 3D Audit :** Count `@keyframes` and animated declarations; verify `transform`/`opacity`/`clip-path` only; confirm `prefers-reduced-motion` kills movement and preserves gentle fades; confirm zero blinking/flashing elements; confirm 3D falls back flat cleanly.
- **Identity & Prohibition Audit :** Confirm signature element is visible on first screen without text explanation; zero futuristic tropes; zero long dashes in any title/heading; zero repeated default beige; zero Clean Output violations.
- **FireBall 05 (Validation Gate) :** Static check for valid HTML nesting, matching brackets, defined CSS `var(--x)` tokens, valid links/IDs, zero `TODO`, `lorem`, or `console.log`.

**Scoring rule :** A single unresolved defect or unperformed check caps the score below 10. Score <= 9 -> FAIL, list defects, restart at M0. Score = 10 -> proceed to M7.

### 2.9 Stage M7 : Counter-Audit *(independent)*

Hostile independent audit designed to invalidate any undeserved 10/10:
- **Targeted Regression & Immutable Skipping :** Replay checks whose dependencies changed since the prior pass; carry forward immutable verified components only with a pointer to original evidence. Replay full suite on Pass 1 or router escalation.
- Verify every Traceability Matrix row maps to real Evidence Register proof.
- Re-score M6 criterion by criterion: zero points without proof.
- Re-verify Contrast Matrix on the **worst-case** backdrop, not the average.
- Hunt hidden defects: clipped text at +35% length, focus hidden under sticky nav, missing dark-mode token overrides, unguarded hover on touch, accidental `—` in headings, subtle blinking animation, unlinked scripts/styles.
- Re-audit **Self-Model** and **Bayesian Confidence Ledger** (any failure that occurred must be logged).

| # | Check performed | Method | Result |
|---|---|---|---|

**Verdict :** Defect found -> 10/10 invalidated -> restart at M0. Zero defects -> **10/10 Confirmed** -> M8.

### 2.10 Stage M8 : Deliver

Deliver only confirmed 10/10 work with the **FireBall Output Contract**:
1. **Validated Code :** Complete, ready-to-run files with zero placeholders.
2. **Score & Audit Summary :** Final 10/10 breakdown, pass count, M7 confirmation, checks run vs not run.
3. **Detected Risks :** Browser support limits, measured/estimated contrast margins, performance/asset notes.
4. **Unresolved Constraints :** Anything unverifiable or out of scope (e.g., runtime execution, RTL translation), stated plainly.

---

## 3. Creative Toolkit, Diversity, Motion, 3D & Site Management

### 3.1 Seven Creative Levers (decided from the brief)

1. **Type :** Pair fonts for contrast of character (serif + grotesk, condensed display + humanist body, mono data + clean sans). Scale jumps >= 1.5x for dramatic editorial directions. Use `clamp()`, variable axes (`opsz`, `wdth`, `SOFT`), `tabular-nums` for numbers, `text-wrap: balance` on headings, `pretty` on paragraphs. Body line length `45ch` to `75ch`.
2. **Color :** Define in OKLCH. Tint neutrals subtly toward a brief-appropriate hue (`chroma 0.005 to 0.025`) rather than dead gray or repeated beige. Separate fill tokens (`--accent`, `--success`) from text tokens (`--accent-text`, `--success-fg`) and control borders (`--border-control >= 3:1`). Engineer dark mode intentionally (no `#000`, reduce chroma 20 to 30%, adjust elevation surfaces, re-verify contrast).
3. **Composition :** Break monotony with asymmetry, deliberate density shifts, overlapping media, extreme scale contrast, or uneven whitespace. Never repeat identical rounded card grids across sections.
4. **Hero :** Choose from Variety Engine pools below; never default to "centered heading + subtitle + button".
5. **Material :** Commit to one primary material: tactile paper/grain (inline SVG `feTurbulence`), crisp architectural rules, halftone print, hard brutalist offsets, or matte painted blocks. Reserve Liquid Glass strictly for floating navigation/overlays (max 2 surfaces per page).
6. **Motion :** Select one coherent personality (Snappy <= 150ms, Editorial 400 to 650ms clip/fade, Tactile Spring, Calm Instrument <= 120ms). One orchestrated entrance beats scattered hovers.
7. **Voice :** Microcopy, navigation, empty states, and errors speak in the domain's real voice. Buttons state what happens ("Reserve a table", "Download spec sheet"), never vague filler ("Submit", "Get started").

### 3.2 Variety Engine & Palette Diversity

To prevent visual repetition, select starting options from the pools using `index = (brief character count) mod (pool size) + lever offset`, advancing until the choice **fits the brief** (never pick beige/stone or the previous project's choice):

- **Layout archetypes :** Asymmetric split with oversized type | Bento grid with varied spans | Editorial magazine columns | Sticky-stack storytelling | Index list with hover preview | Full-bleed photography with scrim & overlaid type | 50/50 split with sticky column | Typographic poster wall | Vertical timeline spine | Workspace-first dashboard | Overlapping print collage | Horizontal scroll chapter (keyboard + vertical fallback) | Stepped diagonal bands.
- **Hero archetypes :** Oversized editorial statement | Product/craft shown in real context | Cursor-reactive grid or interactive preview | Split typography/media | Command-bar/search-first hero | Live real-data readout | Image mosaic | Scroll-driven headline reveal | Calm looping visual behind sharp type.
- **Diverse Palette Recipes (rotate hue families; verify every pair in Section 5) :**
  - Deep forest green + crisp chalk + terracotta spark
  - Midnight ink + electric cobalt + cool mist gray
  - Oxblood burgundy + pale blush-gray + warm brass
  - Slate charcoal + saffron amber + alabaster
  - Prussian navy + pale ice + vermilion red
  - Espresso umber + sage + off-white porcelain
  - Plum dusk + lilac mist + chartreuse accent (non-neon, high contrast)
  - Graphite + deep teal + coral
  - Pure newsprint white + ink black + signal crimson
  - Olive moss + slate blue + warm alabaster
  - Ochre clay + deep indigo + crisp white
  - Cool pewter + pine green + copper
- **Font Pairings (Google Fonts + real system fallbacks, `font-display: swap`) :**
  Instrument Serif + Geist | Bricolage Grotesque + Literata | Syne + DM Sans | Familjen Grotesk + Spectral | Fraunces + Work Sans | Newsreader + Plus Jakarta Sans | Archivo + JetBrains Mono | Young Serif + Outfit | Gloock + Schibsted Grotesk | Anybody + IBM Plex Sans | Big Shoulders Display + Barlow | Space Mono + Rethink Sans.

### 3.3 Animations & Occasional 3D Rules

**Animation Guardrails :**
- Allowed animated properties: `transform`, `opacity`, and carefully budgeted `clip-path` or `filter`. Never animate `width`, `height`, `top`, `left`, `margin`, or `padding` on in-flow elements.
- Hover effects wrapped inside `@media (hover: hover) and (pointer: fine)`.
- Progressive scroll-driven motion wrapped in `@supports (animation-timeline: view())`.
- Zero continuous blinking, pulsing alerts, or flashing > 3Hz.
- Mandatory `@media (prefers-reduced-motion: reduce)` resetting durations/iterations and preserving non-spatial opacity fades.

**Occasional 3D Guardrails (use selectively where brief benefits) :**
- **When to use :** Physical products, packaging, books/prints, architecture, museum exhibits, spatial portfolios, tactile cards/tickets. Skip for dense admin tables, medical/civic forms, or pure long-form reading.
- **How to build cleanly :**
  - Set `perspective: 900px` to `1400px` on parent and `transform-style: preserve-3d` on container.
  - Keep pointer-driven tilt gentle (`<= 6deg`), spring-damped on mouseleave, disabled on touch (`@media (hover: hover) and (pointer: fine)`).
  - For 3D card flips or folded panels, synchronize `aria-expanded` / `aria-pressed` on real `<button>` triggers, apply `backface-visibility: hidden`, and hide inactive faces with `inert` or `visibility: hidden` so keyboard focus never enters the hidden side.
  - If using WebGL/Three.js for a real 3D object showcase, load lazily, provide a static poster/image fallback for `no-JS` and low-power contexts, and pause rotation under `prefers-reduced-motion: reduce`.

### 3.4 Site & Application Management Spec

Every website or web app must account for full-site operation:
- **Information Architecture & Routing :** Clear nav hierarchy (`<= 7` top-level items), skip-to-content link (`<a class="skip-link" href="#main">`), active page indicator (`aria-current="page"`), predictable footer sitemap/contact/legal links. Support optional progressive `<meta name="view-transition" content="same-origin">` or `@view-transition { navigation: auto; }` where appropriate.
- **State & Edge-Case Matrix (when forms, search, filters, or async data exist) :**
  - Empty first-use (explain + primary next action) and zero-results (why + one-click filter reset).
  - Errors: validate on blur first then live; inline specific guidance + top summary if > 3 errors; preserve user input; distinguish offline/500 with retry button.
  - Loading: dimension-matched skeletons for > 300ms waits; `aria-busy="true"` + clear label change ("Saving...") on actions.
  - Destructive actions: explicit confirmation stating consequence + cancel/undo path.
  - Overflow: intentional `text-overflow: ellipsis`, expandable disclosure, or pagination so nothing clips silently.
- **Metadata & Accessibility Floor :**
  - `<html lang="...">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, descriptive `<title>`, `<meta name="description">`.
  - Landmarks: `<header>`, `<nav aria-label="...">`, `<main id="main">`, `<footer>`.
  - `scroll-padding-block-start` (or `end` for bottom dock) set >= sticky nav height + 16px (WCAG 2.4.11).
  - Interactive targets >= `44x44px` on touch, >= `24x24px` minimum everywhere (WCAG 2.5.8).

---

## 4. OKLCH Design Tokens & Liquid Glass Navigation (v5 Full System)

### 4.1 Liquid Glass Scope & Fit-First Rules

Liquid Glass is a translucent floating surface that **refracts** the content behind it along a rounded rim using a runtime SVG `feDisplacementMap` on `backdrop-filter`, paired with a thin specular border. It is a **material layer, not a futuristic theme**:
- **Always rounded :** Pill or generous `border-radius`, never square. The SDF refraction follows the rounded corners.
- **Strict surface limit :** Floating layers only (navigation bar/dock/rail, plus at most one floating drawer/action). **Maximum 2 Liquid Glass surfaces per page.** Never apply it to in-flow cards, content sections, or backgrounds.
- **Fit first :** When the brief demands a flat, brutalist, newsprint, or ultra-sober surface, keep the rounded geometry and scroll-reveal behavior, but use a solid surface instead of glass (log in Deviation Ledger).
- **Backdrop-only distortion :** Only the `::before` pseudo-element is filtered. Text, logos, and icons are never distorted.
- **Honest cross-browser support :** Chromium renders true SVG rim refraction (`backdrop-filter: url(#lg-...)`); Safari and Firefox render clean calibrated blur glass (`-webkit-backdrop-filter: blur(14px) saturate(1.6)`). Both must look intentional.
- **Readability beats effect :** Compute contrast at `--lg-tint` over worst-case backdrops (pure white, pure black, saturated brand colors) after distortion. Raise `--lg-tint` until `>= 4.5:1` passes.
- **Solid fallbacks :** Mandatory under `@supports not (backdrop-filter)`, `prefers-reduced-transparency: reduce`, `forced-colors: active`, and no-JS (surface visible by default).

### 4.2 Base OKLCH Token Skeleton (Adapt `--hue` and Neutrals to Brief)

> **Never ship these placeholder values unmodified.** Set `--hue` and tint your neutrals to match the brief's palette recipe, then run Section 5 `contrast.mjs` before finalizing.

```css
:root {
  color-scheme: light dark;
  --hue: 220; /* Replace per brief; never reuse blindly */

  /* Spacing */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px; --space-8: 32px; --space-10: 48px;
  --space-12: 64px; --space-14: 96px; --space-15: 128px; --space-16: 160px;

  /* Radius */
  --radius-xs: 4px; --radius-sm: 8px; --radius-md: 12px; --radius-lg: 16px;
  --radius-xl: 20px; --radius-2xl: 24px; --radius-full: 9999px;

  /* Typography */
  --font-sans: ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif;
  --font-display: ui-serif, Georgia, 'Times New Roman', serif;
  --font-mono: ui-monospace, 'SFMono-Regular', Menlo, monospace;
  --text-xs: .75rem; --text-sm: .875rem; --text-base: 1rem; --text-lg: 1.25rem;
  --text-xl: 1.5625rem; --text-2xl: 1.9375rem; --text-3xl: 2.4375rem;
  --text-4xl: 3.0625rem; --text-5xl: 3.8125rem; --text-6xl: 4.75rem;
  --text-display: clamp(2.5rem, 1.5rem + 4vw, 4.75rem);
  --leading-tight: 1.1; --leading-snug: 1.2; --leading-normal: 1.5; --leading-relaxed: 1.65;
  --tracking-tight: -0.02em; --tracking-normal: 0; --tracking-wide: 0.02em;

  /* Light color tokens (tint neutrals toward brief hue) */
  --bg-base: oklch(0.985 0.004 var(--hue));
  --bg-surface: oklch(1 0 0);
  --bg-surface-hover: oklch(0.97 0.005 var(--hue));
  --bg-subtle: oklch(0.955 0.008 var(--hue));
  --text-primary: oklch(0.16 0.01 var(--hue));
  --text-secondary: oklch(0.42 0.01 var(--hue));
  --text-tertiary: oklch(0.50 0.01 var(--hue));
  --border-default: oklch(0.90 0.008 var(--hue));
  --border-control: oklch(0.58 0.01 var(--hue));
  --accent: oklch(0.52 0.18 var(--hue));
  --accent-hover: oklch(0.47 0.18 var(--hue));
  --accent-active: oklch(0.42 0.18 var(--hue));
  --accent-subtle: oklch(0.94 0.04 var(--hue));
  --accent-text: oklch(0.46 0.18 var(--hue));
  --on-accent: oklch(1 0 0);

  /* Semantic tokens: fills vs readable text */
  --success: oklch(0.65 0.15 145); --warning: oklch(0.80 0.14 85);
  --danger: oklch(0.60 0.20 25);   --info: oklch(0.65 0.15 230);
  --success-fg: oklch(0.46 0.15 145); --warning-fg: oklch(0.46 0.14 85);
  --danger-fg: oklch(0.48 0.20 25);   --info-fg: oklch(0.46 0.15 230);

  /* Shadows */
  --shadow-xs: 0 1px 2px oklch(0 0 0 / 0.06);
  --shadow-sm: 0 1px 3px oklch(0 0 0 / 0.08), 0 1px 2px -1px oklch(0 0 0 / 0.08);
  --shadow-md: 0 4px 6px -1px oklch(0 0 0 / 0.1), 0 2px 4px -2px oklch(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px oklch(0 0 0 / 0.1), 0 4px 6px -4px oklch(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px oklch(0 0 0 / 0.1), 0 8px 10px -6px oklch(0 0 0 / 0.1);

  /* Motion */
  --duration-micro: 150ms; --duration-fast: 200ms; --duration-base: 250ms;
  --duration-moderate: 350ms; --duration-slow: 500ms;
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in: cubic-bezier(0.4, 0, 1, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);

  /* Z-index */
  --z-base: 0; --z-dropdown: 10; --z-sticky: 20; --z-overlay: 30;
  --z-modal: 40; --z-popover: 50; --z-toast: 60; --z-tooltip: 70;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-base: oklch(0.15 0.008 var(--hue));
    --bg-surface: oklch(0.19 0.008 var(--hue));
    --bg-surface-hover: oklch(0.23 0.01 var(--hue));
    --bg-subtle: oklch(0.22 0.01 var(--hue));
    --text-primary: oklch(0.96 0.005 var(--hue));
    --text-secondary: oklch(0.76 0.008 var(--hue));
    --text-tertiary: oklch(0.68 0.008 var(--hue));
    --border-default: oklch(0.28 0.008 var(--hue));
    --border-control: oklch(0.56 0.008 var(--hue));
    --accent: oklch(0.72 0.14 var(--hue));
    --accent-hover: oklch(0.76 0.14 var(--hue));
    --accent-active: oklch(0.80 0.14 var(--hue));
    --accent-subtle: oklch(0.26 0.05 var(--hue));
    --accent-text: oklch(0.74 0.14 var(--hue));
    --on-accent: oklch(0.15 0 0);
    --success: oklch(0.72 0.12 145); --warning: oklch(0.82 0.12 85);
    --danger: oklch(0.68 0.17 25);   --info: oklch(0.72 0.12 230);
    --success-fg: oklch(0.78 0.12 145); --warning-fg: oklch(0.80 0.12 85);
    --danger-fg: oklch(0.76 0.17 25);   --info-fg: oklch(0.78 0.12 230);

    --shadow-xs: 0 1px 2px oklch(0 0 0 / 0.4);
    --shadow-sm: 0 1px 3px oklch(0 0 0 / 0.5), 0 1px 2px -1px oklch(0 0 0 / 0.5);
    --shadow-md: 0 4px 6px -1px oklch(0 0 0 / 0.5), 0 2px 4px -2px oklch(0 0 0 / 0.5);
    --shadow-lg: 0 10px 15px -3px oklch(0 0 0 / 0.55), 0 4px 6px -4px oklch(0 0 0 / 0.55);
    --shadow-xl: 0 20px 25px -5px oklch(0 0 0 / 0.6), 0 8px 10px -6px oklch(0 0 0 / 0.6);
  }
}

:where(a, button, input, select, textarea, summary, [tabindex]):focus-visible {
  outline: 2px solid var(--accent-text);
  outline-offset: 2px;
}
html { scroll-padding-block-start: var(--space-14); }

.skip-link {
  position: absolute; inset-block-start: -100%; inset-inline-start: var(--space-4);
  z-index: var(--z-tooltip); padding: var(--space-3) var(--space-4);
  background: var(--bg-surface); color: var(--text-primary);
  border: 2px solid var(--accent-text); border-radius: var(--radius-md);
  text-decoration: none; font-weight: 600;
}
.skip-link:focus { inset-block-start: var(--space-4); }

.btn-primary {
  display: inline-flex; align-items: center; justify-content: center; gap: var(--space-2);
  min-block-size: 44px; padding-inline: var(--space-6);
  background: var(--accent); color: var(--on-accent);
  border: 1px solid transparent; border-radius: var(--radius-md);
  font: 500 var(--text-base)/1 var(--font-sans);
  cursor: pointer; text-decoration: none;
  transition: background-color var(--duration-micro) var(--ease-out),
              transform var(--duration-micro) var(--ease-out),
              box-shadow var(--duration-micro) var(--ease-out);
}
@media (hover: hover) {
  .btn-primary:hover:not(:is(:disabled, [aria-disabled="true"], [aria-busy="true"])) {
    background: var(--accent-hover); transform: translateY(-1px); box-shadow: var(--shadow-md);
  }
}
.btn-primary:active:not(:is(:disabled, [aria-disabled="true"], [aria-busy="true"])) {
  transform: scale(0.98); background: var(--accent-active);
}
.btn-primary:is(:disabled, [aria-disabled="true"]) { opacity: .5; cursor: not-allowed; }
.btn-primary[aria-busy="true"] { cursor: progress; }
.btn-primary[aria-busy="true"]::before {
  content: ""; inline-size: 1em; block-size: 1em; border-radius: 50%;
  border: 2px solid currentColor; border-inline-end-color: transparent;
  animation: spin 700ms linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

@media (forced-colors: active) {
  .btn-primary { border-color: ButtonText; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important; animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important; scroll-behavior: auto !important;
  }
}
```

### 4.3 Liquid Glass Navigation Templates : Top, Bottom, Side

Pick the layout template matching the brief: **Top** for most sites, **Bottom dock** for mobile-first/app-like/portfolio flows, **Side rail** for editorial/documentation/desktop-heavy surfaces.

All three share one core behavior:
- At the top of the page (`data-scrolled="false"`), the rounded glass surface is invisible (`opacity: 0` on `::before`) while brand, links, and actions remain crisp and readable over the hero.
- On scroll, the rounded Liquid Glass surface fades in smoothly (`opacity: 1` only, zero resize, zero layout reflow).
- Without JS, `data-scrolled` is never set to `"false"`, so the glass surface stays visible by default.

**Shared Base CSS (include once alongside chosen template) :**

```css
[data-nav-sentinel] { position: absolute; inset-block-start: 0; inset-inline-start: 0;
  block-size: 48px; inline-size: 1px; pointer-events: none; }

.site-header { --nav-fg: var(--text-primary);
  --lg-tint: 68%; /* Raise until worst-case backdrop contrast passes s.5 */
  --lg-rim: oklch(1 0 0 / 0.75); --lg-rim-soft: oklch(1 0 0 / 0.25);
  position: fixed; z-index: var(--z-sticky); pointer-events: none; }
@media (prefers-color-scheme: dark) {
  .site-header { --lg-rim: oklch(1 0 0 / 0.28); --lg-rim-soft: oklch(1 0 0 / 0.08); }
}
.site-header[data-hero="dark"][data-scrolled="false"] { --nav-fg: oklch(0.97 0 0); }

:is(.nav, .dock, .rail) { position: relative; isolation: isolate; pointer-events: auto;
  color: var(--nav-fg); border-radius: var(--radius-full); }
:is(.nav, .dock, .rail)::before {
  content: ""; position: absolute; inset: 0; z-index: -1; border-radius: inherit;
  background: color-mix(in oklch, var(--bg-surface) var(--lg-tint), transparent);
  border: 1px solid color-mix(in oklch, var(--lg-rim) 60%, transparent);
  box-shadow:
    inset 0 1px 0 var(--lg-rim),
    inset 0 -1px 0 var(--lg-rim-soft),
    inset 0 0 18px var(--lg-rim-soft),
    0 10px 30px oklch(0 0 0 / 0.14);
  -webkit-backdrop-filter: blur(14px) saturate(1.6);
          backdrop-filter: var(--lg-backdrop, blur(14px) saturate(1.6));
  opacity: 1; transition: opacity var(--duration-moderate) var(--ease-out);
}
.site-header[data-scrolled="false"] :is(.nav, .dock, .rail)::before { opacity: 0; }

.nav-brand { display: inline-flex; align-items: center; min-block-size: 44px;
  font: 600 1.25rem/1 var(--font-display); color: inherit; text-decoration: none; }
.nav-link { display: inline-flex; align-items: center; gap: var(--space-2); min-block-size: 44px;
  padding-inline: var(--space-4); border-radius: var(--radius-full);
  color: inherit; text-decoration: none; }
@media (hover: hover) { .nav-link:hover { background: color-mix(in oklch, currentColor 12%, transparent); } }
.nav-link[aria-current="page"] { text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: .35em; }
.site-header :where(a, button):focus-visible { outline-color: currentColor; }
.site-header .btn-primary:focus-visible { outline-color: var(--nav-fg); }

@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  :is(.nav, .dock, .rail)::before { background: var(--bg-surface); }
}
@media (prefers-reduced-transparency: reduce) {
  :is(.nav, .dock, .rail)::before { background: var(--bg-surface); -webkit-backdrop-filter: none; backdrop-filter: none; }
}
@media (forced-colors: active) {
  .site-header { --nav-fg: CanvasText; }
  :is(.nav, .dock, .rail)::before { background: Canvas; border-color: CanvasText; box-shadow: none;
    -webkit-backdrop-filter: none; backdrop-filter: none; }
}
@media (prefers-reduced-motion: reduce) {
  :is(.nav, .dock, .rail)::before { transition-duration: 0.01ms; }
}
```

**Shared Liquid Glass JS :**

```js
const header = document.querySelector('.site-header');
const sentinel = document.querySelector('[data-nav-sentinel]');
if (header && sentinel) {
  header.dataset.scrolled = 'false';
  new IntersectionObserver(([entry]) => {
    header.dataset.scrolled = String(!entry.isIntersecting);
  }).observe(sentinel);
}

const lgSupported = !!navigator.userAgentData?.brands?.some((b) => b.brand === 'Chromium')
  && !matchMedia('(prefers-reduced-transparency: reduce)').matches
  && !matchMedia('(forced-colors: active)').matches;

function liquidGlass(el, { bezel = 18, strength = 1, scale = 34, blur = 2 } = {}) {
  const id = 'lg-' + Math.random().toString(36).slice(2, 8);
  const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
  svg.setAttribute('aria-hidden', 'true');
  svg.setAttribute('focusable', 'false');
  svg.style.cssText = 'position:absolute;inline-size:0;block-size:0;overflow:hidden';
  svg.innerHTML = `<filter id="${id}" x="0" y="0" width="100%" height="100%" color-interpolation-filters="sRGB">
    <feImage preserveAspectRatio="none" result="map"/>
    <feDisplacementMap in="SourceGraphic" in2="map" scale="${scale}" xChannelSelector="R" yChannelSelector="G"/>
  </filter>`;
  document.body.append(svg);
  const image = svg.querySelector('feImage');

  const draw = () => {
    const w = Math.round(el.offsetWidth), h = Math.round(el.offsetHeight);
    if (!w || !h) return;
    const rad = Math.min(parseFloat(getComputedStyle(el).borderTopLeftRadius) || h / 2, h / 2, w / 2);
    const b = Math.min(bezel, rad);
    const canvas = document.createElement('canvas');
    canvas.width = w; canvas.height = h;
    const ctx = canvas.getContext('2d');
    const img = ctx.createImageData(w, h), d = img.data;
    for (let y = 0; y < h; y++) {
      for (let x = 0; x < w; x++) {
        const px = x + 0.5 - w / 2, py = y + 0.5 - h / 2;
        const qx = Math.abs(px) - (w / 2 - rad), qy = Math.abs(py) - (h / 2 - rad);
        const sd = Math.hypot(Math.max(qx, 0), Math.max(qy, 0)) + Math.min(Math.max(qx, qy), 0) - rad;
        const depth = -sd;
        let dx = 0, dy = 0;
        if (depth < b) {
          let nx, ny;
          if (qx > 0 || qy > 0) {
            nx = Math.sign(px) * Math.max(qx, 0); ny = Math.sign(py) * Math.max(qy, 0);
            const l = Math.hypot(nx, ny) || 1; nx /= l; ny /= l;
          } else if (qx > qy) { nx = Math.sign(px); ny = 0; } else { nx = 0; ny = Math.sign(py); }
          const t = 1 - Math.max(depth, 0) / b;
          const m = t * t * strength;
          dx = -nx * m; dy = -ny * m;
        }
        const i = (y * w + x) * 4;
        d[i] = 128 + dx * 127; d[i + 1] = 128 + dy * 127; d[i + 2] = 128; d[i + 3] = 255;
      }
    }
    ctx.putImageData(img, 0, 0);
    image.setAttribute('href', canvas.toDataURL());
    el.style.setProperty('--lg-backdrop', `url(#${id}) blur(${blur}px) saturate(1.6) brightness(1.04)`);
  };
  let queued = false;
  new ResizeObserver(() => {
    if (queued) return;
    queued = true;
    requestAnimationFrame(() => { queued = false; draw(); });
  }).observe(el);
}
if (lgSupported) document.querySelectorAll('.nav, .dock, .rail').forEach((el) => liquidGlass(el));

// Top template mobile disclosure
if (header) {
  const toggle = header.querySelector('.nav__toggle');
  const menu = header.querySelector('#nav-menu');
  if (toggle && menu) {
    const setMenu = (open) => { toggle.setAttribute('aria-expanded', String(open)); menu.hidden = !open; };
    toggle.addEventListener('click', () => setMenu(menu.hidden));
    header.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !menu.hidden) { setMenu(false); toggle.focus(); }
    });
    menu.addEventListener('click', (e) => { if (e.target.closest('a')) setMenu(false); });
  }
}
```

#### Template A : Top (Floating Rounded Pill)

Replace placeholder brand/links with real brief content.

```html
<div data-nav-sentinel aria-hidden="true"></div>
<header class="site-header site-header--top" data-hero="light">
  <nav class="nav" aria-label="Main">
    <a class="nav-brand" href="/">Brand</a>
    <ul class="nav__links">
      <li><a class="nav-link" href="#work" aria-current="page">Work</a></li>
      <li><a class="nav-link" href="#journal">Journal</a></li>
    </ul>
    <a class="btn-primary nav__cta" href="#contact">Book visit</a>
    <button class="nav__toggle" type="button" aria-expanded="false" aria-controls="nav-menu">Menu</button>
  </nav>
  <div class="nav__menu" id="nav-menu" hidden>
    <ul>
      <li><a href="#work">Work</a></li>
      <li><a href="#journal">Journal</a></li>
      <li><a href="#contact">Book visit</a></li>
    </ul>
  </div>
</header>
```

```css
.site-header--top { inset-inline: 0; inset-block-start: var(--space-4);
  display: flex; flex-direction: column; align-items: center; gap: var(--space-2);
  padding-inline: var(--space-4); }
.nav { display: flex; align-items: center; gap: var(--space-4);
  inline-size: min(100%, 64rem); padding: var(--space-2) var(--space-3) var(--space-2) var(--space-5); }
.nav__links { display: flex; gap: var(--space-1); margin: 0 0 0 auto; padding: 0; list-style: none; }
.nav__cta { border-radius: var(--radius-full); }
.nav__toggle { display: none; margin-inline-start: auto; min-block-size: 44px; min-inline-size: 44px;
  padding-inline: var(--space-4); border: 1px solid var(--border-control); border-radius: var(--radius-full);
  background: var(--bg-surface); color: var(--text-primary); font: inherit; cursor: pointer; }
.nav__menu { pointer-events: auto; inline-size: min(100%, 46rem); padding: var(--space-4);
  border-radius: var(--radius-2xl); background: var(--bg-surface); color: var(--text-primary);
  border: 1px solid var(--border-default); box-shadow: var(--shadow-lg); }
.nav__menu ul { margin: 0; padding: 0; list-style: none; display: grid; gap: var(--space-1); }
.nav__menu a { display: flex; align-items: center; min-block-size: 48px; padding-inline: var(--space-4);
  border-radius: var(--radius-lg); color: inherit; text-decoration: none; }
@media (max-width: 47.99em) {
  .nav__links, .nav__cta { display: none; }
  .nav__toggle { display: inline-flex; align-items: center; }
}
```

#### Template B : Bottom Dock (Mobile-First, App-Like)

Every item requires a visible icon + label (<= 5 items). Reserve bottom space so content is never covered.

```html
<div data-nav-sentinel aria-hidden="true"></div>
<header class="site-header site-header--bottom" data-hero="light">
  <nav class="dock" aria-label="Main">
    <a class="nav-link" href="#overview" aria-current="page"><svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"></svg><span>Overview</span></a>
    <a class="nav-link" href="#catalog"><svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"></svg><span>Catalog</span></a>
    <a class="nav-link" href="#visit"><svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"></svg><span>Visit</span></a>
  </nav>
</header>
```

```css
.site-header--bottom { inset-inline: 0; inset-block-end: max(var(--space-4), env(safe-area-inset-bottom));
  display: flex; justify-content: center; padding-inline: var(--space-3); }
.dock { display: flex; gap: var(--space-1); padding: var(--space-1); max-inline-size: 100%; }
.dock .nav-link { flex-direction: column; gap: 2px; min-inline-size: 64px; padding-block: var(--space-2);
  font-size: var(--text-xs); }
@media (min-width: 40em) { .dock .nav-link { flex-direction: row; gap: var(--space-2); font-size: var(--text-sm); } }
body { padding-block-end: 6rem; }
html { scroll-padding-block-end: 6rem; }
```

#### Template C : Side Rail (Editorial, Docs, Desktop-Heavy)

Vertical rounded bar on inline-start edge; collapses into a bottom pill bar below `64em`. Offset `main` on desktop so content never sits beneath the rail.

```html
<div data-nav-sentinel aria-hidden="true"></div>
<header class="site-header site-header--side" data-hero="light">
  <nav class="rail" aria-label="Main">
    <a class="nav-brand" href="/">Brand</a>
    <ul class="rail__links">
      <li><a class="nav-link" href="#chapters" aria-current="page">Chapters</a></li>
      <li><a class="nav-link" href="#archive">Archive</a></li>
    </ul>
    <a class="btn-primary" href="#subscribe">Subscribe</a>
  </nav>
</header>
```

```css
.site-header--side { inset-inline-start: var(--space-4); inset-block-start: 50%; transform: translateY(-50%); }
.rail { display: flex; flex-direction: column; gap: var(--space-3); inline-size: max-content; max-inline-size: 12rem;
  max-block-size: calc(100dvh - var(--space-8)); overflow-y: auto;
  padding: var(--space-4) var(--space-3); border-radius: var(--radius-2xl); }
.rail__links { display: grid; gap: var(--space-1); margin: 0; padding: 0; list-style: none; }
@media (min-width: 64em) { main { padding-inline-start: 14rem; } }
@media (max-width: 63.99em) {
  .site-header--side { inset: auto var(--space-3) max(var(--space-3), env(safe-area-inset-bottom)); transform: none; }
  .rail { flex-direction: row; justify-content: center; inline-size: auto; max-inline-size: none;
    padding: var(--space-1); border-radius: var(--radius-full); overflow: visible; }
  .rail .nav-brand, .rail .btn-primary { display: none; }
  .rail__links { display: flex; }
  body { padding-block-end: 6rem; }
  html { scroll-padding-block-end: 6rem; }
}
```

**Navigation Verification Checks (run at M6 & M7) :**
1. Top state: surface invisible, text passes worst-case hero contrast (`data-hero="dark"` if over dark imagery + scrim inside hero if photo is busy).
2. Scrolled state: surface visible, text passes contrast at `--lg-tint` against worst-case backdrops (white, black, peak accent).
3. No-JS: glass surface stays visible by default.
4. Non-Chromium: blur glass renders intentionally without looking broken.
5. `prefers-reduced-transparency` and `forced-colors`: solid surface fallback confirmed.
6. Shape stays rounded in every state; `scroll-padding` >= nav size + offset; max 2 Liquid Glass surfaces on page.

---

## 5. OKLCH Contrast Script (`contrast.mjs`)

Compute all color pairs in sRGB before WCAG luminance. Results within `0.2` of threshold (`4.5` text, `3.0` large text / UI borders) count as FAIL. Include top-state nav over hero, scrolled-state nav over worst-case glass tint, and text over photos.

```js
const oklchToRgb = (L, C, hDeg) => {
  const h = (hDeg * Math.PI) / 180, a = C * Math.cos(h), b = C * Math.sin(h);
  const l = (L + 0.3963377774 * a + 0.2158037573 * b) ** 3;
  const m = (L - 0.1055613458 * a - 0.0638541728 * b) ** 3;
  const s = (L - 0.0894841775 * a - 1.291485548 * b) ** 3;
  const lin = [
    4.0767416621 * l - 3.3077115913 * m + 0.2309699292 * s,
    -1.2684380046 * l + 2.6097574011 * m - 0.3413193965 * s,
    -0.0041960863 * l - 0.7034186147 * m + 1.707614701 * s,
  ];
  return lin.map((v) => {
    v = Math.min(1, Math.max(0, v));
    return Math.round(255 * (v <= 0.0031308 ? 12.92 * v : 1.055 * v ** (1 / 2.4) - 0.055));
  });
};
const relL = (rgb) => {
  const [R, G, B] = rgb.map((v) => { v /= 255; return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; });
  return 0.2126 * R + 0.7152 * G + 0.0722 * B;
};
const ratio = (a, b) => { const [x, y] = [relL(a), relL(b)].sort((p, q) => q - p); return (x + 0.05) / (y + 0.05); };

const H = 220; // Sync with --hue
const pairs = [
  ["text-tertiary on bg-subtle (light)", [0.50, 0.01, H], [0.955, 0.008, H], 4.5],
  ["on-accent on accent (light)", [1, 0, 0], [0.52, 0.18, H], 4.5],
  ["accent-text on bg-subtle (light)", [0.46, 0.18, H], [0.955, 0.008, H], 4.5],
  ["border-control on bg-surface (light)", [0.58, 0.01, H], [1, 0, 0], 3],
  ["text-tertiary on bg-subtle (dark)", [0.68, 0.008, H], [0.22, 0.01, H], 4.5],
  ["on-accent on accent (dark)", [0.15, 0, 0], [0.72, 0.14, H], 4.5],
  ["border-control on bg-surface (dark)", [0.56, 0.008, H], [0.19, 0.008, H], 3],
];
for (const [name, fg, bg, min] of pairs) {
  const f = oklchToRgb(...fg), b = oklchToRgb(...bg), r = ratio(f, b);
  console.log(`${r >= min + 0.2 ? "PASS" : "FAIL"}  ${name}: (${f}) vs (${b}) -> ${r.toFixed(2)}:1 (min ${min})`);
}
```

---

## 6. Final Checklist & Report Format

### 6.1 Pre-Delivery Checklist
- [ ] M0 Router decisions honored throughout; zero mid-pass router drift.
- [ ] Every creative choice (palette, typography, layout, nav, motion, occasional 3D) fits the brief and is justified in M3.
- [ ] Zero futuristic tropes, zero blinking/flashing elements, zero long dashes (`—`) in titles/headings, non-repetitive palette (not beige-by-default).
- [ ] Clean Output verified: zero lorem, TODOs, console logs, swatches, section eyebrows without real info, or AI design commentary in deliverables.
- [ ] Worst-case OKLCH contrast verified across light/dark schemes and Liquid Glass states.
- [ ] Fallbacks verified: no-JS, `prefers-reduced-transparency`, `forced-colors`, `prefers-reduced-motion`, non-Chromium blur glass, and flat 2D fallback for any 3D.
- [ ] Site management verified: semantic landmarks, ordered headings, metadata, edge states, 320 / 768 / 1440 / 2560px responsiveness.
- [ ] Regression replayed, M7 Counter-Audit confirmed 10/10.

### 6.2 Concise Chat Report (after M8 confirmation)
1. **Built :** One-line summary of the deliverable.
2. **Score & Passes :** `10/10` per-criterion breakdown, pass count, M7 Counter-Audit verdict (`Confirmed`), active M0 mode/depth/budget.
3. **Checks Run & Not Run :** Concrete checks + contrast ratios vs unexecuted runtime checks stated plainly.
4. **FireBall Output Contract :** Validated complete code, detected risks, unresolved constraints.
