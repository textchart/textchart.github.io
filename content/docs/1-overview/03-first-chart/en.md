---
title: "Your first chart in three minutes"
nav: "Your first chart, three minutes"
desc: "Install the binary, write one JSON document, run one command. The document field by field, the flags every form shares, and the three errors you will hit first."
group: how
order: 3
---

<!--
读者画像：初级=刚听说这东西，想跑通第一张图；高级=要接进 CI，要搞清每个参数。
价值：三分钟走完一条路：装、写文档、跑命令。
This is the hands-on page: install, write a document, run it, then the
flags and the errors. The forms themselves are in the pick page.
-->

Three minutes: install one binary, write one JSON document, run one command. What comes out is a chart you can paste into a terminal, an issue or a README.

## Install

```console
$ cargo install textchart
```

The backend is Rust, and the crate is the whole tool: a spec in, characters out, one binary, **no runtime dependencies**. The current release is v0.5.1 — on crates.io (that command), as a NuGet tool package, and as GitHub release tarballs, so the same binary reaches a CI runner that has no Rust toolchain.

## The document

Write `chart.json`:

```json
{
  "spec": "textchart/v1",
  "type": "bar",
  "title": "CI 各阶段耗时（秒）",
  "data": [
    { "label": "build", "value": 42 },
    { "label": "test", "value": 118 },
    { "label": "package", "value": 27 }
  ]
}
```

Field by field:

- **`spec`** — the version. This backend speaks `textchart/v1` and refuses anything else.
- **`type`** — the shape. Each form wants its own fields: a bar wants `data`, a sparkline wants `series`, a matrix wants `rows` + `cols` + `cells`. The [cheat sheet](/docs/overview/pick-the-form/) lists all fourteen.
- **`title`** — the caption. Only the line chart draws it; the other forms do not print it.
- **`data`** — the rows themselves: a `label` and a `value`.
- **`max`** (optional) — the upper bound of the value axis.
- **`basis`** (optional) — `"total"` scales the bars against the sum instead of against the largest value, so a bar is the share of the whole.
- **`width`** (optional) — the width of the drawn area, in cells.

## Your first command

```console
$ textchart apply chart.json
build   █████████░░░░░░░░░░░░░░░         42   22.5%
test    ████████████████████████        118   63.1%
package █████░░░░░░░░░░░░░░░░░░░         27   14.4%
```

A bar carries no scale, so the exact value and the share travel with it — nothing here has to be read off by eye.

## The other road: the data on the command line

```console
$ textchart bar --item build=42 --item test=118 --item package=27
build   █████████░░░░░░░░░░░░░░░         42   22.5%
test    ████████████████████████        118   63.1%
package █████░░░░░░░░░░░░░░░░░░░         27   14.4%
```

The same chart, with no file to create and nothing to clean up afterwards — which is the road a script takes. A `-` in place of the file name reads standard input, so the document can arrive from a pipe:

```console
$ cat chart.json | textchart apply -
```

A form subcommand takes **no file**. Hand it one and it sends you to `apply`:

```console
$ textchart bar demos/gonet-code-stats.json
unexpected argument "demos/gonet-code-stats.json" — files go through `textchart apply <file>`
```

## The options every form shares

Nine of them:

| flag | what it does |
|---|---|
| `--mode block\|emoji` | block glyphs (safe in a code block) or emoji (for a table cell) |
| `--width N` | how wide the drawn area is, in cells — 24 by default, 40 for a line chart |
| `--height N` | how many rows a line chart takes; 0 means as many as the range needs |
| `--title TEXT` | the caption — a line chart draws it under the plot, the other forms do not print it |
| `--max N` | the upper bound of the value axis |
| `--cell` | the bar glyphs only — for a table cell whose label and numbers have their own columns; 16 cells wide, and `--width` does not change that — only a document's own `width` field does |
| `--mini` | the shape only: no value columns, no legend — except a heatmap and a matrix, which keep the legend that names their glyphs |
| `--with-source` | the chart, then the spec behind it, so the numbers are never lost |
| `--no-legend` | leave the legend out |

Not every flag means the same thing on both roads. `--type` belongs to `apply` alone — a form subcommand refuses it — while `--max` is accepted by both, and on `apply` it overrides the document's own `max` field. On `apply`, a document's `width` field beats the flag, and a quadrant grid takes its size from the document's `width` and `height` fields (15 × 9 by default), not from the flags.

```console
$ textchart apply chart.json --with-source
build   █████████░░░░░░░░░░░░░░░         42   22.5%
test    ████████████████████████        118   63.1%
package █████░░░░░░░░░░░░░░░░░░░         27   14.4%
data: {"spec":"textchart/v1","type":"bar","title":"CI 各阶段耗时（秒）","data":[{"label":"build","value":42.0},{"label":"test","value":118.0},{"label":"package","value":27.0}]}
```

Each form has its own data flags, because each form has its own shape: `bar`, `stacked`, `diverging` and `funnel` take `--item LABEL=VALUE`; `pictogram` adds `--unit N`; `bullet` takes `--item LABEL=VALUE,TARGET`; `sparkline` and `line` take `--series NAME=V1,V2,…` (and `line` a `--label NAME`); `dot` takes `--point X,Y`; `heatmap` takes `--row LABEL=V1,V2,…` and `--levels N`; `matrix` takes `--col NAME` and `--row LABEL=STATE,STATE,…`; `gantt` takes `--task LABEL=START,LEN` and `--scale NAME`; `boxplot` takes `--row LABEL=MIN,Q1,MED,Q3,MAX`; `quadrant` takes `--item NAME=X,Y,VALUE` and `--group NAME`.

A flag value splits at the first `=`, so the label is everything before it and may contain commas; where the flag carries several numbers, what follows splits on commas too. `--point X,Y` carries its two numbers without an `=` at all, and `--levels`, `--unit` and `--max` take a bare number.

Two more commands sit alongside them: `textchart validate <file>` checks a document without drawing it, and `textchart kinds` prints the fourteen names. `textchart --help` lists the whole set, and `textchart bar --help` lists one form's flags.

```console
$ textchart validate chart.json
ok: chart.json is a valid textchart/v1 (bar)
```

`--max` is the upper bound of the value axis, and it applies to the flags road as well as the document road:

```console
$ textchart bar --item build=42 --item test=118 --item package=27 --max 150
build   ███████░░░░░░░░░░░░░░░░░         42   22.5%
test    ███████████████████░░░░░        118   63.1%
package ████░░░░░░░░░░░░░░░░░░░░         27   14.4%
```

## The three errors you will hit

**The document does not say what to draw.**

```console
$ echo '{"spec":"textchart/v1"}' | textchart apply -
the document has no "type" — name the shape ("type": "bar") or use a subcommand
```

**The shape is not one of the fourteen.**

```console
$ echo '{"type":"nope"}' | textchart apply -
unknown type "nope" — this backend draws: bar, stacked, sparkline, dot, heatmap, pictogram, matrix, gantt, bullet, diverging, funnel, boxplot, line, quadrant
```

**The version or a field is wrong.**

```console
$ echo '{"spec":"textchart/v2","type":"bar","data":[{"label":"a","value":1}]}' | textchart apply -
unknown spec version "textchart/v2" (this backend speaks textchart/v1)
```

```console
$ echo '{"type":"quadrant"}' | textchart apply -
quadrant needs "items": [{"name":…,"x":0.2,"y":0.8}]
```

```console
$ echo '{"type":"heatmap","levels":5,"rows":[{"label":"a","values":[1]}]}' | textchart apply -
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
```

Every refusal names the thing it needs: the shape it can draw, the field it is missing, or the limit that was crossed.

**One case is not an error at all.** A gantt entry without a fixed date is not drawn — drawing an undecided date as a decided one is making things up — so the entry is skipped, and the output says how many it skipped. The rest of the chart still comes out.

```console
$ echo '{"type":"gantt","scale":["W1","W2"],"tasks":[{"label":"design","start":0,"len":1},{"label":"third party","start":1,"len":1,"tentative":true}]}' | textchart apply -
            W1  W2
design      ███
skipped 1 entry without a fixed date
```

## FAQ

### A document or flags — which one?

Use the **document** when the data is an artefact you review, share and keep: one JSON that several backends read, and a shape you can change with `--type` without touching the data. Use the **flags** when the chart is a one-off or lives in a script: nothing to create, nothing to clean up.

### Can I check a document before drawing it?

Yes: `textchart validate <file>` prints whether it is a valid document and which shape it carries, without drawing anything.

### Why does my chart have no numbers on it?

Because `--mini` was passed (or `--cell`): those print the shape alone. Drop the flag and the values come back — the numbers are part of the output, not an extra.

### How do I put the chart in a table cell?

`--mode emoji --cell` prints the bar glyphs and nothing else, in an area 16 cells wide — eight emoji — so the table keeps its own columns for the label and the numbers. [Put a chart inside a table cell](/docs/practice/in-a-table/) has the whole recipe.

### Do I have to install it?

No. The output is text, so an agent can draw the chart itself. Install the binary when the chart has to be identical every time, or when the numbers come from a pipeline instead of from a prompt.
