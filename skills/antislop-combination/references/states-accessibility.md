# States, Forms and Accessibility

A UI that only works on the happy path, with a mouse, on a fast connection, in one theme, is unfinished. This file is the checklist for the rules in the playbook; it applies to every mode.

## States

Every data view needs these states, designed and reachable:

| State | What the reader needs | Avoid |
|---|---|---|
| **Empty (first run)** | What will appear here and the one action that fills it ("No jobs yet. Run a sync to see results here" + button) | "No data available", random illustration, fake sample metrics, an all-clear on an account with no data |
| **Empty (filtered to nothing)** | The active filters as removable chips + "Clear filters" | Pretending the whole product is empty; losing the filters |
| **Loading** | Skeletons that match the final layout's size and shape, or a busy button that keeps its width and label and adds a spinner / reads "Saving" then "Saved" | Bare spinners replacing whole sections, layout jumps, full-page skeletons that never match the real content |
| **Stale while refreshing** | Keep old data visible but dimmed (`opacity-40 pointer-events-none` or similar); never flash zeros; ignore out-of-order responses | Flicker, two competing spinners, old response overwriting a newer one |
| **Error** | What failed, what to do next, retry action; one page-level note, even when old data stays visible | Repeating identical error text in every card, raw error codes as the message, "Oops" |
| **Partial failure** | Mark only the failed panel; rest of the page stays usable | Blanking the whole page for one failed widget |
| **Tiny data** | Grey "was N" deltas, no percentages on bases under about 5, honest "no data yet" | -100% on 1 -> 0, wild percentages from tiny bases |
| **Permission denied** | Say who can grant access and how; offer request access if possible | Same generic empty state as "no data" |
| **Sample/demo data** | Clear SAMPLE banner with "Hide sample"; never mixed with real numbers | Sample numbers looking like production data |
| **Long content** | Wrap or truncate with full value reachable (title/tooltip/expand); long names and locale strings tested | Breaking layout, hiding the full value, truncating names while decorative chips stay |

Global state rules:

- Reserve height for charts, images and messages before they load; nothing jumps.
- One skeleton system across the app: shared header, width and card structure; reuse components.
- The URL holds the view: filters, tab and page number survive reload/share; active filters visible and removable.
- Optimistic UI ("show first, sync after") only for harmless, reversible actions, and roll back on failure. Never for money or records others rely on.
- Protect irreversible actions: offer undo when possible; otherwise confirm or use hold-to-delete with keyboard equivalent.

## Forms

- **Visible labels** for every field. A placeholder is not a label. Labels above fields.
- **Let the device help**: correct `type`, `inputmode`, `autocomplete` (name, email, tel, one-time-code, current-password, new-password, cc-number...). Never block paste. Inputs at least 16px on mobile to prevent iOS zoom.
- **Validate on blur**, not while typing; clear the error as soon as it is fixed. Errors sit beside the field with one short shake at most, never shake alone; move focus to the first error on failed submit.
- **A failed submit loses nothing**: keep typed values. Never ask for the same information twice in one flow. Warn before losing unsaved changes.
- **Accept any format**: allow spaces and dashes in phone and card numbers, normalize afterward. Show format hints where needed.
- **No novelty controls**: no animated underline inputs, no floating labels that vanish, no custom dropdowns where native selects are clearer. Simple border, simple focus ring.
- Buttons name the action ("Send reminder", "Save changes"), not "Submit"/"OK". One primary button per view; the rest quiet.
- Every form control needs an accessible name, state (required, invalid, described-by error message), and keyboard operation.

## Keyboard and focus

- Everything interactive is reachable and operable by keyboard in visual order: `Tab`/`Shift+Tab`, `Enter`/`Space`, arrow keys in composite widgets, `Escape` to close menus/dialogs.
- Every focused element has a clearly visible focus indicator. Never `outline: none` / `outline: 0` without an equal or better replacement; use `:focus-visible`.
- Modals and drawers trap focus while open, close on Escape, and return focus to the trigger. Clicking outside closes menus. No focus leaking behind overlays.
- Sticky headers/bars must not hide the focused element; add scroll padding if needed.
- Hover-only interactions have tap and keyboard equivalents. Dragging is optional: anything draggable also works by click/tap/keyboard.
- The hit area of interactive charts is the whole plot height; arrow keys move a focus point and show its tooltip with a visible mark.
- Edge controls reach the edge: a control pinned to a screen edge/corner is clickable right up to it, with no dead strip.

## Contrast and color

- Text: 4.5:1 for normal text, 3:1 for large text (18pt regular or 14pt bold / about 24px or 18.66px). Verify with a contrast formula or tool, including text over images/gradients; check every surface it sits on (card, hover, page) in both themes.
- Non-text: 3:1 for interactive component boundaries, focus indicators and status indicators against their background. Chart data marks need 3:1 against neighbors.
- Never use color alone to convey meaning (error, success, status, required, chart series). Pair with text, icon, shape, line style or pattern. Deltas get an arrow and word ("+13% vs last week").
- Muted text tokens must be tested on every surface, not just the card.
- Forced colors (`forced-colors-mode` / Windows high contrast): keep borders on cards/controls transparent-visible (e.g., a transparent 1px border) so edges still render; test focus and status marks.
- Dark mode is checked if shipped, on screenshots by setting the app's own theme as well as system preference; set `color-scheme`.
- Avoid pure #000 on pure #fff if the product uses softer neutrals; contrast and consistency matter more than the recipe.

## Motion and preference

- Motion answers a question (where from, where to, did it work) or shows a state change; otherwise omit.
- `prefers-reduced-motion: reduce` makes every non-essential movement instant or a short opacity fade. Nothing the reader needs is carried by motion alone.
- Nothing auto-plays in a loop; anything moving longer than 5 seconds needs a pause control.
- Operational control transitions: 100 to 300ms, ease-out. Hover, focus, press and selection color/opacity changes stay within 100 to 200ms; menus, popovers and panels may take up to 300ms. No bounce or spring overshoot on data.
- Transform feedback stays within the refine rules (`unslop-playbook.md` rules 25 to 34 and 56 to 58). On operational controls the common cases are a menu growing from its trigger (97% to 100%, rule 26), a selection indicator sliding between tabs (rule 27), `:active` press feedback scaling to about 97% (rule 56), and one short error shake (rule 30). No hover lifts, slides, scales or parallax on nav or cards.
- Dashboard data transitions are the one exception to the control budget: changed numbers and chart morphs run up to 500ms and a new-row tint is a one-shot fade up to 1.5s (see `dashboard.md` motion). Nothing loops or blocks input, and reduced motion turns all of it off.

## Responsive and mobile

- Layout reflows into a distinct mobile state, not a squeezed desktop. Define states across the width range (phone, tablet, small laptop), not only two endpoints.
- No horizontal page scroll at 375px (`document.documentElement.scrollWidth === innerWidth`). Text wraps or truncates; long strings in flex rows use `min-width: 0` and `flex-shrink: 0` on siblings/controls; nothing clips.
- Multi-column grids collapse and stack; sizes (type, padding, gaps, section heights) use a mobile scale rather than desktop values squeezed.
- Wide data tables reflow into rows/cards or sit inside an isolated scroll container with a visible scroll cue.
- Navigation reflows into a phone pattern (menu grid/sheet, bottom nav only when appropriate) instead of a squeezed desktop row or sideways-scrolling tabs. Sticky bars respect safe areas and never cover content.
- Touch targets at least 44 x 44px (24px minimum with enough spacing per WCAG 2.2 where space is constrained; 44px is the product default) with spacing between adjacent targets.
- Hover-only actions have visible tap equivalents. Forms: 16px inputs; mobile keyboard never covers the focused field.
- Text can resize to 200% without clipping or loss; support reflow at 320px CSS width (400% zoom on 1280px).
- Never disable zoom (`user-scalable=no`, `maximum-scale=1` forbidden). Do not fight browser shortcuts.

## Semantics and naming

- Use native elements: `<button>` for actions, `<a href>` for navigation, `<label>` for fields, `<table>` for tabular data, `<dialog>` or proper dialog semantics for modals. A clickable `div`/`span` needs full keyboard and semantic repair or should be replaced.
- Every interactive element has an accessible name. Icon-only buttons get `aria-label` or visually hidden text; the icon gets `aria-hidden="true"`. Every image has `alt` (empty `alt=""` if decorative).
- `cursor: pointer` on enabled interactive elements, `not-allowed` on disabled; distinct hover, active and disabled states, never color alone.
- Do not write ARIA that contradicts the native role. Prefer native HTML first; add ARIA only where semantics cannot be native (tabs, comboboxes, switches, expanded/collapsed state).
- Whole-document pages: `<html lang>`, unique `<title>`, landmarks (`header`, `nav`, `main`, `footer`), one `h1`, no skipped heading levels.
- Live regions for async status/errors where appropriate; avoid noisy announcements.
- Modals: labelled title, focus trap, Escape, focus return, inert background.

## Charts and data-view accessibility

- Every chart has a text alternative / `aria-label` summary (range, extremes, latest value) and, for interactive charts, keyboard-navigable data points.
- Spoken values lead with context and spell words out ("June 1, 36 pancakes", not "Jun 6-1").
- Heatmap cells have accessible names carrying row, column and exact value; missing cells announce as missing.
- Data marks meet 3:1 non-text contrast; series are distinguishable without color (shape, pattern, line style, direct labels).
- Don't hide essential text inside `title` attributes only; use accessible tooltips that show on focus and dismiss on Escape.

## Accessibility evidence checklist

Before claiming accessible:

- [ ] Contrast verified for text, controls, focus and chart marks in every shipped theme.
- [ ] Tab through the full page: order logical, focus always visible, dialogs trap/return focus, Escape works.
- [ ] Screen-reader spot-check (or accessible tree inspection) for main flows: names, states, errors, chart summaries, table headers.
- [ ] 200% text resize and 320px reflow without clipping or horizontal scroll.
- [ ] Forms: labels, autocomplete, validation, error recovery, paste allowed, mobile input sizing.
- [ ] Reduced motion, forced colors and prefers-contrast behave.
- [ ] No Lighthouse/axe score claimed as conformance proof. Automated tools catch a subset; report what was actually tested.

---

Adapted from `miqdadbadjuber/anti-slop` (antislop core/antislop-human/antislop-layoutmobile rules, MIT), `rey-molina/unslopping-ui-ux` (states, forms, access rules 35 to 46, 59 to 62, MIT), `LeoStehlik/no-slop-ui` (review checklist, MIT), and `abdiraimov-otabek/dashboard-design-skill` (chart accessibility, MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
