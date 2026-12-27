---
title: "Pick the chart by the shape of your data"
nav: "Match the chart to your data"
desc: "Fourteen forms, one cheat sheet: look at the shape of the numbers you have — a ranking, a whole made of parts, a series over time, a relation, a spread, a plan, a target — and the form follows."
group: how
order: 2
---

<!--
读者画像：初级=手里有一组数，想知道能画成什么样；高级=要给 agent 选形式。
价值：按"手里是什么数据"选，不用背 API。
This is the pick page: the shape of the data decides the form. The fourteen
forms are expanded one by one in the next chapter; here they are a cheat
sheet, plus the table you fall back on when none of them fits.
-->

You have a set of numbers. Before you go looking for a charting library, **ask what the numbers are**: a few amounts to rank? One whole made of parts? A series over time? Two measures that might relate?

The shape decides the form. Fourteen forms, grouped below by the shape of the data they fit. Every block on this page is the character backend's own output, not a hand-placed sample — the site build re-runs the backend and compares snapshots, so the chart on the page is what the binary draws today.

> Each form is expanded in [the next chapter](/docs/visualizations/all-forms/): what it looks like, the rules the backend obeys, and when not to use it. The same forms drawn **with emoji** are in [the emoji chapter](/docs/visualizations/emoji/). ASCII structure diagrams have their own: [the structure chapter](/docs/visualizations/structure/).

<div class="gallery">
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-few-numbers-ranked">
    <p class="fig-label">Bar <span class="k">bar</span></p>
    {{chart:gonet-code-stats::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#one-whole-made-of-parts">
    <p class="fig-label">Stacked bar <span class="k">stacked</span></p>
    {{chart:gonet-share::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-series-over-time">
    <p class="fig-label">Sparkline <span class="k">sparkline</span></p>
    {{chart:build-times::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#how-two-measures-relate">
    <p class="fig-label">Dot plot <span class="k">dot</span></p>
    {{chart:scatter::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-two-dimensional-spread">
    <p class="fig-label">Heatmap <span class="k">heatmap</span></p>
    {{chart:commit-hours::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-count">
    <p class="fig-label">Pictogram <span class="k">pictogram</span></p>
    {{chart:release-cadence::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#who-supports-what">
    <p class="fig-label">State matrix <span class="k">matrix</span></p>
    {{chart:platform-matrix::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-plan">
    <p class="fig-label">Text gantt <span class="k">gantt</span></p>
    {{chart:roadmap::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-value-and-a-target">
    <p class="fig-label">Bullet graph <span class="k">bullet</span></p>
    {{chart:gonet-ratio::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#change-with-a-sign">
    <p class="fig-label">Diverging bar <span class="k">diverging</span></p>
    {{chart:latency-sla::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-series-of-stages">
    <p class="fig-label">Funnel <span class="k">funnel</span></p>
    {{chart:funnel::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#the-spread-of-one-measure">
    <p class="fig-label">Box plot <span class="k">boxplot</span></p>
    {{chart:response-times::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#lines-textchart-draws-them-itself">
    <p class="fig-label">Line <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#two-measures-one-position">
    <p class="fig-label">Quadrant <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>

## The cheat sheet: shape → form

| the shape of your data | form | the data is | the document wants |
|---|---|---|---|
| a few amounts, ranked | `bar` | `--item LABEL=VALUE` | `data` |
| one whole made of parts | `stacked` | `--item LABEL=VALUE` | `data` |
| a series over time | `sparkline` | `--series NAME=V1,V2,…` | `series` |
| a series over time, drawn in full | `line` | `--series NAME=V1,V2,…` `--label NAME` | `series` |
| how two measures relate | `dot` | `--point X,Y` | `points` |
| a two-dimensional spread | `heatmap` | `--row LABEL=V1,V2,…` `--levels N` | `rows` |
| a count | `pictogram` | `--item LABEL=VALUE` `--unit N` | `rows` |
| who supports what | `matrix` | `--col NAME` `--row LABEL=STATE,STATE,…` | `rows` + `cols` + `cells` |
| a plan | `gantt` | `--task LABEL=START,LEN` `--scale NAME` | `tasks` + `scale` |
| a value against a target | `bullet` | `--item LABEL=VALUE,TARGET` | `rows` |
| change with a sign | `diverging` | `--item LABEL=VALUE` | `data` |
| a series of stages | `funnel` | `--item LABEL=VALUE` | `data` |
| the spread of one measure | `boxplot` | `--row LABEL=MIN,Q1,MED,Q3,MAX` | `rows` |
| two measures, one position | `quadrant` | `--item NAME=X,Y,VALUE` `--group NAME` | `items` |

A flag value splits at the first `=`, and what follows splits on commas — so a label may contain commas of its own. `textchart kinds` prints the fourteen names, and the [first-chart page](/docs/overview/first-chart/) lists the nine options every form shares.

## The catch: what each form insists on

| form | what it insists on | when not to use it |
|---|---|---|
| `bar` | the exact value and, once there is more than one row, the share travel with it; a non-zero value gets at least one cell; the document can set `"basis": "total"` to scale against the sum instead of the largest value | the reader needs a scale or interaction, or there are more than a dozen rows |
| `stacked` | one glyph per segment, and the legend names every segment — the segments carry no label of their own; the legend gives each its share and its absolute value | more than five or six categories (the legend gets longer than the chart), or comparing two segments in the middle |
| `sparkline` | shape only, so the numbers get their own column: the output carries the last value and the range `[min – max]`; `▁▂▃▄▅▆▇█` is eight levels of height, one glyph per point; eight to sixteen points is a reading guideline, not a backend limit — it draws as many points as it is given | fewer than four points (the shape is noise), or points that are not a continuous process |
| `line` | the numbers on the y axis are coordinates, not data points — the exact values come separately; never under four points; never connect discrete data | the data is discrete, or the values are not a continuous process |
| `dot` | discrete data is not connected; a line between points is a claim the data does not make; keep the axis line thin | the data is continuous (then it wants a line) |
| `heatmap` | one glyph per level and a legend naming every glyph that appears, `· 0` included; `levels` is at most 4 — two levels sharing a glyph would make the legend lie; the scale must be monotone, and the block shades `·░▒▓█` are one hue, light to dark, while the emoji ramp `⬜🟦🟩🟨🟧` is a rainbow — draw it in block mode when the order of the levels carries the meaning; no numbers in the cells; a whole row goes in one cell, never one cell per column, and the backend neither wraps nor truncates it; twelve to sixteen columns per row is a reading guideline, not a limit | you really need 24 cells or more (use SVG), or the reader wants exact values |
| `pictogram` | the legend is mandatory — `legend: 1 █ = 10` — otherwise a glyph is worth nothing; the unit is a round number near `max / 8`, so the longest row lands on about eight glyphs, and a row is capped at 24 glyphs; a value below half a unit rounds down to no glyph, which is why the exact count sits at the end of the row | the values are wildly different (a few of them blow the row up), or the reader wants a proportion rather than a count |
| `matrix` | the states are `✓ ok · ▲ warn · ✗ no` and the legend prints all three — colour is never the only encoding; a state nobody recognises is `?` in characters and `❔` in emoji; a row must carry exactly as many states as there are columns, and the backend refuses a mismatch rather than padding it | hardly ever — but remind yourself: this should be a table, not a chart |
| `gantt` | the scale header and the bars share one cell width — three cells per scale unit, one space between — or the ticks drift off; an entry without a fixed date is not drawn: mark it `"tentative": true` and the backend skips it and says how many it skipped | more than ten entries, or the scale is harder to read than the bars |
| `bullet` | the target is a marker (`▏`), not a second bar; the target, the value and the maximum all get numbers; the maximum is the larger of the two unless the document sets `max` | there is no target (then it is just a bar) |
| `diverging` | the zero line sits in the middle and both bars grow away from it; a negative bar ends at the line and carries a `◀` — a bar pinned to the left edge would read as a smaller change than it is, and the two directions are drawn differently, not only coloured differently | every value has the same sign (the shape buys you nothing — use a bar) |
| `funnel` | the percentage is against the first step, not against the previous one — readers assume the latter, so either say which it is or give absolute values only | the steps are not strict subsets of each other (parallel sources, for instance) |
| `boxplot` | min / q1 / med / q3 / max all get numbers — the box itself is only a shape | the sample is too small to have meaningful quartiles |
| `quadrant` | `x` runs from 0 at the left edge to 1 at the right, `y` from 0 at the bottom to 1 at the top, and the grid is 15 columns by 9 rows unless the document sets `width` and `height`; the symbol marks "there is something here", the colour block says how big it is; the labels sit in two layers, above the chart and below it — not four sides, because a label beside the chart has to be padded to the widest label on that side, and wide characters make that padding wrong — and each label sits where its own item is, moving to the next line when two of them would collide | more than twenty points (the grid cannot hold them), or the reader wants exact coordinates |

A line is the easiest shape to get wrong — it has to carry a slope, and a slope is information. A hand-rolled line chart was tried in this project and abandoned: uglier than the library, and its numbers were off. So the **asciigraph algorithm was ported into this CLI** (MIT; the original is the JavaScript `asciichart`) — the interpolation, the grid, the box-drawing transitions, none of it rewritten. After the port the output is character-for-character the same as the original, and a test holds it there.

## One example, end to end

The commonest shape of all: a few amounts, ranked.

{{fig:gonet-code-stats}}

Data: {{datalink:gonet-code-stats}}

```console
$ textchart bar --item dev=10192 --item test=12841
dev  ███████████████████░░░░░     10,192   44.2%
test ████████████████████████     12,841   55.8%
```

The number on the right of the bar is not decoration — it is the only exact information in the chart.

## When no form fits: use a table

The most common shape of all is not a chart at all: **the table carries the exact values, the characters in the cell carry the proportion**.

| language | lines | share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:cell:repo-langs::3}} |
| docs | 980 | 3.0% | {{cell:cell:repo-langs::4}} |

Data: {{datalink:repo-langs}}

**Why this is the cheapest form**: a table should carry exact values anyway, and one cell adds a sense of proportion, so the reader does not have to cross-reference two places. **The cell holds only the shape; the numbers have their own columns** — an emoji is two cells wide, so the cell's width is the shape's width: `--cell` prints the bar glyphs and nothing else, in an area 16 cells wide, which is eight emoji.

```console
$ textchart apply demos/gonet-code-stats.json --mode emoji --cell
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

## And when the reader needs a scale

**Need interaction or a scale: use SVG.** [draw](https://x-cmd.com/draw) reads the same document; the two are not either/or — one data, two exits. The boundary is spelled out in [the limits chapter](/docs/limits/when-to-use-svg/).

Draw the same fact once. A bar in a table and an SVG chart saying the same thing read as two different facts, and the reader starts looking for the discrepancy.

> The full field list is in [`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md); runnable examples are in [`demos/`](https://github.com/textchart/textchart/tree/main/demos).

## FAQ

### How do I choose between a bar and a stacked bar?

Ask whether the reader wants a **ranking** (which amount is bigger) or a **composition** (what these parts make of the whole). A bar ranks, a stacked bar shows one whole; a stacked bar with three parts is a ranking you have to read sideways.

### A sparkline or a line chart?

A sparkline is a shape with no scale, so it earns its place as **one column of a table** — one row per object, one column per trend. A line chart is a chart: it has an axis, a scale and a title. Use the line chart when the reader has to read a value, the sparkline when they only have to compare shapes.

### What if my data does not fit any of the fourteen?

Make a table. A character chart is a shape, not a store of values; if the reader wants the numbers, the numbers belong in columns, and a bar in the cell gives them the proportion for free.

### Can I mix two forms in one picture?

Not in one chart. Two charts side by side are fine — the backend draws one shape per document. What you cannot do is put two shapes in one cell or one row: they would have to share a scale, and there is no scale.

### Do I have to learn fourteen commands?

No. One command, `textchart apply <document>`, draws whatever the document says, and `--type` changes the shape. The cheat sheet above is for choosing the `type`, not for memorising flags.
