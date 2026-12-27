---
title: "Twelve ways readers misread your chart"
nav: "Twelve ways readers misread"
desc: "Width, colour, connecting lines, counting rules, dates and hosted links — the twelve ways a character chart turns into a wrong conclusion, and the fix that stops each one."
group: rules
order: 1
---

A character chart has no scale and no second chance: get one detail wrong and the reader concludes something the data does not say.

Every one of these has gone wrong here at least once. The examples below are output the backend produced today, and every fix is one you can copy.

## 1. Emoji are not the same width in a monospace font

The same 🟦 can be one cell in one terminal and two in another. **A bar aligned with spaces leans as soon as one emoji is wider than the others.**

The cause is that an emoji's width is a property of the font, not a standard: "one glyph per cell" is a promise the terminal does not keep.

So the backend plans for **two cells per emoji**. In emoji mode it draws half as many glyphs for the same area — 24 cells of bar become 12 emoji — and it prints the shape **last**, label, number, shape, so a terminal that disagrees about the width cannot shift the columns in front of it. The same document in both modes:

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

**Put bars in table cells** — the table does the aligning — and **keep code blocks to glyphs that are one cell wide**: the block elements and the eighths (`█▓▒░▉▊▋▌▍▎▏`), the sparkline steps (`▁▂▃▄▅▆▇█`), the heatmap shades (`·░▒▓█`), the `●` of a dot plot, and the box drawing the line chart and the axes use (`─│╭╮╰╯╴╶└`). Each of them takes one cell in a monospace font.

`block` for code blocks. `emoji` for a table cell, and it wants `--cell` — the bar glyphs only, so the label and the numbers get their own table columns. `--cell` draws 16 cells wide, which is eight emoji:

```console
$ textchart apply demos/gonet-code-stats.json --mode emoji --cell
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

One row per bar; the table supplies the label and the numbers. The whole width story is in [Width decides everything](/docs/rules/width-and-glyphs/).

## 2. Chinese characters are twice as wide

In a monospace font a CJK character takes **two cells**. `开发` is four cells wide; `abc` is three. **Measuring width in characters gives you a leaning chart, every time.**

The backend measures what the terminal measures: **display width**, not character count, so Chinese and English labels line up.

```text
开发 ████████████████████████     10,192     50%
abc  ████████████████████████     10,192     50%
```

Tree descriptions and Chinese labels in gantt charts have caught us out before.

## 3. Colour cannot be the only encoding

Colour can only be an accelerator: give every state a **symbol** or a **value**, and let every glyph set carry a legend.

Colour is one channel, and when it is the only one, the encoding is unreadable for anyone whose eyes or terminal disagrees with it. A colour-blind reader cannot tell 🟩 from 🟥; a log redirected to a file or an email turned into plain text takes the colour away entirely.

The state glyphs carry a symbol as well as a shade:

```text
           linux  darwin windows
按行统计       ✓       ✓       ✓
表格嵌条       ✓       ✓       ✗
热力网格       ✓       ✓       ✗
文本甘特       ✓       ✓       ▲
legend: ✓ ok · ▲ warn · ✗ no
```

**One colour per chart** — that is what a bar does (one 🟦 for the whole chart). A different colour per row is decoration nobody can decode; readers assume the colour means something. A chart where each segment has its own colour (a stacked bar) must carry a legend saying which segment is which:

```text
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ 开发 42.9% 10,192 · ▓ 测试 54.1% 12,841 · ▒ 构建 2.9% 697
```

## 4. The exact value needs its own column

A bar carries a proportion; a sparkline carries a shape. **A bar with no numbers beside it is useless to an agent** — it reads a row of squares and has to guess.

This is not a matter of taste. It is a matter of survival. Two denominators are in play in a bar chart: the bar length is relative to the largest value (or to `--max`), the percentage is the share of the total. The number column is what removes the ambiguity.

So the value and the share travel with the bar, always. And when they cannot travel with it, the chart is not a chart — use SVG.

## 5. Discrete data is not connected

A slope is information, and a line between two points says something the data does not.

Dot plots and rug plots hold discrete data. The dot plot draws one `●` per point and interpolates nothing. And once the lines are gone, the few verticals still look like data — so keep the axis line thin.

```text
      88│                       ●
        │             ●
        │                  ●
        │        ●
        │          ●
        │   ●                ●
        │     ●         ●
      12│●
        └────────────────────────
         1           10
```

## 6. A heatmap does not get a column per cell

**A whole row goes into one cell.** The glyphs are the cell boundaries; the table's rules would cut the heatmap into confetti.

This one has caught us out too: the heatmap turned into a pile of little boxes, and the reader saw a table, not a heatmap. The shades are one hue, light to dark, so the scale stays monotone.

The legend has to name **every glyph that appears** — a cell at level 0 draws the dimmest one, `·`, so the legend carries `· 0` too:

```text
12-17 ·░▒
18-24 ▓▒░
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

The scale has four steps, because the glyph set has four shades; asking for more is refused rather than answered with two levels sharing one glyph:

```console
$ textchart heatmap --row "12-17=0,1" --levels 8
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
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

A hand-rolled ASCII line chart comes out uglier than the algorithm, and its numbers are off.

Lines have a settled algorithm — [asciigraph](https://github.com/guptarohit/asciigraph) (Go, MIT; the original is the JavaScript `asciichart`) — and that algorithm is implemented in this backend (`textchart line`), with the output matching the original character for character and a test holding it there:

```console
$ textchart line --series "p95=1.2,4.8,7.3,5.9,8.3,6.1,3.4" --height 6
```

```text
 8.30 ┤                        ╭──╮
 7.12 ┤          ╭─────╮    ╭──╯  ╰───╮
 5.93 ┤       ╭──╯     ╰────╯         ╰──╮
 4.75 ┤     ╭─╯                          ╰──╮
 3.57 ┤   ╭─╯                               ╰─
 2.38 ┤ ╭─╯
 1.20 ┼─╯
```

**"Do not hand-roll" means do not invent a line algorithm — use that one.** Installing two libraries solves a different problem.

---

## The one line to remember

Twelve traps, one cause: **a character chart is lossy**. So the only question is: **can the reader get the number they need out of this chart?**

If not, add a number. If you cannot add one, use SVG instead.

## FAQ

### Which of the twelve is most likely to catch me out?

The one that changes a conclusion without looking broken: a bar with no numbers beside it (trap 4), or a colour-coded state with no symbol (trap 3). The width traps (1 and 2) get noticed immediately — a leaning bar is obvious and gets fixed.

### Why does the figure carry two percentages?

The bar length is scaled to the largest value (a ranking), while the percentage is a share of the total. The same number means different things under the two, and they can be far apart, so the backend prints the exact value and the share side by side and lets the reader decide which one they are looking at. `--max` pins the upper bound of the bar.

### What does "colour is never the only encoding" mean in practice?

Every state gets a symbol (`✓ ok · ▲ warn · ✗ no`), and every glyph set gets a legend. Colour stays as an accelerator; it never carries the meaning on its own.

### Do I have to follow all twelve before I ship one chart?

You have to follow the ones your chart can violate. A terminal bar with Latin labels needs traps 1, 2 and 4 and nothing else; a status matrix in a release note needs 3 and 11 as well.

### Where does `textchart line` come from?

From [asciigraph](https://github.com/guptarohit/asciigraph) (Go, MIT), which is itself a port of the JavaScript `asciichart`. The algorithm was ported into this backend, the output matches the original character for character, and a test holds it there.
