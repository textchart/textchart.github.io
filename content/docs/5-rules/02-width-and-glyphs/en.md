---
title: "Width decides everything"
nav: "Emoji and Chinese take two cells"
desc: "An emoji is two cells, a Chinese character is two cells, everything in the block set is one. Which glyphs are safe in a code block, and how to measure a line before you paste it."
group: rules
order: 2
---

Every chart that goes wrong in a terminal goes wrong the same way: two rows that should end in the same column do not. Glyph width decides it. An emoji is two cells, a Chinese character is two cells, everything in the block set is one.

Which glyphs are safe where, and how to measure a line before you paste it — those two questions decide the rest.

## An emoji is two cells — and not always the same two

The same 🟦 can be one cell in one terminal and two in another. **A bar aligned with spaces leans as soon as one emoji is wider than the others**, because the width of an emoji is a property of the font, not a standard.

The backend does not bet on the font: it plans for **two cells per emoji**. In emoji mode it draws **half as many glyphs for the same area** — the same visual width. The shape is printed **last**, in the order label, number, shape, so a terminal that disagrees about the width cannot push the columns in front of it out of line. The same document in both modes:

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

Both are 24 cells of shape: 24 block glyphs in the first, 12 emoji in the second.

## A Chinese character is two cells

In a monospace font a CJK character takes **two cells**. Three of them are as wide as `abc`. **Measuring width in characters gives you a leaning chart, every time.**

The backend measures **display width**, not character count — so the label column is padded to the widest label's width in cells, and Chinese and English sit side by side without a lean:

```text
开发 ████████████████████████     10,192     50%
abc  ████████████████████████     10,192     50%
```

Tree descriptions and Chinese labels in gantt charts have bitten this rule, because the label is the widest thing in the row and everything to its right is measured against it.

## The one-cell set

These glyphs take **one cell** in a monospace font. One cell each is what makes them safe to align by hand and safe to paste into a code block:

| family | glyphs | used by |
|---|---|---|
| block elements and eighths | `█▓▒░▉▊▋▌▍▎▏` | bars, stacked segments, the bullet graph's target marker (`▏`) |
| sparkline steps | `▁▂▃▄▅▆▇█` | the sparkline |
| heatmap shades | `·░▒▓█` | the heatmap, light to dark, one hue |
| the dot | `●` | the dot plot |
| box drawing | `─│╭╮╰╯╴╶┤┼` | the line chart and the axes |
| structure lines | `─│└├▶▲` | trees and structure diagrams, one cell per glyph |
| states | `✓` `▲` `✗` `?` | the matrix — `✓ ok`, `▲ warn`, `✗ no`, `?` for a state it does not know (in emoji mode `❔`) |

Anything outside that set has to earn its place: an emoji is two cells wide and its width is font-dependent, so it goes where the table does the aligning.

## Where each set goes

**A code block takes the block set.** `--mode block` is the default, and every glyph it prints is one cell wide, so the chart lines up in a terminal, a log file, a `git diff` and a plain-text mail.

**A table cell takes the emoji set.** The table pads every cell to the column width, so a two-cell emoji cannot lean anything, and the shape goes last:

```console
$ textchart apply demos/gonet-code-stats.json --mode emoji --cell
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

One row per bar, the glyphs and nothing else — the label and the numbers get their own table columns, and the cell is eight emoji wide, which is sixteen cells.

```console
$ textchart apply demos/gonet-code-stats.json --mode block --cell
█████████████░░░
████████████████
█░░░░░░░░░░░░░░░
```

The same bar in the same document, sixteen block glyphs wide. If a cell has to hold a row of text as well, the block set is the one that fits.

A structure diagram takes the box-drawing set. One glyph is one cell: a tree indents two cells per level (`├─` for every branch, `└─` for the last one), a box is as wide as its longest word with Chinese counted as two cells, and two cells sit between boxes so the arrow fits.

## How the width is measured

The backend pads by **display width**, so a row is measured in cells from end to end:

| what | how wide |
|---|---|
| the drawn area | **24 cells** by default; `--width N` changes it (a line chart defaults to 40) |
| the label column | as wide as the widest label, in cells |
| the value column | right-aligned in **10** cells |
| the share column | right-aligned in **7** cells |
| a `--cell` bar | **16 cells** — eight emoji, or sixteen block glyphs |
| in emoji mode | **half as many glyphs** for the same cells, and the shape comes last |

So a 24-cell bar in block mode is 24 `█` characters, and the same bar in emoji mode is 12 emoji — which is 24 cells if the terminal agrees, and whatever it agrees on if it does not. That is why the emoji bar is the last thing on the line and the label and the numbers come first.

## Measuring a line yourself

When you write a chart by hand, count **columns, not characters**:

- an ASCII letter, a digit, a space, a block glyph, a box-drawing glyph: **one cell**
- a Chinese, Japanese or Korean character: **two cells**
- an emoji: **two cells**, and not reliably

Three Chinese characters are as wide as `abc`. Two emoji are as wide as `██`. That is the whole rule.

And one check catches most of it: paste the chart where it will live and look at the far edge — every bar should end in the same column, and the numbers should line up. If a row is short, find the label that is wider than you thought: it is either a CJK character or an emoji that the font renders wider than the one you measured in.

## FAQ

### How do I know if my terminal draws an emoji as one cell or two?

You cannot know from the terminal — that is the point. Design for two cells, which is what the backend does, and keep the emoji in a place where the alignment is somebody else's job: a table cell.

### Can I mix Chinese labels and emoji in one chart?

Yes. The label column is padded by display width, so the Chinese label lines up; and the emoji shape is printed last, so its width cannot disturb the columns before it. What you cannot do is align an emoji against another emoji by counting characters.

### Is `--width` counted in cells or in glyphs?

In cells. `--width 40` is forty cells — 40 block glyphs, or 20 emoji. The line chart defaults to 40 cells, and every other form to 24.

### Which glyphs are safe in a code block?

The one-cell set above: block elements and eighths, the sparkline steps, the heatmap shades, `●`, the box drawing and the structure lines. `--mode block` is the default and prints only those.

### My bar is too long for the place it goes. What do I change?

`--width N`. It sets the drawn area in cells, and the number columns stay where they are, so the whole row shrinks to fit.
