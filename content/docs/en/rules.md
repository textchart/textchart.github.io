---
title: "Draw it so nobody reads it wrong"
nav: "Traps"
desc: "Twelve traps that have bitten this project — width, colour, connecting lines, counting rules, dates, and the hand-rolled line chart — each with the fix, so the reader gets the number instead of a wrong conclusion."
group: how
order: 4
---



A character chart carries no scale and no second chance: **get one detail wrong and the reader draws a wrong conclusion.**

All twelve of these have bitten this project. They are here not to look thorough, but so the next chart does not step on them again. Each one comes with the fix.

## 1. Emoji are not the same width in a monospace font

The same 🟦 can be one cell in one terminal and two in another. **A bar aligned with spaces leans as soon as one emoji is wider than the others.**

The character backend plans for two cells per emoji: in emoji mode it draws half as many glyphs for the same area, and it prints the shape **last** — label, number, shape — so a terminal that disagrees about the width cannot shift the columns before it. The same document in both modes:

```text
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

```text
开发     10,192   42.9% 🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦⬜⬜
测试     12,841   54.1% 🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦
构建        697    2.9% 🟦⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
```

So: **put bars in table cells** (the table does the aligning), and **keep code blocks to glyphs that are one cell wide** — the block elements and the eighths (`█▓▒░▉▊▋▌▍▎▏`), the sparkline steps (`▁▂▃▄▅▆▇█`), the heatmap shades (`·░▒▓█`), the `●` of a dot plot, and the box drawing the line chart and the axes use (`─│╭╮╰╯╴╶└`). Each of them takes one cell in a monospace font.

`block` for code blocks. `emoji` for a table cell, and it wants `--cell` — the bar glyphs only, so the label and the numbers get their own table columns:

```console
$ textchart apply demos/gonet-code-stats.json --mode emoji --cell
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

One row per bar; the table supplies the label and the numbers.

## 2. Chinese characters are twice as wide

In a monospace font a CJK character takes **two cells**. Three of them are as wide as `abc`. **Measuring width in characters gives you a leaning chart, every time.**

The backend measures **display width**, not character count, so Chinese and English labels line up:

```text
开发 ████████████████████████     10,192     50%
abc  ████████████████████████     10,192     50%
```

Tree descriptions and Chinese labels in gantt charts have bitten this rule.

## 3. Colour cannot be the only encoding

A colour-blind reader cannot tell 🟩 from 🟥. Colour is one channel, and when it is the only one, the encoding is unreadable for anyone whose eyes or terminal disagrees with it.

Give every state a **symbol** or a **value**, and let every glyph set carry a legend. The state glyphs carry a symbol as well as a shade:

```text
   a b
r1 ✓ ▲
r2 ✓ ✗
legend: ✓ ok · ▲ warn · ✗ no
```

**One colour per chart** — that is what a bar does (one 🟦 for the whole chart). A different colour per row is decoration nobody can decode; readers assume the colour means something. A chart where each segment has its own colour (a stacked bar) must carry a legend saying which segment is which:

```text
██████████████▓▓▓▓▓▓▓▓▓▓
legend: █ dev 60% 60 · ▓ test 40% 40
```

## 4. The exact value needs its own column

A bar carries a proportion; a sparkline carries a shape. **A bar with no numbers beside it is useless to an agent** — it reads a row of squares and has to guess.

This is not a matter of taste. It is a matter of survival. Two denominators are in play in a bar chart: the bar length is relative to the largest value (or to `--max`), the percentage is the share of the total. The number column is what removes the ambiguity.

So the value and the share travel with the bar, always. And when they cannot travel with it, the chart is not a chart — use SVG.

## 5. Discrete data is not connected

Dot plots and rug plots hold discrete data. A line between the points says something the data does not say (a slope is information). And once the lines are gone, the few verticals still look like data — so keep the axis line thin.

The dot plot draws one `●` per point and interpolates nothing:

```text
       7│            ●
        │
        │
        │
        │                       ●
        │
        │
       2│●
        └────────────────────────
         1           3
```

## 6. A heatmap does not get a column per cell

The glyphs are the cell boundaries; the table's rules would cut the heatmap into confetti. **A whole row goes into one cell.**

This one has bitten too: the heatmap turned into a pile of little boxes, and the reader saw a table, not a heatmap. The shades are one hue, light to dark, so the scale stays monotone.

The legend has to name **every glyph that appears** — a cell at level 0 draws the dimmest one, `·`, so the legend carries `· 0` too:

```text
12-17 ·░▒▓
18-24 ░▒▓▓
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

The scale has four steps, because the glyph set has four shades; asking for more is refused rather than answered with two levels sharing one glyph:

```console
$ textchart heatmap --row "12-17=0,1" --levels 8
```

## 7. An entry without a fixed date does not go into a gantt

Drawing an undecided date as a decided one is **making things up**. If the plan has a "waiting for the API" entry, it stays outside the gantt.

The backend separates the undecided entries before it draws: they are skipped, and the output says how many were skipped, so the omission is visible instead of silent. The plan behind this one carries a single tentative entry, `等三方回复`, which is not on the chart:

```text
           W1  W2  W3  W4  W5
设计       ███
后端           ███ ███
前端           ███ ███
文档                   ███
回归                       ███
skipped 1 entry without a fixed date
```

## 8. The counting rules have to be fixed

Physical lines or logical lines? Does `vendor/` count? Only files git tracks, or the whole working tree?

**Comparability across versions depends on the rules not moving.** A chart whose rules drift is worse than no chart: it makes people believe they are comparing something.

Write the rules down before the first run, and keep them next to the document the chart is rendered from — the next run reads the same document, so it is bound by them.

## 9. One chart answers one question

Lines and files in one chart are two units, and the reader cannot compare them. **Two charts.**

## 10. A hosted URL is public

Putting data in a URL puts it on the internet. The draw link makes this concrete: `d=` **is** the data, so the link is reversible — whoever has the link has the data.

Sensitive data gets rendered locally, never linked.

## 11. Draw the same fact once

If a table already carries a bar, do not put a chart of the same thing on the same page. The reader reads it as two different facts and starts looking for the discrepancy.

## 12. A hand-rolled line chart is uglier than the library, and less accurate

A hand-rolled ASCII line chart comes out uglier than the algorithm, and its numbers are off. Lines have a settled algorithm — [asciigraph](https://github.com/guptarohit/asciigraph) (Go, MIT; the original is the JavaScript `asciichart`) — and that algorithm is implemented in this backend (`textchart line`), with the output matching the original character for character and a test holding it there:

```text
 8.34 ┤                  ╭─────────╮
 7.16 ┤             ╭────╯         ╰──────────
 5.98 ┤     ╭───────╯
 4.80 ┼─────╯
```

**So "do not hand-roll" means: do not invent a line algorithm, use that one** — not "install two libraries".

---

## The one line to remember

Twelve traps, one cause: **a character chart is lossy**. So the only question is: **can the reader get the number they need out of this chart?**

If not, add a number. If you cannot add one, use SVG instead.
