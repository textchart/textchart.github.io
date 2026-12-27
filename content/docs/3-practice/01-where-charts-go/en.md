---
title: "Put the same chart in your terminal, release notes, issue and README"
nav: "One dataset, four places"
desc: "The same code statistics land in the terminal, the release notes, an issue and a README — what each place can show, what belongs in it, and the counting rules that keep two runs comparable."
group: practice
order: 1
---

<!--
Reader: someone who just shipped a version and wants a chart in the release notes or the README; and someone who has to set the rule "where does a chart go" for a whole platform.
Value: one dataset, four placements, decided once.
-->

You ship one set of numbers and it lands in four places: the CI log, the release notes, an issue, the README. A terminal has no renderer; a README outlives the release. Each place shows the same numbers in its own way.

One rule holds the four together: **one data document, four drawings of it**. The numbers get computed once, so they cannot disagree.

The example is real statistics from a Go project (`gonet`): how many lines of development, test and build code it has. **That repository is private**, so the numbers are here and the link is not. Before you quote real numbers, work out whether a reader can check them.

## The counting rules come before the chart

Two runs compare only if the rules behind them match. Write those rules down first:

| category | label in the document | what it covers | numbers |
|---|---|---|---|
| development | 开发 | `internal/**/*.go`, `cmd/**/*.go`, excluding `_test.go` | 55 files / 10,192 lines |
| test | 测试 | `**/*_test.go`, `test/` (the e2e scripts) | 62 files / 12,841 lines |
| build | 构建 | `dist/` (release script, Cloudflare Worker, wrangler config), `go.mod`, `go.sum`, `.gitignore` | 7 files / 697 lines |

Three of those rules are the ones people argue about:

- Count only **files git tracks** (`git ls-files`) — not the `dist/out/` artifacts, not `node_modules/`.
- **Physical lines**, not lines-after-stripping-comments — it has to match `wc -l`.
- `vendor/` gets **its own row**, out of the main table: about 2.1 million lines, 89 times everything else put together. Share a table with the rest and it flattens the three categories into one line.

One run produces 124 files and 23,730 lines. Every number below is a reading of that one run.

Drift the rules and versions stop comparing. Charts are cheap; drifted rules cost you a rewrite of the release notes.

## There is only one document

The counting script draws nothing. It writes a document:

```json
{
  "spec": "textchart/v1",
  "type": "bar",
  "title": "gonet 代码统计 —— v0.6.0",
  "data": [
    { "label": "开发", "value": 10192 },
    { "label": "测试", "value": 12841 },
    { "label": "构建", "value": 697 }
  ]
}
```

The labels are Chinese because this is the demo file in the repository, and the same document draws both language versions of this site. Readers can check the numbers themselves: {{datalink:gonet-code-stats}}

Every other place draws that same document; nothing gets computed twice. The percentages come out of these three numbers, and the file counts in the tables come out of the same counting run. **Disagreement is the dangerous part**: a bar saying 42.9% next to a table saying 10,192 lines, and no way for the reader to tell which one to believe.

## The terminal: characters, and nothing else

A terminal has no renderer, so characters are the only option.

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

- Keep `--mode block` (the default): block glyphs are monospaced and line up inside a code block.
- **Not emoji**: a glyph is two cells wide, and its width is not even consistent; in a narrow terminal the bar bursts.
- The value always follows. Logs get grepped, truncated and parsed downstream, and **a log without numbers is not a log**.

A release script with no document file to hand takes the other path — the data goes on the command line and the chart comes out the same:

```console
$ textchart bar --item 开发=10192 --item 测试=12841 --item 构建=697
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

## Release notes: let the table do the aligning

GitHub draws SVG, so a chart and a table both fit here. The safe move is an **emoji bar inside a table**: the bar carries the shape alone, one row per line, and the label and the numbers get columns of their own.

```console
$ textchart apply demos/gonet-code-stats.json --cell --mode emoji
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

| category | files | lines | share | |
|---|---|---|---|---|
| development | 55 | 10,192 | 42.9% | 🟦🟦🟦🟦🟦🟦⬜⬜ |
| test | 62 | 12,841 | 54.1% | 🟦🟦🟦🟦🟦🟦🟦🟦 |
| build | 7 | 697 | 2.9% | 🟦⬜⬜⬜⬜⬜⬜⬜ |

The table does the aligning, so the emoji never has to worry about being two cells wide, and the exact number sits in the column beside it for anyone who wants it. The build row still gets one filled cell: a share too small to see is still a share.

**If you want a scale and a hover, use SVG** ([draw](https://x-cmd.com/draw)):

{{fig:draw:gonet-code-stats}}

Either is fine, but **never put two charts of the same fact on one page**. A reader takes two drawings of one fact as two facts.

## An issue: the conclusion first

A typical issue body:

```markdown
This release brings the test suite to 12,841 lines (54.1%) — 1.26× the development code.

| category | files | lines | share | |
|---|---|---|---|---|
| development | 55 | 10,192 | 42.9% | 🟦🟦🟦🟦🟦🟦⬜⬜ |
| test | 62 | 12,841 | 54.1% | 🟦🟦🟦🟦🟦🟦🟦🟦 |
| build | 7 | 697 | 2.9% | 🟦⬜⬜⬜⬜⬜⬜⬜ |

<details><summary>The rules</summary>

Only files git tracks; physical lines; vendor/ in its own row.
</details>
```

GitHub draws issues too, but an issue has two rules of its own:

1. **An issue talks about "this version"** — put this release's numbers in it, not the running totals.
2. **Fold the long parts away**: a table goes inside `<details>`, so the conclusion comes first and the detail follows.

**The table is always there; the chart is the extra.** Most readers of an issue came for the conclusion, and the chart is for whoever is scanning.

## A README: nothing that can break

A README is a long-lived document, and that changes the rules. **Do not lean on an external image host** — the link breaks. Either commit the SVG (`docs/`) or have CI draw and commit it; if that is too much, use characters. The hidden benefit of characters in a README: **they never break.** No external dependency means no "the image is gone".

So the most robust combination is **a table plus a character bar** — or just the table. The bar is the shape alone again, this time in one-cell block glyphs:

```console
$ textchart apply demos/gonet-code-stats.json --cell
█████████████░░░
████████████████
█░░░░░░░░░░░░░░░
```

| category | files | lines | share | |
|---|---|---|---|---|
| development | 55 | 10,192 | 42.9% | `█████████████░░░` |
| test | 62 | 12,841 | 54.1% | `████████████████` |
| build | 7 | 697 | 2.9% | `█░░░░░░░░░░░░░░░` |

Same data, two placements: characters in a README (nothing to depend on), emoji in a GitHub table (the table does the aligning).

## The four places side by side

| where | what it can show | what to put | why |
|---|---|---|---|
| terminal / CI output | text and nothing else | **characters** (`--mode block`) | no renderer; the numbers must follow |
| release notes | SVG + tables | **emoji in a table**, or SVG | the table does the aligning, so the emoji need not align itself |
| an issue | SVG + tables | **emoji in a table**, details folded | readers came for the conclusion |
| a README | SVG + tables | **table + character bar** | long-lived; no external images; characters never break |

The medium decides the renderer; the data document decides the numbers. Decide it once: one file, four drawings, all four reading the same run. The mechanics of the table version are in [Put a chart inside a table cell](/docs/practice/in-a-table/), and the script that keeps all four in step is in [Every release ships the same chart](/docs/practice/pipeline/).

## FAQ

### Do I need a separate file for each of the four places?

No — one. The document is written once and each place draws it, so a number that changes in one place changes everywhere it appears, and nothing drifts out of step with the release notes.

### Why characters in the terminal and emoji on GitHub?

A terminal has no renderer and promises nothing about width, so the bar has to be one cell per glyph. GitHub's table pads every cell to the column width, which is exactly what a two-cell emoji needs.

### Can the release notes carry both the emoji bar and the SVG chart?

No. Two drawings of the same fact read as two facts. Pick the one that answers the question — a table with a bar for the shape, an SVG chart when the reader needs a scale.

### Should the README chart be drawn by CI?

Either commit the SVG yourself or have CI draw and commit it; what matters is that the README has no external image to lose. If that is too much machinery, characters need nothing at all.

### Why is the `vendor/` row kept out of the table?

About 2.1 million lines, 89 times everything else put together. In the same table it flattens three categories into one line, and the shape you came to see disappears.
