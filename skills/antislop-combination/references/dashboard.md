# Dashboard Craft

A dashboard answers **one question per screen at first glance** ("is the school OK today?", "is it growing, and what's driving it?"), shows what needs attention, and puts the action one click away. Every element answers the question, flags a problem, or gets out of the way.

## Leading words

- **First glance**: what a reader gets in 3 seconds without hovering. Design for it first.
- **Monitor**: the reader's sequence: overview -> what needs attention -> closer look -> act. Problems are found in a glance, and each has its action beside it.
- **Quiet**: calm until something is wrong. Grey and one entity hue for healthy data; bright or warm color only on what needs attention.
- **Wordless**: names, numbers, units and one- or two-word baselines on the screen, plus compact numeric facts ("CPL 24 902, CTR 1.8%"); explanations live in tooltips. Target: zero sentences outside tooltips and empty states.
- **Honest**: a number is the same everywhere it appears, estimates are labelled, a tiny base never shouts.
- **Goal beside the number**: a target metric shows value, goal and what is left on one tile (tick bar or plain words).

## Build or redesign

1. **Name the question.** Start from the closest playbook below, then write the screen's one question, the 3 to 6 numbers that answer it, the problem rules as numbers ("CPL above 1.2x target on 2 of the last 3 days"), the action for each problem, plus a fixed fixture that triggers every problem and its expected answers. Done when those lists exist.
2. **Pick a form for each number** from the encoding ladder in `dataviz.md`. Done when every number has a form and a one-line reason.
3. **Pick a layout, then the hierarchy.** For a new screen propose two named layouts with one line each and let the user choose. Then lay out: header (title, range, filter) -> KPI cards -> main view (the answer; for monitoring, the grid or list where problems show) -> breakdowns -> detail lists. Most important top-left; cards in a row hold similar content; on monitoring screens the KPI cards and problem view fit above the fold.
4. **Set tokens before any component** (colors light/dark, radius, space, type, shadows).
5. **Build each component from its pattern below.** A deviation gets a short comment at the top of the page's file.
6. **Design every state**: loading, stale, error, empty, tiny data, sample data. See `states-accessibility.md`.
7. **Run the QA pass** in `verification.md`: known totals first, then words audit, salience test, screenshots at three widths.

## Critique order for a dashboard

Look at the screen (screenshot or live), then answer in this order:

1. **Verdict** in one line, plain ("Better, not good yet").
2. **What works**: 2 to 4 specifics.
3. **Issues ranked by harm**: honesty (disagreeing numbers, misleading deltas or sparklines) -> salience (does the eye land on what needs action, or is the problem the palest thing?) -> hierarchy (what leads, what competes) -> text (sentences that should be shape or tooltip) -> component smells -> polish. Each issue names the element, what the reader sees, and the fix.
4. Offer to fix in one pass, with screenshots before commit.

A pretty screen with two answers to one question is not good. A screen that is honest but reads as a report (sentences under numbers, insight rows) fails the Wordless test.

## Rules that apply everywhere

- **Color follows the entity**: one hue for people or traffic, one for money; a warm hue only for a problem; red only for a bad change on a meaningful base; intensity grows toward the problem, never toward "good". Unselected tiles, previous periods and secondary series are grey. Red and green never carry meaning alone.
- **Context**: every headline number answers "compared to what?" with one baseline: previous period (same elapsed time), target, normal range or history.
- **Numbers**: tabular figures, right-aligned in columns; as precise as the decision needs (5.2M on a card, exact in the tooltip); compact values truncate, never round up ($999,999 is $999.9K, not $1M); compact on axes (1k, $4k); `<0.1%` below 0.1%; a plain "No data" or `n/a` marker for no data (not an em dash), never a fake $0 or 0%.
- **Comparison**: previous period is a grey or dashed line; an unfinished period is drawn dashed. A base under about 5 reads "was 1" in grey, never a red -100%. Deltas are colored by meaning: lower-is-better metrics (cost, CPL, churn) flip green and red; neutral ones (spend, volume) stay grey.
- **Say it once**: a number shown twice agrees, and appears once as a claim.
- **Attention lives on the data**: the problem is flagged where it appears (a warm heatmap cell, a red chip) with its action beside it, not restated in a sentence elsewhere.
- **Selection** is a soft tinted fill with a faint ring, not an underline or left stripe.
- **Share bars** are slim 3px rounded tracks along the row's bottom edge.
- **Controls are custom and calm** where the project allows: popover calendar for dates, menu grid for phone navigation, segmented tabs that shrink rather than scroll. Follow existing product controls if they already work.
- **Density**: 14px base text, 16px icons, 1 / 1.2 / 1.5 stroke, medium weight over semibold.
- **Motion has a job**: show what you point at, show that a value changed, or show where something went. Numbers are final on load, charts morph instead of redrawing, nothing loops on a settled screen, reduced motion turns it all off.
- **Width grows with the screen** on dashboards: more columns, never a narrow column floating in white space.

## Layout

### Page order

Header row (title left; "Updated ...", Filter, date range right, in one pill group) -> setup or sample banner when relevant -> KPI cards (+ main chart in one card when tiles drive it) -> the main view where problems show -> breakdown panels -> recent activity / tables. Most important top-left: readers scan top-down, and the top gets the most attention.

### Width

- Content pages (settings, forms, docs): cap around 1180px, centered.
- Dashboards: grow on big screens. From 1800px viewport, content may reach about 1640px and four breakdown panels sit in one row. An ultrawide window showing a 1100px column between two empty bands reads as broken.
- Make wide opt-in per page so forms stay narrow.
- **Tailwind v4 gotcha**: arbitrary px breakpoints (`min-[1800px]:`) are not ordered against named rem breakpoints (`lg:` = 64rem) and can lose. Write rem breakpoints (`min-[112.5rem]:grid-cols-4`) and verify computed `grid-template-columns`. Class strings must stay literal, never assembled from fragments.

### Grids

- KPI strip: 2 columns on phones, 3 on small screens, 5 (or the tile count) from `lg`.
- Attention row (only when a problem has no home on screen): 1 to 3 items across, noun + number + action, never sentences; two or more items, since one lonely card reads as leftover.
- Panels: 1 -> 2 (`lg`) -> 4 (>=112.5rem), or a 12-column grid with 7+5 and 6+6 rows.
- **No holes**: cards in one row hold similar amounts of content (limit 8 rows each). A stretched card with a blank lower half reads as broken; restructure, fold it into a neighbor, or move it.

### The monitoring view fits one screen

KPI cards and the main problem view fit above the fold at 1440 x 900. Breakdowns and detail lists may scroll; the answer and the problems may not. This wins over "KPI strip + main chart in one card": on a monitoring screen KPI cards report, and the trend chart moves below the problem view. The tile-driven chart belongs to analytics screens.

### Phones (375px)

- No horizontal page scroll; check `document.documentElement.scrollWidth === innerWidth`.
- Navigation: site picker + current page + a Menu button opening a grid of pages (3 columns, icon over label); close on tap, Escape, outside tap, route change. Not a sideways-scrolling tab row.
- Charts: `touch-pan-y` (never `touch-none`) so vertical swipe still scrolls the page.
- Segmented tabs: shrink and truncate with `title`, never scroll.
- Date calendar: bottom sheet, one month.
- Rows fold before they truncate: drop decorations (avatars, icon squares, chips) and move their facts into the muted second line, so names and numbers stay whole.
- Heatmaps keep every column at 375px: narrower label column (36px), 5px gaps, 32px cells, legend hidden (tooltip still explains). Holds to about 7 columns; beyond that aggregate to weeks.

### Density and type

Base 14px (13px for dense tables and sub-lines), labels 12 to 13px muted, KPI values 28 to 32px, panel titles 15 to 16px semibold. Inner rows 40 to 44px tall. Hairlines around 7.5% ink; muted text >= 4.5:1 on every surface it sits on. Icons 16px, stroke 1 to 1.5, never mix stroke widths in one row.

### Dark mode

Every color is a token defined for both themes; tints are token + alpha so they adapt. Check dark mode by setting the app's own theme, not only the browser color scheme (an app setting overrides `prefers-color-scheme`).

## Tokens

Define every color once, for light and dark, then use tokens + alpha for tints. Starter set (plain CSS variables or Tailwind v4 `@theme`):

```css
:root {
  color-scheme: light dark;
  --color-page: light-dark(#f8f8f6, #0b0b0d);
  --color-card: light-dark(#ffffff, #141417);
  --color-soft: light-dark(#f1f1ef, #1c1c20);
  --color-side: light-dark(#f3f3f1, #101013);
  --color-ink: light-dark(#17171a, #f3f3f5);
  --color-ink-2: light-dark(#48484d, #c4c4ca);
  --color-muted: light-dark(#66666d, #8c8c95);
  --color-line: light-dark(rgb(0 0 0 / .075), rgb(255 255 255 / .08));
  --color-line-strong: light-dark(rgb(0 0 0 / .14), rgb(255 255 255 / .16));
  --color-accent: light-dark(#3e63dd, #7b96ff);
  --color-on-accent: #ffffff;
  --color-money: light-dark(#0f7f57, #34c48b);
  --color-up: light-dark(#0f7f57, #34c48b);
  --color-down: light-dark(#d23f45, #ff6b70);
  --color-warn: light-dark(#c98a00, #f6b100);
  --color-tip: light-dark(#1f2530, #2a3548);
  --color-live: #12a150;
  --shadow-card: 0 1px 2px rgb(0 0 0 / .04), 0 1px 1px rgb(0 0 0 / .02);
  --shadow-pop: 0 12px 32px -8px rgb(0 0 0 / .18), 0 0 0 1px rgb(0 0 0 / .06);

  /* Scales: one short set each */
  --radius-tag: 6px; --radius-control: 8px; --radius-inner: 10px; --radius-card: 12px;
  --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px; --space-6: 24px; --space-8: 32px;
  --gutter: 16px; --card-pad: 24px;
}
```

For pinned themes, set `color-scheme: light` / `dark` on `[data-theme]` and let `light-dark()` resolve. If `light-dark()` support is a concern, duplicate the values under a `prefers-color-scheme` block plus pinned-theme selectors; the point is one name, two values.

Rules:

- Two semantic hues carry meaning: `accent` (traffic, people, selection) and `money` (revenue), plus `warn` for below threshold. Everything else is ink, muted or line. Another hue needs a reason (a third entity), not decoration.
- Three intensities, three jobs: **pale** (token at 7 to 20%) for non-data and de-emphasis: tracks, healthy heatmap tiers, avatar tints; **medium** (the token) for data marks; **bright or dark** only for attention. A screen of medium and bright everywhere has nothing left to highlight with.
- Heatmap tiers are token + alpha: e.g. accent at 26 / 15 / 7% over the card for healthy steps, warn at 30% with dark text for the problem tier.
- Selection: `bg-accent/6` + `ring-accent/20`; range band `bg-accent/10`; bar track `bg-line/70`; hover `bg-soft/70`.
- Check muted text contrast on every surface it sits on (card, soft, hover, page) in both themes.
- Radius: one short scale (tag, control, inner, card, pill). Cards 8 to 12px by default for operational UIs; 14 to 16px is acceptable only when the product already uses it consistently. Do not use 20px+ everywhere.

## Components

Specs are framework-neutral; translate tokens freely. Use existing product components when they already follow the pattern.

- **KPI strip and selected tile**: for the 3 to 7 headline numbers; clicking a tile picks the metric the main chart shows. One card with hairline dividers (when tiles are selectable and drive the chart) or separate cards with 16px gap (when tiles only report). Tile: label 14px ink-2 with a small monochrome icon square or delta on the right; value 28 to 32px semibold, tight tracking, tabular; delta with one- or two-word baseline ("+13% vs last week"); optional sparkline. Explanation lives in the tile tooltip, never a sentence on a sub-line. Selected = inner rounded fill (`accent` at 6% + faint ring), `aria-pressed`, visible focus ring. Trap: underline or left edge as selection marker. Trap: a partial period compared with a full one as a red delta.
- **Target tiles (tick bar)**: for a metric with a goal where pacing matters more than history. Outer soft panel holds label row (metric left, target right); inner card holds the number with target as muted suffix ("$48,230 of $60,000"). Tick bar: 50 to 70 thin ticks (2px wide, 3px gap, about 28px tall); filled ticks take metric color, unfilled are line grey. Footer: what is left in plain words ("$11,770 to go by Dec 31") and percent. Bad-is-high metrics (churn): color ticks green to amber to red with one marker tick at the warning threshold. No target set -> hide the bar, show plain value, never a fake 0%.
- **Delta badge**: `+13%` green / `-9%` red is wrong for lower-is-better metrics; color by meaning, not direction. `+/-0%` grey. Base below about 5 -> grey "was 1". Above +/-999% -> "10x+" / "-99%". Never repeat a tile's delta elsewhere.
- **Sparkline**: 24 to 40px tall, 1.5px line, faint fill, no axes. Selected tile uses metric color; others grey. Must cover the exact same window as the main chart (trim leading empty days identically).
- **Main chart**: glance (sparkline/card thumbnail: no axes, tap opens more), interactive (axes, tooltips, range), expanded (deep investigation). Keep the same shape and values when changing sizes. Title carries the takeaway as label + number, not a bare noun. One metric at a time in its color, 1.5 to 2px line, subtle area fill. Y axis: 4 to 5 round ticks (0, 1k, 2k), labels 11 to 12px muted, zero baseline for bars. X axis: 5 to 7 ticks ("21 Sep"), never every day; hourly for Today, daily to about 120 days, monthly beyond. Previous period: grey or dashed, no fill, behind. Incomplete current bucket: dotted tail. Tooltip: date header, colored dot + value, previous value and % change; vertical hairline. Selected bar: rounded outline around the full column, same column is hit area and focus mark. Trim leading empty days by default with a "show all" link.
- **Ranked breakdown list**: for "what is the top and by how much". Row: icon 16px, name (truncate), value right-aligned tabular, share % muted fixed width. Bar: 3px rounded track along the row bottom, fill in entity color at about 75% opacity, full on hover. No tinted block behind text. Header row with column name and metric, 12px muted. Tabs inside the panel: shrinking segmented control, never sideways scroll. Shares below 0.1% read `<0.1%`. Clicking a row filters the dashboard by it. One taxonomy per question; if a tooltip says "73% from Threads" and the list says "Referral 73%", the reader sees two answers.
- **Date range picker**: trigger is one pill showing active range + chevron, optional prev/next arrows. Menu groups presets by hairlines with a check on active; custom range swaps to a one-month calendar with 6 fixed rows (no height jump), 36px cells, Monday or locale-first weekday order. First click = start, second = end; band follows pointer between solid circular end days; band halves round only at outer week breaks. Today gets a small dot; future and disallowed days disabled. Footer: exact range + day count, Apply disabled until complete. Phones: bottom sheet. Trap: native `<input type="date">` looks unfinished and inconsistent unless the whole product uses it deliberately.
- **Filters**: one Filter button opening a grouped menu (Source, URL, Location, System, Visitor, Custom). Suggested chips at the bottom built from top rows. Active filters as removable chips under the header; new filter dims old numbers until new ones land.
- **Attention and actions**: flag the problem in place (warm heatmap cell, red overdue chip, dashed "not done yet" cell). The flag is the most salient mark in its card. Put the action on or beside the flag (cell is the remind button, row ends in call/remind actions, flagged row opens record). After the action the flag changes state (bell -> check) and a one-line toast confirms. Separate attention row is the last resort for a problem with no home: noun + number + action, at most three, never full sentences, never repeating a tile.
- **Heatmap (matrix)**: one measure across two dimensions where the grid is the point (classes x days, weekday x hour). Rounded cells 8 to 10px radius, 32 to 36px tall, 5 to 8px gap; row labels left, column headers above, latest complete column marked with accent + dot. Fixed trailing window (last 7 days); past about 14 columns aggregate to weeks. Classed tiers of one hue at meaningful thresholds, intensity growing toward the problem: healthiest palest, one warm tier past threshold. Warm tier carries a non-color cue (underline, bold number, triangle). Cell text is ink/ink-2, never accent. Numbers in cells only on small grids (up to about 60 cells) with 4.5:1 contrast; exact value and parts in tooltip. Missing data is its own state (dashed outline cell with icon); when fixable, the cell is the action button. Legend in header with tier swatches and missing-state swatch. Never a ramp where the worst cell is palest or the best cell is loudest.
- **Bullet graph**: replacement for gauges and dials. Horizontal bar about one-third of the track height, target as short perpendicular line, 2 to 5 background ranges in intensities of one hue (darker = poorer), shared layout across rows. Lower-is-better reverses range order. Future target gets a projected segment.
- **Segmented share bar**: one row of rounded pills whose widths are the shares, 2 to 6px apart, 8 to 10px tall; ordered parts use one hue's intensities ending in warning/danger. Legend under with swatch, label, amount; exact values in tooltips.
- **Funnel**: horizontal steps as equal-height bars, widths = share of step 1, labels above, count and % below. Never a trapezoid funnel that distorts ratios. Drop between steps as a small grey chip ("-62%"); the step whose drop is worst gets warm color and the action. Compare periods with a grey ghost bar behind each step, not a second colored funnel. Max five steps on screen.
- **Cohort retention grid**: rows = cohorts (newest at bottom), columns = weeks since signup, cell = % active; row label includes cohort size. Future cells stay blank, never 0%. Sequential one-hue tiers where darker = more retained (high is good, so pale is the problem); mark below-median cohorts with a warm cue on the row label, not by recoloring the grid. Bottom median row for comparison.
- **Map (choropleth)**: only when place is the question. One sequential scale, 2 to 5 classed steps, legend inside the card; grey for no data, never the lightest data color. Events as markers of a different shape and hue, in the legend. Pair with a ranked list carrying the exact numbers; small places that matter must appear in the list.
- **Uptime bars**: one row per service: name, thin daily bars (45 or 90 days), uptime % right, "N days ago" and "today" under the row. Healthy days grey or quiet green; only degraded (amber) and down (red) take strong color with incident in tooltip. Overall state in one banner above. Open incident card above bars: title, state word, updates newest first with times.
- **Goal progress**: bullet graph with target line plus dashed projected segment from current pace to period end. One line of facts: "$7.2k of $10k, 18 days left, on pace for $9.1k". Pace number warns when short.
- **Comparison table**: entities as columns (2 to 5), metrics as rows; best value per row in ink weight, others ink-2; no rainbow fills. Period comparison: current, previous, delta columns; deltas colored by meaning. Sticky first column and header; right-aligned tabular numbers.
- **Leaderboard row**: rank muted, logo or letter avatar, name with one muted detail, value, delta pill, optional sparkline. Two columns of 5 on desktop, one on phones. Delta says what it compares ("+9% wk"); new entries show "new", never infinity. Past ten rows use "Show more".
- **Chart annotations**: thin vertical line at the moment + 2 to 3 word label pill at plot top; full note in tooltip. Up to five per chart; toggle when more. Annotations come from data (deploys, posts, incidents), never typed by hand.
- **Trace waterfall**: one row per step: name (tool/service muted), bar on one shared time axis starting at step start, duration right-aligned tabular; nested steps indented. Work in entity hue; waiting hatched grey; failed step is the only warm bar with error in tooltip. Slowest step duration in ink weight. Summary line above ("17.3 s, 14 steps, slowest: search 6.1 s"). Compress long waits with a break mark and offer "Show waits to scale" toggle. Condensed form: one segmented bar in step order ending in result word and total time.
- **Tables and recent activity**: hairline row separators, muted date column, right-aligned amounts, small source chips with favicons. Money rows: flag, amount 18 to 20px semibold, product/country, source chip ("likely" muted when estimated), relative time. People rows: letter avatar with pastel tint, name + muted detail, status chip, value, icon actions. On phones drop avatar/chip and fold facts into the muted line before any name truncates.
- **Words that remain**: actions name what they do; one word per concept across the product; empty states say what appears and how to get it; errors say what went wrong with a fix button (no "Oops", no raw error codes); instructions sit next to the control; size for the longest locale.
- **Tooltip**: one system screen-wide: dark surface, white text, 12px, 8 to 10px radius, above the element and kept inside viewport. Chart tooltips lead with the big exact value, then muted label line. Every icon-only control and compact number has one; shows on keyboard focus; hides on scroll, Escape, and when its element re-renders.
- **Realtime**: "Now" = last 30 minutes; active = a hit in the last 5 to 10 minutes. Live count with breathing green dot in nav only when actually live. A ranked "likely" list beats a decorative live feed.
- **States**: loading skeleton matches final content; stale keeps old payload visible but dimmed while loading, never flashes zeros, ignores out-of-order responses; error is one page-level note even with old data on screen; empty never shows an all-clear on an empty account (keep structure, show sample under soft overlay with one CTA, or a one-line hint); tiny data uses grey "was N", no percentages on bases under about 5; sample data gets a clear SAMPLE banner with "Hide sample" and is never mixed with real numbers.
- **Trust cues (revenue)**: say what money means once ("net of tax, before fees, in USD"); label estimates with a "likely" chip and method tooltip; "Updated 2 min ago" with spinner while refreshing; tooltip states the real refresh interval.

## Playbooks: ten dashboard types

Start from the closest playbook, then replace thresholds and metrics with the user's data. These are first drafts of the four lists, not templates to paste.

| # | Type | Question | Numbers (3 to 6) | Problem rules as numbers | Main view / layout |
|---|---|---|---|---|---|
| 1 | Web analytics | How many came, from where, did they do the thing? | visitors, pageviews, conversion, top source, live visitors | visitors down >30% vs same elapsed period on base >= 100; a source >= 10% of visits drops to 0; tracking silent > 2h in business hours | visitors over time with previous dashed + annotations; Classic strip |
| 2 | SaaS revenue (MRR) | Is revenue growing, and what moved it? | MRR, net new MRR, churn rate, ARPA, active customers | net new MRR < 0 for month; monthly churn > 5%; one customer > 20% of MRR; failed payments not retried > 3 days | MRR over 12 months + movement breakdown (new, expansion, contraction, churn); Control center |
| 3 | Product analytics | Are people using it, where do they drop? | DAU/WAU, activation, week-4 retention, key action per user | activation below target 3 days running; a funnel step < 50% of its normal; newest cohort week-4 retention below median | funnel + cohort grid; Classic strip or Control center |
| 4 | E-commerce | Are we selling, and what's selling? | revenue, orders, AOV, conversion, refunds | conversion down > 25% vs same weekday; top product out of stock; refunds > 3%; checkout errors > 1% | revenue by day/hour vs same period; product leaderboard; Classic strip + Leaderboard |
| 5 | Ads and marketing | Is each client/campaign spending well, who needs me today? | spend, leads, CPL (lower better), CTR, budget runway | CPL > 1.2x target 2 of last 3 days; pacing > 110% budget; spend with zero leads for 48h | CPL heatmap clients x days; budget bullet graphs; Monitor grid |
| 6 | AI and LLM usage | What are we spending on models, is it worth it? | cost, tokens in/out, requests, cost per successful task, error/timeout rate | daily cost > 1.5x 7-day median; error rate > 2%; one model/user > 50% of cost; p95 latency above target | cost by day stacked <= 6 series + Other; model/user leaderboard; trace waterfall; Leaderboard or Control center |
| 7 | Ops and uptime | Is anything broken now, since when? | overall state, services down/degraded, p75 latency, error rate, open incidents | any service down; latency > 2x baseline for 10 min; error rate > 1%; cron/queue missed last run | uptime bars per service, open incident timeline, trace waterfall for failures; Status board or Wall |
| 8 | Support desk | Are customers waiting too long, on what? | open tickets, median first response, SLA breaches, CSAT, backlog trend | any ticket past SLA; median response above target; backlog growing 3 days; CSAT < 80% on base >= 20 | queue table sorted by time to breach with action per row; List and detail |
| 9 | Finance and portfolio | What do I have, what changed today? | total value, change today, cash, allocation, largest mover | holding moves > 5% in a day; cash below floor; allocation drifts > 5 points from target | holdings list with sparkline/value/delta; segmented allocation; List and detail |
| 10 | School and multi-entity ops | Which classes/stores/sites need attention today? | entities on track, attendance/throughput, entities below threshold, tasks not done | attendance < 85%; register not marked by 10:00; entity below threshold 3 days | heatmap entities x days with problem tier strongest and action on cell; Monitor grid |

**Admin and internal tools** are not dashboards: a CRUD table with filters. Use List and detail, keep at most one KPI strip, spend effort on the table.

## Layout ideas: eight named pages

For a new dashboard, propose **two** by name with one line each and let the user choose. Never default to the same strip-chart-lists page for every brief.

| Layout | Question | Shape | Wins / loses |
|---|---|---|---|
| **Classic strip** | How is it going, what's driving it? | KPI strip (selected tile drives chart) -> main chart -> ranked lists in pairs | traffic, product usage; loses for monitoring or no single headline metric |
| **Control center** | Which of my metrics moved? | Grid of metric cards each with small chart + side column for what moved | revenue/finance where 4 to 6 metrics matter equally; loses when one metric is hero |
| **Status board** | Is anything broken now, since when? | Overall state banner -> open incident timeline -> service rows with daily bars | uptime, jobs, integrations; losses if nothing is "up or not" |
| **Monitor grid** | Who needs attention today? | KPI row -> heatmap entities x days as main view with actions on problem cells | many similar entities checked daily; loses for one entity |
| **Leaderboard** | Who is winning, who is moving? | Trend chart above; ranked rows with logo, value, delta, sparkline | AI models, products, customers, reps; loses when rank doesn't matter |
| **Map hero** | Where is it happening? | Choropleth first screen + legend, location filter, explore tabs | only when place is the question; otherwise ranked list with flags |
| **Wall** | What is the room looking at? | 4 to 8 giant numbers with faint sparklines, one bad color, auto-refresh, time corner | TV/on-call screens; keep wordless |
| **List and detail** | Show everything, then one in depth | Dense list left (name, sparkline, value, delta) -> selected detail right | portfolios, queues, inboxes, projects; on phone detail pushes |

Choosing pairs: "How is it going?" -> Classic strip / Control center. "Which metric moved?" -> Control center / Classic strip. "Is anything broken?" -> Status board / Wall. "Who needs attention?" -> Monitor grid / List and detail. "Who is winning?" -> Leaderboard / List and detail. "Where?" -> Map hero / Classic strip with country list. "What is the room looking at?" -> Wall / Status board.

## Motion and interaction

Every movement on a dashboard does one of three jobs. Anything else is decoration and noise.

1. **Show what you point at**: hovered bar lights, value takes the headline, legend chip fills its arc.
2. **Show that a value changed**: number rolls to new value, status icon changes shape, new row arrives tinted then fades to normal.
3. **Show where something went**: bar opens its table, row opens a panel beside the list, ticked rows bring up a bulk bar.

Corollaries: the first glance never waits (numbers final on load, no count-up, no bars growing from zero, no chart draw-in); still until something changes (nothing loops or shimmers on a settled screen except a true live dot); morph, don't redraw on filter/range change; reduced motion turns every movement into instant or a short opacity fade.

Timing: hover/selected/legend 120 to 150ms ease-out; tooltip 100ms fade; headline value on scrub swaps instantly; changed number roll 300 to 500ms ease-out; chart morph 300 to 450ms ease-in-out; status icon shape 180 to 240ms; panel/drawer 240 to 300ms `cubic-bezier(.2,.8,.2,1)`; bulk bar 180 to 220ms; new row tint 1.2 to 1.5s linear fade. Controls follow the 100 to 300ms budget in `states-accessibility.md`; the data transitions and one-shot row tint here are its documented dashboard exception. No spring overshoot or bounce on data.

Skip by default: count-ups on load, bars growing in, looping pulses, shuffling rows under the pointer, decorative chart animations, entrance animations on every card. On operational screens, restraint wins.

## Dashboard smells

The full QA smell table lives in `verification.md`. The most common: sentence under every KPI, insight rows, rainbow icon tiles, gauges instead of bullet graphs, inverted heatmap salience, 2 to 3 slice donut as main view, native date input, red -100% on base 1, repeated card errors, sideways-scrolling phone tabs, stretched half-empty cards, and numbers that count up or disagree.

---

Adapted from `abdiraimov-otabek/dashboard-design-skill` (SKILL.md and references: layout, tokens, components, playbooks, layout ideas, perception, motion, QA; MIT), with operational radius/surface defaults reconciled with `LeoStehlik/no-slop-ui` and `rey-molina/unslopping-ui-ux` (MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
