---
title: "The number must travel with the picture"
nav: "The numbers travel with the picture"
desc: "A bar carries a proportion and nothing else. How the exact value, the share, the legend and the counting rules travel with the shape — and why a hosted link counts as publishing the data."
group: rules
order: 3
---

A bar carries a proportion and nothing else: it does not say how wide the area was, what the maximum was, or what the unit was. So the number has to travel with it, and so does the legend that says what the shades mean.

Two things are usually missing from a hand-made character chart — the numbers and the legend — and they are the two things a reader cannot guess.

## The four rules the backend keeps

Every output obeys these four, whatever the form:

1. **The numbers travel with the picture.** A bar has no scale, so the exact value and the share sit beside it.
2. **Colour is never the only encoding.** Every glyph set carries a legend; the state shapes carry a symbol as well as a shade.
3. **Discrete data is not connected.** A scatter plot is dots; a line between them would be a claim the data does not make.
4. **A share too small to see is still a share.** A non-zero value always gets at least one cell.

Two more boundaries come with them: an entry without a fixed date is not drawn, and a heatmap has one glyph per level, so the legend names every glyph that appears.

## The value and the share

The bar below carries two numbers, and both are needed, because there are two denominators in play: the bar length is relative to the largest value (or to `--max`), the percentage is the share of the total.

```text
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

`10,192` is the value; `42.9%` is its share of the 23,730 lines in the run. The number column is what removes the ambiguity — without it, the reader has to guess which of the two the bar means.

Change the denominator and the bar changes with it:

```console
$ textchart apply demos/gonet-code-stats.json --max 23730
开发 ██████████░░░░░░░░░░░░░░     10,192   42.9%
测试 █████████████░░░░░░░░░░░     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

Now the length is the share of the whole instead of the ranking, and the same rule holds in the document: a `"basis": "total"` bar draws against the total rather than the largest value. Say which denominator you used — the picture does not.

And the small row: `构建` is 2.9% of the run and still gets a filled cell. **A share too small to see is still a share**; dropping it to an empty cell would turn a small number into a zero.

## A legend that names every glyph

Colour is one channel, and when it is the only one the encoding is unreadable for anyone whose eyes or terminal disagree with it. So every glyph set carries a legend, and the legend names **every glyph that appears**:

```text
           linux  darwin windows
按行统计       ✓       ✓       ✓
表格嵌条       ✓       ✓       ✗
热力网格       ✓       ✓       ✗
文本甘特       ✓       ✓       ▲
legend: ✓ ok · ▲ warn · ✗ no
```

The state shapes carry a symbol as well as a shade, so the row still reads in a terminal with no colour at all. A stacked bar, where each segment has its own shade, carries the share and the value in its legend:

```text
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ 开发 42.9% 10,192 · ▓ 测试 54.1% 12,841 · ▒ 构建 2.9% 697
```

A heatmap is the strict case: the shades are one hue, light to dark, one glyph per level, and a cell at level 0 draws the dimmest one, `·` — so the legend carries `· 0` as well.

```text
12-17 ·░▒
18-24 ▓▒░
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

That is why the scale stops at four: the glyph set has four shades, and two levels sharing one glyph would be a lie. The tool refuses rather than draws it.

```console
$ textchart heatmap --row "12-17=0,1" --levels 8
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
```

And one rule for the shape itself: **one colour per chart**. A bar is one `🟦` for the whole chart; a different colour per row is decoration nobody can decode, because readers assume the colour means something.

## The counting rules are part of the chart

Two runs are comparable only if the rules that produced them are the same, so the rules are written down before the first run and kept next to the document the chart is rendered from. The questions people argue about:

- Physical lines or lines after stripping comments? **Physical lines**, so it matches `wc -l`.
- Only the files git tracks, or the whole working tree? **Only what git tracks** (`git ls-files`) — not `dist/out/`, not `node_modules/`.
- Does `vendor/` count? It gets **its own row**, out of the main table: about 2.1 million lines, 89 times everything else put together, and in the same table it flattens the three categories into one line.

One run of those rules produced 124 files and 23,730 lines, and every number in this article is a reading of that one run.

A chart whose rules drift is worse than no chart: it makes people believe they are comparing something. The chart is the cheap part — the rules are what cost you a rewrite of the release notes.

## An undecided date is not drawn

Drawing an undecided date as a decided one is making things up. If the plan has a "waiting for the API" entry, it stays outside the gantt — and the omission is announced rather than silent, because the backend separates the undecided entries before it draws and says how many it skipped:

```text
           W1  W2  W3  W4  W5
设计       ███
后端           ███ ███
前端           ███ ███
文档                   ███
回归                       ███
skipped 1 entry without a fixed date
```

The plan behind that chart carries one tentative entry, `等三方回复`, and it is not on the picture.

## A hosted link is the data

A URL is public, and the draw link makes that concrete: `d=` **is** the data, encoded into the link. So the link is reversible — whoever has the link has the data.

```
https://x-cmd.com/draw?type=bar&scheme=light&d=%7B%22spec%22%3A%22textchart%2Fv1%22%2C%22title%22%3A%22gonet%20%E4%BB%A3%E7%A0%81%E7%BB%9F%E8%AE%A1%20%E2%80%94%E2%80%94%20v0.6.0%22%2C%22data%22%3A%5B%7B%22label%22%3A%22%E5%BC%80%E5%8F%91%22%2C%22value%22%3A10192%7D%2C%7B%22label%22%3A%22%E6%B5%8B%E8%AF%95%22%2C%22value%22%3A12841%7D%2C%7B%22label%22%3A%22%E6%9E%84%E5%BB%BA%22%2C%22value%22%3A697%7D%5D%7D
```

Sensitive data gets rendered locally, never linked. And when you do publish, keep the document next to the picture so the numbers are one click away — the link to the source document ({{datalink:gonet-code-stats}}), or `--with-source`, which appends the document to the output itself.

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

And the last of the rules: **draw the same fact once.** If a table already carries a bar, a chart of the same thing on the same page reads as two different facts, and the reader starts hunting for the discrepancy.

## FAQ

### Does a bar show the share or the ranking?

Both, and they are different numbers. The bar length is relative to the largest value, or to `--max`, or to the total when the document says `"basis": "total"`; the percentage is always the share of the total. Say which one you drew against.

### Why does the smallest row still get a filled cell?

Because a non-zero value is not zero. 2.9% gets one cell, and the exact number sits beside it — dropping it to an empty cell would change the meaning of the row.

### When do I need a legend?

Whenever the chart has more than one meaning to carry: a stacked bar's segments, a matrix's states, a heatmap's shades. The backend prints one with every glyph set, and `--no-legend` turns it off when the caption already says what everything is.

### Can I publish a chart of private data?

Not through a hosted link — `d=` is the data, so the link is the data. Render it locally and paste the characters; the numbers are in the picture and nowhere else.

### Where do the exact values come from — the picture or the document?

Both, and they are the same numbers. The document is the source of truth and the picture is drawn from it, so the numbers travel with the shape instead of being typed in beside it.
