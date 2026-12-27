---
title: "Put a chart inside a table cell"
nav: "A chart inside a table cell"
desc: "How to put a bar, a sparkline or a status row into a table: what the cell holds, what the columns hold, why an emoji is two cells wide, and when a table cell is the wrong place for a chart."
group: practice
order: 2
---

<!--
Reader: someone building a status table, a README table or a release-notes table and deciding whether a bar may go in a cell.
Value: the exact rules for what may live in a cell, and the command that draws it.
-->

A table is the one place where a chart can be both exact and glanceable — but only if the cell holds the shape and the columns hold the numbers.

`--cell` gives you a bar that is nothing but the bar, and the table does the aligning, so a two-cell emoji stops being a problem.

## The cell holds the shape, the columns hold the numbers

`--cell` draws the bar alone, sixteen cells wide — eight emoji glyphs, or sixteen block glyphs:

```console
$ textchart apply demos/repo-langs.json --cell --mode emoji
🟦🟦🟦🟦⬜⬜⬜⬜
🟦🟦⬜⬜⬜⬜⬜⬜
🟦⬜⬜⬜⬜⬜⬜⬜
🟦⬜⬜⬜⬜⬜⬜⬜
🟦⬜⬜⬜⬜⬜⬜⬜
```

That output belongs in a table, one row per line:

| language | lines | share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:cell:repo-langs::3}} |
| docs | 980 | 3.0% | {{cell:cell:repo-langs::4}} |

Eight glyphs means one glyph is 12.5% of the row — a bar that shows a share in eighths, with the exact number in the column beside it. The smallest non-zero value still gets one glyph: a share too small to see is still a share.

The same data in characters, for a README, a wiki or anywhere the table is not GitHub:

```console
$ textchart apply demos/repo-langs.json --cell
█████████░░░░░░░
█████░░░░░░░░░░░
█░░░░░░░░░░░░░░░
█░░░░░░░░░░░░░░░
█░░░░░░░░░░░░░░░
```

| language | lines | share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | `█████████░░░░░░░` |
| TypeScript | 9,310 | 28.2% | `█████░░░░░░░░░░░` |
| Shell | 2,740 | 8.3% | `█░░░░░░░░░░░░░░░` |
| Python | 1,610 | 4.9% | `█░░░░░░░░░░░░░░░` |
| docs | 980 | 3.0% | `█░░░░░░░░░░░░░░░` |

Block glyphs are one cell each, so they need no table to align them. Put them in backticks and they survive a proportional font, a code block, a terminal, a README. The whole difference is this: the emoji is prettier in a table, the characters travel anywhere.

## Why emoji is the version for tables

The backend measures width in display cells, and an emoji occupies two of them. The same 🟦 is one cell in one terminal and two in another, so a row aligned with spaces leans as soon as one glyph is wider than the next.

Three rules follow from that width:

- **emoji goes in table cells** — the table does the aligning;
- **code blocks use the character version**;
- **an emoji row is label · numbers · shape** — a deliberate layout: the numbers first, the shape last, so whatever width the shape takes cannot push another column out of line.

```console
$ textchart apply demos/repo-langs.json --mode emoji
Go             18,420   55.7% 🟦🟦🟦🟦🟦🟦🟦⬜⬜⬜⬜⬜
TypeScript      9,310   28.2% 🟦🟦🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜
Shell           2,740    8.3% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
Python          1,610    4.9% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
docs              980      3% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
```

The reordering applies to the row-shaped forms the emoji mode redraws — a bar, a pictogram, a bullet, a diverging bar, a funnel. A sparkline keeps its shape in front of its numbers, because its glyphs are one cell wide and there is nothing to misalign. A stacked bar is a single row of glyphs, and its numbers live in the legend underneath.

**Colour carries the value, and the legend carries the meaning.** Emoji has no ramp of one hue: the character set goes `·░▒▓█`, light to dark in one colour, while the emoji set is `⬜🟦🟩🟨🟧` — a rainbow, and a rainbow cannot be read as a scale. So a level in emoji *is* a colour, and a colour-blind reader cannot tell 🟩 from 🟥.

The backend holds to one rule: **colour is never the only encoding**. Where a colour can mean more than one thing, the output names it. The stacked bar's legend gives every segment its label, its share and its absolute value; the heatmap's legend gives every level; the pictogram's legend says what one glyph is worth; the matrix legend names the states.

Where one colour can only mean one thing — a bar, a bullet, a funnel, a gantt — no legend is needed, because the number beside the shape says what it is. The diverging bar is the one form that encodes the sign twice: 🟦 / 🟥 for colour, and left or right of the zero line for direction.

**Some forms do not survive the swap.** Of the fourteen forms, thirteen have an emoji version. Three of them — the sparkline, the dot plot and the box plot — come out exactly as the character version, because the shape needs height, a small dense mark, or thin lines. The line chart has no emoji version at all: a line is carried by height and box drawing, and emoji has neither.

## A column of sparklines

A sparkline is one cell per point, so it drops into a table cell as it is — no `--cell`, no width games:

```console
$ textchart sparkline --series "join=4.1,4.3,4.2,4.6,4.4,4.8,4.5,4.9,4.7,5.0" --label join
join ▁▃▂▅▃▆▄▇▆█          5  [4.1 – 5]
```

One row per package, the glyph run in its own column, the last value and the range in columns of their own:

{{fig:test-duration}}

| package | last 10 CI runs (min) | last | range |
|---|---|---|---|
| join | ▁▃▂▅▃▆▄▇▆█ | 5 | 4.1 – 5 |
| splitter | ▂▁▃▂▅▃▇▅█▆ | 5.1 | 4.1 – 5.4 |
| tun | ▁▂▄▆█▇▅▄▄▃ | 5.9 | 4.8 – 8.4 |
| e2e | ▁▂▁▄▃▆▅▇▆█ | 10.8 | 9.4 – 10.8 |

A trend column answers "is this package getting slower?" at a glance. The range column keeps the row from being nothing but a shape. The trend glyphs are the same in emoji mode: there is no emoji sparkline, and there does not need to be.

## When a table cell is the wrong place

- **In a code block or a terminal.** Alignment there depends on spaces, and emoji widths disagree. Use the character version, and keep the numbers next to it.
- **When the cell would need two numbers.** A bar cell carries one shape; if the reader needs the value, the target and the maximum, those are columns — or the chart is a bullet graph, which puts them in one row on purpose.
- **When the reader needs a scale.** A bar has no ticks. If "how much" has to be read against a range, an SVG chart with an axis says it and a cell cannot.
- **When the same fact is already on the page.** One fact, one drawing; two drawings of it read as two facts.
- **When the colour carries the meaning and the reader cannot see it.** A diverging bar encodes the sign twice — 🟦 / 🟥 for colour, left or right of the zero line for direction — but a reader who cannot separate red from green still needs the direction spelled out in the label.
- **When there are more categories than the row has room for.** A stacked bar's legend grows faster than its bar; past five or six categories the legend is longer than the chart.

Follow those rules and the table survives being read twice: the exact number is in a column, the shape is in the cell, and one command produced both.

## FAQ

### Does `--cell` work for every form?

It gives a bar on its own: the labels, the numbers and the legend are dropped, and what is left is the bar, sixteen cells wide. Other forms come out as they are: a sparkline keeps its shape and its numbers, and a heatmap and a matrix keep the legend that names their glyphs — a glyph with no legend entry is a glyph nobody can read. `textchart <form> --help` lists what each form takes.

### Why is the emoji bar eight glyphs and the character bar sixteen cells?

`--cell` is sixteen cells wide, and an emoji is two cells, so eight glyphs fill it. The character version is one cell per glyph, so it takes sixteen.

### Can I leave the numbers out and keep only the bar?

Then the cell is a shape with no scale and no value, and the reader has to guess what one glyph is worth. Keep the numbers in columns — the rule the backend follows is that the exact value travels with the picture.

### Does an emoji bar work on GitHub?

Yes — a GitHub table pads every cell to the column width, which is exactly what a two-cell glyph needs. In a proportional font or a code block it will not line up, and there the character version is the one that holds.

### Which forms have no emoji version?

The line chart is the only form with no emoji version: a line is carried by height and box drawing, and emoji has neither. The sparkline, the dot plot and the box plot have an emoji version, and it comes out identical to the character one.
