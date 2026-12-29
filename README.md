# Antislop Combination

**One merged agent skill that unslops vibe-coded interfaces and builds dashboards that look designed, not generated.**

Antislop Combination combines five open-source anti-slop skills into a single agent skill: one workflow, one reference set, one Delivery Gate. It works with any coding agent that reads `SKILL.md` files, including OpenCode, Claude Code, Codex CLI, Cursor, Gemini CLI and Copilot.

## What it combines

| Source | License | What was merged |
|---|---|---|
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | MIT | Purpose filter, hard rules, liveliness dials, Delivery Gate, UI / human / layout-mobile / copy / code rule sets, app and dashboard slop tells |
| [rey-molina/unslopping-ui-ux](https://github.com/rey-molina/unslopping-ui-ux) | MIT | The delete-first 66-rule cleanup playbook, `scan.py`, `measure-layout.js`, BEFORE/AFTER workflow |
| [abdiraimov-otabek/dashboard-design-skill](https://github.com/abdiraimov-otabek/dashboard-design-skill) | MIT | One-question dashboards, tokens, layout, components, ten playbooks, eight layouts, data perception, motion, screenshot QA (known totals, words audit, salience test) |
| [LeoStehlik/no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) | MIT | Restrained operational UI defaults, banned patterns, review checklist, PASS / REVISE / ESCALATE verdicts |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 | Surface modes, refinement vs redesign, cognitive-load review, 10-heuristic critique scoring (0 to 4), P0 to P3 severity; condensed and rewritten |

Not bundled, because their licenses do not permit copying: [datavizlouis/viz-inspector](https://github.com/datavizlouis/viz-inspector) (no license) and [gustavo-henriq/antislop-ui-ux-skill](https://github.com/gustavo-henriq/antislop-ui-ux-skill) (all rights reserved). Both are linked as optional companions below.

## What it changes

| Without it | With it |
|---|---|
| Glow, gradients, eye-brow labels, pill buttons everywhere | Flat surfaces, one heading, one accent, short radius scale |
| Spacing by eye; 9 gaps, 7 radii, 11 font sizes | Measured one gutter, one card inset, one left edge, one scale |
| Sentence under every KPI number | Delta with a one-word baseline; explanation in tooltip |
| Fake metrics, avatars, testimonials and activity feeds | Real data or visibly labelled placeholders |
| Red `-100%` when 1 becomes 0 | Grey "was 1" |
| Rainbow heatmap where the worst cell is palest | Classed tiers, warm problem tier, non-color cue |
| Radial gauge | Bullet graph |
| Two y-axes on one chart | One axis per chart, same unit series |
| Native date input in a custom dashboard | Popover calendar with range band and end caps |
| "No data available" with an illustration | Empty state that says why and gives the next action |
| "Looks fine" | Click-through evidence, known totals, words audit, salience test, Delivery Gate PASS |

## Install

### Any agent via skills CLI

```bash
npx skills add GlitchWorlds/antislop-combination -g -a opencode
```

Use `-a` with your agent(s), for example `-a opencode`, `-a claude-code`, `-a codex`, `-a cursor`. Omit `-a` to choose interactively.

### Claude Code plugin

```text
/plugin marketplace add GlitchWorlds/antislop-combination
/plugin install antislop-combination@antislop-combination
```

### Manual

Copy `skills/antislop-combination/` into your agent's global skills directory:

- OpenCode / generic: `~/.agents/skills/antislop-combination/`
- Claude Code: `~/.claude/skills/antislop-combination/`
- Project-level: `.agents/skills/`, `.opencode/skills/` or `.claude/skills/` inside the project

Verify the folder contains `SKILL.md`, `references/`, `scripts/`, `LICENSE`, `THIRD_PARTY_NOTICES.md` and `licenses/`.

## Usage

```text
Unslop this dashboard with Antislop Combination. Keep our tokens and framework.
Measure the layout first, fix the slop, then run the Delivery Gate.

Use Antislop Combination to critique this page. Read-only: do not edit files yet.

Build an MRR dashboard for operators with Antislop Combination. Pick two layouts
for me, use real data from these queries, and verify known totals before finishing.

Review this form for accessibility and states only. Use Antislop Combination.
```

The skill routes itself into one of three modes:

| Mode | When | Deliverable |
|---|---|---|
| **REVIEW** | "critique", "audit", "is this good?" | Read-only report: verdict, strengths, ranked findings with P0 to P3 and evidence, heuristic score, untested items |
| **UNSLOP** | "unslop", "clean up", "looks vibe-coded" | Cleaned existing interface, brand preserved: delete first, align, fix data, states, access, refine motion; report changes and gate result |
| **BUILD** | "build", "redesign" | New screen or redesign: Design Read and dials, question-first dashboard, tokens, components, states, screenshot QA, gate result |

## What's inside

```text
skills/antislop-combination/
├── SKILL.md                          # entry point: modes, workflow, Delivery Gate, routing
├── LICENSE                           # MIT license for this repository's own work
├── THIRD_PARTY_NOTICES.md            # source, license and file-level attribution
├── licenses/                         # upstream MIT and Apache-2.0 texts, Impeccable NOTICE
├── references/
│   ├── unslop-playbook.md            # 66 rules, operational defaults, app/dashboard tells, mistakes
│   ├── slop-catalog.md               # AI slop patterns, tells, fixes, "not slop" cautions
│   ├── design-direction.md           # brief wins, surface modes, Design Read, dials, liveliness
│   ├── dashboard.md                  # dashboard workflow, layouts, tokens, components, playbooks, motion
│   ├── dataviz.md                    # encoding ladder, chart chooser, color, axes, accessibility, traps
│   ├── states-accessibility.md       # states, forms, keyboard, contrast, responsive, semantics
│   ├── copy-and-code.md              # UI copy rules, copy slop, code comment hygiene, source discipline
│   ├── critique-audit.md             # cognitive load, 10 heuristics, P0 to P3, review checklist, report format
│   └── verification.md               # click-through, known totals, words audit, salience, screenshots, Gate
└── scripts/
    ├── scan.py                       # stdlib Python static hints for decoration and scale sprawl
    └── measure-layout.js             # read-only browser snippet: gaps, radii, alignment, overflow
```

## Scripts

```bash
# Optional static scan (Python 3.9+, stdlib only)
python3 skills/antislop-combination/scripts/scan.py <folder> [--strict]

# --strict exits 1 when hints or over-limit scales exist. Findings are hints, not verdicts.
```

`measure-layout.js` is a self-contained IIFE for the browser. Paste it into DevTools on the rendered page or evaluate it with a browser tool. It returns:

```js
{ problems: [...], details: { cards, gaps, radii, titleX, cardX, textSizes, overflow } }
```

An empty `problems` list means the grid is even. Read-only: it changes nothing on the page.

## Design principles

- **The brief and the product win.** Existing tokens, components, brand choices, requirements, accessibility and data correctness outrank every default here.
- **Review means read-only.** No edits, installs or scaffolding until the user approves fixes.
- **Delete before restyling.** A prettier badge is still a badge nobody needs.
- **Measure, don't guess.** 16px and 24px look the same in a screenshot. Use the measurer.
- **No slop is the floor, not the goal.** A clean but sterile screen fails; direction, one focal point, one accent and an identity motif are required.
- **Proof before claim.** The Delivery Gate needs evidence: click-through list, measured layout, known totals, inspected screenshots. Untestable items are reported as `NOT VERIFIED`, never as PASS.

## Optional companions

These are not bundled:

- [pbakaus/impeccable](https://github.com/pbakaus/impeccable): full design-director CLI and deterministic detector (`npx impeccable install`). Great alongside this skill if you want its command set and browser overlay.
- [datavizlouis/viz-inspector](https://github.com/datavizlouis/viz-inspector): data-viz inspection skill for BI dashboards (no license, review terms before use).
- [gustavo-henriq/antislop-ui-ux-skill](https://github.com/gustavo-henriq/antislop-ui-ux-skill): wireframe-first unslop skill for Claude Code, Codex and OpenCode (all rights reserved; linked for reference only, do not copy without permission).
- [abdiraimov-otabek/dashboard-design-skill](https://github.com/abdiraimov-otabek/dashboard-design-skill): includes ten playbooks' full references, React/Tailwind snippets and SwiftUI notes beyond what is summarized here.
- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop): full multi-skill system with CLI, pixel QA scripts and settings.

## Credits and license

This repository is an original synthesis with adapted rules and copied scripts from the MIT and Apache-2.0 projects listed above. Full attribution, file-level mapping and license texts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [`licenses/`](licenses/). The same notice, license and license texts also ship inside [`skills/antislop-combination/`](skills/antislop-combination/) so installed and manually copied skills retain them; the root copies are byte-identical.

New work in this repository is [MIT licensed](LICENSE).
