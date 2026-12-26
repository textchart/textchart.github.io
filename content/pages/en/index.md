---
title: "textchart — charts in terminals, logs and diffs, without a renderer"
desc: "An SVG chart needs a renderer and a network; CI output, commit messages and plain-text mail have neither. Characters need nothing — they are just text."
---

<!--
读者画像
  初级：刚发完一版，想在 release notes 或 CI 日志里放张图的后端工程师。
        会写 Go/Python，听说过 sparkline，没听说过 textchart，预算 5 分钟。
  高级：写 agent skill、做内部工具平台的人，要一份 agent 能离线读懂、能落地的规范。
我们给的价值
  没有渲染器的地方也能画图，而且数据不丢。
这篇文章的目标
  让读者在"终端/日志/diff"这种介质里，第一反应是画字符图而不是放弃画图。
马上要触及的人
  刚发完一版、想在 release notes 里放张图的人。
-->

<section class="hero">
  <h1>Where there is no renderer<br><span class="accent">you can still draw the data</span></h1>
  <p class="sub">An SVG chart needs a renderer and a network — and CI output, commit messages and plain-text mail have neither. Characters need nothing: they are just text.</p>
</section>

<div class="hero-points">
  <div class="point"><span class="ic">▚</span>Fourteen forms — rankings, compositions, trends, spreads, plans, targets — every one of them characters.</div>
  <div class="point"><span class="ic">▚</span>The numbers travel with the shape: a bar has no scale, so the exact value gets its own column.</div>
  <div class="point"><span class="ic">▚</span>No renderer, no network, no image — the output is text, so it diffs, it greps, and it goes straight into a commit message.</div>
</div>

textchart draws data as characters, in the medium that CI output, commit messages and plain-text mail actually have. It is written for engineers who want a chart where no renderer can run — a release note, a CI log, a diff — and for agents that have to draw one offline.

The CLI is optional. Most of the time an agent that reads the [skill](/skills/textchart/) has the rules and the output is text, so it can draw these itself; the binary exists for the cases where a model is not in the loop.

## All of these are characters

<p class="fig-note">No images, no SVG, no renderer — every line is text. Open one for the rules it has to follow.</p>

<div class="gallery">
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-few-numbers-ranked">
    <p class="fig-label">Bar <span class="k">bar</span></p>
    {{chart:gonet-code-stats::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#one-whole-made-of-parts">
    <p class="fig-label">Stacked bar <span class="k">stacked</span></p>
    {{chart:gonet-share::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-series-over-time">
    <p class="fig-label">Sparkline <span class="k">sparkline</span></p>
    {{chart:build-times::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#how-two-measures-relate">
    <p class="fig-label">Dot plot <span class="k">dot</span></p>
    {{chart:scatter::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-two-dimensional-spread">
    <p class="fig-label">Heatmap <span class="k">heatmap</span></p>
    {{chart:commit-hours::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-count">
    <p class="fig-label">Pictogram <span class="k">pictogram</span></p>
    {{chart:release-cadence::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#who-supports-what">
    <p class="fig-label">State matrix <span class="k">matrix</span></p>
    {{chart:platform-matrix::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-plan">
    <p class="fig-label">Text gantt <span class="k">gantt</span></p>
    {{chart:roadmap::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-value-and-a-target">
    <p class="fig-label">Bullet graph <span class="k">bullet</span></p>
    {{chart:gonet-ratio::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#change-with-a-sign">
    <p class="fig-label">Diverging bar <span class="k">diverging</span></p>
    {{chart:latency-sla::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#a-series-of-stages">
    <p class="fig-label">Funnel <span class="k">funnel</span></p>
    {{chart:funnel::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#the-spread-of-one-measure">
    <p class="fig-label">Box plot <span class="k">boxplot</span></p>
    {{chart:response-times::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#lines-textchart-draws-them-itself">
    <p class="fig-label">Line <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="/docs/visualizations/all-forms/#two-measures-one-position">
    <p class="fig-label">Quadrant <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>

<p class="fig-note">Each of the fourteen has its own shape and its own taboos: <strong>what your numbers can look like</strong> · {{datalink:gonet-code-stats}}</p>

## One real chart

<p class="fig-note">Real statistics from one Go release — development, test and build lines. The bar carries no scale, so the exact value and its share on the right are the only exact information in it.</p>

{{fig:gonet-code-stats}}

## Read on

**What you get**

- **[Put a chart in your terminal, log, diff or CI output](/docs/overview/what-you-get/)** — one JSON in, characters out, the numbers beside the shape
- **[Pick the chart by the shape of your data](/docs/overview/pick-the-form/)** — a ranking, a trend, a relation: fourteen forms, one cheat sheet
- **[Your first chart in three minutes](/docs/overview/first-chart/)** — install, write one document, run one command

**The forms**

- **[Fourteen charts, all in one place](/docs/visualizations/all-forms/)** — what each one draws, and when not to use it
- **[Emoji charts: when they work, what they cost](/docs/visualizations/emoji/)** — thirteen emoji versions and their three costs
- **[Draw architecture and dependencies with plain characters](/docs/visualizations/structure/)** — trees, matrices and boxes without a renderer

**Putting them to work**

- **[Put the same chart in your terminal, release notes, issue and README](/docs/practice/where-charts-go/)** — one data document, four drawings of it
- **[Put a chart inside a table cell](/docs/practice/in-a-table/)** — the shape in the cell, the numbers in their own columns
- **[Every release ships the same chart](/docs/practice/pipeline/)** — the numbers come from a pipeline, not from a prompt

**Where characters stop**

- **[When to switch from characters to SVG](/docs/limits/when-to-use-svg/)** — lossy, no scale, and no room for twenty values
- **[One JSON document draws as characters or SVG](/docs/limits/draw-or-textchart/)** — one spec, two renderers
- **[When the data outgrows the chart](/docs/limits/scale-and-precision/)** — what fits in 24 cells, and what to do when it does not

**Traps to avoid**

- **[Twelve ways readers misread your chart](/docs/rules/traps/)** — the traps we walked into, and the fix for each
- **[Width decides everything](/docs/rules/width-and-glyphs/)** — emoji is two cells, Chinese is two cells, and what fits in a code block
- **[The number must travel with the picture](/docs/rules/numbers-and-legends/)** — values, shares, legends and counting rules

- **[The skill](/skills/textchart/)** — the same rules packaged for agents: one skill, named after the project, mirrored from the repository

## Use it now

```console
$ cargo install textchart
$ textchart bar --item dev=10192 --item test=12841 --item build=697
dev   ███████████████████░░░░░     10,192   42.9%
test  ████████████████████████     12,841   54.1%
build █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

The other path takes a document: `textchart apply demos/gonet-code-stats.json` draws the shape the document asks for, `--type bar` forces another one, and `-` reads standard input. `textchart kinds` lists the fourteen forms; `textchart validate <file>` checks a document without drawing it.

> One binary, no runtime dependencies. The current release is v0.5.0, on [crates.io](https://crates.io/crates/textchart), as a NuGet tool package and as GitHub release tarballs.

And you do not have to install anything: an agent that reads the [skill](/skills/textchart/) can draw these itself, because the output is text. The CLI earns its place in the three cases the skill cannot cover — the same chart every time, numbers that arrive from a pipeline (CI, a release script, a cron job), and one document that several backends read.

## The docs
