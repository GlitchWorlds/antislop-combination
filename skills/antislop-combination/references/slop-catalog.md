# Slop Catalog

A diagnostic scan, not a ban list. Single patterns are fine when they serve a purpose and are not on the hard-ban list. What makes a design read as slop is many of these appearing together with no reason.

Two rules govern the whole catalog:

1. **Purpose test.** Before using a technique, answer: what does this serve? A hierarchy, identity, readability or data goal keeps it and the reason is written down. "It looks AI" or "it looks safe" means it goes.
2. **Hard limits (never allowed).** Fabricated numbers, testimonials or claims; dead controls and dead nav links; placeholder controls that only toast; missing empty/loading/error states; contrast failures; keyboard traps or missing focus; color as the only signal; inaccessible forms; fake "live" indicators; assets or people invented without confirmation; em dashes in product copy you write; unverified performance claims.

When a hard limit and the brand direction conflict, stop and ask instead of silently overriding.

## Visual and color

| Pattern | Telltale signs | Fix / purpose test |
|---|---|---|
| Generic blue-purple gradient | Blue to purple, blue to cyan, purple to pink, full-page colored glow | Flat surfaces. Gradients only if the brand owns them or a hierarchy job needs them. |
| Excessive glassmorphism | Blur on navbar, cards, modals, sidebar all at once | Solid backgrounds, subtle border. One floating layer may earn blur; four do not. |
| Excessive border radius | Buttons, inputs, cards, badges, modals all pill-shaped | Short radius scale; pills only for tags/status pills where meaningful. |
| Overly soft shadows | Every component floats on a large shadow | Minimal shadow or hairline border; deeper shadow only for real elevation (menus, dialogs). |
| Glow everywhere | Glow on cards, buttons, icons, badges, backgrounds, borders | Remove; state with text or icon. |
| AI default palette | Rainbow gradients, purple-and-black, neon accents, pastel blocks, radial orbs | Pick tokens from the brand or a restrained palette: neutrals + one accent + semantic colors. |
| Decorative background grid | Blueprint lines, graph paper, dot grids, thin scan lines | Remove unless it is the product's identity and stays behind the content. |
| Trend stacking | Blob + mesh gradient + glow + noise + grid + monospace + rounded UI together | Keep one device with a job; drop the rest. |
| Dark mode by default for no reason | Whole app black/neon because it looks "tech" | Follow the brand and user preference; check both themes. |
| Too many colors | 5 to 7 competing hues on one page without a system | Neutral base, one accent, semantic meaning only. |
| One accent doing everything | Accent on buttons, icons, badges, links, backgrounds, borders | Accent marks the main action and selection; everything else neutral. |
| Sterile default | Flat white/grey, generic type, no texture, no identity, over-filtered | Add direction and liveliness (see `design-direction.md`). Not slop is the floor. |
| Skeleton preview as product shot | Grey skeleton bars posed as a screenshot | Show the real product or a clearly labelled illustration. |
| Colored glows / conic gradient donuts / gradient borders | Decorative color-effects on cards, borders, charts | Solid subtle border; charts use data encoding only. |
| Blue-black "premium dark" / cyan on navy | Generic AI dark-mode palette | True neutral dark surfaces, intentional accent. |

## Layout and components

| Pattern | Telltale signs | Fix / purpose test |
|---|---|---|
| Monotonous template layout | Hero, subtitle, 2 CTAs, screenshot, feature grid, testimonials, FAQ, CTA, footer | Structure from content needs, not a remembered template. |
| Copy-paste feature cards | Identical size, height, icon, padding across all cards | Vary by content importance; if items are truly equal, use a compact list/table instead of decorative cards. |
| Nested boxes | Cards inside cards, each with border and shadow, icons boxed in tinted squares | Space or one divider; keep a group boundary only for distinct scope. |
| Bento grid | Mosaic of differently sized cards as the default section | Use only when content truly has unequal weight and each cell earns its size. |
| Uniform spacing | Every section uses the same padding regardless of content | Group related things closer; separate sections by hierarchy. |
| Fake terminal window | Styled terminal with typed-out commands as hero visual | Real product or honest demo. |
| Hero section inside a dashboard/admin | Marketing headline inside the signed-in product | One clear page title; context only if it changes understanding. |
| Metric-card grid as the default dashboard | Four identical stat cards regardless of the screen's job | Lead with the decision; keep only metrics that inform it. |
| Dead space to look expensive | Huge empty padding across operational screens | Consistent 24 to 32px padding; density appropriate to tools. |
| Mobile stacked into one long scroll | Desktop rows dumped into a long column with no hierarchy | Proper responsive layout: KPIs in 2x2, primary content first, fold secondary facts. |
| Floating card with dramatic shadow | Decorative detached shells, floating sidebars | Solid fixed shell; shadow max `0 2px 8px rgba(0,0,0,0.08)` unless genuinely elevated. |
| Pill buttons everywhere | All controls rounded-full | 6 to 10px controls; pills for filters/tags only where already the product's pattern. |
| Right-side rail with "Today" schedule | Generic filler rail | Only if the product actually needs it. |
| Zebra stripes on tables | Striped rows in a non-dense table | Clean rows, subtle hover, hairline separators; zebra only for dense scanning when the product does it. |

## Decorative elements

| Pattern | Telltale signs | Fix / purpose test |
|---|---|---|
| Generic AI icons | Sparkles, stars, magic wand, lightning, diamond, cube, robot, AI orb | Name the feature by what it does; use a consistent functional icon set. |
| Emoji as icons | Emoji in headings, buttons, status columns | One icon set, one size, one stroke. |
| Colored left stripe | Thin colored bar on cards/rows/headers as decoration | State via text or small icon. |
| Arrows on almost every button | `->` or diagonal arrows purely as ornament | Keep only where direction is the meaning (navigation, external link). |
| AI capsule badges | Pill + border + dot + glow with "AI Powered", "Beta", "New", "Secure" | Badges only for exceptions or real status. |
| Eyebrow badge above headline | Small pill/capsule or small-caps label repeating what the H1 says | Delete the eyebrow; the heading is enough. |
| Typed status dots via `::before` | Colored dots before every row label without text/shape | Inline icon/badge with accessible label; never color alone. |
| Decorative status pulse | Pulsing dot that does not reflect live state | Remove or make it truthful. |
| Generic AI typography | Large monospace headings, uppercase wide-tracked labels everywhere, mixed serif+sans | One family, clear scale, sentence case. |
| Typeface chosen without reason | Font picked because it is the AI default | Choose for brand character; popular fonts are valid with a reason. |
| Generic illustrations | Undraw/Storyset/3D blob characters, drawn "photos" | Real imagery or honest placeholder. |
| Fake terminal / emoji capability tiles | Decorative fake windows, rocket/sparkle icon tiles | Drop. |
| Animated underline inputs / morphing focus | Novel form controls in operational UI | Standard visible border/focus ring; labels above fields. |

## Copy and content

| Pattern | Telltale signs | Fix / purpose test |
|---|---|---|
| Em dash | "Fast, secure — and built for developers" | Use comma, period, colon or parentheses. Hard rule for copy you write. |
| Generic CTAs | Get Started, Learn More, Try Now, Explore, Discover, Submit, OK | Verb + object: "Send reminder", "Create report". |
| AI marketing buzzwords | AI-powered, revolutionary, next-generation, seamless, cutting-edge, effortless, supercharge, elevate, unlock | Say what it does. If the sentence survives without the buzzword, delete the word. |
| Significance inflation | "pivotal moment", "stands as a testament", "underscores its importance" | State the plain fact. |
| Fake statistics | 10K+ users, 99.9% uptime, 500M requests, 120+ countries without source | Real data or none. Label estimates. |
| Fake testimonials / avatars | AI avatars, random names/titles, invented reviews | Real people or no section. |
| Fabricated trust | "SOC 2 compliant", "ISO 27001", "300% faster", fake logos | Only with evidence; otherwise claim nothing. |
| Generic FAQ | "Is my data secure?", "Can I cancel anytime?" | Only product-specific questions users actually ask; otherwise omit. |
| Filler placeholder copy in fields | "John Doe", "Acme Corp", "Let's build something" | Obvious placeholders or empty. |
| Empty marketing microcopy in UI | "Operational clarity without the clutter", "One place to track what matters" | Direct task labels only. |
| Chatbot / assistant voice | "Great question!", "In today's fast-paced world", "It's not just X, it's Y" | Remove; state the information. |
| Rule-of-three padding | Every list has exactly three things, every claim in threes | Use the real number. |
| Two names for one thing | "Threads" vs "Referral", "debtor" vs "late payer" | One taxonomy and one word list. |

## Functionality and content honesty

| Pattern | Telltale signs | Fix / purpose test |
|---|---|---|
| Non-functional interactive elements | Buttons do nothing, dropdowns do not open, forms cannot submit | Remove or implement. Every control has a real behavior. |
| Placebo controls | Search accepts typing but does not filter, export only fires a toast | Implement the promised action; otherwise remove. |
| Happy-path-only design | No empty, loading, or error state | Add all three to every data view. |
| Dead navigation | Navbar links to pages/sections that do not exist | Real destinations only; label "Coming soon" if a placeholder is truly needed. |
| Assumed logo/profile photos | Generated logos, avatars, team photos without instruction | Ask or use clear placeholder (text logo, initial avatar). |
| Filler activity feeds | Fake people doing fake things | Real events or honest empty state. |
| CSS/source patching via script | A helper script does string replacement on `.css`/source files | Implement the feature directly in source. |
| Unlabelled estimates | Numbers presented as exact when modelled | Label estimates ("likely", "estimate") with method in tooltip. |

## Identity and originality

| Pattern | Telltale signs | Fix |
|---|---|---|
| No visual identity | Swap the logo and the design fits any product | Use the Design Read and liveliness levers; add one identity motif. |
| Clone of popular products | Unasked mimicry of Linear, Vercel, Stripe, Notion | Keep the convention where it helps usability; build identity from this product's content. |
| Sterile compliance | Clean but characterless, everything grey | Add deliberate accent, type voice, composition rhythm. |

## Motion degeneracies

| Pattern | Telltale signs | Fix |
|---|---|---|
| Endless pulses and loops | Elements bounce, float, pulse forever without user trigger | Motion only for a state change or user action. |
| Template animations stacked | Fade up + float + scale + bounce on everything | Choreograph; usually none on operational screens. |
| Count-up on load | Numbers roll/draw from zero on first paint | Final values on load; animate only later changes. |
| Bouncy data | Spring overshoot on bars/numbers | Ease-out, no overshoot. |
| Reduced-motion ignored | Animation remains under `prefers-reduced-motion` | Turn it off or make instant. |
| Hover transform on nav/cards | `translateX`/scale on nav hover | Background/border change only for operational UI. |

## Dashboard and app shapes

See `unslop-playbook.md` ("App and dashboard slop tells") for the full table: default dashboard shell, scaffold sidebar, invented stat cards, filler feed, charts without a question, generic table columns, filler data, placeholder states. Also scan for these strongly AI-associated dashboard smells:

| Smell | Instead |
|---|---|
| Sentence under every KPI number | Delta with one-word baseline; explanation in tooltip |
| Row of insight sentences | Flag the problem on the data with its action beside it |
| Radial gauge or dial | Bullet graph: bar, target line, ranges |
| Two to three slice donut as main view | Ranked list with share bars |
| Rainbow icon tiles per card | Monochrome icon squares; color only with meaning |
| Red and green as only signal | Add shape, icon or label; check color blindness |
| Native date inputs | Popover calendar with band and end caps (or keep native only if the product uses it consistently and it is accessible) |
| Symmetric card stretched half-empty beside tall neighbor | Restructure row; cards in a row hold similar content |
| "Nothing urgent" on an account with no data | Setup step; no data is not good news |
| Identical error text in every card | One page-level error note |
| Tabs scrolling sideways on phones | Shrinking segmented control or menu grid |
| Narrow centered column on a wide monitor | Wide mode that adds columns; content pages stay capped |

## What is NOT automatically slop

Do not flag these without a product reason. A house rule can still prefer otherwise, but it is taste, not slop:

- One accent color used for the primary action and selection.
- A bold palette, unusual typeface or dark theme that the brand owns.
- A single glass, gradient or glow effect that carries hierarchy and is not repeated everywhere.
- Icons from a common library (Lucide, etc.) used consistently and functionally.
- Cards and tables where they organize real, comparable content.
- Motion that explains a change and respects reduced motion.
- A dashboard with KPI tiles when those numbers truly drive the decision.

---

Adapted from `miqdadbadjuber/anti-slop` (catalog and purpose filter, MIT), `LeoStehlik/no-slop-ui` (banned patterns, MIT), `rey-molina/unslopping-ui-ux` (delete rules, MIT), and `abdiraimov-otabek/dashboard-design-skill` (dashboard smells, MIT). See `THIRD_PARTY_NOTICES.md` alongside this skill.
