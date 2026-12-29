---
name: antislop-combination
description: "Combined anti-slop design skill for unslopping, reviewing and building web UIs, especially dashboards and admin panels. Use when a UI looks AI-generated, vibecoded, generic, cluttered or inconsistent; when asked to unslop, de-slop, clean up, polish, audit, critique or QA a page, screen, dashboard or app; or when building a dashboard or data-heavy surface that must feel deliberately designed. Merges antislop, unslopping-ui-ux, dashboard-design, no-slop-ui and Impeccable practices. Not for backend-only, data-pipeline or test-only work."
license: MIT
metadata:
  version: 1.0.0
---

# Antislop Combination

One merged design skill for making AI-looking interfaces read as designed by a person. Built for web UI, tuned for dashboards and admin panels.

It combines five open-source practices into one workflow:

- **antislop** (miqdadbadjuber): the purpose filter, hard rules, liveliness dials and Delivery Gate.
- **unslop** (rey-molina): the delete-first 66-rule cleanup playbook with `scan.py` and `measure-layout.js`.
- **dashboard-design** (abdiraimov-otabek): one-question dashboards, components, tokens, data perception, playbooks, layouts and screenshot QA.
- **no-slop-ui** (LeoStehlik): restrained operational UI defaults and the PASS / REVISE / ESCALATE review checklist.
- **Impeccable** (pbakaus): the design-director modes, cognitive-load review, 10-heuristic critique scoring and P0 to P3 severity.

**This is a filter, not a house style.** The brief and the product's own design system outrank every default in this skill. Removing slop is only half the job: a clean but sterile screen also fails. Direction and identity must be added, not assumed.

## When to use it

Use for any visible interface work: dashboards, admin panels, analytics pages, settings, forms, tables, onboarding, empty states, marketing pages when asked.

Do not activate for backend-only, data-pipeline, infrastructure or test-only tasks. Do not use it to override product requirements, accessibility, security, localization or data correctness; if a default here conflicts with one of those, keep the requirement and explain the tradeoff.

## First moves, every time

1. **Classify the request**: REVIEW, UNSLOP or BUILD (see Modes below). If the user mixes them, default to the read-only stage first only when they asked for a review or audit; otherwise do the cleanup they asked for.
2. **Find the direction before changing anything**: existing tokens, `DESIGN.md`, `PRODUCT.md`, an adjacent screen, the component library, the brief. Reuse what exists before inventing.
3. **State the design read** in one line (required for BUILD and full redesigns; useful for UNSLOP):
   `Reading this as: <surface kind> for <audience>, in <visual language>, dial ENERGY x / RHYTHM y / MOTION z.`
   Dashboards and admin tools are **Operate** surfaces: the default is `ENERGY 1 / RHYTHM 1 / MOTION 1` unless the product's own system says otherwise.
4. **Load only the references the task needs** (table below). Do not read everything up front.
5. **Ask at most one decisive question** when a fork would change the work. Resolve everything else from the brief, code and evidence.

## Modes

| Mode | User sounds like | You do | Read first |
|---|---|---|---|
| **REVIEW** | "critique this", "audit my dashboard", "is this good?", "what's wrong with this UI?" | Read-only diagnosis. No file edits, no installs, no scaffolding. Report findings with evidence. Switch to UNSLOP only after the user approves fixes. | `references/critique-audit.md`, `references/verification.md` (plus domain refs) |
| **UNSLOP** | "unslop this", "clean this up", "it looks vibe-coded", "fix the spacing" | Bounded cleanup of an existing interface. Keep brand, colors, fonts, framework and working behavior. Delete first, then align. | `references/unslop-playbook.md`, `references/slop-catalog.md`; domain refs |
| **BUILD** | "build a dashboard for X", "redesign this screen" | New screen or full redesign. Name the question, set direction and tokens, build components and states, run QA. | `references/design-direction.md`, `references/dashboard.md`, `references/dataviz.md`, `references/states-accessibility.md`, `references/verification.md` |

### REVIEW protocol

- Open the real screen if possible (screenshots or browser) and read the relevant source. Reading code alone is not seeing the screen.
- Lead with the **verdict** (one line, plain), then **what works** (2 to 4 specifics), then **issues ranked by harm**: honesty (wrong, misleading or unsupported data) -> salience (does the eye land on the answer or the problem?) -> hierarchy -> text -> component smells -> polish. Each issue names the element, what the reader experiences and the fix.
- For a full critique, use the 10-heuristic score card (0 to 4 each) and P0 to P3 severity from `references/critique-audit.md`. Carry concrete evidence, never "consider improving".
- End with what was **not tested** and the smallest next step. Do not end with a wall of generic suggestions.

### UNSLOP loop (default for existing UI)

Keep the incumbent identity. This is a cleanup, not a redesign. If the project's style guide conflicts with a rule, say so and ask instead of silently overriding the brand.

1. **See it.** Run the app. Open the real screens at 1440 px and 390 px (also 3440 px if wide layouts exist) with realistic data: long names, many rows, negative numbers, a failed item, an empty account, both themes. Thin demo data hides most problems.
2. **Scan the code.** `python3 scripts/scan.py <folder>` lists decoration and counts radii, gaps and text sizes. Findings are hints, not verdicts.
3. **Measure the screen.** Run `scripts/measure-layout.js` in the browser console or through a browser tool. It reports gaps, card radii, title/card alignment, uneven card bottoms, text-size count and horizontal overflow. Trust the numbers over your eye.
4. **Delete decoration first** (unslop rules 1 to 10 and 47 to 49; slop catalog). A prettier badge is still a badge nobody needs.
5. **Align to one system** (rules 11 to 18 and 53 to 55): one gutter, one card inset, one left edge, matching radii and type scale, one accent. Put the values in tokens so other screens inherit them.
6. **Make data honest and readable** (rules 19 to 24, 66; `references/dashboard.md`, `references/dataviz.md` for dashboards): real values, correct comparison, one axis, aligned numbers, consistent formats, action in the label.
7. **Cover states, forms and access** (rules 35 to 46, 50 to 52, 59 to 62; `references/states-accessibility.md`): empty, loading, error, stale; visible labels; keyboard and focus; contrast; 44 px targets; mobile reflow.
8. **Refine interaction last** (rules 25 to 34, 56 to 58; `references/dashboard.md` motion): only motion that answers a question. Controls stay within 100 to 300 ms (`references/states-accessibility.md`); dashboard data transitions follow `references/dashboard.md`. Never block input; respect `prefers-reduced-motion`. No entrance animations or count-ups on operational screens by default.
9. **Re-critique, verify, report.** Look at your own result with `references/critique-audit.md`, delete once more if needed, rerun scanner and measurer, click through main flows with mouse and keyboard, check the phone width and each theme, run the project's tests. Report what changed per screen, what you noticed but did not change, and the Delivery Gate result.

If a rule is broken by the product's design system on purpose, name the conflict and keep the product's choice. Never redesign the brand while claiming to clean it up.

### BUILD protocol

For a new screen, a full redesign or a multi-screen flow, read `references/design-direction.md` and follow its Design Read first. Then:

1. **Name the question** (dashboards): one question per screen, the 3 to 6 numbers that answer it, problem rules as numbers, and the action for each problem. Use `references/dashboard.md` playbooks.
2. **Choose a form for each number** before choosing a component (`references/dataviz.md`, encoding ladder).
3. **Pick a layout and hierarchy.** For dashboards, propose two named layouts with one line each and let the user choose. For smaller work, pick the simplest layout that serves the task.
4. **Set tokens before components** (colors light and dark, radius scale, spacing scale, type scale, shadows). Use existing tokens first.
5. **Build with the product's stack and patterns.** Reuse components before writing new ones. No external script patching source or CSS; implement in source.
6. **Design every state**: loading, stale, error, empty, tiny data, sample data, plus focus, disabled, hover, selected.
7. **Critique and QA**: self-critique, then the QA pass in `references/verification.md` (known totals, words audit, salience test, screenshots at three widths, perception and keyboard checks). Fix, rerun, then deliver.

## The design read and liveliness dials

Removing slop leaves a void unless direction fills it. Set three dials explicitly before building, derive them from the brief or `DESIGN.md`, and hold them to the last section:

| Dial | 1 (Calm) | 2 (Balanced) | 3 (Bold) | Answers |
|---|---|---|---|---|
| **ENERGY** | Linear, GOV.UK | Stripe, Vercel | Agency portfolio | How hard does the design say hello? |
| **RHYTHM** | Uniform grid | Consistent with a few breaks | Asymmetric compositions | How much do sections vary? |
| **MOTION** | Hover and state changes only | Transitions, reveal on scroll | Choreography | How much motion, and why? |

- If the brief expresses energy and mood, infer the dials and proceed.
- If direction is ambiguous, ask exactly one decisive question (for example: "Closer to Linear-clean or experimental?").
- If there is no direction and nobody can be asked, label the output **"draft without direction"**, set **ENERGY 1 / RHYTHM 1 / MOTION 1**, and do not present it as a finished deliverable.
- If the owner's direction explicitly asks for a named slop pattern, do not silently follow it and do not silently override it: name the element, name the rule, ask, and record the answer.

Liveliness levers (all required in some form): one clear focal point per screen, deliberate hierarchical contrast, whitespace used as structure, exactly one deliberate accent or gesture, and one identity motif (a repeated pattern, gesture or typographic voice specific to this product). Full detail in `references/design-direction.md`.

## Delivery Gate (mandatory before claiming done)

Run this before delivering. Output a PASS/FAIL report with concrete evidence (command output, click-through list, screenshot measurements). If any applicable item fails, fix it, rerun the gate, and only then deliver. Never ship a report that contains a FAIL. If something cannot be tested in this environment (static mockup, no browser), say so plainly and verify by code inspection instead of claiming it ran.

**Full report** (one line per applicable item) is required for a new page, new screen, app shell, full redesign or full audit. **Scoped report** (only the rules the edit touches, plus one line for untouched blocks) is allowed for a bounded edit such as one component.

Absolute checks (all must pass):

- [ ] **Honest content**: every number, metric, delta, testimonial, avatar, event, name and claim is real or visibly labelled as placeholder/sample (`[REAL DATA]`, SAMPLE banner, "Coming soon"). No invented metrics, fake customers, fabricated security or performance claims, no dead nav links.
- [ ] **Every control works**: buttons, links, menus, tabs, filters, forms, toggles do what they promise. No placebo toasts. Every interactive element was exercised, or the report states which could not be.
- [ ] **States exist**: every data view has empty, loading and error states that say why and what next; empty data is never shown as an all-clear; stale data stays visible and dimmed during refresh; errors are not repeated in every card.
- [ ] **Accessible**: AA contrast (4.5:1 text, 3:1 large text and UI/data marks), color is never the only signal, keyboard does everything, focus always visible and returned after dialogs, accessible names and labels, alt text, 44 px touch targets, no zoom blocking, `prefers-reduced-motion` respected, page has `lang`, title, landmarks and one `h1`.
- [ ] **Responsive**: no horizontal overflow at 375 px, a real phone layout (not a squeezed desktop), tables reflow or scroll in an isolated container with a cue, nav reflows, 16 px inputs on mobile.
- [ ] **Themes**: every shipped theme works in light and dark; no broken contrast or clipped text; check forced colors and `prefers-contrast` when relevant.
- [ ] **Product copy**: no em dashes in copy you write, no AI marketing buzzwords, actions name what they do, dates and numbers use one format and the reader's locale.
- [ ] **Design substance**: direction decided (or labelled draft without direction), no unexplained generic slop patterns, liveliness present (focal point, accent, motif), brand and working patterns preserved.
- [ ] **Performance mechanisms**: media has dimensions, hero image is not lazy, no render-blocking third-party script in `<head>`, no unmeasured performance claims.
- [ ] **Source discipline**: changes made in source, not by rewrite scripts; scope respected; existing components/tokens reused; app builds and console is clean (or the report says what failed).

Dashboard additions (read `references/verification.md` for the procedure):

- [ ] **Known totals agree**: KPI tiles, charts, tables, tooltips and deltas match independent expected answers for a fixed fixture.
- [ ] **Words audit**: zero sentences outside tooltips and empty states (or each remaining sentence has a written reason).
- [ ] **Salience test**: blurred or 1-second glance lands first on the screen's answer or its problem, not on decoration or a healthy metric.
- [ ] **Real-data checks**: messy data (zeros, outlier, empty week, longest names) holds; color-blindness emulation, keyboard and screen reader pass for charts and heatmaps.

Full checklist and report template: `references/verification.md`.

## Reporting

**After edits**: what changed per screen (specific, grouped by screen), what you noticed but did not change, verification evidence, and the Delivery Gate result. Mention any untested behavior plainly.

**After a review**: method line, verdict, strengths, ranked findings with IDs and severity, evidence, fixes, score card when applicable, untested items.

Write like a direct senior designer: name exact elements, state user impact, give concrete fixes. No filler, no "seamlessly", no "elevate", no praise padding.

## Reference map

| File | Read when |
|---|---|
| `references/unslop-playbook.md` | UNSLOP: the 66 delete/align/data/states/refine rules, operational UI defaults, dashboard app tells, common mistakes |
| `references/slop-catalog.md` | Any mode: catalog of AI slop patterns, tells and purpose tests |
| `references/design-direction.md` | BUILD, redesign or missing direction: modes, Design Read, dials, identity, brief resolution |
| `references/dashboard.md` | Any dashboard/admin panel: question-first workflow, layouts, tokens, components, playbooks, motion, dashboard smells |
| `references/dataviz.md` | Any chart, KPI, table or data display: encoding ladder, color, axes, chart chooser, misleading-chart traps, chart accessibility |
| `references/states-accessibility.md` | Any UI with data, forms or interaction: states, forms, keyboard, focus, contrast, responsive, motion, semantics |
| `references/copy-and-code.md` | Any UI copy, labels, errors or code comments; source-discipline checks |
| `references/critique-audit.md` | REVIEW or self-critique: cognitive load, Nielsen heuristics scoring, P0 to P3 findings, review checklist, report templates |
| `references/verification.md` | Before delivery: click-through, screenshot protocol, known totals, words audit, salience test, consistency checks, Gate report |
| `scripts/scan.py` | UNSLOP: Python 3 stdlib scan of markup/styles for decoration and scale sprawl; rule numbers refer to `unslop-playbook.md` |
| `scripts/measure-layout.js` | UNSLOP: read-only browser snippet returning `{ problems, details }` for gaps, radii, alignment, text sizes, overflow |

## Scripts

```bash
# Static hints: decoration, scale counts; --strict exits 1 on any hint or over-limit scale
python3 scripts/scan.py <folder> [--strict]
```

```js
// Paste into the browser console on the rendered page, or evaluate with a browser tool.
// Read-only. Returns { problems, details }. An empty problems list means the grid is even.
// (Full source: scripts/measure-layout.js)
```

Neither script is a verdict. They point the eye; the critique and QA decide.

## Attribution and license

This skill is an original synthesis with adapted rules and copied scripts from five open-source projects. License texts and notices ship alongside this file: `THIRD_PARTY_NOTICES.md`, `licenses/` and `LICENSE` (byte-identical copies also live in the repository root). Source projects: `miqdadbadjuber/anti-slop` (MIT), `rey-molina/unslopping-ui-ux` (MIT), `abdiraimov-otabek/dashboard-design-skill` (MIT), `LeoStehlik/no-slop-ui` (MIT), `pbakaus/impeccable` (Apache-2.0). New work in this repository is MIT licensed.
