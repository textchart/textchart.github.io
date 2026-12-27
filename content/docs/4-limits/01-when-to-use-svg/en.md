---
title: "When to switch from characters to SVG"
nav: "When to switch to SVG"
desc: "A character chart is lossy, has no scale to read a value off, and outgrows an 80-column terminal. What each limit costs, when it is time to switch, and what to switch to."
group: limits
order: 6
---

<!--
读者画像：中级=在 README 里放了字符图，想知道有没有更好的；高级=要给团队定"图往哪放"的规矩。
价值：讲清三条硬伤各自的代价、什么时候真该换、换成什么；最后给判断顺序。
-->

Some data does not belong in a character chart. Not because the backend drew it badly — because characters cannot carry a scale, cannot give the number back, and do not grow past the width of a terminal. Three reasons, and what to use in each case.

## Reason one: it is lossy

`🟦🟦🟦⬜⬜⬜⬜⬜⬜⬜` does not decode back into 32%. The shape carries a proportion and nothing else: it does not say how wide the drawn area was, what the maximum was, or what the unit was, so no arithmetic turns the glyphs back into the number.

So every drawing needs its exact values beside it, or a link that gets you the data. The backend does the first by default — a bar prints the value and the share as columns of their own, a sparkline prints the last value and the range — and `--with-source` appends the document, so the numbers are never only in the picture:

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

**If you cannot do that, do not use a character chart** — that is not a chart that saves effort, it is a chart that lies. It is rule 4 of the rules page: the exact value needs its own column.

**When to switch:** when the number has to be quoted, compared, summed or checked by something other than a human eye, stop drawing and tabulate. A table has no resolution problem at all — the value *is* the cell. When the page renders SVG, an SVG chart puts the number on the axis, where it can be read off directly.

## Reason two: no scale, no interaction

A bar has no axis. A dot plot has no zoom. A heatmap cannot tell you the exact value of one cell.

The mechanism is that the drawn area carries position, not measurement. A bar's value axis *is* the printed column beside it, so there is no second reading of the bar. A dot plot draws a fixed grid — 24 columns by 8 rows — and prints only the ends of each range: the x minimum and maximum under the axis, the y minimum and maximum beside it. There is no tick per unit, no way to zoom, nothing to hover. A heatmap has at most four levels, because the glyph set has four shades, and the legend names the levels rather than the values.

```console
$ textchart apply demos/review-scatter.json
     900│                       ●
        │
        │               ●
        │
        │         ●        ●
        │     ●     ●
        │  ● ●  ●
       8│●●●
        └────────────────────────
         12          620
```

When a reader asks "at which minute did this line jump?", a character chart cannot answer. The way out is to move the question out of the picture: a table answers "which minute" better than any chart, and SVG answers it with an axis, a scale and a hover.

## Reason three: the picture outgrows the screen

The width is fixed: a terminal is 80 columns, a log line is a few characters wide. Ten values fit. Twenty start wrapping, scrolling, getting cut off.

The backend enforces no such threshold — it neither wraps nor truncates — so the fixed parts are these. The drawn area is 24 cells wide by default, and `--width N` changes it. A bar row is not 24 columns: it is the label, then the 24-cell bar, then a 10-column value, then a 7-column share, so the three rows in the example are 48 columns each and an 80-column terminal takes them without complaint. A wider label or a longer number pushes the row past the edge, and then the terminal wraps it. The count of values is not the width of a bar either: twenty items are twenty lines. The count does drive the width in the forms that print one glyph per value — a sparkline prints one glyph per point, a heatmap and a matrix print one cell per column, a stacked bar is a single row as wide as its categories.

What twenty values do hit is the resolution of the bar. The drawn area carries twenty-four steps of about four percent of the maximum, so values that differ by less than that draw the same length of bar, and the printed number is the only thing that separates them. [Scale and precision](/docs/limits/scale-and-precision/) works the arithmetic out, including what `--width` buys and when a table takes over.

**When to switch:** a table for tens of rows; `--width N` when the terminal has the columns; a narrower question when the data itself is wide; SVG where the page can render it.

## Where it is the only option: the medium has no renderer

Terminal output, logs, git diffs, plain-text mail, CI output, commit messages — there, SVG is not "a bit slower", it is **unreachable**: the link breaks, the diff comes out as binary noise. A PNG pasted into a terminal is a wall of bytes; a character chart is the whole payload, and it survives being copied, grepped and diffed.

That is the one place a character chart belongs.

## Where to use something else

| Where you are | Use |
|---|---|
| README / issue / PR / release / blog | SVG ([draw](https://x-cmd.com/draw)) — GitHub renders it for you |
| You need interaction: change a value, tune a parameter, explore | SVG (draw) |
| You need a real scale | SVG (draw) |
| Tens of rows | a table, not a chart |
| Terminal / log / diff / mail / CI | characters (textchart) |

The split is decided by the medium, not by taste: SVG where the page will render it, characters where nothing will.

## The better option: draw

[draw](https://x-cmd.com/draw) reads **the same data document** — `?d=` is the data itself — and gives you SVG (or PNG with `&format=png`, or an explore mode at `/draw/explore?…` where you can change the numbers).

- Repository: [x-cmd/draw](https://github.com/x-cmd/draw)
- Its skill carries the full list of chart types and parameters

So textchart and draw are **not either/or**: one data document, two exits. Characters in the terminal, SVG in the release notes, and the numbers agree because they read the same document.

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

Give the same document to draw and you get a chart with a scale you can click:

{{fig:draw:gonet-code-stats}}

> Data: {{datalink:gonet-code-stats}}

### How to build a datalink

A datalink is a link that carries the data, so a reader who has the link can recover the numbers without the picture. Two forms of it: the source document — the link above the figure — and the draw URL, where the document is the `d=` parameter:

```text
https://x-cmd.com/draw?type=bar&d=<URL-encoded JSON>
```

`d=` **is** the data, so the link is reversible: whoever has the link has the data, and can re-render it, re-scale it, or read the numbers straight out of it.

One thing to know: a hosted URL is public. Putting the data in a URL puts it on the internet, which is rule 10 of the rules page — sensitive data gets rendered locally, never linked.

Not every shape survives the trip: of the fourteen textchart forms, only four turn into a draw link, and two of them change shape on the way. The other nine have no counterpart at all — characters are their only road out. [One JSON document draws as characters or SVG](/docs/limits/draw-or-textchart/) has the table.

## Which one: three steps

1. **Who is this data for** — a person, an agent, or both.
2. **What can this medium render** — SVG? plain text? a terminal and nothing else?
3. **Where SVG renders, use draw; where it does not, use textchart.**

## Related, in case you need them

These are separate projects — each answers a different need.

**The same document as SVG** — [x-cmd/draw](https://github.com/x-cmd/draw). The other half of the spec: the chart types draw knows, every parameter, and a skill with the full list. Read it when you want the drawing rather than the drawing-in-a-terminal.

**A chart right now, with nothing installed** — [x-cmd.com/draw](https://x-cmd.com/draw). Hand it a document, get a chart back: one URL, no install, no local render, and the result can be linked, embedded or explored with the numbers changed.

**A structure diagram GitHub will render for you** — [mermaid-cookbook.github.io](https://mermaid-cookbook.github.io). 37 diagram types and 138 runnable examples, a gallery you can enter by the need rather than by the syntax, a gap list of the cases draw cannot draw yet, and an editor that keeps the source in the URL. Worth a look when the shape is a state machine, a sequence or a class diagram — the ones a character chart cannot carry.

**A link that carries the data itself** — [datalink.ac](https://datalink.ac). The data lives in the URL: a reader opens it and sees the picture, an agent reads the same link and gets the numbers. Useful when the link has to travel farther than the page it came from.

textchart covers the case none of them do: a place with no renderer at all.

## FAQ

### Is a character chart just a worse SVG?

No. It is the answer for a different medium. Where an SVG can arrive, an SVG carries a scale, an interaction and a hover that characters cannot; where nothing can render, characters are the only payload that survives.

### My README renders SVG. Should I still use textchart?

No — use [draw](https://x-cmd.com/draw) with the same document. The point of the spec is that you do not rewrite the data when you move from a terminal to a page: the same JSON feeds both.

### Can a page carry both a character chart and an SVG?

Yes, and they can be the same data. A terminal-shaped summary next to a clickable chart is a common pairing; keep the numbers in the character version, since that is the one an agent has to read.

### What if I cannot print the exact value next to the shape?

Then do not use a character chart. Put the value in a table column, or move to SVG — a chart that cannot be read back is a picture, not a chart.

### Is it safe to put internal numbers in a draw link?

No. `d=` is the data, so the link is reversible and the URL is public. Render sensitive data locally and never publish the link.

## The one line to remember

A character chart is not a cheap substitute for SVG. It is the answer for a
**different medium**. Look at the medium first, then pick the renderer — get
that order wrong and neither one comes out right.
