# Unslop Playbook

An interface looks AI-generated for two reasons: it **says too much** (labels, badges, glows, slogans) and it **measures nothing** (every gap and corner is slightly different). Delete first, then put what is left on one grid.

Keep the product's own brand, colors, fonts and framework. This is a cleanup, not a redesign.

## Workflow

1. **See it.** Open the real screens at 1440 px and 390 px with realistic data: long names, many rows, negative numbers, a failed item, an empty account. Thin demo data hides most problems.
2. **Scan the code.** `python3 scripts/scan.py <folder>` lists decoration and counts radii, gaps and text sizes in use. Hints, not verdicts.
3. **Measure each screen.** Run `scripts/measure-layout.js` in the browser console or through a browser tool. It reports gaps, corners, left edges and cards that end at different heights. Trust the numbers over your eye.
4. **Delete** (rules 1 to 10, 47 to 49, 63 to 65), then **align** (11 to 18, 53 to 55), **fix the data display** (19 to 24, 66), **cover states, forms and access** (35 to 46, 50 to 52, 59 to 62), and only then **refine the interaction** (25 to 34, 56 to 58).
5. **Critique your own result and delete once more.**
6. **Verify.** Measure again, click through the main flows with mouse and keyboard, check the phone size and dark mode if present, run the project's tests.

Report what changed per screen, and list separately anything you noticed but did not change.

## Delete

| # | Rule | Do this |
|---|---|---|
| 1 | No decoration as design | Remove glows, color gradients and blurred blobs. Flat surfaces. A soft neutral shadow sets cards apart, not a border; things that float get a deeper one. In dark mode, where shadows fade, use a lighter card surface. Keep a transparent 1px border so forced-colors mode still draws the edge. |
| 2 | No colored left borders | Show state with text or a small icon. |
| 3 | No eyebrow labels | The heading is enough: no small-caps line above it. |
| 4 | No text that repeats | If the subtitle restates the title, delete it. One title per page. |
| 5 | Badges are for exceptions | "Failed" gets a badge; "Active" on every row is plain text. |
| 6 | Emoji are not icons | One icon set, one size, one stroke. No checkmarks, stars or arrows typed as characters. |
| 7 | No fake life | No pulsing "live" dot unless something is live. |
| 8 | No invented numbers | Every figure comes from data. No made-up trends or "trusted by" counts. |
| 9 | Plain words | Say what it does, not "powered by AI" or "seamless". If a sentence works without "elevate" or "cutting-edge", delete the word. |
| 10 | Never a modal over a modal | Success is a short toast. Dialogs are for decisions. |

## Align

| # | Rule | Do this |
|---|---|---|
| 11 | One gutter | The same gap between cards, horizontally and vertically (16px works). |
| 12 | One inner padding | Every card uses the same inset, and so does the page margin (24px works). |
| 13 | One left edge | Top bar, page title and first card start at the same x, on every page, and the content keeps one width. In a form, title, labels, fields and button share that edge. |
| 14 | Rows end together | Cards side by side share top and bottom. Let the chart fill the spare height. |
| 15 | A short radius scale | At most five: tag, control, inner box, card, pill. All cards match. |
| 16 | One sidebar inset | Logo, icons, section labels and avatar share one line; so do all the labels. |
| 17 | A short type scale | About six sizes. Sentence case. Bold only for the thing you look for first. |
| 18 | One accent color | It marks the main action and the current page. Neutrals do the rest: no color per row, category or icon unless it tells you something. |
| 53 | Center by eye | An icon that measures centered can look off (a play triangle, an arrow). Nudge the icon, never the box. |
| 54 | Headings break evenly | `text-wrap: balance` on headings, so no word is left alone. |
| 55 | Space shows what belongs together | Inside a card, a label sits closer to its own field than to the next group. |

Put these in design tokens (`--gutter`, `--card-pad`, `--radius-*`, `--shadow-*`) so the next page gets them for free.

## Show data

| # | Rule | Do this |
|---|---|---|
| 19 | KPI card order | Label, number, one line of context. Same inset in each card. |
| 20 | Compare only what compares | A half-finished month against a full one is a false drop. Compare rates, or say "8 this month". |
| 21 | One axis per chart | Two scales make heights meaningless. Plot series that share a unit; show exact values on hover. |
| 22 | Numbers line up | Right-aligned, tabular figures, never broken over two lines. Drop decimals only where cents don't matter. |
| 23 | The whole row is clickable | One real link per row, stretched over it, so keyboard and screen readers still work. The row gets a quiet background on hover. |
| 24 | Buttons name the action | "Save reminder", not "OK" or "Submit". |
| 66 | One format per kind | Dates in a list are all written the same way, and so are amounts: not "Jan 4", "01/05/27" and "Friday" together, nor "$1.4k" beside "$980.00". |

## Refine

Motion is allowed when it answers a question: where did this come from, where did it go, did it work? Otherwise leave it out.

| # | Rule | Do this |
|---|---|---|
| 25 | Nested corners are concentric | Inner radius = outer radius minus the padding between them (applies when padding is smaller than the outer radius). |
| 26 | Menus grow from their button | Set `transform-origin` to the corner that touches the trigger. Start at about 97% size, not at zero. |
| 27 | Selection slides | The background of the active tab glides from the previous one. |
| 28 | Lists close gently | Fade the removed row, then close the gap. Update counters at once. |
| 29 | Confirm where the result lands | If an item moves to another tab or cart, pulse that counter once. |
| 30 | Errors point at the problem | Message beside the field, plus one short shake. Never the shake alone. |
| 31 | Show first, sync after | Only for harmless, reversible actions, and roll back if saving fails. Never for money or records others rely on. |
| 32 | Protect what can't be undone | Offer undo when possible. If not, ask first or use hold-to-delete with a keyboard equivalent. |
| 33 | Toasts stack | Several messages become one pile that opens on hover and focus, not a wall. |
| 34 | Hover is forgiving | A submenu survives a diagonal move toward it. Tooltips wait once, then the neighbors show at once. |
| 56 | A press is felt | Buttons shrink slightly while pressed (`:active`, about 97%). |
| 57 | Direction has meaning | If steps or pages slide, forward goes left and back goes right (mirrored for right-to-left). |
| 58 | Dragged items snap | Near a valid spot, the item settles into it, and the spot is visible before release. |

Limits: 100 to 300 ms for controls, once, never blocking input. Prefer `transform` and `opacity`. Ease out: start fast, end slow. Turn it off under `prefers-reduced-motion`. Dashboard data transitions (number roll, chart morph, one-shot row tint) follow `dashboard.md`.

**Skip by default on operational screens**: text that decodes letter by letter, rolling digits on load, staggered entrances, theme wipes, stretchy scrolling, 3D carousels, bounce or spring overshoot. They suit a launch page, not a screen someone uses every day.

## States

| # | Rule | Do this |
|---|---|---|
| 35 | No blank dead ends | Empty, no-results and error states say why and offer the next step. |
| 36 | Loading keeps the shape | Skeletons match the final layout. A busy button keeps its width and label and adds a spinner, or reads "Saving" then "Saved" in place. |
| 37 | The URL holds the view | Filters, tab and page number survive reload and sharing. Active filters are visible and removable. |
| 38 | Long text is expected | Wrap or truncate without breaking the layout, and keep the full value reachable. |
| 59 | A cut list looks cut | Fade the edge only while there is more to scroll. It is a hint, not decoration (rule 1). |

## Forms

| # | Rule | Do this |
|---|---|---|
| 39 | Visible labels | Every field has one. A placeholder is not a label. |
| 40 | Let the device help | Correct `type`, `inputmode` and `autocomplete`. Never block paste. 16px inputs on phones. |
| 41 | A failed submit loses nothing | Keep what was typed and focus the first error. |
| 42 | Respect the typing | Never ask for the same thing twice. Warn before losing unsaved changes. |
| 60 | Errors wait their turn | Check a field when the person leaves it, not while typing. Clear the message as soon as it is fixed. |
| 61 | Accept any format | Take spaces and dashes in phone and card numbers, then clean them up. |

## Access

| # | Rule | Do this |
|---|---|---|
| 43 | Color is never the only signal | Pair it with a word, icon or shape. |
| 44 | Keyboard does everything | Esc closes, focus returns to where it was, sticky bars never hide it. |
| 45 | Dragging is optional | Anything draggable also works by click or tap. |
| 46 | Don't fight the browser | Never disable zoom. Headings go in order. Each page has its own title. |
| 62 | Edge controls reach the edge | A control pinned to a screen edge or corner is clickable right up to it, with no dead strip. |

## More to delete

| # | Rule | Do this |
|---|---|---|
| 47 | No card inside a card | Separate with space or one divider. No outline around each row or value either. |
| 48 | No icon tiles | Drop the tinted box with an icon on every card or heading. |
| 49 | No template layout | No rows of identical feature cards. Long text is left-aligned, not centered. |
| 63 | No drawn photos | A place, product or person needs a real photo, not a gradient scene or an SVG drawing. If there is none, use a plain placeholder and say so. |
| 64 | No sparkles icon | An AI feature is named by what it does: "Summarize", "Shorten". No stars or magic wand beside it. |
| 65 | One primary button | One filled button per view, for the main action. The others are quiet. |

## Theme, formats and speed

| # | Rule | Do this |
|---|---|---|
| 50 | Dark mode is checked | If there is one, check every screen in both and set `color-scheme`. |
| 51 | Format for the reader | Dates, numbers and money follow the user's locale. Long card and account numbers show in groups (usually four). |
| 52 | Keep it light | Images have set dimensions and lazy-load below the fold. Page or virtualize long lists. A tiny blurred placeholder can hold a large image until it arrives. |

## Always

- **Nothing jumps.** Reserve the height of charts, images and messages before they load.
- **One skeleton.** Pages of one app share header, width and card structure. Reuse a component before writing one.
- **Quiet scrollbars.** `scrollbar-width: thin`, matching the surface.
- **Phones are a layout, not a squeeze.** KPIs in 2 x 2, rows stacked, no sideways scroll on the page.
- **Keep it accessible.** Text contrast 4.5:1, visible focus, labels on icon buttons, 44px touch targets.

## Operational UI defaults

Use these only where the product and brief leave a choice open. Existing tokens, components and conventions win.

- **Sidebar**: 240 to 260px fixed, solid background, 1px border-right. No floating shells, no rounded outer corners.
- **Cards**: 8 to 12px radius max, subtle 1px border, shadow max `0 2px 8px rgba(0,0,0,0.08)`. No glow, no float. (If the product's own scale is 14 to 16px, keep the product's scale consistent; do not mix.)
- **Buttons**: solid fill or simple border, 6 to 10px radius max. No pills, no gradients.
- **Typography**: clear hierarchy, 14 to 16px body, system UI or a single sans-serif chosen for the product. No mixed serif/sans.
- **Spacing**: 4 / 8 / 12 / 16 / 24 / 32px scale. Consistent. No random gaps.
- **Borders**: 1px solid, subtle color. No thick decorative borders, no gradient borders.
- **Transitions**: 100 to 200ms ease for hover, focus and selection color or opacity on standard controls; menus, popovers and panels up to 300ms. No bounce. Deliberate press and sliding-selection feedback follows rules 26, 27 and 56 and the limits above.
- **Inputs**: solid border, simple focus ring, labels above fields.
- **Icons**: 16 to 20px, monochrome or subtle color, no decorative backgrounds, one set, one stroke.

**Colour priority**: (1) project theme and tokens; (2) honour an explicit user theme choice over system preference; (3) if no palette exists, pick a restrained neutral palette and two semantic hues (see `dashboard.md` tokens); (4) never invent random combinations.

## App and dashboard slop tells

The landing-page patterns have app-side equivalents. These are what agents reach for when the screen is a dashboard or signed-in view.

| Tell | Why it fails | Fix |
|---|---|---|
| **Default dashboard shell**: sidebar, top bar, four stat cards, a chart, a table, identical before anyone asked what the screen is for | Layout picked from memory, not from the work | Name the screen's job and the one decision it supports, then build hierarchy around that. Cut sections that exist only because dashboards usually have them. |
| **Scaffold sidebar**: flat list of 8+ identical rows, active state only slightly darker, no hover/pressed, collapse clips labels, no phone trigger | The most-seen component was never designed | Group destinations with quiet labels, mark current with shape/weight plus color, keep marker when collapsed to icons. Collapse is a real button with `aria-expanded`; icon-only destinations keep accessible names; phone gets a sheet trigger with Escape and focus return; rows meet 44px target; async destinations use skeleton rows. |
| **Stat cards with invented numbers**: 12,483 / 94.2% / $48.2K / 1,204 with green "+12% this week" | Numbers are decoration and deltas are claims with no series | Use real data or none. A delta appears only when the comparison period is real and named. Label prototype values as placeholder. |
| **Filler activity feed**: "Sarah Chen updated a document..." | Invented people and events | Show real events or an honest empty state with the first action. |
| **Charts without a question**: chart with a generic title, no actionable axis | A chart is an answer; without the question it is texture | Write the question before drawing it and put it in the title ("Failed jobs per hour, last 24h"). If a sentence answers it better, use the sentence. Chart segments need 3:1 contrast against neighbors. |
| **Generic table columns**: Name / Status / Date / Actions with a three-dot menu on every row | Columns come from the component, not the data | Pick columns from the decision the user makes; put the deciding field early. Row menu holds actions that exist. |
| **Filler data in fields and columns**: "John Doe", "johndoe@example.com", "Let's build something" | Fabricated content disguised as real | Leave empty or use obvious placeholders ("Your Name", "email@example.com", "[REAL DATA]"). |
| **Placeholder empty and loading states**: "No data available" with an illustration, bare spinner, skeleton of a layout that never fills | Technically has states, tells the user nothing | Empty state says why and gives the one action that fills it. Loading says what it is loading. Error says what failed and what next. First run, filtered-to-nothing and permission denied are different screens. |

## Common mistakes

- **Restyling instead of deleting.** A prettier badge is still a badge nobody needs.
- **Fixing one page.** If the gap is wrong on one screen, fix the token, not the screen.
- **Judging spacing by eye.** 16 and 24 look alike in a screenshot. Measure.
- **Removing meaning with the decoration.** Color that carried a state needs a word in its place.
- **Trusting utility classes blindly.** Purged CSS builds drop unused classes, so a new one may do nothing. Check it on screen.
- **Polishing before deleting.** Motion on a cluttered screen is more clutter. Rules 25 to 34 and 56 to 58 come last.
- **Overriding the brand.** If the project's style guide conflicts with a rule, say so and ask.
- **Turning the whole app into the same flat grey.** Removing decoration without adding direction yields the sterile default. State the direction and set the dials.

---

Rule set 1 to 66 and mistakes adapted from `rey-molina/unslopping-ui-ux` (MIT). Operational defaults and review posture adapted from `LeoStehlik/no-slop-ui` (MIT). App and dashboard tells adapted from `miqdadbadjuber/anti-slop` (`antislop-ui`, MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
