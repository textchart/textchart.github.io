---
title: "Too many values, not enough room"
nav: "Scale and precision"
desc: "The picture is 24 cells wide, a terminal is 80 columns, and a bar has twenty-four steps of resolution. How wide a chart can get before it wraps, how many rows still read, and where the exact numbers go."
group: limits
order: 8
---

<!--
读者画像：中级=数据点越来越多，图表开始难看；高级=要给团队定"多大的数据该画图、该写字"的红线。
价值：讲清宽度的真实构成、行的上限、精度怎么算、精度怎么买回来、什么时候改成表格。
-->

A character chart has a fixed amount of room. The picture is 24 cells wide by default, a terminal is 80 columns, and every bar is a whole number of cells. Past that, the chart stops being a shape and becomes a wall — and the numbers stop being readable. Here is how the room is spent, and what to do when the data no longer fits.

## The picture is 24 cells wide

That is the default width of the drawn area, and `--width N` changes it:

```console
$ textchart apply demos/gonet-code-stats.json --width 40
开发 ████████████████████████████████░░░░░░░░     10,192   42.9%
测试 ████████████████████████████████████████     12,841   54.1%
构建 ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

Two forms have their own defaults: the line chart takes **40** cells, because a line needs room to be a line, and `--cell` takes **16** cells — eight emoji — because a table cell is narrow.

## A bar row is 48 columns, not 24

The 24 cells are only the shape. The row around it is wider: the label, then the 24-cell bar, then a 10-column value, then a 7-column share.

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

Those three rows are 48 columns each, and an 80-column terminal takes them without complaint. A wider label or a longer number pushes the row past the edge — here it is 92 columns, and the terminal folds it:

```console
$ textchart bar --item "一个非常长的标签它占掉了非常多的终端列数宽度空间=120" --item b=100
一个非常长的标签它占掉了非常多的终端列数宽度空间 ████████████████████████        120   54.5%
b                                                ████████████████████░░░░        100   45.5%
```

The backend enforces no threshold here: it neither wraps nor truncates. It prints the row and lets the terminal decide. So the label is part of the budget — a long label is the first thing to shorten, not the bar.

## How many rows still read

The number of values is not the width of a bar: twenty items are twenty lines, and twenty lines are not wide. The terminal scrolls them; a log file keeps them.

What the count does hit is the moment the picture stops being a picture:

- **Ten values fit; twenty start wrapping, scrolling, getting cut off.**
- **A bar stops helping past about a dozen rows.** Past that, the reader is scrolling a list of numbers that could have been a table.
- **A dot plot breaks past about twenty points.** The grid is 24 columns by 8 rows, so more points than that turn the picture into a mosaic.
- **A quadrant grid is 15 × 9 by default** — 135 cells. Past roughly twenty items the labels and the dots fight each other for the same space.

## Where the count becomes the width

Some forms print one glyph per value, and then the count *is* the width:

- a sparkline prints one glyph per point;
- a heatmap and a matrix print one cell per column;
- a stacked bar is a single row as wide as its categories.

```console
$ textchart sparkline --series "x=1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30"
x ▁▁▁▂▂▂▂▃▃▃▃▄▄▄▄▅▅▅▅▆▆▆▆▇▇▇▇███         30  [1 – 30]
```

Thirty points are thirty glyphs, and a heatmap of a week of CI runs is twenty-four columns wide:

```console
$ textchart apply demos/ci-duration.json
周一 ·····░▒▓▓███▓▓██▓▒▒░░···
周二 ····░▒▓███▓▓███▓▒▒░░····
周三 ····░▓██▓▓▓████▓▒▒░░····
周四 ····░▒▓██▓▓▓██▓▓▒▒░░····
周五 ·····▒▓███▓▒▓██▓▒░░░····
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

A heatmap's width is fixed by the data, not by `--width`: the number of columns is the number of values in a row. That is also why a heatmap row belongs in **one** table cell — the glyphs are the cell boundaries, and the table's rules would cut the picture into confetti.

## Precision: twenty-four steps

The bar's cell count is `round(value / max × 24)`, with one rule on top: a non-zero value always takes at least one cell, and a zero takes none.

Two consequences follow, and they are the reason a bar always ships with its numbers:

1. **The bar has twenty-four steps** — about four percent of the maximum each. Two values that differ by less than that draw the same length of bar.
2. **Everything below about six percent of the maximum lands on the same single cell.** Only the printed number separates them.

```console
$ textchart bar --item alpha=120 --item beta=5 --item gamma=3
alpha ████████████████████████        120   93.8%
beta  █░░░░░░░░░░░░░░░░░░░░░░░          5    3.9%
gamma █░░░░░░░░░░░░░░░░░░░░░░░          3    2.3%
```

`beta` and `gamma` are different numbers and the same one cell. The printed column is the only thing that tells them apart — which is rule 4 of the rules page, and the reason a bar without numbers is not a chart.

In emoji mode the bar is twelve glyphs of two cells each, so the smallest visible step doubles: twelve steps of about eight percent instead of twenty-four steps of about four.

## Buying the precision back

Three moves, in the order worth trying:

**Print the number.** Always. It is free, it is the exact value, and it is the only part of the chart an agent can read.

**Fix the upper bound.** The bar is measured against the largest value unless the document or the command says otherwise. `--max N` sets that bound explicitly, which makes the picture mean what you say it means:

```console
$ textchart apply demos/gonet-code-stats.json --max 20000
开发 ████████████░░░░░░░░░░░░     10,192   42.9%
测试 ███████████████░░░░░░░░░     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

**Buy more cells.** `--width N` buys resolution directly: the same three values on a 40-cell bar separate `beta` from `gamma`, because the small value now gets two cells and not one.

```console
$ textchart bar --item alpha=120 --item beta=5 --item gamma=3 --width 40
alpha ████████████████████████████████████████        120   93.8%
beta  ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░          5    3.9%
gamma █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░          3    2.3%
```

## When to use a table instead

Past about a dozen rows, a table wins — and it wins on precision, not just on length: a table has no resolution limit, so every value is exact and every value is quotable.

The form that keeps both is the one the whole site is built around: **the table carries the exact values, one cell carries the proportion.** The document sets `"basis": "total"`, so the bar is the share of the whole rather than of the largest row, and `--cell` prints the bar glyphs alone:

| Language | Lines | Share | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:cell:repo-langs::3}} |
| docs | 980 | 3% | {{cell:cell:repo-langs::4}} |

Data: {{datalink:repo-langs}}

Ten rows of this, in a terminal, a README or an issue comment — the table does the aligning, the numbers stay exact, and the reader gets the shape for free.

## FAQ

### How many rows is too many?

A bar stops helping past about a dozen rows; past twenty values the picture overflows an 80-column terminal. Tens of rows belong in a table, with one cell for the proportion if you want the shape too.

### How do I keep the precision?

Print the exact value beside every shape, fix the upper bound with `--max`, and buy resolution with `--width N`. The picture alone never carries the number — that is what the printed column is for.

### Does `--width` change the whole row?

Only the shape. The row is the label plus the bar plus a 10-column value and a 7-column share, so a 40-cell bar is a 64-column row. The label is what usually pushes a row past 80 columns.

### Is a heatmap limited by `--width`?

No. A heatmap prints one cell per value, so its width is the number of values in a row. That is also why a heatmap row goes into a single table cell instead of one cell per column.

### When do I stop and switch to SVG?

When the reader needs to read a value off the picture, zoom, or hover — the three things a character chart cannot do. [Three reasons a character chart is the wrong answer](/docs/limits/when-to-use-svg/) has the full comparison.

## The one line to remember

The picture is 24 cells wide and the numbers are the point. When the values no longer fit, widen the bar, print the number — or stop drawing and make a table.
