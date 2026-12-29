# Copy and Code Hygiene

Product copy is interface, not decoration. It should name things, give actions, explain states and get out of the way. The same standard applies to code comments: they are for the next engineer, not for performing effort.

## UI copy rules

- **Plain words first.** Say what it does. If a sentence works without "elevate", "seamless" or "cutting-edge", delete the word.
- **No em dashes in copy you write.** Use comma, period, colon or parentheses. (Supplied user copy and identifiers stay intact; if the owner's writing sample uses em dashes, ask before changing it.)
- **One title per page, sentence case.** No eyebrow labels, no subtitle that restates the title, no slogans inside tools.
- **Buttons name the action**: "Save reminder", "Send invoice", "Retry sync", never "OK", "Yes", "Submit", "Click here". One primary action per view.
- **Labels are visible labels**, not placeholders. One word per concept across the product (keep a word list: "debtor" never becomes "late payer").
- **One format per kind**: dates in a list are written the same way; amounts too. Follow the reader's locale for dates, numbers and money. Long card/account numbers show in groups (usually four).
- **Errors**: say what went wrong and what to do next, beside the field or in a page-level note. No "Oops", no raw error codes as the message, no repeated error in every card.
- **Empty states**: say what will appear and how to get it ("Payments appear here after the first one is taken" + "Take payment"), not whimsy or "No data available".
- **Toasts/confirmations**: short, specific, in place, non-blocking. "Reminder sent to 3 parents", not "Success!".
- **No fake content**: no lorem ipsum in shipped UI, no realistic invented names, companies, testimonials, stats or activity. Use obvious placeholders (`Your Name`, `email@example.com`, `[REAL DATA]`) or empty.
- **Avoid middle dots and em dashes as separators in new UI copy**; use spacing, short labels or separate groups. Keep supplied text and required notation intact.
- **Words audit (dashboards)**: target zero sentences on screen outside tooltips and empty states. Allowed: names, numbers, units, one- or two-word baselines, legend labels, button verbs, 1 to 2 word status chips. Anything longer goes into a tooltip or is deleted.

## Copy slop catalog

| Pattern | Sounds like | Write instead |
|---|---|---|
| Empty AI vocabulary | "seamless", "effortless", "supercharge", "unlock", "elevate", "AI-powered", "next-generation", "revolutionary", "cutting-edge", "game-changing" | The concrete capability: "syncs every 5 minutes", "imports CSV" |
| Significance inflation | "pivotal moment", "stands as a testament", "underscores the importance", "marks a new era" | The plain fact with a date or number if real |
| Empty social proof | "trusted by thousands", "loved by teams", "10K+ users" with no source | A real named customer or nothing |
| Weasel attribution | "experts say", "studies show", "industry-leading" | Name the source or remove the claim |
| Fake-candid opener | "Honestly?", "Let's be real", "Here's the thing" | Start with the point |
| Chatbot opener/closer | "Great question!", "In today's fast-paced world", "I hope this helps!" | Just the answer |
| Signposting | "Let's dive in", "Here's what you need to know", "In this article" | The content itself |
| Teaser reveal | "But there's a catch...", "Here's the kicker" | Say the catch |
| Faux-intimate address | "You're not alone if you've ever...", "We've all been there" | State the problem directly |
| All-caps emphasis / stacked adjectives | "REVOLUTIONARY. SIMPLE. FAST." | One concrete claim per line |
| Rule of three padding | Every list or headline forced into three items | Use the real count |
| Negative parallelism | "It's not just a dashboard, it's a command center" | Say what it is |
| Aphorism / mic-drop | "Because clarity isn't a feature. It's a mindset." | Delete |
| Staccato drama | "Fast. Secure. Built for you." on every card | One informative label |
| Synonym cycling | "dashboard", "panel", "console", "hub" for one thing | One word per concept |
| Summary echo | Repeating the whole section in a closing sentence | Delete the echo |
| Fabricated specifics | Precise numbers, dates or quotes with no source | Real data, or no number |
| Speculative gap filling | Inventing details the brief never supplied | Ask or label placeholder |
| Persuasive authority trope | "As any experienced operator knows..." | State the fact |
| Temporal runway | "In an era of...", "As AI reshapes..." | Direct context or nothing |

## Microcopy check

- Would a busy operator understand the label in one scan, without jargon?
- Does the button say what happens next?
- Does the empty/error state answer "why" and "what now"?
- Does the copy survive translation (longer strings, no idioms, no hard-coded abbreviations)?
- Is every number, name and claim real or visibly marked?
- Could any sentence become a shape, tooltip, icon or nothing? If yes, do that.

## Code comments

Delete comments that add nothing:

- Decorative separators (`// ===== SECTION =====`), banners and ASCII art.
- Restating the obvious (`// increment counter` above `count++`; `// return result`).
- Workflow narration (`// now we loop through users` on every block) and line-by-line narration of self-explanatory code.
- Empty labels (`// handle edge case` with no explanation of which).
- Vague placeholders (`// TODO: fix this later`) without what/why/owner.
- Signature echo: parameter docs that only repeat the names and types.
- Decorative emoji, end markers (`// end of function`), changelog comments ("added in v2.1", "FIX: ticket 123" when git holds it).
- Excuse comments that justify a bug instead of fixing it.

Keep and write comments that carry information the code cannot:

- **Why**, constraints, invariants, non-obvious ordering, tradeoffs ("Sort is required before merge; backend assumes stable IDs").
- External references: issue links, spec sections, browser quirks, workarounds with expiry conditions.
- Public API docstrings and generated docs where the project expects them.
- Warnings about destructive or non-obvious side effects.
- Short section markers only when a file is genuinely too long to navigate otherwise; delete them otherwise.
- Match the project's comment voice. A short, direct sentence beats a paragraph of performance.

Bad:

```js
// Loop through all users and check if they are active
for (const user of users) {
  // Check if active
  if (user.active) {
```

Good:

```js
// Inactive users are skipped: billing records must stay append-only (see ADR-12).
for (const user of users) {
  if (user.active) {
```

## Source discipline

- Never implement a UI feature by running an external script that rewrites CSS or source with string replacement. Build it in source; delete leftover patch scripts.
- No dead controls, fake handlers, hard-coded demo arrays presented as real data, or `TODO` placeholders in shipped states. If a placeholder is unavoidable, label it visibly and mark it in code.
- Reuse existing components, tokens and utilities before adding new ones. Match surrounding naming and style. Keep the diff within scope.
- Run the project's build, lint, typecheck and tests before claiming success. Report exact commands and observed output.

---

Adapted from `miqdadbadjuber/anti-slop` (R-02 copy rule, antislop-copywriting patterns, antislop-code, MIT), `rey-molina/unslopping-ui-ux` (copy rules 9, 24, 66, MIT), `LeoStehlik/no-slop-ui` (copy checklist, MIT), and `abdiraimov-otabek/dashboard-design-skill` ("Words that remain", MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
