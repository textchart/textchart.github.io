---
title: "Every release ships the same chart"
nav: "The same chart every release"
desc: "How a pipeline produces a chart that does not drift: pin the counting rules, pick one of two command paths, let the binary draw it, archive the data beside it."
group: practice
order: 3
---

<!--
Reader: someone whose release script prints a chart, and someone who has to make sure the numbers in last month's release notes and this month's are actually comparable.
Value: a pipeline that produces the same chart every time, and keeps the data with it.
-->

A chart drawn by hand comes out different the next time somebody else draws it — a different width, a different label, a glyph set from a different version of the tool. A chart drawn by a script does not, and that is the whole reason to script it.

Four steps, and the order matters: pin the counting rules, pick one of the two command paths, let the binary do the drawing, archive the data beside the picture.

## Pin the counting rules first

Two runs can be compared only if the rules behind them are the same. So the rules live in the repository, next to the script that counts, not in the head of whoever reads the release notes:

- Count only **files git tracks** (`git ls-files`) — not the `dist/out/` artifacts, not `node_modules/`.
- **Physical lines**, not lines-after-stripping-comments — it has to match `wc -l`.
- `vendor/` gets **its own row**, out of the main table: about 2.1 million lines, 89 times everything else put together, and in the same table it flattens the other categories into one line.

One run of the counting script over the Go project in [the four places](/docs/practice/where-charts-go/) produces 124 files and 23,730 lines. Every number in every release note is a reading of one such run, and the rules are what make two readings comparable. When the rules drift, comparability across versions goes with them, and no amount of careful drawing puts it back.

## Two paths, and no swapping between them

**A document.** `textchart apply <spec.json|->` reads the document, and the `type` field inside it says which shape to draw. `-` reads standard input, and `--type` overrides the type the document carries.

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

**Flags.** `textchart <form> [flags]` puts the data on the command line, with no file to create and nothing to clean up afterwards:

```console
$ textchart bar --item 开发=10192 --item 测试=12841 --item 构建=697
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

Same chart, same bytes. A form subcommand takes no file — hand it one and it says so, then prints that form's usage:

```console
$ textchart bar demos/gonet-code-stats.json
unexpected argument "demos/gonet-code-stats.json" — files go through `textchart apply <file>`
```

A script that also writes the numbers somewhere else — a release note, an archive, another tool — wants the **document**: one file, several backends reading it. A script whose data is already in hand and leaves nothing behind wants the **flags**.

Every form has its own data flags, because every form has its own shape:

| form | data flags |
|---|---|
| `bar` `stacked` `diverging` `funnel` | `--item LABEL=VALUE` |
| `pictogram` | `--item LABEL=VALUE` `--unit N` |
| `bullet` | `--item LABEL=VALUE,TARGET` |
| `sparkline` `line` | `--series NAME=V1,V2,…` `--label NAME` |
| `dot` | `--point X,Y` |
| `heatmap` | `--row LABEL=V1,V2,…` `--levels N` |
| `matrix` | `--col NAME` `--row LABEL=STATE,STATE,…` |
| `gantt` | `--task LABEL=START,LEN` `--scale NAME` |
| `boxplot` | `--row LABEL=MIN,Q1,MED,Q3,MAX` |
| `quadrant` | `--item NAME=X,Y,VALUE` `--group NAME` |

A flag value splits at the first `=`, so the label is everything before it and may contain commas; where the flag carries several numbers, what follows splits on commas too. `--point X,Y` carries its two numbers without an `=` at all, and `--levels`, `--unit` and `--max` take a bare number.

## The nine flags a script actually uses

| flag | what it does |
|---|---|
| `--mode block\|emoji` | block glyphs (safe in a code block) or emoji (for a table cell) |
| `--width N` | how wide the drawn area is, in cells — 24 by default, 40 for a line chart |
| `--height N` | how many rows a line chart takes; 0 means as many as the range needs |
| `--title TEXT` | the caption — a line chart draws it under the plot, the other forms do not print it |
| `--max N` | the upper bound of the value axis |
| `--cell` | the bar glyphs only, for a table cell that has its own columns for the label and the numbers; always sixteen cells wide — `--width` does not change that, only a document's own `width` field does |
| `--mini` | the shape only: no value columns, no legend — except a heatmap and a matrix, which keep the legend that names their glyphs |
| `--with-source` | the chart, then the document behind it, so the numbers are never lost |
| `--no-legend` | leave the legend out |

Not every flag means the same thing on both paths. `--type` belongs to `apply` alone — a form subcommand refuses it — while `--max` is accepted by both, and on `apply` it overrides the document's own `max` field. On `apply`, a document's `width` field beats the flag, and a quadrant grid takes its size from the document's `width` and `height` fields (15 × 9 by default), not from the flags.

Same data, another shape — `--type` is enough:

```console
$ textchart apply --type stacked demos/gonet-code-stats.json
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ 开发 42.9% 10,192 · ▓ 测试 54.1% 12,841 · ▒ 构建 2.9% 697
```

## Why the chart comes out the same every time

The binary is the reason. One Rust program, no runtime dependencies, and the same input writes the same bytes: the same glyphs, the same column widths, the same rounding of the percentages. Two runs a week apart produce two identical files, and a diff between them is a diff in the data.

Two things can still move the picture, and both get pinned rather than hoped for:

- **The version.** The glyph set lives in the binary, so a new release can draw a slightly different bar. Pin the version — the crate is at 0.5.1 — and upgrade it on purpose.
- **The flags.** The width, the mode and the maximum are inputs like any other. Pass them from one place, not from each caller.

An agent asked to "draw the same chart again" may well draw a different chart: the numbers can come out right and the shape still drifts. The binary does not drift.

This site runs on the same rule: every figure on a page is drawn by the backend at build time, and CI re-renders the snapshots and fails if they moved. A page can never show a chart the backend would not draw today.

## Keep the data beside the picture

A chart without its data is a claim; a chart with its data is a record. `--with-source` writes the document under the picture, so the file that goes into the archive carries the numbers that produced it:

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

And the document is checked before it is drawn, so a malformed file fails the job instead of shipping a wrong picture:

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)
```

So a release script comes down to a few lines, and the archive is the document plus the output:

```bash
#!/bin/sh
set -eu
textchart validate stats/code-stats.json
textchart apply stats/code-stats.json --with-source > out/code-stats.txt
```

Commit `stats/code-stats.json` next to it, and the next run has something to be compared against: the same rules, version, flags and document shape. The release notes, the CI log and the README all read that one document, as in [the four places](/docs/practice/where-charts-go/).

## For agents: the same rules, read offline

The rules on this site are packaged for agents to read offline — one skill, named after the project, mirrored from the repository: the [skill](/skills/textchart/).

Reading it is enough to draw the chart; the output is text, so an agent can produce it without the CLI installed. The CLI earns its place in three cases: the same chart every time, where the output does not drift with the model; numbers that arrive from a pipeline — CI, a release script, a cron job; and the document itself as the unit of work, one JSON that several backends read.

What you end up with is a pipeline you can run again in six months and still compare against: the rules pinned, the version pinned, the flags pinned, the data archived with the picture.

## FAQ

### Do I need the CLI, or can an agent draw the chart?

An agent can draw it without the CLI — the output is text either way. The CLI is worth installing for the three things it does that an agent cannot: the same chart every time, with no drift with the model; numbers pulled straight from a pipeline; one document that several backends read.

### Should a script use a document or flags?

The document when the script also writes the numbers somewhere else — a release note, an archive, another backend: one file, several readers. The flags when the data is already in the script and nothing is left behind afterwards.

### How do I know two runs used the same rules?

The rules live in the repository next to the script, and the archive holds the data with the picture: `--with-source` writes the document under the chart, so a later run can be compared against an earlier one field by field.

### The chart changed but the data did not. What moved?

Either the binary was upgraded — the glyph set lives in it — or a flag changed, most often the width or the mode. Pin the version and pass the flags from one place.

### Where do the numbers for the release notes come from?

From the same document the CI log draws. [The four places](/docs/practice/where-charts-go/) spell out which form each place takes; the rule is that the document decides the numbers and the medium decides the renderer.
