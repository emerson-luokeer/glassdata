# GlassData

**Data pages with the full feel of a business-intelligence dashboard — live data, charts, and tables that read as decisions — without the weight of a BI platform.**

**Get the complete edition on Agensi:** [https://agensi.io/skills/glassdata](https://agensi.io/skills/glassdata)

## In plain words

Most data pages fail in one of two ways. Either they are assembled from loose components — a chart here, a table there, filters that only half agree with each other — and the reader has to do the thinking the page should have done. Or they are built inside a heavy BI platform, with all the machinery, cost, and slowness that comes with it.

GlassData is a skill for AI agents that build data pages, and it takes a third route: the whole page is conducted, end to end, by one closed ritual. The page starts from the question it has to answer — not from a component. It is drawn on a map before any code exists. Its tables and charts are built under a single filter system, so one filter moves everything at once. And before the page is called done, the finished screen is checked against the map, item by item.

The result is an ordinary web page: fast to open, simple to maintain, and designed to be read — not just assembled.

## The promise

A page built with this skill carries the reading quality of a well-made BI dashboard — indicators, charts, and tables that agree with each other and support a decision — while staying as light as a common web page. No embedded BI engine. No heavy dependency without a written justification. Lightness here is a limit of the method, not a preference.

## What it delivers

- **A page that answers a question.** Every page starts from a single sentence: the question the screen answers, the handful of numbers that answer it, and the reader who decides from it.
- **Tables treated as the main piece.** In data pages, the table is what the reader uses the longest — so it gets its own complete design discipline instead of being a generic block dropped in at the end.
- **Charts chosen by the data, not by decoration.** Each chart type is picked for the kind of reading it has to support, and composed into the page under one visual contract.
- **One filter system for the whole page.** A filter changes every chart and every table at the same time. No piece keeps its own private version of the data.
- **Live data with declared states.** Every piece states how it behaves while loading, on success, when empty, on error, and when only part of the data arrived — plus a visible stamp of how fresh the data is.
- **Motion on a budget, tokens under contract.** Movement is restricted to what renders cheaply and respects reduced-motion preferences; the visual identity rests on two primary colors, legible type, and a written token contract.
- **A gate before "done".** The built page is swept against its map, item by item. Anything the map asked for that the screen does not show blocks the delivery until it is fixed. In the worked example, that sweep ran 54 checks: 50 conform, 4 declared not applicable with their reasons written in, 0 divergent, 0 missing.

## Who this is for

- People who build dashboards, interactive reports, and internal data screens with the help of an AI agent.
- People who already use — or are willing to adopt — the fixed stack: **Tailwind + Shadcn UI + Framer Motion + Lucide React**.
- People whose pages will be read every day, by other people, to make decisions — not demos that impress once and are abandoned in the second week.

## Who this is not for

- **It is not a full corporate BI platform.** There is no semantic modeling, no formula language of its own, no access governance, no enterprise data layer. If you need those, you need a BI platform, with the structure — and the weight — it requires.
- **It is not a component library.** The skill ships no catalog of ready-made pieces to copy. It teaches how to decide, design, and check each piece inside a specific page.
- **It does not waive the stack.** The guidance is written for Tailwind + Shadcn UI + Framer Motion + Lucide React. Outside that stack, part of the guidance loses precision and the method no longer stands behind the result.

## The method, in outline

The ritual has four movements, always in this order:

1. **Read** — define the reading before any component: the question, the central numbers, the reader.
2. **Map** — draw the page before writing it: an allocation map of what goes where and why, a spec sheet for each table, a chart chosen for each dataset, and the page's visual contract, closed.
3. **Build** — build to the map, piece by piece: tables first, charts and indicator cards under the same filters, the states of every piece, and the data's freshness stamp.
4. **Sweep** — check the finished page against the map, item by item. Position, order, or hierarchy that was asked for and not applied fails the delivery until corrected.

Two locks hold across all four movements: the **lightness lock** (the page stays as light as an ordinary web page — ideas that break the budget get simplified, never the other way around) and the **anti-generic directive** (the page must look designed for that data and that reader — never a stock template with the text swapped).

That is the outline. The full method — the complete rules of each movement, the table design discipline, the chart-selection criteria, the filter and state systems, the token contract, the blank templates, and a complete worked example carried from map to sweep — lives in the full edition of the skill. It is not in this showcase: this page exists so you can judge the writing, the structure, and the standard the method holds — not to teach the method itself.


## The family

GlassData is one of four skills built together, on the same method spine. In the family's order:

- **CodeLine** — Programming: the machinery — how code is born, is controlled, runs, and is assembled into an application. ([repository on GitHub](https://github.com/emerson-luokeer/codeline) · [CodeLine on Agensi](https://agensi.io/skills/codeline))
- **VivoMap** — the living map that links the construction's decisions, screens, and functions. ([repository on GitHub](https://github.com/emerson-luokeer/vivomap) · [VivoMap on Agensi](https://agensi.io/skills/vivomap))
- **DataKeep** — Back-end: where data lives with guarantees, and through which everything goes live. ([repository on GitHub](https://github.com/emerson-luokeer/datakeep) · [DataKeep on Agensi](https://agensi.io/skills/datakeep))
- **GlassData** — Front-end: the interface — whole websites that present data, with tables, charts, and panels as the core. ([GlassData on Agensi](https://agensi.io/skills/glassdata))
- **VivoPlant** — The complete package: the four together, mounted and checked against each other. ([repository on GitHub](https://github.com/emerson-luokeer/vivoplant) · [VivoPlant on Agensi](https://agensi.io/skills/vivoplant))

Each one is complete on its own, and each one points to the next, so the four complete each other. Together, they hand work to each other through declared contracts — and the map keeps the whole set visible. The four together also form **VivoPlant**, the complete package. Every sister's showcase and store page are linked above.

## Declared limits

- **Page layer only.** The skill designs and builds the interface. It declares the data contract the page needs, but it does not design databases, APIs, or business rules.
- **No ready-made themes.** The visual contract is built per page, from defined rules and limits. There is no visual skin to apply without deciding.
- **The result depends on the data.** The skill stands behind reading, structure, and finish. The quality of the decision a page supports depends on the quality and freshness of the data behind it.

## License

Showcase excerpt — © 2026 Emerson Luokeer, all rights reserved. The complete edition is sold on Agensi — see [`LICENSE`](LICENSE).
