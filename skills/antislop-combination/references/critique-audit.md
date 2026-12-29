# Critique and Audit

Use for REVIEW mode and for self-critique before delivering edits. A review is **read-only by default**: report findings, do not edit files, install packages or run setup commands unless the user approves specific fixes.

## Method

1. **Resolve the target**: concrete file path or URL. Prefer source path over dev-server URL for reference. Read relevant source and, when possible, open the real screen (browser/screenshots). Reading code is not seeing the screen.
2. **Pick the evidence set**: source review, design review against the real rendered states, deterministic scan (`python3 scripts/scan.py <folder>`), layout measurement (`scripts/measure-layout.js`), browser checks (console, viewport sizes, keyboard). If a step is skipped or fails, say which and why; never call an empty scan clean by default.
3. **Avoid anchoring**: do visual/UX judgment before reading detector output, then combine. Deterministic detectors catch a subset (patterns, not layout, hierarchy or honesty); a clean scan does not mean clean design. If the harness supports subagents, design review and detector evidence may run independently; otherwise declare single-context review.
4. **Compare like with like**: before/after or variant reviews use the same data, ordering, filters, selection, scroll position, viewport and theme. State any deliberate difference and its effect on the task.

## Severity and verdict

**Issue severity**

| Level | Meaning | Action |
|---|---|---|
| **P0 Blocking** | Prevents task completion entirely, or violates a hard-ban (fake data, dead control, inaccessible critical flow, broken layout) | Fix immediately |
| **P1 Major** | Significant difficulty or confusion; user would contact support | Fix before release |
| **P2 Minor** | Annoyance with a workaround | Fix in next pass |
| **P3 Polish** | Nice to fix, no real user impact | Fix if time permits |

Rule of thumb: if a user would contact support about it, it is at least P1.

**Quick review verdict** (for bounded reviews):

- **PASS**: the task works and every applicable check has evidence.
- **REVISE**: a relevant check fails or a critical interaction remains unverified. Name the smallest change or test needed.
- **ESCALATE**: a consequential product decision cannot be resolved from the brief or project. Ask one focused question and preserve existing behavior meanwhile.

## Design-director critique

For a full review, deliver in this order:

1. **Method line**: `Method: design review + evidence` or `Method: single-context review (subagents unavailable)` for harnesses with subagents; do not pretend otherwise.
2. **Design specificity verdict**: does the work feel authored for this product, or category-interchangeable? Would swapping the logo make it fit any product?
3. **Overall impression**: a few sentences, honest, what works and the single biggest opportunity.
4. **What works**: 2 to 4 specific strengths and why they work.
5. **Priority issues**: 3 to 5 highest-impact problems, each with `[ID, P-level] What`, why it matters to the user/business, and a concrete fix.
6. **Heuristic score card** (full critique): the 10 Nielsen heuristics scored 0 to 4, with key issue or `n/a` per row. Mark truly inapplicable heuristics `n/a` with reason; show the applicable maximum (e.g. 32 if two are n/a).
7. **Cognitive load assessment**: failed checklist items below.
8. **Persona red flags**: 1 to 3 realistic personas (or project personas) walked through the primary action; name exact elements that fail them.
9. **All findings table**: every surviving finding, one row each: `ID | P | Rule/Heuristic | Where | What | Fix`. Do not cap or bundle; next runs need to verify each.
10. **Untested or skipped**: what could not be run/verified and why.
11. **Next steps / questions** (only if needed; max 2 to 4 targeted questions with options).

Be direct and specific: name exact elements, state user impact, give concrete fixes. Never soften criticism into "consider exploring"; never invent findings to fill sections.

### Scoring bands (10 heuristics x 0 to 4)

| Total | Percentage | Rating | Meaning |
|---|---|---|---|
| 36 to 40 | 90%+ | Excellent | Minor polish only; ship it |
| 28 to 35 | 70%+ | Good | Address weak areas; solid foundation |
| 20 to 27 | 50%+ | Acceptable | Significant improvements needed before users are happy |
| 12 to 19 | 30%+ | Poor | Major UX overhaul required |
| 0 to 11 | < 30% | Critical | Redesign needed; unusable in current state |

When heuristics are `n/a`, read the band from the percentage (24/32 = 75%, Good). Most real interfaces land between 20 and 32 out of 40; do not hand out 4s for "good enough".

### The ten heuristics (what to check)

| # | Heuristic | Check for | Score 0 to 4 |
|---|---|---|---|
| 1 | Visibility of system status | Loading indicators, action confirmation, progress, current location, inline validation | 0 absent or misleading; 2 partial; 4 timely and clear everywhere |
| 2 | Match system / real world | User language, familiar concepts, logical order, units and formats | Adapt from user's world, not implementation |
| 3 | User control and freedom | Undo, cancel, escape, clear exits, no traps | Recovery paths exist and are obvious |
| 4 | Consistency and standards | Same words/actions/patterns; platform and product conventions | Consistency within and across screens |
| 5 | Error prevention | Constraints, confirmations, good defaults, forgiving input | Prevent > message > fail |
| 6 | Recognition rather than recall | Visible options, context kept, no memory bridge between steps | Minimize memory load |
| 7 | Flexibility and efficiency | Shortcuts for experts, sensible defaults for novices, bulk actions | Power use without bloating novices' paths |
| 8 | Aesthetic and minimalist design | Signal over noise, relevant info only, hierarchy | Remove irrelevant units; visual calm |
| 9 | Error recovery | Error messages say what, why, how to fix; preserve input | Specific, actionable, blame-free |
| 10 | Help and documentation | Inline guidance where needed, no walls of text; empty state guidance | Help at point of need, searchable if docs |

Scoring anchors: **0** absent or actively harmful; **1** major gaps that block or confuse; **2** partially present with clear failures; **3** solid with a few gaps; **4** genuinely excellent. A 4 is a high bar.

## Cognitive load assessment

Three types of load: **intrinsic** (the task's own complexity, manage with steps, defaults, progressive disclosure), **extraneous** (bad design, eliminate ruthlessly), **germane** (learning that builds understanding, support with consistent patterns and feedback).

Checklist (count failures):

- [ ] **Single focus**: primary task is completable without distraction from competing elements.
- [ ] **Chunking**: information presented in digestible groups (about 4 items per group).
- [ ] **Grouping**: related items visually grouped by proximity/border/container.
- [ ] **Visual hierarchy**: immediately clear what matters most.
- [ ] **One thing at a time**: user can focus on one decision before the next.
- [ ] **Minimal choices**: about 4 visible options at any decision point.
- [ ] **Working memory**: user does not need to remember information from a previous screen to act here.
- [ ] **Progressive disclosure**: complexity revealed only when needed.

Scoring: 0 to 1 failures = low (good); 2 to 3 = moderate (address soon); 4+ = high (critical fix). Humans hold about 4 items in working memory at once; 5 to 7 is overload territory, 8+ demands grouping or removing. Common violations: wall of options, memory bridge, hidden navigation, jargon barrier, visual noise floor, inconsistent patterns, multi-task demand, context switch across screens/modals.

## Audit dimensions and evidence

| Dimension | What to inspect | Evidence |
|---|---|---|
| **Honesty and content** | Real numbers/testimonials/claims; placeholders labelled; known totals agree; no filler demo data; copy survives production data | Source + fixture totals + rendered screen |
| **Product fit and hierarchy** | First screen serves the task; adjacent patterns reused; one focal point; page title/action clear | Screenshots, source |
| **States** | Empty, loading, stale, error, tiny data, sample, permission; stable dimensions | Exercise each state |
| **Layout and responsive** | Widths (375, 1440, 3440 as relevant), overflow, grid holes, title/card alignment, phone navigation | Screenshots + `measure-layout.js` + `scrollWidth === innerWidth` |
| **Visual system** | Scales (radius, type, spacing), palette, shadows, borders, consistency across screens | Tokens + measured values |
| **Accessibility** | Contrast, keyboard, focus, labels, zoom, reduced motion, forced colors, chart alternatives | Manual checks, not a single audit score |
| **Copy** | Plain words, labels, actions, errors, formats | Screen + source |
| **Motion/performance** | Motion jobs, reduced motion, media dimensions, console errors, layout shift | Browser + device emulation |

Automated tools (axe, Lighthouse) catch a subset. Never claim WCAG conformance from a score; report exactly what was tested.

## Review checklist (operational UI)

Apply relevant checks; record untested behavior separately.

**Product fit**

- [ ] Design follows existing components and preserves cues that help people use it.
- [ ] Comparisons start from identical data, order, filters, selection, viewport and theme.
- [ ] First screen is the actual product experience, not a marketing hero (unless landing page).
- [ ] Layout serves scan/compare/edit/decide/navigate; no invented metrics, charts, badges or activity.
- [ ] Screen makes sense with production data, empty states and long labels.

**Layout**

- [ ] Dashboards use dense scannable structure, not oversized decorative cards.
- [ ] Sidebars/toolbars have stable dimensions, not floating decorative shells.
- [ ] Cards used only for repeated items, modals or genuinely framed tools.
- [ ] Each nested group communicates a distinct scope/action.
- [ ] Rows render correctly with short and long labels; icons align, initials centered, baselines line up.
- [ ] Mobile and desktop have explicit responsive constraints; text does not overlap.

**Components**

- [ ] Main action and recovery path work; simulated actions are labelled with no external effects.
- [ ] Buttons use familiar icons where appropriate; no default pill styling.
- [ ] Tables, forms, filters, tabs, menus use normal product patterns.
- [ ] Inputs have visible labels, ordinary borders, predictable focus.
- [ ] Vertical swipe from horizontal control still scrolls; touch and keyboard adjustment works.
- [ ] Loading, disabled, active, selected, empty, error states keep stable dimensions.

**Visual style**

- [ ] No glassmorphism, decorative gradients, gradient text, glow or floating blobs.
- [ ] Restrained radius (6 to 10px controls, 8 to 12px cards unless design system differs).
- [ ] Clear hierarchy without hero-scale type in compact UI; themes respected; subtle shadows only.

**Motion**

- [ ] Hover changes are subtle (color/border/shadow) unless product domain needs more.
- [ ] No decorative transform, bounce, spring, scale, slide or parallax on operational controls. Only the interaction feedback in `unslop-playbook.md` rules 25 to 34 and 56 to 58 is allowed; no hover transforms on nav or cards.
- [ ] Loading keeps layout dimensions.

**Copy**

- [ ] Related links/metadata stay distinct when wrapped; spacing or labels instead of middle dots/em dashes in new copy.
- [ ] Title names task/result; questions ask for real input.
- [ ] Removed prompt fragments, repeated headings, redundant totals; filtered/empty/error states still make sense.
- [ ] Guidance, labels, permissions, warnings, accessible names survive edits.
- [ ] No eyebrow + headline; no vague SaaS filler; button text names action and fits mobile.

**Data and accessibility** (from `dataviz.md`, `states-accessibility.md`)

- [ ] Numbers agree; context present; correct encoding; no misleading axes/colors.
- [ ] Contrast, keyboard, labels, states, reduced motion and themes verified.

---

Critique protocol, severity, score bands and cognitive-load framework adapted from `pbakaus/impeccable` (`critique.md`, `critique-rubric.md`, Apache-2.0, condensed and rewritten). Review checklist and verdicts adapted from `LeoStehlik/no-slop-ui` (MIT). Dashboard critique order adapted from `abdiraimov-otabek/dashboard-design-skill` (MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
