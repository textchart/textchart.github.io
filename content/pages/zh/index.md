---
title: "textchart —— 没有渲染器的地方，把数据画成字符"
desc: "十四种形式、九个公共参数，把数据画成字符：终端、CI 输出、提交信息、纯文本邮件里都放得下图。数据是一份 textchart/v1 JSON，字符、emoji、SVG 读的是同一份。"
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
  <h1>没有渲染器的地方<br><span class="accent">也能把数据画出来</span></h1>
  <p class="sub">SVG 图要渲染器，也要网络——而 CI 输出、提交信息、纯文本邮件里两样都没有。字符图不需要任何东西：它就是字。</p>
</section>

<div class="hero-points">
  <div class="point"><span class="ic">▚</span>终端、日志、git diff、纯文本邮件——这些地方不用装任何东西就能看图。</div>
  <div class="point"><span class="ic">▚</span>十四种形式：排行、构成、趋势、分布、排期、目标——都是字符。</div>
  <div class="point"><span class="ic">▚</span>图旁边永远带着数——字符是有损编码，只剩形状就废了。</div>
</div>

textchart 把数据画成字符，落在 CI 输出、提交信息、纯文本邮件这些介质上。它写给两种人：想在 release note 或 CI 日志里放张图的后端工程师，以及需要在离线状态下画图的 agent。

**CLI 不是必须的。** 大多数时候，读完 [skill](/skills/textchart/) 的 agent 自己就能画——输出本来就是文本，不用装二进制。CLI 真正值钱的地方在模型不在场的时候：每次都要同一张图，数字来自流水线，以及文档本身就是干活的单位。

## 下面这些，全是字符

<p class="fig-note">没有图片、没有 SVG、没有渲染器——每一条都是字。点开看每种形式的规矩。</p>

<div class="gallery">
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#几个数比大小">
    <p class="fig-label">横条 <span class="k">bar</span></p>
    {{chart:gonet-code-stats::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一个整体由几块组成">
    <p class="fig-label">堆叠条 <span class="k">stacked</span></p>
    {{chart:gonet-share::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一串随时间变化的数">
    <p class="fig-label">迷你趋势 <span class="k">sparkline</span></p>
    {{chart:build-times::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#两个量的关系">
    <p class="fig-label">点图 <span class="k">dot</span></p>
    {{chart:scatter::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#二维的分布">
    <p class="fig-label">热力网格 <span class="k">heatmap</span></p>
    {{chart:commit-hours::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一堆数量">
    <p class="fig-label">象形图 <span class="k">pictogram</span></p>
    {{chart:release-cadence::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#谁支持谁">
    <p class="fig-label">状态矩阵 <span class="k">matrix</span></p>
    {{chart:platform-matrix::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一个计划">
    <p class="fig-label">文本甘特 <span class="k">gantt</span></p>
    {{chart:roadmap::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一个值和一个目标">
    <p class="fig-label">子弹图 <span class="k">bullet</span></p>
    {{chart:gonet-ratio::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#有正负的变化">
    <p class="fig-label">发散条 <span class="k">diverging</span></p>
    {{chart:latency-sla::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一串阶段">
    <p class="fig-label">漏斗 <span class="k">funnel</span></p>
    {{chart:funnel::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#一个量的分布">
    <p class="fig-label">箱线图 <span class="k">boxplot</span></p>
    {{chart:response-times::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#折线textchart-自己画">
    <p class="fig-label">折线 <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#两个维度一个位置">
    <p class="fig-label">四象限 <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>

<p class="fig-note">这十四种各有各的脾气与禁忌：<strong>手里有一堆数，能画成哪几种样子</strong> · {{datalink:gonet-code-stats}}</p>

## 一张真的图

<p class="fig-note">某个 Go 项目一次发版统计里的开发、测试、构建行数。条形没有刻度，右边的数字和占比是这张图里唯一精确的信息。</p>

{{fig:gonet-code-stats}}

## 往下读

**你能得到什么**

- **[把图放进终端、日志、diff 或 CI 输出](/zh/docs/overview/what-you-get/)** —— 一份 JSON 进去，字符出来，数值跟在图形旁边
- **[按数据的形状挑图](/zh/docs/overview/pick-the-form/)** —— 排行、趋势、关系：十四种形式，一张速查表
- **[三分钟画出第一张图](/zh/docs/overview/first-chart/)** —— 装上、写一份文档、跑一条命令

**这些形式**

- **[十四种图，一次看全](/zh/docs/visualizations/all-forms/)** —— 每一种画什么、什么时候别用
- **[emoji 什么时候好用，代价是什么](/zh/docs/visualizations/emoji/)** —— 十三种 emoji 版与它的三笔代价
- **[架构图与依赖图，用字符就能画](/zh/docs/visualizations/structure/)** —— 树、矩阵、框图，不要渲染器

**用起来**

- **[同一份数据，放进终端、release notes、issue 和 README](/zh/docs/practice/where-charts-go/)** —— 一份数据文档，四处画它
- **[把图放进表格单元格](/zh/docs/practice/in-a-table/)** —— 格子放形状，数值另占列
- **[每次发布，产出同一张图](/zh/docs/practice/pipeline/)** —— 数字来自流水线，不来自提示词

**字符图的边界**

- **[什么时候该换 SVG](/zh/docs/limits/when-to-use-svg/)** —— 有损、没有刻度、二十个值就撑爆
- **[一份 JSON，画成字符，也画成 SVG](/zh/docs/limits/draw-or-textchart/)** —— 一份 spec，两个渲染器
- **[数据一多，图就撑不住](/zh/docs/limits/scale-and-precision/)** —— 24 格装得下什么，装不下怎么办

**别踩这些坑**

- **[十二条让读者读错图的坑](/zh/docs/rules/traps/)** —— 我们踩过的，与各自的解法
- **[宽度决定一切](/zh/docs/rules/width-and-glyphs/)** —— emoji 两格、中文两格、代码块里该用什么字符
- **[数值必须跟着图走](/zh/docs/rules/numbers-and-legends/)** —— 精确值、占比、图例与口径

- **[技能](/skills/textchart/)** —— 同一套规则打包给 agent：一份技能，名字取自项目名，与仓库镜像

## 现在就用

CLI 有两条路，背后是同一个渲染器：

| 路 | 命令 | 数据从哪来 | 谁走这条 |
|---|---|---|---|
| 文档 | `textchart apply <file>` | 一份 JSON，文档里的 `"type"` 决定画哪种形状 | 同一份数据要放好几个地方 |
| 参数 | `textchart <form> --item/--row/--series/--point/--task …` | 命令行，不落文件，事后不用清理 | 脚本、流水线、定时任务 |

```console
$ cargo install textchart
$ textchart bar --item 开发=10192 --item 测试=12841 --item 构建=697
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

走文档的那条路，形状由文档自己说：

```console
$ textchart apply demos/gonet-code-stats.json
$ textchart apply --type stacked demos/gonet-code-stats.json   # 同一份数据，换一种形状
$ cat demos/gonet-code-stats.json | textchart apply -           # 标准输入
$ textchart kinds                                              # 十四种形式的名单
$ textchart validate demos/gonet-code-stats.json               # 只校验，不画
```

> 一个二进制，不带任何运行时依赖。当前版本 v0.5.0，发布在 [crates.io](https://crates.io/crates/textchart)，另有 NuGet 工具包与 GitHub release 压缩包。

而且你什么都不用装：读完 [skill](/skills/textchart/) 的 agent 自己就能画。CLI 的价值集中在三处——每次都要同一张图（模型现画的形状会飘）、数字来自流水线（CI、发版脚本、cron 得有人替它画）、文档本身是干活的单位（一份 JSON，好几个后端都读它）。

## 文档
