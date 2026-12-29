# Verification and Delivery Gate

Reading the code is not seeing the screen. Claiming verification you did not run is a failed delivery. Run this pass before showing work to anyone and before claiming done.

## Order of verification

1. **Run and click through** the real app (or state plainly that it cannot run).
2. **Known totals** (numbers before pixels).
3. **Words audit**.
4. **Salience test**.
5. **Real data and perception checks**.
6. **Screenshots** at real viewports and states; measure when unsure.
7. **Consistency checks**.
8. **Delivery Gate report**.

## 1. Run and click through

- Build/run the app; check the console for errors after load and after main actions.
- Click through every interactive element one at a time: buttons, links, dropdowns, forms, tabs, modals, toggles, accordions, navigation. Record what happened (`"Sign up -> /signup, empty form -> inline validation, mobile menu -> opens and closes, no console errors"`).
- Exercise every shipped theme and mobile breakpoints during the click-through.
- An element passes only when its action really happens. A toast with no effect is a dead control.
- If the deliverable is a static mockup or chat-only output, say so and verify each element by code inspection instead of claiming it was clicked.

## 2. Known totals (numbers before pixels)

Screenshots catch broken layouts, not three components agreeing on the same wrong number.

1. **Seed a small fixed dataset** (fixture or the app's sample-data switch with fixed seed) and compute expected answers outside the dashboard code: by hand or a script that does not import its queries. Period total, previous total and delta, busiest day, top row of each ranked list and its share.
2. **Check each component on its own** against those answers, reading what it renders:
   - KPI tile: number and delta as displayed.
   - Chart: plotted series summed over the range equals tile total; peak equals busiest day.
   - Table/ranked list: rows plus "Other" sum to total; top row and share match.
   - Every tooltip, chip or caption that repeats a number.
3. **Make it a test that fails on mismatch** when practical: Playwright reading tile text, chart data/aria labels and table footer, or unit tests on selectors feeding each component. Rerun after changes to queries, ranges, time zones or rounding.

Done when every component matches expected answers independently, then continue.

## 3. Words audit

Count sentences on the rendered screen outside tooltips and empty states. Target: **zero**.

- A KPI sub-line explaining the number -> move to the tile tooltip.
- A row of insight sentences -> flag the problem on the data with its action beside it.
- A chart note ("axis starts at 60%", "October is unfinished") -> axis labels and dashed style say it; rest goes to tooltip.
- Allowed on screen: names, numbers, units, one- or two-word baselines ("vs Sep", "yesterday"), legend labels, button verbs, 1 to 2 word status chips.
- Done when count is zero, or each remaining sentence has a written reason.

## 4. Salience test

Look at the full screenshot for one second (or blur it) and note where the eye lands first, second, third.

- First lands on the screen's answer or the problem; never on a logo, decoration or healthy number.
- Every problem from the build's first step is visible without hover and is the most salient mark in its card.
- Healthy data is calm; if more than a few marks per card are bright, nothing is.

Done when landing order matches the question and problem list.

## 5. Real data and perception checks

- Run the screen on a real messy dataset as well as the fixture: zero days, one huge outlier, an empty week, longest names, longest locale. Marks still read, nothing overflows.
- **Color blindness**: emulate deuteranopia, protanopia, tritanopia, achromatopsia (Chrome DevTools Rendering -> Emulate vision deficiencies or equivalent). Every problem stays findable; series stay distinct by shape or position.
- `prefers-contrast: more` and forced colors (Windows high contrast): flags, focus marks and chart values stay visible.
- **Keyboard and screen reader** through the main chart/heatmap: focus visible, values read with context first ("5-A, 28 October, 20 of 26 present").

## 6. Screenshot protocol

- Drive the real app with the project's browser tooling (Playwright/Puppeteer or browser tool). Use `deviceScaleFactor: 2` for crisp crops.
- Sample pages with `file://` or a local dev server; for logged-in pages use an app-supported throwaway account and clean up when done. Never store real credentials in the report.
- Widths: **3440** (ultrawide, if the layout grows), **1440** (laptop), **375** (phone, full page).
- Capture states: each tab/mode, selected tile, date menu open, custom calendar mid-pick and complete, filter menu, phone menu open, empty account, dark theme, tooltip open, action taken. For motion: mid-interaction, panel open over list, reduced motion on, first capture right after load with numbers already final.
- Crop to components (`locator.screenshot()` / clip) to judge detail; full page to judge balance.
- Verify layout by measurement when unsure: computed `gridTemplateColumns`, and on phones `document.documentElement.scrollWidth === innerWidth`. Run `scripts/measure-layout.js` for gaps, radii, alignment.
- Open and actually look at every screenshot. Do not report "screenshots pass" without inspecting them.

## 7. Consistency checks

- Same number agrees everywhere: tile vs tooltip, heatmap column vs tile, chart peak vs "busiest day", channel vs source share, list total vs ring/bar total.
- Sparklines and main chart cover the same days.
- No red delta on base under about 5; comparison window same length and same elapsed time.
- No `NaN`, `Infinity`, `-$0.00`, `-0%`, `1m 60s`, `1 visitors`, `0.0%`.
- Switch site/range quickly: old data dims, nothing flashes to zero, older response never overwrites newer.
- Failed fetch shows one note even while old data stays on screen.
- Tooltips and helper text match reality (refresh interval, what "revenue" includes).

## Dashboard and UI smell list

Spot it -> do this instead:

| Smell | Instead |
|---|---|
| Tinted block behind each list row | 3px bar along row bottom edge |
| Underline or left edge marking selected tile | Soft tinted fill + faint ring |
| Native date inputs (in a custom-styled dashboard) | Popover calendar with band and end caps |
| Narrow centered column on wide screen | Wide mode with more columns |
| Sideways-scrolling tabs/nav | Shrinking segmented control; menu grid on phones |
| Red -100% on 1 -> 0 | Grey "was 1" |
| A card repeating a tile's number | Delete the card |
| Wide cards holding one small number | Fold into KPI card or tooltip, or delete |
| Random y-axis ticks (2,103) | Round ticks (1k, 2k), zero baseline |
| Flat sparkline with spike at end | Trim to chart's window |
| Two names for one thing | One taxonomy, labelled source |
| 2 to 3 slice donut as main view | Ranked list with share bars |
| Glass, neon, 3D icons in KPI cards, date chip on every card | Quiet surfaces, one accent, one global range |
| Sentence under every KPI number | Delta + one-word baseline; explanation in tooltip |
| Row of insight sentences | Flag problem on data, action beside it |
| Heatmap where worst cell is palest | Classed tiers + warm below-target tier |
| Every heatmap cell saturated | Pale-to-medium healthy tiers; color for problems only |
| Radial gauge/dial | Bullet graph |
| Rainbow icon tiles per card | Monochrome icon squares |
| Red/green as only signal | Shape, icon or label; or blue/orange |
| Card stretched half-empty beside tall neighbor | Restructure row so cards hold similar content |
| Partial period as red drop | Neutral "94% yesterday" until period closes; dashed partial bar |
| "Nothing urgent" on an account with no data | Setup step: no data is not good news |
| Names truncated on phones while avatars/chips stay | Fold decorations' facts into second line first |
| Same error text in every card | One page-level note |
| Numbers count up / bars grow on load | Final values on load; animate only later changes |
| Chart wipes and redraws from zero on filter | Morph marks from old value to new |
| Ticking number twitches sideways | Tabular figures |
| Rows reshuffle under pointer on live data | Hold order while hovered; "3 new" pill |
| $999,999 rounded up to $1.0M | Truncate to $999.9K; exact in tooltip |

## Tailwind v4 gotchas

- Arbitrary px breakpoints (`min-[1800px]:`) are not ordered against named rem breakpoints and can lose to `lg:`. Write rem (`min-[112.5rem]:`).
- Class names must appear literally in source; strings assembled from fragments are never generated.
- Purged builds drop unused classes; verify the rendered element, not just the class name.

## Delivery Gate report

Run before delivering. Output **PASS/FAIL with concrete evidence**. If any applicable item fails, fix it and rerun. Never ship a report containing a FAIL.

**Full report**: one line per applicable item across all blocks, required for a new page, new screen, app shell, full redesign or full audit.

**Scoped report**: compact, allowed for a bounded edit (single component, section tweak, copy pass, code comments). List one line per rule the edit touches (including every relevant hard rule), then close with `Untouched blocks (outside this edit): ...`. Never use scoped format to skip a rule the edit can break (a color change touches contrast and themes; a copy edit touches honesty, buzzwords, action labels; an interactive change touches function and state rules).

### Block A: Honesty and function (hard gate)

- [ ] Every statistic, metric, delta, testimonial, avatar, event, name and claim is real or visibly labelled placeholder/sample. No fabricated content.
- [ ] Every nav item has a real destination.
- [ ] Every interactive element performs its promised action; no placebo controls; click-through evidence recorded (or untestable behavior stated).
- [ ] Every data view has empty, loading, error (and stale where relevant) states that say why and what next.
- [ ] No template FAQ; no invented assets (logos, avatars, people) without instruction or honest placeholder.
- [ ] No source/CSS patching via external script.

### Block B: Accessibility and resilience (hard gate)

- [ ] Contrast verified: text 4.5:1 / large 3:1; controls, focus and chart marks 3:1.
- [ ] Color never the only signal.
- [ ] Keyboard reaches and operates everything; focus visible and returned; Escape closes dialogs.
- [ ] Accessible names, labels, alt text, native semantics, no ARIA contradictions; `lang`, title, landmarks, heading order on whole pages.
- [ ] 44px targets; 16px mobile inputs; no zoom blocking; 200% text resize holds.
- [ ] Reduced motion honored; no motion longer than 5 seconds without pause.
- [ ] Every shipped theme works; forced colors/high contrast checked where relevant.
- [ ] No horizontal overflow at 375px; phone layout is distinct; tables reflow or scroll isolated.

### Block C: Product quality and direction

- [ ] Direction decided (Design Read + dials) or output labelled "draft without direction" with 1/1/1 dials.
- [ ] Liveliness present: one focal point, hierarchy, structural whitespace, one deliberate accent, identity motif.
- [ ] No unexplained slop patterns from the catalog; purposeful techniques have a written reason.
- [ ] Copy is plain; no em dashes in agent-written copy; actions name what they do; numbers/dates formatted consistently.
- [ ] Performance mechanisms: media dimensions, hero not lazy, no render-blocking third-party script; measured claims only.
- [ ] Changes stay in scope; existing components/tokens reused; project builds/tests pass (or failures reported).

### Block D: Dashboard QA (when applicable)

- [ ] Known totals match independently computed answers across tiles, charts, tables, tooltips.
- [ ] Words audit: zero sentences outside tooltips/empty states (or justified).
- [ ] Salience test: eye lands on answer/problem.
- [ ] Messy data, color-blindness emulation, keyboard/screen reader checks pass.
- [ ] Monitoring view fits above the fold at 1440x900; wide layout uses width.
- [ ] No smells from the table above remain unexplained.

### Report template

```
Delivery Gate: PASS
- Honesty: PASS. All metrics wired to fixture data; sample banner shown; no placeholder claims.
- Controls: PASS. Clicked: [list]. Console clean. (or: "X not clickable because ...")
- States: PASS. Empty / loading / error / stale seen in ...
- Accessibility: PASS. Contrast checked with ..., keyboard tab order ..., focus visible, 200% zoom ...
- Responsive: PASS. 375 / 1440 / 3440 screenshots; scrollWidth === innerWidth at 375.
- Themes: PASS. Light and dark screenshots inspected.
- Direction: PASS. Reading this as ...
- Copy: PASS. ...
- Dashboard QA: PASS. Expected totals ...; 0 sentences; salience lands on ...
- Not verified: ...
```

If an item genuinely cannot be verified, write `NOT VERIFIED: <reason>` instead of PASS, and do not claim completion.

---

Verification procedures, known totals, words audit, salience test, screenshot protocol, consistency checks and smell list adapted from `abdiraimov-otabek/dashboard-design-skill` (`qa.md` and `layout.md`, MIT); click-through and hard-gate evidence adapted from `miqdadbadjuber/anti-slop` (MIT); PASS/REVISE/ESCALATE verdicts from `LeoStehlik/no-slop-ui` (MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
