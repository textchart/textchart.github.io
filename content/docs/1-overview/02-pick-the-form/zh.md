---
title: "按数据的形状挑图"
nav: "按数据形状挑图"
desc: "手里有一组数，先看它是什么形状，再挑形式。十四种的速查表：排行、构成、趋势、关系、分布、排期、目标——附每种的真实输出、数据参数与文档字段。"
group: how
order: 2
---

手里有一组数，先别急着找图形库。**先问它是什么形状**：是几个量比大小？一个整体由几块组成？一串随时间的数？

形状定了，形式就定了。textchart 有十四种形式，按数据的形状分好了。

## 速查：形状 → 形式

| 数据形状 | 形式 | 数据参数 | 文档字段 | 什么时候别用 |
|---|---|---|---|---|
| 几个量比大小 | `bar` | `--item LABEL=VALUE` | `data` | 超过十几行；读者要刻度、要交互 |
| 一个整体由几块组成 | `stacked` | `--item LABEL=VALUE` | `data` | 类别超过五六个；要比的是其中两段 |
| 一串随时间变化的数 | `sparkline` | `--series NAME=V1,V2,…` | `series` | 点少于四个；点之间不是连续过程 |
| 一串随时间变化的数，画全 | `line` | `--series NAME=V1,V2,…` `--label NAME` | `series` | 点少于四个；离散数据别连线 |
| 两个量的关系 | `dot` | `--point X,Y` | `points` | 数据本身是连续的（那就用折线） |
| 二维的分布 | `heatmap` | `--row LABEL=V1,V2,…` `--levels N` | `rows` | 真要 24 格以上；读者要的是精确值 |
| 一堆数量 | `pictogram` | `--item LABEL=VALUE` `--unit N` | `rows` | 数值差距很大；读者要比例不要个数 |
| 谁支持谁 | `matrix` | `--col NAME` `--row LABEL=STATE,STATE,…` | `rows` + `cols` + `cells` | 几乎没有——但这本来就该是表格 |
| 一个计划 | `gantt` | `--task LABEL=START,LEN` `--scale NAME` | `tasks` + `scale` | 条目超过十条；刻度比条目还难读 |
| 一个值对着一个目标 | `bullet` | `--item LABEL=VALUE,TARGET` | `rows` | 没有目标值的时候（用横条） |
| 有正负的变化 | `diverging` | `--item LABEL=VALUE` | `data` | 全是同号的时候 |
| 一串阶段 | `funnel` | `--item LABEL=VALUE` | `data` | 各级之间不是严格的包含关系 |
| 一个量的分布 | `boxplot` | `--row LABEL=MIN,Q1,MED,Q3,MAX` | `rows` | 样本太小，几个点算不出分位数 |
| 两个维度一个位置 | `quadrant` | `--item NAME=X,Y,VALUE` `--group NAME` | `items` | 点超过二十个；读者要精确坐标 |

几条硬上限，命令行不认越界的值：

- 热力图的 `levels` 最多 **4**——四个字形，两个级共用一个字形，图例就会说谎。
- 象形图一行最多 **24** 个字形；单位默认取接近 max/8 的整数（1、2、5 或 10 乘十的幂），`--unit` 能改。
- 折线与迷你趋势少于 **四个**点别画：两个点的「折线」是一条斜杠，没有信息。
- 四象限的网格默认 **15 列 9 行**，取自文档的 `width` / `height` 字段。

## 十四种，长什么样

每一格都是字符后端自己画的输出，不是手摆的样例。挑完之后，去[形式那篇](/zh/docs/visualizations/all-forms/)看每一种的完整展开。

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
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#两个维度一个位置">
    <p class="fig-label">折线 <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="/zh/docs/visualizations/all-forms/#折线textchart-自己画">
    <p class="fig-label">四象限 <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>

## 怎么把数据交进去

**文档说画什么数据，命令说怎么把它交进来。** CLI 有两条路，背后是同一个渲染器。

```console
$ textchart apply demos/gonet-code-stats.json                 # 文档的 "type" 决定形状
$ textchart apply - < chart.json                              # "-" 读标准输入
$ textchart apply demos/gonet-code-stats.json --type stacked  # 同一份数据换一种形状
$ textchart bar --item 开发=10192 --item 测试=12841           # 数据直接写在命令行上
```

形式子命令不接文件，喂给它文件会报错，并指向 `apply`：

```console
$ textchart bar demos/gonet-code-stats.json
unexpected argument "demos/gonet-code-stats.json" — files go through `textchart apply <file>`
```

参数值按**第一个 `=`** 切开，剩下按逗号切——所以标签里可以有逗号。

每种形式都收同样九个公共选项（`--mode`、`--width`、`--height`、`--title`、`--max`、`--cell`、`--mini`、`--with-source`、`--no-legend`），`apply` 另外多一个 `--type`。那张表在[第一张图](/zh/docs/overview/first-chart/)那篇。

旁边还有两个命令：`textchart validate <file>` 只校验文档不画图，`textchart kinds` 打印十四个形式的名字。

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)
```

CLI 不是必须的。读完规则集的 agent 自己就能画大部分形式，输出本来就是文本。CLI 的价值在别处：同一份数据每次都出同一张图，数字直接来自流水线（CI、发布脚本、定时任务）而不是重敲进提示词；一份文档多个后端都能读——这里是字符，另一头是 draw 的 SVG。

> 完整的字段定义在 [`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md)，可运行的例子在 [`demos/`](https://github.com/textchart/textchart/tree/main/demos)；十二条真咬过人的坑在[规则页](/zh/docs/rules/traps/)。

## 挑不出来的时候，用表格

最常见的一种情况：手里是一张表，既要精确值，又想有一眼能看的比例感。那就不用图，用**表格里嵌条形**。

| 语言 | 行数 | 占比 | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:cell:repo-langs::3}} |
| 文档 | 980 | 3% | {{cell:cell:repo-langs::4}} |

数据：{{datalink:repo-langs}}

**为什么这样最省事**：表格本来就要给精确值，顺手加一格比例感，读者不用在两个地方之间来回对照。**格子里只放图形，数字在自己的列里**——emoji 一个两格宽，所以格子的宽度就是图形本身的宽度。`--cell` 只打印条形字符，区域宽 16 格，正好是八个 emoji。

```console
$ textchart apply demos/gonet-code-stats.json --mode emoji --cell
🟦🟦🟦🟦🟦🟦⬜⬜
🟦🟦🟦🟦🟦🟦🟦🟦
🟦⬜⬜⬜⬜⬜⬜⬜
```

## 折线是特例

折线是最容易画砸的一种——它要带**斜率**，而斜率是信息。这个项目里手搓过一次：比库难看，量出来还不准。

所以这个 CLI 移植了 asciigraph 的算法（MIT；asciigraph 本身又是 JS 的 asciichart 移植而来）——插值、网格、框线字符的转折，一行不差。移植后与原版逐字相同（有测试盯着）。

```console
$ textchart apply demos/tun-latency.json
 8.34 ┤                  ╭─────────╮
 7.16 ┤             ╭────╯         ╰──────────
 5.98 ┤     ╭───────╯
 4.80 ┼─────╯
              tun 套件的测试耗时（分钟）
```

{{fig:line:tun-latency}}

**再画一条**（四个包的测试耗时，各一条）：

{{fig:line:test-duration}}

**这就是用 Rust 写这个 CLI 的理由**：十四种形式都由同一个二进制画出来——一份文档进去，字符出来，路上不起第二个进程，也不牵进包管理器。

**规矩**：

- **y 轴的刻度是坐标，不是数据点**——精确值要另给（`--with-source` 或数据链接）。
- **点少于四个别画**（两个点的「折线」是一条斜杠，没有信息）。
- **离散数据不连线**。
- 宽度默认 40（折线需要地方拐弯），`--width N` 与 `--height N` 可调。

## 挑形式的最后一步

1. **精确值 + 比例感，用表格嵌条。** 终端里想放表格，用 `--cell` 拿到那一格该有的字符。
2. **要交互或要刻度，用 SVG。** draw 读同一份文档，两条路不是二选一——一份数据两个出口，边界写在[边界页](/zh/docs/limits/when-to-use-svg/)。

同一个事实只画一次——表格嵌条和 SVG 图讲同一件事，读者会以为是两个事实。

## 常见问题

### 我只有一组数，从哪开始？

先数一数：几个值？要的是一个整体的份额，还是一串随时间变的数？前两个是 `bar` 与 `stacked`，第三个是 `sparkline` 或 `line`。

### 十四种都要记下来吗？

不用。记住三条就够：比大小用 `bar`，看构成用 `stacked`，看趋势用 `sparkline`。其余的等数据形状逼你用，再去[形式那篇](/zh/docs/visualizations/all-forms/)查。

### 表格式的数据到底该用图还是表？

用表。`matrix` 那种支持矩阵就是表格的伪装——它每个格子只有一个符号，抽成表格反而更清楚。

### sparkline 和折线有什么区别？

sparkline 只画形状，一行一个对象，可以放进表格当一列；折线画全，带 y 轴刻度，占一整张图。

### 要精确坐标怎么办？

用 SVG。字符图给不了刻度，边界写在[边界页](/zh/docs/limits/scale-and-precision/)。
