# Data Visualization Rules

Charts are answers, not decoration. Write the question first, pick the encoding with the most accuracy the question needs, and reserve color and emphasis for what matters.

## Encoding ladder

People judge some visual properties accurately and others poorly (Cleveland & McGill). Pick the highest rung that fits:

| Rung | Encoding | Use for |
|---|---|---|
| 1 | Position on a common scale | Lines, dots, bars on one axis: trends and comparisons |
| 2 | Length | Bars, bullet graphs, share bars |
| 3 | Color intensity (one hue, light to dark) | Matrices only: a heatmap where position is taken by the grid |
| 4 | Area, angle | Almost never: donuts and pies only for one overwhelming share |
| - | Hue | Categories, never magnitude: people do not read hues as ordered |

Off the ladder: radial gauges and dials (wasted space, poor angle judgment), treemaps on monitoring screens (fine for slow exploration), 3D charts (only when data is truly three-dimensional and shape matters more than exact values, which is never a monitoring screen).

Pie/donut: casual part-to-whole only, a handful of slices, headline value in the hole. On dashboards prefer a segmented bar or ranked list with share bars; a donut earns its place only when one share dominates.

**Choose with real messy data**, not a neat sample: noise, zero days, a huge outlier, an empty week, longest names. Lines between alternating zeros zigzag and hide values; bars keep zeros readable.

## Chart chooser by question

| The reader's question | Use | Avoid / notes |
|---|---|---|
| How did a value change over time? | Line chart (one metric, 1.5 to 2px, subtle fill) or bars for discrete periods | Avoid many separate line colors; previous period dashed grey behind |
| How do categories compare? | Horizontal bars sorted by value; ranked list with share bars | No rainbow per bar; one hue unless categories mean something |
| What is the composition of a total? | Segmented share bar / stacked bars with <= 6 series + "Other"; ranked list with share % | Pie with many slices, 2 to 3 slice donut as main view |
| How is a measure distributed across two dimensions? | Heatmap with classed tiers, one hue + warm problem tier | Rainbow heatmaps, unclassed continuous ramp, worst cell palest |
| How does a value relate to a target? | Bullet graph (bar + target line + qualitative ranges) or target tile with tick bar | Radial gauge/dial, progress bar without target |
| Where did time go in one run? | Trace waterfall on a shared time axis; waits hatched | Step list without durations, decorative flames |
| How do cohorts retain over time? | Cohort retention grid, sequential one-hue tiers, future cells blank | Filling future cells with 0, recoloring whole grid for a flag |
| How does a flow drop off? | Funnel as equal-height bars proportional to step 1; worst drop highlighted with action | Trapezoid funnel shapes that distort ratios |
| Where is it happening? | Choropleth with classed sequential scale + grey no-data + ranked list for exact values | Map when place is not the question; tiny places only on map |
| Is a change statistically meaningful or unusual? | Sparkline + delta with baseline; annotations for events | Delta with no baseline, tiny base shouting percentage |
| Who is winning / moving? | Leaderboard rows with value, delta pill, sparkline | Overloaded tables with no ranking logic |
| What changed in a total? | Movement bars (new, expansion, contraction, churn), gains first then losses | Hiding negative movements or mixing colors with rank |

## Axes, scales and marks

- **Fixed range** when bounds are known (0 to 100% for a rate, attendance), so full and empty read at a glance. **Dynamic range** when there is no natural maximum, so small values still show shape.
- **Bars always start at zero.** A line may start above zero only when the axis says so clearly.
- About four gridlines at intuitive round steps (0, 1k, 2k; 20, 40, 60). For time, steps readers count in: 7 days across a 30-day window, months across a year. Never odd ticks like 2,103.
- Zero baseline for bars; never truncate a bar axis to exaggerate differences. Full-height bars, no 3D, no shadows/gloss on data marks.
- **One axis per chart.** Dual y-axes make crossing heights meaningless; split into two aligned charts or normalize series.
- Sparklines/glance views: no axes, no gridlines, a dot on the last point, same window across a set.
- Sort categorical bars by value unless the category has a natural order (months, severity, funnel steps).

## Preattentive attributes and salience

Color, size, position, length, orientation and enclosure are processed before reading. Spend them on the one thing per region that needs attention:

- A single saturated element in a grey field is found instantly; ten saturated elements become a search.
- Big numbers draw the eye first; the top gets the most dwell time; attention fades along repeated identical elements, so the most important item goes first.
- **Salience test**: blur the screenshot or look for one second. The eye must land on the screen's answer or the problem, never on a logo, decoration or healthy number.
- Healthy data stays calm; if more than a few marks per card are bright, nothing is highlighted.

## Color rules

Few's rules, compressed:

1. Same color looks different on different backgrounds: keep chart backgrounds flat and consistent.
2. Data must contrast with its background.
3. Add color only with a purpose: highlight, group, or encode a value.
4. Different colors only for different meanings; bars that differ only by name share one color.
5. Three intensities, three jobs: pale for non-data and de-emphasis (grids, tracks, other series), medium for data, bright/dark only for attention.
6. Quantity is one hue light to dark; two ramps meeting at a meaningful midpoint make a diverging scale (zero, target, average, 50%).
7. Non-data ink (axes, borders, gridlines) is just visible enough to do its job.
8. Red and green alone are invisible to about 8% of men: pair with shape, icon, position or text, or use blue/orange.
9. No visual effects: no shadows on data, no gloss, no 3D.

Balance and meaning:

- Categories look equally important: even out saturation and lightness across category colors. Spend a heavier color only on what should draw the eye.
- Colors in one chart must be distinguishable **by name** ("purple and green", not "purple and pink-purple"). Blue vs yellow is the second most common confusion after red/green.
- Check every chart under a color-blindness filter (deuteranopia, protanopia, tritanopia, achromatopsia emulation).
- Color meanings are cultural: green for gains and red for losses is reversed in some markets. Follow the reader's convention and back color with an arrow, sign or label.
- Respect `prefers-contrast: more`, forced colors, reduced transparency and dark mode.
- Semantic hues: one accent/entity hue, one money hue, warn/danger for problems. Neutral ink for everything else.

Scales (Muth):

- **Sequential** (light to dark) when no natural middle exists; readers understand "darker = more" without a key.
- **Diverging** when a meaningful middle exists; emphasizes both extremes and always needs a key.
- **Classed** (a few steps) when readers must sort items into groups/ranges or thresholds exist; **unclassed** for general patterns.

### The inverted-salience trap

A sequential scale makes low values pale. When low is the problem (attendance, uptime, conversion), the worst cell becomes the least visible; when high is the problem (cost, error rate), the healthiest cells can become the loudest. Use classed tiers whose intensity grows **toward the threshold/problem**, healthiest values palest, and one warm warning hue past the threshold with a non-color cue (underline, bold, triangle, icon).

## Heatmaps

- One hue, 3 to 5 classes at meaningful thresholds, intensity growing toward the problem; one warm tier past threshold.
- Numbers inside cells only when the matrix is small (up to about 60 cells) and every number fits with 4.5:1 contrast; otherwise color only with exact value in tooltip.
- Missing value is its own state (outline, dashed border, icon), never an empty-looking cell that reads as zero.
- Today's/latest complete column is marked; future cells are not drawn.
- Legend shows tier thresholds and the missing-state swatch in the header.

## Bullet graph and sparklines

- **Bullet graph** (Few): label left; linear scale from zero; featured measure bar about one-third of track thickness; comparative measure (target) as short perpendicular line; 2 to 5 background ranges (ideally 3) in intensities of one hue, darker for poor. Lower-is-better reverses range order. Future target gets a projected segment.
- **Sparkline**: word-sized line giving history to a number; no axes/gridlines; a dot on the last point; same window across a set; value sits beside it.

## Context: compared to what?

A number alone says nothing. Each headline number carries **one** comparison: previous period (same elapsed time), target, normal range or history. Say it in a symbol plus one or two words ("+2 vs Sep", "-15% vs last month"), with the exact baseline in the tooltip.

Rules for numbers and deltas:

- Same number agrees everywhere it appears: tile, chart, tooltip, table footer.
- Precision matches the decision: 5.2M on a card, exact in tooltip. Compact values truncate, never round up ($999,999 is $999.9K, not $1M). `<0.1%` below 0.1%.
- No data shows as "no data" / `n/a`, never a fake $0 or 0%.
- Base under about 5: grey "was 1", never a red -100%.
- Unfinished period: dashed/ghost bar or neutral "94% of yesterday", not a red drop against a full period.
- Deltas colored by meaning: lower-is-better metrics flip green/red; neutral metrics stay grey; over +/-999% shows "10x+" / "-99%".
- No `NaN`, `Infinity`, `-$0.00`, `-0%`, `1m 60s`, `1 visitors`, `0.0%` from rounding bugs.

## Misleading-chart traps

- Truncated bar axis or inflated area encoding.
- Dual y-axes on one chart.
- Rainbow palette on a single ordered series.
- Heatmap where worst cell is palest or healthiest cell is loudest.
- Pie/donut with too many slices or slices that don't sum to the whole.
- Cumulative vs period values mixed on one line without label.
- Averages hiding tiny samples or outliers.
- Comparison against a different-length or unfinished period.
- 3D, drop shadows or bevel on data marks.
- Animation that redraws from zero on filter change, hiding what changed.
- "Total" that silently excludes "Other"/nulls/categories.

## Interactive charts and accessibility

- Every chart has a text alternative: `aria-label` or caption summary with range, extremes and latest value; not a raw data dump.
- Keyboard access to values: arrow keys move a focus point, show its tooltip, visible focus mark. The hit area for pointer interaction is the whole plot height, not the thin marks.
- Spoken values put context first and speak words fully: "June 1, 36 pancakes", "5-A, 28 October, 20 of 26 present"; never "Jun" or "6-1". Large series speak in intervals ("1 to 7 June: 240 sold"), not point by point.
- Color never the only carrier (WCAG 1.4.1): add shape, icon, pattern, line style or label. Data marks need 3:1 contrast against neighbors (1.4.11); text in charts 4.5:1 (large text 3:1). Heatmap cells are exempt from 1.4.11 when color is the data, but their numbers are not.
- Respect `prefers-reduced-motion` and prefers-contrast.
- Native apps additionally provide an audio graph where platform guidance calls for it.

## Few's thirteen mistakes (checklist)

1. Exceeding one screen for the monitoring view.
2. Numbers without context.
3. Excessive detail or precision.
4. A deficient measure (unclear unit, or not what the decision needs).
5. The wrong display medium for the message.
6. Meaningless variety (a different chart type per panel to look interesting).
7. Poorly designed display media (unlabelled, 3D, badly ordered).
8. Inaccurate encoding (bars not starting at zero).
9. Poor arrangement (things to compare not side by side on one scale).
10. Important data not highlighted, or everything highlighted.
11. Useless decoration.
12. Misused or overused color.
13. An unattractive display: a busy screen is a slow screen.

---

Distilled from `abdiraimov-otabek/dashboard-design-skill` references `perception.md` and `components.md` (MIT), which summarize Stephen Few, Edward Tufte, Cole Nussbaumer Knaflic, Cleveland & McGill, Lisa Charlotte Muth and WCAG, with additional general data-visualization practice. See `THIRD_PARTY_NOTICES.md` alongside this skill.
