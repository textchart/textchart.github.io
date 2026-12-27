---
title: "Fourteen charts, all in one place"
nav: "All fourteen, with real output"
desc: "Pick a chart by the shape of your data. Fourteen forms — a ranking, a composition, a trend, a relation, a spread, a plan, a target — each with the real output of the binary, the rules the backend obeys, and the case where you should not use it."
group: how
order: 1
---

<!--
读者画像：初级=手里有一组数，想知道能画成什么样；高级=要给 agent 选形式。
价值：按"手里是什么数据"选，不用背 API。
目标：读者下次拿到数据能立刻挑出一种形式。

This is the first article: textchart — drawing with characters.
The same forms in emoji are in the second: emojichart. ASCII structure
diagrams have their own: ascii-diagram.
-->

Pick the wrong shape and the chart stops carrying the point. Pick by the shape of the data — a few numbers to rank, one whole made of parts, a series over time — and the reader gets it in one glance. Below are the fourteen forms the backend draws: for each one, the data it takes, the output it really prints, and the case where you should not use it.

Every block of output on this page came out of the binary. The site build re-runs the backend and diffs the result against a snapshot, so what you see is what `textchart` draws today.

> The same forms drawn **with emoji** are in the second article: [the emoji version](/docs/visualizations/emoji/). ASCII structure diagrams have their own: [structure](/docs/visualizations/structure/). The complete list of what this can draw is in [what you get](/docs/overview/what-you-get/).

<div class="gallery">
  <a class="gallery-cell" href="#a-few-numbers-ranked">
    <p class="fig-label">Bar <span class="k">bar</span></p>
    {{chart:gonet-code-stats::mini}}
  </a>
  <a class="gallery-cell" href="#one-whole-made-of-parts">
    <p class="fig-label">Stacked bar <span class="k">stacked</span></p>
    {{chart:gonet-share::mini}}
  </a>
  <a class="gallery-cell" href="#a-series-over-time">
    <p class="fig-label">Sparkline <span class="k">sparkline</span></p>
    {{chart:build-times::mini}}
  </a>
  <a class="gallery-cell" href="#how-two-measures-relate">
    <p class="fig-label">Dot plot <span class="k">dot</span></p>
    {{chart:scatter::mini}}
  </a>
  <a class="gallery-cell" href="#a-two-dimensional-spread">
    <p class="fig-label">Heatmap <span class="k">heatmap</span></p>
    {{chart:commit-hours::mini}}
  </a>
  <a class="gallery-cell" href="#a-count">
    <p class="fig-label">Pictogram <span class="k">pictogram</span></p>
    {{chart:release-cadence::mini}}
  </a>
  <a class="gallery-cell" href="#who-supports-what">
    <p class="fig-label">State matrix <span class="k">matrix</span></p>
    {{chart:platform-matrix::mini}}
  </a>
  <a class="gallery-cell" href="#a-plan">
    <p class="fig-label">Text gantt <span class="k">gantt</span></p>
    {{chart:roadmap::mini}}
  </a>
  <a class="gallery-cell" href="#a-value-and-a-target">
    <p class="fig-label">Bullet graph <span class="k">bullet</span></p>
    {{chart:gonet-ratio::mini}}
  </a>
  <a class="gallery-cell" href="#change-with-a-sign">
    <p class="fig-label">Diverging bar <span class="k">diverging</span></p>
    {{chart:latency-sla::mini}}
  </a>
  <a class="gallery-cell" href="#a-series-of-stages">
    <p class="fig-label">Funnel <span class="k">funnel</span></p>
    {{chart:funnel::mini}}
  </a>
  <a class="gallery-cell" href="#the-spread-of-one-measure">
    <p class="fig-label">Box plot <span class="k">boxplot</span></p>
    {{chart:response-times::mini}}
  </a>
  <a class="gallery-cell" href="#lines-textchart-draws-them-itself">
    <p class="fig-label">Line <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="#two-measures-one-position">
    <p class="fig-label">Quadrant <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>

## Two ways in: a document, or flags

**The document says what to draw; the flags say how to hand it over.** The CLI has two paths and one renderer behind them.

```console
$ textchart apply demos/gonet-code-stats.json            # the document's "type" picks the shape
$ textchart apply - < chart.json                         # "-" reads standard input
$ textchart apply demos/gonet-code-stats.json --type line  # force another shape from the same data
$ textchart bar --item dev=10192 --item test=12841       # the same chart, from flags
$ textchart sparkline --series "join=4.1,4.6,5.0"
```

A form subcommand does not take a file; it says so and points at `apply`:

```console
$ textchart bar demos/gonet-code-stats.json
```

Each form has its own data flags, because each form has its own shape:

| form | the data is | flags | the document wants |
|---|---|---|---|
| `bar` | a few amounts, ranked | `--item LABEL=VALUE` | `data` |
| `stacked` | one whole made of parts | `--item LABEL=VALUE` | `data` |
| `sparkline` | a series over time | `--series NAME=V1,V2,…` | `series` |
| `line` | a series over time, drawn in full | `--series NAME=V1,V2,…` `--label NAME` | `series` |
| `dot` | how two measures relate | `--point X,Y` | `points` |
| `heatmap` | a two-dimensional spread | `--row LABEL=V1,V2,…` `--levels N` | `rows` |
| `pictogram` | a count | `--item LABEL=VALUE` `--unit N` | `rows` |
| `matrix` | who supports what | `--col NAME` `--row LABEL=STATE,STATE,…` | `rows` + `cols` + `cells` |
| `gantt` | a plan | `--task LABEL=START,LEN` `--scale NAME` | `tasks` + `scale` |
| `bullet` | a value against a target | `--item LABEL=VALUE,TARGET` | `rows` |
| `diverging` | change with a sign | `--item LABEL=VALUE` | `data` |
| `funnel` | a series of stages | `--item LABEL=VALUE` | `data` |
| `boxplot` | the spread of one measure | `--row LABEL=MIN,Q1,MED,Q3,MAX` | `rows` |
| `quadrant` | two measures, one position | `--item NAME=X,Y,VALUE` `--group NAME` | `items` |

A value is split at the first `=`, and what is left of it is split on commas — so a label may contain commas of its own.

Nine options are shared by every form:

| option | what it does |
|---|---|
| `--mode block\|emoji` | block glyphs (safe in code blocks) or emoji (for table cells) |
| `--width N` | width of the drawn area, in cells (24 by default, 40 for a line chart) |
| `--height N` | height of a line chart, in rows |
| `--title TEXT` | the caption |
| `--max N` | the upper bound of the value axis |
| `--cell` | the bar glyphs only, for a table cell (16 cells wide) |
| `--mini` | the shape only: no value columns, no legend |
| `--with-source` | append the document, so the data is never lost |
| `--no-legend` | leave the legend out |

`apply` takes the same list and adds `--type FORM`, which belongs to it alone — a form subcommand refuses it. `--max` works on both paths; on `apply` it overrides the document's own `max` field. Two more commands sit alongside them: `textchart validate <file>` checks a document without drawing it, and `textchart kinds` prints the fourteen names.

The CLI is optional. An agent that has read the rules can draw most of these by itself, because the output is text. What the CLI adds is narrower and worth having: the same chart every time, with numbers straight from a pipeline (a CI job, a release script, a cron job) instead of retyped into a prompt, and one document that several backends read — characters here, SVG through draw.

> The full field list is in [`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md); runnable examples are in [`demos/`](https://github.com/textchart/textchart/tree/main/demos).

---

## A few numbers, ranked

**The data**: a handful of amounts, each with a name. Nothing else — no time, no parts, no target.

{{fig:gonet-code-stats}}

Data: {{datalink:gonet-code-stats}}

```console
$ textchart bar --item dev=10192 --item test=12841
dev  ███████████████████░░░░░     10,192   44.2%
test ████████████████████████     12,841   55.8%
```

**What it draws**: one bar per row, longest at the top, all measured against the same bound.

**Rules**: a bar carries no scale, so **the value follows it** — the output prints the exact value and its share of the total. A share too small to see still gets a cell: a non-zero value is clamped to at least one cell, or the reader takes it for zero. The document can set `"basis": "total"`, which scales the bars against the sum instead of against the largest value, so a bar is the share of the whole.

**Do not use when**: the reader needs a scale or interaction, or there are more than a dozen rows.

**A real case**: the top of a README, showing what a repository is written in — more to the reader than "written in Go".

{{fig:repo-langs}}

**Take away**: the number on the right of the bar is not decoration — it is the only exact information in the chart.

---

## One whole made of parts

**The data**: one total, split into pieces that add up to it. The parts are peers, not a ranking.

{{fig:gonet-share}}

Data: {{datalink:gonet-share}}

```console
$ textchart stacked --item dev=10192 --item test=12841 --item build=697
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ dev 42.9% 10,192 · ▓ test 54.1% 12,841 · ▒ build 2.9% 697
```

**What it draws**: one row of glyphs, one glyph per segment, in the order given.

**Rules**: one glyph per segment, and **the legend must name every segment** — the segments sit in order and carry no label of their own, so without the legend nobody knows which is which. The legend gives each segment its share and its absolute value.

**Do not use when**: there are more than five or six categories (the legend gets longer than the chart), or the reader wants to compare two segments in the middle.

**A real case**: a release note saying this release adds mostly, edits some, deletes little — one stacked bar says that faster than three lines.

{{fig:release-notes}}

**Take away**: where a stacked bar beats a pie — it is one line, so it fits in a table and stays aligned in a terminal.

---

## A series over time

**The data**: one value per point, in order. The order is the message.

{{fig:build-times}}

Data: {{datalink:build-times}}

```console
$ textchart sparkline --series "join=4.1,4.6,5.2,4.7,5.9,5.1,6.4,5.8"
join ▁▃▄▃▆▄█▆        5.8  [4.1 – 6.4]
```

**What it draws**: one glyph per point, `▁▂▃▄▅▆▇█` — eight levels of height.

**Why it is worth a row of its own**: a trend would otherwise take a whole chart; a sparkline turns it into **one column of a table** — one row per object, one column per trend, so a reader compares eight lines side by side instead of flipping between eight charts.

**Rules**: the block glyphs are monospaced, so they are safe in a code block; it shows a shape only, so **the numbers get their own column** (the output carries the last value and the range `[min – max]`; the middle values are in the source document). Eight to sixteen points is a reading guideline, not a limit in the backend — it draws as many points as it is given, one glyph each.

**Do not use when**: fewer than four points (the shape is noise), or the points are not a continuous process (do not connect discrete data).

**A real case**: the test duration of four packages in the CI log — the `tun` row is climbing, and that is the whole point.

{{fig:test-duration}}

**Take away**: one column of sparklines is worth a stack of line charts.

---

## How two measures relate

**The data**: pairs. Two numbers per row, no order between the rows.

{{fig:scatter}}

Data: {{datalink:scatter}}

```console
$ textchart dot --point 1,12 --point 4,55 --point 6,78
      78│                       ●
        │                        
        │              ●         
        │                        
        │                        
        │                        
        │                        
      12│●                       
        └────────────────────────
         1           6
```

**What it draws**: one `●` per pair, on two axes, and nothing joins them.

**Rules**: **discrete data is not connected**. Drawing a line between points says something the data does not say (a slope is information). And once the lines are gone, the few verticals still look like data — so keep the axis line thin.

**Do not use when**: the data is continuous (then it wants a line).

**A real case**: PR size against review time — big changes take longer to review, obviously, but only the scatter shows how many are exceptions.

{{fig:review-scatter}}

**Take away**: a line is a claim. With no claim to make, draw points.

---

## A two-dimensional spread

**The data**: a grid. Rows, columns, and a number in each cell.

{{fig:commit-hours}}

Data: {{datalink:commit-hours}}

```console
$ textchart heatmap --row "12-17=0,0,1,2" --levels 4
12-17 ··░▒
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

**What it draws**: one glyph per cell, standing for a **level** (0 to `levels`), not for a raw count.

**Rules**:

- **Do not give every cell a column.** The glyphs are the cell boundaries; the table's rules would cut the heatmap into confetti. A whole row goes in **one cell**.
- The scale must be monotone. The block shades `·░▒▓█` are one hue, light to dark; the emoji ramp `⬜🟦🟩🟨🟧` is a rainbow, so an emoji heatmap orders its levels by hue instead of by lightness. Draw it in block mode when the order of the levels is what carries the meaning.
- `levels` is at most 4 — four shades, and past that two levels would share one glyph, which makes the legend lie. The backend refuses it.
- **The legend names every glyph that appears.** It lists level 0 as `· 0` whenever a cell carries it, and levels 1 to `levels` after it, so no glyph is ever drawn without a name.
- Do not put numbers in the cells — if you need numbers, that is another table (they are in the source document).
- A row is drawn as one string of cells, and the backend neither wraps nor truncates it. Twelve to sixteen columns per row is a reading guideline for a narrow screen, not a limit the backend enforces.

```console
$ textchart heatmap --row "12-17=0,1" --levels 5
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
```

**Do not use when**: you really need 24 cells or more (use SVG), or the reader wants exact values (a heatmap cannot give them).

**A real case**: when CI runs during the week, to decide whether to stagger the batch jobs.

{{fig:ci-duration}}

**Take away**: a heatmap is for seeing the shape. If the reader wants numbers, give them a table.

---

## A count

**The data**: how many of something. The unit is what one glyph is worth.

{{fig:release-cadence}}

Data: {{datalink:release-cadence}}

```console
$ textchart pictogram --item mon=34 --item tue=41 --unit 10
mon ███         34
tue ████         41
legend: 1 █ = 10
```

**What it draws**: one glyph per fixed amount, with the count printed at the end of the row.

**Rules**: **the legend is mandatory**, otherwise the reader cannot tell what a glyph is worth — it reads `legend: 1 █ = 10`. The unit is a round number near `max / 8`, so the longest row lands on about eight glyphs unless `--unit` says otherwise, and a row is capped at 24 glyphs. A value below half a unit rounds down to no glyph at all, which is why the exact count sits at the end of the row.

**Do not use when**: the values are wildly different (a few of them blow the row up), or the reader wants a proportion rather than a count.

**A real case**: a week of commit rhythm in an issue — "busy Monday, nothing at the weekend" says more than "recently active".

{{fig:weekly-commits}}

**Take away**: a pictogram gives a feeling of "roughly this many". The exact number goes elsewhere.

---

## Who supports what

**The data**: rows of things, columns of contexts, and a state per cell.

{{fig:platform-matrix}}

Data: {{datalink:platform-matrix}}

```console
$ textchart matrix --col linux --col darwin --row "stats=ok,warn"
       linux darwin
stats      ✓      ▲
legend: ✓ ok · ▲ warn · ✗ no
```

**What it draws**: one state glyph per cell, with the column names across the top.

**Rules**: the states are `✓ ok · ▲ warn · ✗ no`, and the legend prints all three — **colour is never the only encoding**, so the symbol carries the state and the colour only repeats it. A row must carry exactly as many states as there are columns; the backend refuses a mismatch rather than padding it.

**Do not use when**: hardly ever — but remind yourself: **this should be a table, not a chart.**

**A real case**: the support matrix pasted in an issue — one symbol per cell, and the missing platform shows up at a glance.

{{fig:support-matrix}}

**Take away**: a matrix is a table in disguise. Do not colour it.

---

## A plan

**The data**: tasks, where each one starts, and how long it runs.

{{fig:roadmap}}

Data: {{datalink:roadmap}}

```console
$ textchart gantt --task "design=0,1" --task "dev=1,2" --scale W1 --scale W2 --scale W3
       W1  W2  W3  
design ███
dev        ███ ███
```

**What it draws**: one row per task, one block per time slot, under a scale header.

**Rules**: the scale header and the bars share one cell width — three cells per scale unit, one space between them — or the ticks drift off; **an entry without a fixed date is not drawn** — drawing an undecided date as a decided one is making things up. Mark such an entry `"tentative": true` in the document, and the backend skips it and says how many it skipped:

```console
$ textchart apply demos/roadmap.json
       W1  W2  W3  W4
设计   ███
开发       ███ ███
回归               ███
skipped 1 entry without a fixed date
```

**Do not use when**: there are more than ten entries, or the scale is harder to read than the bars.

**A real case**: the release schedule in an issue. Note that "waiting for a third party" has no fixed date — it was skipped.

{{fig:release-plan}}

**Take away**: on a gantt, leaving one row out is safer than drawing one that lies.

---

## A value and a target

**The data**: one value, one target, and a scale they share.

{{fig:gonet-ratio}}

Data: {{datalink:gonet-ratio}}

```console
$ textchart bullet --item "tests=12841,10192"
tests ██████████████████▏█████   12,841  target 10,192  max 12,841
```

**What it draws**: one bar for the value, a vertical marker for the target.

**Rules**: the target is a **marker** (`▏`), not a second bar; the target, the value and the maximum all get numbers. The maximum is the larger of the two unless the document sets `max`.

**Do not use when**: there is no target (then it is just a bar).

**A real case**: each package's coverage against its target; the target is a vertical mark, not a second bar.

{{fig:coverage-budget}}

**Take away**: the target is one vertical mark, not another bar.

---

## Change with a sign

**The data**: changes against a baseline. Some up, some down.

{{fig:latency-sla}}

Data: {{datalink:latency-sla}}

```console
$ textchart diverging --item tls=-84 --item tcp=23
tls ◀███████████│                  -84
tcp             │███░░░░░░░░░       23
```

**What it draws**: bars growing away from a zero line in the middle, in both directions.

**Rules**: the zero line sits in the middle, and **both bars grow away from it** — a negative bar ends at the line and carries a `◀`; one pinned to the left edge reads as a smaller change than it is. The two directions are drawn differently, not only coloured differently.

**Do not use when**: every value has the same sign (the diverging shape buys you nothing — use a bar).

**A real case**: which files this PR touched and how much it added or removed — the negative bars end at the zero line, so the deletions stand out.

{{fig:pr-diff}}

**Take away**: the value of a diverging bar is on the negative side. A negative bar that does not touch the zero line was drawn for nothing.

---

## A series of stages

**The data**: counts at each step of one pipeline, each step a subset of the one before.

{{fig:funnel}}

Data: {{datalink:funnel}}

```console
$ textchart funnel --item visit=10000 --item download=3200
visit    ████████████████████████    100%
download ████████     32%
```

**What it draws**: one bar per stage, shrinking down the list, with a percentage beside it.

**Rules**: the percentage is **against the first step**, not against the previous one — readers assume the latter, so either say which it is or give absolute values only.

**Do not use when**: the steps are not strict subsets of each other (parallel sources, for instance).

**A real case**: where a release gets to — merge, CI, artifacts, signing, announcement. The stage it stalls at is obvious.

{{fig:release-stages}}

**Take away**: say what the percentage is a percentage *of*, or the reader will invent a denominator.

---

## The spread of one measure

**The data**: five numbers per row — min, q1, median, q3, max — or a sample the backend can reduce to them.

{{fig:response-times}}

Data: {{datalink:response-times}}

```console
$ textchart boxplot --row "/api=12,34,58,91,210"
/api ├──██▮████─────────────┤  min 12  q1 34  med 58  q3 91  max 210
```

**What it draws**: a box with a median mark inside it and whiskers to both ends.

**Rules**: min / q1 / med / q3 / max all get numbers — the box itself is only a shape.

**Do not use when**: the sample is too small to have meaningful quartiles.

**A real case**: benchmark latency distributions — when the medians are close, the tail is the difference.

{{fig:bench-latency}}

**Take away**: a box plot is five numbers pressed into a shape. Give the five numbers.

---

## Two measures, one position

**The data**: a name, a position on each of two scales, and a size.

{{fig:quadrant}}

Data: {{datalink:quadrant}}

```console
$ textchart quadrant --item "heatmap=0.18,0.82,90"
   heatmap
┌──────────────────────────────┐
│              │               │
│      ▓●      │               │
│              │               │
│              │               │
│──────────────┼ ──────────────│
│              │               │
│              │               │
│              │               │
│              │               │
└──────────────────────────────┘
```

**What it draws**: a grid with two crossing axes and one mark per item. `x` runs from 0 at the left edge to 1 at the right, `y` from 0 at the bottom to 1 at the top, and the grid is 15 columns by 9 rows unless the document sets `width` and `height`.

**The symbol and the colour block say different things**: the symbol marks "there is something here", the colour block says how big it is (the larger the value, the heavier the block).

**The labels are in two layers**: the upper half above the chart, the lower half below it. Two layers, not four sides — a label beside the chart has to be padded to the widest label on that side, and wide characters (Chinese) make that padding wrong. Both layers start at the same edge, so there is nothing to misalign.

**Each label sits where its item is**, and moves to the next line when two of them would collide.

**Do not use when**: there are more than twenty points (the grid cannot hold them and the chart turns into mosaic), or the reader wants exact coordinates (characters have no scale).

**Take away**: what a quadrant chart is worth is the position — put each label on the side that faces it and the reader never has to hunt.

---

## A bar inside a table

The most common shape of all: **the table carries the exact values, the characters in the cell carry the proportion**.

| language | lines | share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:repo-langs::3}} |
| docs | 980 | 3.0% | {{cell:repo-langs::4}} |

Data: {{datalink:repo-langs}}

**Why this is the cheapest form**: a table should carry exact values anyway, and one cell adds a sense of proportion, so the reader does not have to cross-reference two places. **The cell holds only the shape; the numbers have their own columns** — an emoji is two cells wide, so the cell's width is the shape's width: `--cell` prints the bar glyphs and nothing else, in an area 16 cells wide, which is eight emoji.

---

## Lines: textchart draws them itself

A line is the easiest shape to get wrong — it has to carry a **slope**, and a slope is information. A hand-rolled line chart was tried in this project and abandoned: uglier than the library, and its numbers were off.

So the **asciigraph algorithm was ported into this CLI** (MIT; the original is the JavaScript `asciichart`) — the interpolation, the grid, the box-drawing transitions, none of it rewritten. After the port the output is character-for-character the same as the original, and a test holds it there.

```console
$ textchart apply demos/tun-latency.json
 8.34 ┤                  ╭─────────╮
 7.16 ┤             ╭────╯         ╰──────────
 5.98 ┤     ╭───────╯
 4.80 ┼─────╯
```

{{fig:line:tun-latency}}

**And a second one** (the test duration of four packages, one line each):

{{fig:line:test-duration}}

**This is why the CLI is written in Rust**: every form is drawn in the same binary — no second process, no package manager in the loop, one document in and characters out.

**Rules**:

- **The numbers on the y axis are coordinates, not data points** — the exact values come separately (`--with-source` or a link to the document).
- **Do not draw a line under four points** (a "line" through two points is a slash with no information in it).
- **Do not connect discrete data.**
- The width is 40 by default (a line needs room to turn), and `--width N` / `--height N` adjust it.

---

## The last step in picking a form

1. **Exact values plus a sense of proportion: put a bar in the table** (a table should carry exact values anyway). To get the glyphs for one cell:

   ```console
   $ textchart apply demos/gonet-code-stats.json --mode emoji --cell
   🟦🟦🟦🟦🟦🟦⬜⬜
   🟦🟦🟦🟦🟦🟦🟦🟦
   🟦⬜⬜⬜⬜⬜⬜⬜
   ```

2. **Need interaction or a scale: use SVG.** draw reads the same document; the two are not either/or — one data, two exits. The boundary is spelled out in [when to use SVG](/docs/limits/when-to-use-svg/).

Draw the same fact once. A bar in a table and an SVG chart saying the same thing read as two different facts, and the reader starts looking for the discrepancy.

---

## Frequently asked

### I just have a list of numbers. Which form do I reach for?

Start from what the numbers *are*: several amounts to compare → `bar`; one total split into parts → `stacked`; values over time → `sparkline`, or `line` when the trend deserves a full chart. A pair of measures → `dot`. If you are still unsure, the [overview page](/docs/overview/pick-the-form/) has the same table in short form.

### Why does every bar print the number next to it?

Because a bar has no scale. The glyph says "more than the row below", the number says "how much", and only the second one is exact. Drop it and the reader is back to guessing — which is also why the rules say the number has to travel with the picture.

### Can one chart show both the ranking and the trend?

Not one glyph row, no. A bar ranks; a sparkline trends. But they share a table: one row per object, a bar column and a sparkline column, and the reader sees both at once. That is the shape most dashboards should have.

### The line chart does not look like my data. Why?

Two likely reasons: the y-axis numbers are coordinates rather than your values (the exact numbers come from `--with-source` or the source document), or the line is drawing a slope the data does not support. A line is a claim — if the points are discrete, use `dot` instead.

### Do I need the CLI, or can an agent draw these by itself?

An agent that knows the rules can draw any of these by hand; the output is plain text. The CLI earns its place when the chart has to be the same every time, when the numbers come from a pipeline rather than from a prompt, or when one document should feed several backends. And when a shape does not fit, the backend says so rather than guessing: a heatmap above four levels is refused, a matrix row whose states do not match the columns is refused, and a gantt entry without a fixed date is skipped with a count of how many were skipped.
