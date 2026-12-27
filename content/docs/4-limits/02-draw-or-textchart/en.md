---
title: "One JSON document draws as characters or SVG"
nav: "One JSON, characters or SVG"
desc: "textchart/v1 is one JSON document that several backends read: the characters you see in a terminal, and the SVG behind a draw link. Which of the fourteen forms survive the trip, and what `?d=` really carries."
group: limits
order: 7
---

<!--
读者画像：中级=已经用 textchart 画过图，想知道能不能顺便出一张 SVG；高级=在设计一套"文档为源、渲染器可选"的内部工具链。
价值：讲清 spec 一份、两个后端各自的读法、能转的和不能转的、d= 就是数据这件事。
-->

`textchart/v1` is one JSON document, and more than one thing can draw it. The document is the data; a renderer is a choice. That is the whole arrangement — and it is why the same file gives you characters in a terminal and SVG in a release note without being written twice.

## The document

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

- `spec` — the version. Optional; when present it must be `textchart/v1`.
- `type` — the shape. Required. It is what tells each backend what to draw.
- `title` — a caption. Optional; backends that draw a title use it.
- `data` — the numbers, in the shape the `type` expects: `data` for a bar, `series` for a sparkline, `points` for a dot plot, `rows` for a heatmap, and so on.

A backend refuses what it cannot honour, by name, instead of guessing — with `spec.json` holding `{"spec":"textchart/v1","type":"nope"}` and `badver.json` holding `{"spec":"textchart/v2","type":"bar","data":[]}`:

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)

$ textchart apply spec.json
unknown type "nope" — this backend draws: bar, stacked, sparkline, dot, heatmap, pictogram, matrix, gantt, bullet, diverging, funnel, boxplot, line, quadrant

$ textchart apply badver.json
unknown spec version "textchart/v2" (this backend speaks textchart/v1)
```

The full field list lives in [`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md); runnable examples live in [`demos/`](https://github.com/textchart/textchart/tree/main/demos).

## The two roads to a drawing

```
draw's ?d= payload  ──►  textchart renders the subset it can  ──►  characters
        │
        └──────────►  draw renders it  ──►  SVG
```

**The character side.** One document in, characters out:

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

**The SVG side.** The same document, as the `d=` parameter of a draw URL — and that is where the relationship stops being an analogy. `?d=` is not a rendering of the document, it *is* the document:

```text
https://x-cmd.com/draw?type=bar&d=<URL-encoded JSON>
```

`d=` **is** the data, so the link is reversible: whoever has the link has the data, and can re-render it, re-scale it (`scale=1–3`), or read the numbers straight out of it. Add `&format=png` and you get a bitmap instead of an SVG; open the same parameters at `/draw/explore?…` and you get a page where the numbers can be changed and the chart redraws.

The same data, drawn twice:

{{fig:draw:gonet-code-stats}}

> Data: {{datalink:gonet-code-stats}}

One thing to know before you publish a URL: **a hosted URL is public**. Putting the data in a URL puts it on the internet, which is rule 10 of the rules page — sensitive data gets rendered locally, never linked.

## The relationship is a profile, not ownership

Neither side contains the other. draw draws SVG for the shapes that only make sense on a canvas; textchart draws characters for the shapes draw has no type for. So the data half of `textchart/v1` is a restricted profile of draw's payload, and the extension half covers what draw cannot draw at all.

Neither owns the spec. What the spec owns is the **document**: one `type`, one set of numbers, read by every backend that speaks it.

## The four forms that survive the trip

These four use draw's own shapes, so they turn into a draw link with a one-line translation:

| textchart | draw | note |
|---|---|---|
| `bar` | `bar` | the same |
| `stacked` | `pie` | a pie on draw's side — a different shape |
| `sparkline` | `line` | draw's line wants x labels; without them, the numbers stand in |
| `dot` | `scatter` | the same |

The translation is not an identity: `stacked` becomes a pie on draw's side, and draw's line wants x labels the spec may not have. The line chart (`line`) is a member of the same family as `sparkline` and lands on draw as a line too — with the same requirement for x-axis labels. Leave them out and draw answers with an error rather than a guess:

```text
"labels" must be a non-empty array of x-axis labels
```

So a sparkline document that wants an SVG counterpart carries a `labels` array (the site fills in the point numbers when it has to).

## The nine that have no counterpart

`heatmap` `pictogram` `matrix` `gantt` `bullet` `diverging` `funnel` `boxplot` `quadrant`

draw has no type for these, so they are the extension half of the spec — and **characters are their only road out**. A heatmap in a terminal, a gantt in a commit message, a matrix in an issue comment: none of them can become an SVG link, because the shape does not exist on the other side. That is not a gap to be closed; it is the reason the character backend exists at all.

## Both sides in one file

The document is the unit of work. One JSON, several backends:

- the characters, for a terminal, a log, a diff, an email or a CI run;
- the SVG, for a README, an issue, a release note or a blog post;
- the source document itself, for an agent that wants the numbers rather than a picture.

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}

$ textchart kinds
bar
stacked
sparkline
dot
heatmap
pictogram
matrix
gantt
bullet
diverging
funnel
boxplot
line
quadrant
```

## Related, in case you need them

**The same document as SVG** — [x-cmd/draw](https://github.com/x-cmd/draw). The other half of the spec: the chart types draw knows, every parameter, and a skill with the full list.

**A chart right now, with nothing installed** — [x-cmd.com/draw](https://x-cmd.com/draw). Hand it a document, get a chart back: one URL, no install, no local render, and the result can be linked, embedded or explored with the numbers changed.

**A link that carries the data itself** — [datalink.ac](https://datalink.ac). The data lives in the URL: a reader opens it and sees the picture, an agent reads the same link and gets the numbers. Useful when the link has to travel farther than the page it came from.

**A structure diagram GitHub will render for you** — [mermaid-cookbook.github.io](https://mermaid-cookbook.github.io). 37 diagram types and 138 runnable examples, a gallery you can enter by the need rather than by the syntax, a gap list of the cases draw cannot draw yet, and an editor that keeps the source in the URL.

## FAQ

### Do textchart and draw compete?

No, and neither one owns the spec. The data half of `textchart/v1` is a restricted profile of draw's payload; the extension half covers the shapes draw has no type for. The document is the shared thing.

### Which of the fourteen forms can become a draw link?

Four: `bar` → `bar`, `stacked` → `pie`, `sparkline` → `line`, `dot` → `scatter`. Two of them change shape on the way — a stacked bar becomes a pie, and a sparkline becomes a line that needs x-axis labels.

### Why does draw reject my line document?

Because draw's line wants x-axis labels and the spec may not carry them. Draw answers `"labels" must be a non-empty array of x-axis labels` — add a `labels` array to the document and it renders.

### Can I use a draw link for private data?

No. `d=` is the data itself, so the link is reversible, and a hosted URL is public. Render sensitive data locally and keep the link out of the page.

### Do I need to install anything to get the SVG?

No. [x-cmd.com/draw](https://x-cmd.com/draw) takes the document and returns the chart from one URL. The binary earns its place when the characters have to be produced locally, every time, from a pipeline.

## The one line to remember

The document is the data; the renderer is a choice. Write the JSON once — characters where nothing can render, SVG where something can.
