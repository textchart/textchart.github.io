---
title: "Emoji charts: when they work, what they cost"
nav: "Emoji charts and what they cost"
desc: "Thirteen of the fourteen forms have an emoji version — the line chart is the one that has none, because a line is carried by height and box drawing. What the swap costs: one glyph is two cells, the shape comes last, colour is never the only encoding."
group: how
order: 2
---

<!--
Second article: emojichart — the same forms, drawn with emoji (a trend, a dot plot and a box plot cannot be done in emoji; the article says why).
First is characters (textchart), third is ASCII lines (asciigraph).
-->

Drop 🟦🟩🟨 into a table cell and the colour does the talking. Tables are where emoji earns its keep.

It also costs three things: one glyph takes two cells, colour cannot carry a value on its own, and some shapes cannot be drawn at all — and the three do not cost the same in every form. The backend draws **fourteen** forms; **thirteen of them have an emoji version**, and the line chart is the one that does not — a line is carried by height and box drawing, and emoji has neither.

> The same forms in characters are in the first article: [all forms](/docs/visualizations/all-forms/). The complete list of flags is in [what you get](/docs/overview/what-you-get/).

## What emoji costs

**One glyph is two cells.** The backend measures width in display cells, and an emoji occupies two of them. The same 🟦 is one cell in one terminal and two in another, so a row aligned with spaces leans as soon as one glyph is wider than the next. Three consequences:

- **emoji goes in table cells** — the table does the aligning;
- **code blocks use the character version**;
- **an emoji row is label · numbers · shape**: the numbers first, the shape last, so whatever width the shape takes cannot push another column out of line.

The reordering applies to the row-shaped forms the emoji mode redraws — a bar, a pictogram, a bullet, a diverging bar, a funnel. A sparkline keeps its shape in front of its numbers, because its glyphs are one cell wide and there is nothing to misalign; a stacked bar is a single row of glyphs, and its numbers live in the legend underneath.

**Colour carries the value, and the legend carries the meaning.** Emoji has no ramp of one hue: the character set goes `·░▒▓█`, light to dark in a single colour, while the emoji set is `⬜🟦🟩🟨🟧` — a rainbow, and a rainbow cannot be read as a scale. So a level in emoji *is* a colour, and a colour-blind reader cannot tell 🟩 from 🟥. The rule the backend holds to is that **colour is never the only encoding**: where a colour can mean more than one thing, the output names it. The stacked bar's legend gives every segment its label, its share and its absolute value; the heatmap's legend gives every level; the pictogram's legend says what one glyph is worth; the matrix legend names the states. Where one colour can only mean one thing — a bar, a bullet, a funnel, a gantt — no legend is needed, because the number beside the shape says what it is. The diverging bar is the one form that encodes the sign twice: 🟦 / 🟥 for colour, and left or right of the zero line for direction.

**Some things emoji cannot draw.** A trend needs height, a dot needs to be small, a box plot needs thin lines — emoji has none of those. For those three, the emoji version is the character version, and each section says why. The line chart is the fourth: it has no emoji version at all.

## The thirteen forms in emoji

Thirteen of the fourteen forms have an emoji version; the line chart, the fourteenth, does not, because a line is carried by height and box drawing. Of the thirteen, three — the sparkline, the dot plot and the box plot — render exactly as the character version, because the shape needs height, a small dense mark, or thin lines.

| form | in emoji mode | what it costs |
|---|---|---|
| bar | 🟦 / ⬜ | half the glyphs for the same visual width; the smallest bar is one glyph, i.e. two cells |
| stacked | one colour per segment | the legend has to name every segment |
| sparkline | unchanged — `▁▂▃▄▅▆▇█` | nothing: a trend is carried by height |
| dot | unchanged — `●` | nothing: the points are one cell each |
| heatmap | `⬜🟦🟩🟨🟧` | a rainbow instead of one hue, and a row twice as wide |
| pictogram | 🟩 | twice as wide as the character row |
| matrix | `✅ ⚠️ ❌` | two cells per cell; the header still sets the column width |
| gantt | 🟦 / ⬜ | the scale label is cut to two cells |
| bullet | 🟦 / ⬜ + `▏` | the marker is one cell inside a two-cell slot, so the row ends one cell short |
| diverging | 🟦 / 🟥 + `│` | the sign is encoded twice; the empty half is filled with ⬜ |
| funnel | 🟦 | not halved: the emoji bar is twice the visual width |
| box plot | unchanged — `├─┤▮` | nothing: the frame needs thin lines |
| quadrant | `🟦🟩🟨🟧` + a symbol | the grid cell is three cells wide instead of two |

The bill is always those two cells. Three forms are untouched, four are halved so the visual width holds, three double in width, and three pay in their own way: the matrix spends two cells per cell, the gantt's scale label keeps two cells, the quadrant grid cell is three wide.

### 1. Bar

{{fig:emoji:repo-langs}}
{{fig:emoji:gonet-code-stats}}

**The cost**: the emoji bar is half as many glyphs for the same visual width — twelve emoji where the character bar has twenty-four cells, and the drawn area never goes below four glyphs. A narrow bar does not collapse: the row is still twelve glyphs wide, and the smallest non-zero value still gets one filled glyph, which in emoji is two cells. The smallest visible step doubles.

The same data in both modes, with `--mode emoji` (or its alias `--mode table`):

```console
$ textchart apply demos/repo-langs.json
Go         █████████████░░░░░░░░░░░     18,420   55.7%
TypeScript ███████░░░░░░░░░░░░░░░░░      9,310   28.2%
Shell      ██░░░░░░░░░░░░░░░░░░░░░░      2,740    8.3%
Python     █░░░░░░░░░░░░░░░░░░░░░░░      1,610    4.9%
docs       █░░░░░░░░░░░░░░░░░░░░░░░        980      3%

$ textchart apply demos/repo-langs.json --mode emoji
Go             18,420   55.7% 🟦🟦🟦🟦🟦🟦🟦⬜⬜⬜⬜⬜
TypeScript      9,310   28.2% 🟦🟦🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜
Shell           2,740    8.3% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
Python          1,610    4.9% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
docs              980      3% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
```

In emoji mode the shape moves to the end of the row and the numbers move up front; in character mode the shape sits in the middle. Skip it in a terminal (not enough width), and skip it when there is a single row: one emoji is two cells, and with nothing to compare against there is no shape.

### 2. Stacked bar

{{fig:emoji:release-notes}}
{{fig:emoji:gonet-share}}

One colour per segment, and the legend has to say which is which — colour is the only encoding here, so the legend is the whole key. The legend line gives each segment its glyph, its label, its share and its absolute value.

```console
$ textchart apply demos/gonet-share.json --mode emoji
🟦🟦🟦🟦🟦🟩🟩🟩🟩🟩🟩🟨
legend: 🟦 开发 42.9% 10,192 · 🟩 测试 54.1% 12,841 · 🟨 构建 2.9% 697
```

The bar itself is halved like a plain bar: twelve glyphs at the default width.

**Do not use**: more than five or six categories (the legend gets longer than the bar).

### 3. Sparkline

{{fig:emoji:test-duration}}
{{fig:build-times}}

**The emoji version is the character version.** The backend draws the same eight block glyphs in both modes (`▁▂▃▄▅▆▇█`), because a trend is carried by **height** and emoji has no height. This one cannot be done in emoji; the two modes print the same characters.

(For the whole trend rather than one column, use the line chart — `textchart line`. That is characters too: box drawing has no emoji version.)

**What you can do**: draw one emoji per point and use the **count** for the level — but that is a different chart (a pictogram), not a trend.

### 4. Dot plot

{{fig:emoji:review-scatter}}
{{fig:scatter}}

The backend draws `●` in both modes. Dots have to be small and dense; an emoji is two cells wide, so two points one column apart would overlap and the plot becomes a wall.

**With only a dozen points**: big emoji like 🔵/🟢 are easier to spot — if you accept that they get chunky.

### 5. Heatmap

{{fig:emoji:ci-duration}}
{{fig:emoji:commit-hours}}

**The cost**: emoji has no ramp of one hue, only ⬜🟦🟩🟨🟧 — a **rainbow scale**. That is the inherent price of the emoji version; the character version uses `·░▒▓█`, which is one hue, light to dark. The rainbow also makes the row twice as wide as the character row: one glyph per column, two cells each.

The scale is capped at four levels, because two levels sharing one glyph would make the legend lie:

```console
$ textchart heatmap --row "12-17=0,1,2" --levels 5
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
```

The legend names every glyph that appears, including the empty one — a zero level draws `⬜`, and the legend says `⬜ 0`:

```console
$ textchart apply demos/commit-hours.json --mode emoji
12-17 ⬜⬜🟦🟩⬜⬜⬜⬜⬜⬜⬜⬜
12-19 🟩⬜⬜🟩🟩⬜⬜⬜⬜🟦🟩🟩
12-21 ⬜⬜🟦⬜🟨🟩⬜⬜🟩⬜⬜⬜
legend: ⬜ 0 · 🟦 1 · 🟩 2 · 🟨 3 · 🟧 4
```

**Do not use**: with readers who are sensitive to colour — the rainbow is the price, and emoji has no one-hue version of it. More than four levels is not a choice to make: the backend refuses it.

### 6. Pictogram

{{fig:emoji:weekly-commits}}
{{fig:emoji:release-cadence}}

One glyph is two cells, and the glyph count is not halved, so the emoji row is twice as wide as the character row (a row is capped at 24 glyphs, 48 cells). Pick the unit so the longest row stays within five or six glyphs, and let the legend say what one glyph is worth:

```console
$ textchart apply demos/release-cadence.json --mode emoji
12-17         12 🟩
12-18         14 🟩
12-19         27 🟩🟩🟩
12-20         34 🟩🟩🟩
12-21         41 🟩🟩🟩🟩
legend: 1 🟩 = 10
```

A value below one unit draws no glyph at all: with a unit of 10, a day with 4 commits is an empty cell, and the number in its own column is the only trace of it.

**Do not use**: in a terminal (not enough width).

### 7. State matrix

{{fig:emoji:support-matrix}}
{{fig:emoji:platform-matrix}}

**This is where emoji pays best**: a matrix or a status table is a table anyway, and emoji is exactly what a cell wants.

There is a cost: the emoji state symbols (✅⚠️❌) are all two cells — so the columns need **no alignment of their own**: a column of two-cell glyphs lines itself up. The renderer still pads each cell to the width of the column header, so the header decides the column width, and a state the backend does not recognise gets `❔`:

```console
$ textchart matrix --col a --row "x=unknown" --mode emoji
  a
x ❔
legend: ✅ ok · ⚠️ warn · ❌ no
```

### 8. Text gantt

{{fig:emoji:release-plan}}
{{fig:emoji:roadmap}}

One emoji per time slot (two cells) plus the separator space, so the column pitch is three cells against the character version's four — and the scale label gets two cells, so it is cut to fit. "W1" fits exactly, a Chinese word keeps one character, and anything longer is truncated:

```console
$ textchart gantt --task "design=0,2" --scale W12 --mode emoji
       W1
design 🟦
```

An entry without a fixed date is not drawn, and the output says how many it skipped:

```console
$ textchart apply demos/release-plan.json --mode emoji
           W1 W2 W3 W4 W5
设计       🟦 ⬜ ⬜ ⬜ ⬜
后端       ⬜ 🟦 🟦 ⬜ ⬜
前端       ⬜ 🟦 🟦 ⬜ ⬜
文档       ⬜ ⬜ ⬜ 🟦 ⬜
回归       ⬜ ⬜ ⬜ ⬜ 🟦
skipped 1 entry without a fixed date
```

**Do not use**: when the scale labels are long words — go back to characters.

### 9. Bullet graph

{{fig:emoji:coverage-budget}}
{{fig:emoji:gonet-ratio}}

The target marker inside an emoji bar is a `▏`, one cell wide, sitting among two-cell emoji — so it replaces a two-cell slot with a one-cell mark and the row ends up **one cell short**. Everything after the marker sits a cell to the left of its neighbours. Fine in a table cell, a cell off in a code block.

The numbers come first and the bar last: label, value, target, maximum, then the shape.

```console
$ textchart apply demos/coverage-budget.json --mode emoji
internal/conn          94  target 90  max 100 🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦▏⬜
internal/session       78  target 85  max 100 🟦🟦🟦🟦🟦🟦🟦🟦🟦▏⬜⬜
internal/tun           61  target 80  max 100 🟦🟦🟦🟦🟦🟦🟦▏⬜⬜⬜⬜
cmd                    42  target 70  max 100 🟦🟦🟦🟦🟦▏⬜⬜⬜⬜⬜⬜
```

### 10. Diverging bar

{{fig:emoji:pr-diff}}
{{fig:emoji:latency-sla}}

The sign is carried by **colour** (🟦 / 🟥) *and* **direction** (left or right of the zero line) — two encodings, because colour must never be the only one. The zero line sits in the middle, six emoji to each side at the default width, and the empty half is filled with `⬜` rather than spaces: spaces would move the zero line and the two halves would not match.

**For readers who cannot separate red from green**: put the direction in the label too.

### 11. Funnel

{{fig:emoji:release-stages}}
{{fig:emoji:funnel}}

The funnel is the one bar-shaped form whose emoji version is **not** halved. It keeps the full glyph count, so at the default width the emoji bar is 24 glyphs — 48 cells, twice the visual width of the character funnel. Pass `--width 12` to bring it back to the width of the character version.

The percentage comes before the bar, and it is against the first stage.

### 12. Box plot

{{fig:emoji:bench-latency}}
{{fig:response-times}}

Both modes draw `├─┤▮`, because a box plot is carried by **box-drawing characters**, and emoji has no thin lines — you could only fake it with squares, and it would stop looking like a box plot at all. The five numbers — min, q1, med, q3, max — are printed as they are in character mode.

**This is the one emoji should give up on**: use characters.

### 13. Quadrant

{{fig:emoji:quadrant}}

The grid cell is three cells wide in emoji mode — two for the colour block, one for the symbol — against two in character mode. The symbol and the colour block say different things: the symbol marks "there is something here", the colour block says how big it is. The block is one of four ranks by value (`🟦🟩🟨🟧`, the largest value getting the last of the four), and the symbol is one of six (`●◆▲■★◉`), so two items landing in one cell are still told apart.

**The layout**: the labels are in two layers — the upper half above the chart, the lower half below it. Two layers, because a label beside the chart has to be padded to the widest label on that side, and wide characters make that padding wrong.

## A bar inside a table: where emoji shines

| language | lines | share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:repo-langs::3}} |
| docs | 980 | 3.0% | {{cell:repo-langs::4}} |

**The cell holds only the shape; the numbers have their own columns** — aligning is the table's job, so the emoji never has to worry about being two cells wide. `--cell` sets the width to sixteen cells, so a cell bar is eight glyphs: one glyph is 12.5% of the row, and the exact value is in the column beside it.

## When to go back to characters entirely

- **Terminals, logs, CI output** — not enough width; an emoji takes two cells, and a funnel — the one form the backend does not halve — takes twice the cells of the character bar it replaces.
- **Code blocks** — alignment depends on spaces, and emoji widths disagree.
- **Forms that rely on one-cell alignment** (a gantt's scale, a box plot's frame) — emoji has no one-cell glyph.

## When to switch to emoji

- **Table cells** — matrices, pictograms, a bar inside a table: this is where the emoji version looks best.
- **GitHub issues, pull requests, release notes** — the table does the aligning.
- **Reading, not measuring** — when the reader wants the gist rather than the exact value, emoji is easier to pick up.

## The one line to remember

The emoji version does not replace the character version. The division of labour: the width belongs to the table, the numbers come before the shape, and every colour that can mean two things is named by a legend. In terminals and code blocks, characters still win.

## Frequently asked

### Which forms are the same in both modes?

Three: the sparkline, the dot plot and the box plot. They render exactly as the character version, because a trend needs height, a dot needs to be small and dense, and a box plot needs thin lines — none of which emoji has.

### Why is there no emoji line chart?

A line is carried by height and by box-drawing transitions. Emoji has no height and no thin strokes, so an emoji line would be a row of squares — a bar chart pretending to be a line. Use `textchart line`, or `textchart sparkline` for a one-cell-wide trend.

### How do emoji line up inside a table, and why do the numbers come first?

Two questions, one answer: the table does the aligning, and the shape goes last. One emoji is two cells, and the width of an emoji row is not the same everywhere. If the shape came first, a wide row would push the numbers out of alignment with the rows above it; putting the shape last makes a misaligned shape harmless. Inside a table you need not align anything yourself: the cell holds only the shape, the exact value sits in a column of its own, and the renderer decides the column widths. `--cell` fixes the drawn area at sixteen cells, which is eight emoji, so every row comes out the same width.

### What about colour-blind readers — is the emoji heatmap as readable?

Not as readable, and that is the trade you are making. `·░▒▓█` is one hue going light to dark, so the levels read as an order; `⬜🟦🟩🟨🟧` is a rainbow, so they read as different things. When the order of the levels is the message, draw the heatmap in block mode. More generally, never let colour carry the information alone: have the legend name every level and every segment, and let the symbols and the numbers say it a second time.

### Can I use emoji in a terminal, or does emoji cost more width?

It works, but do the width arithmetic first: the funnel is not halved, and its emoji bar is twice the visual width of the character one. Two cells instead of one is the rule everywhere else. If the row has to fit in a terminal, characters still win — the character block glyphs are one cell wide everywhere.
