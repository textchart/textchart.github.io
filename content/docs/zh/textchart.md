---
title: "手里有一堆数，字符能画成哪几种样子"
nav: "字符画"
desc: "用字符画图。十四种形式——排行、构成、趋势、关系、分布、排期、目标——每种给出最小例子、后端遵守的规矩，以及什么时候别用它。"
group: how
order: 1
---

<!--
读者画像：初级=手里有一组数，想知道能画成什么样；高级=要给 agent 选形式。
价值：按"手里是什么数据"选，不用背 12 个 API。
目标：读者下次拿到数据能立刻挑出一种形式。
-->

<!--
这是第一篇：textchart —— 用字符画。
同一批形式的 emoji 版在第二篇（emojichart），ASCII 折线图在第三篇（asciigraph）。
-->

手里有一组数，先别急着找图形库——**先问自己：这组数是什么**。是几个量比大小？一个整体由几块组成？随时间变化的一串数？

十四种形式，按数据的样子分好了。每一段都是字符后端自己的输出，不是手摆的样例——站点构建时重新跑一遍后端并比对快照，页面上的图就是它今天画出来的东西。

> 同样的形式，**用 emoji 画**在第二篇：[emojichart](/zh/docs/emojichart/)。ASCII 结构图另有一篇：[ascii-diagram](/zh/docs/ascii-diagram/)。**能做什么的完整清单**在[这一页](/zh/docs/capabilities/)。

<div class="gallery">
  <a class="gallery-cell" href="#几个数比大小">
    <p class="fig-label">横条 <span class="k">bar</span></p>
    {{chart:gonet-code-stats::mini}}
  </a>
  <a class="gallery-cell" href="#一个整体由几块组成">
    <p class="fig-label">堆叠条 <span class="k">stacked</span></p>
    {{chart:gonet-share::mini}}
  </a>
  <a class="gallery-cell" href="#一串随时间变化的数">
    <p class="fig-label">迷你趋势 <span class="k">sparkline</span></p>
    {{chart:build-times::mini}}
  </a>
  <a class="gallery-cell" href="#两个量的关系">
    <p class="fig-label">点图 <span class="k">dot</span></p>
    {{chart:scatter::mini}}
  </a>
  <a class="gallery-cell" href="#二维的分布">
    <p class="fig-label">热力网格 <span class="k">heatmap</span></p>
    {{chart:commit-hours::mini}}
  </a>
  <a class="gallery-cell" href="#一堆数量">
    <p class="fig-label">象形图 <span class="k">pictogram</span></p>
    {{chart:release-cadence::mini}}
  </a>
  <a class="gallery-cell" href="#谁支持谁">
    <p class="fig-label">状态矩阵 <span class="k">matrix</span></p>
    {{chart:platform-matrix::mini}}
  </a>
  <a class="gallery-cell" href="#一个计划">
    <p class="fig-label">文本甘特 <span class="k">gantt</span></p>
    {{chart:roadmap::mini}}
  </a>
  <a class="gallery-cell" href="#一个值和一个目标">
    <p class="fig-label">子弹图 <span class="k">bullet</span></p>
    {{chart:gonet-ratio::mini}}
  </a>
  <a class="gallery-cell" href="#有正负的变化">
    <p class="fig-label">发散条 <span class="k">diverging</span></p>
    {{chart:latency-sla::mini}}
  </a>
  <a class="gallery-cell" href="#一串阶段">
    <p class="fig-label">漏斗 <span class="k">funnel</span></p>
    {{chart:funnel::mini}}
  </a>
  <a class="gallery-cell" href="#一个量的分布">
    <p class="fig-label">箱线图 <span class="k">boxplot</span></p>
    {{chart:response-times::mini}}
  </a>
  <a class="gallery-cell" href="#折线textchart-自己画">
    <p class="fig-label">折线 <span class="k">line</span></p>
    {{chart:tun-latency::mini}}
  </a>
  <a class="gallery-cell" href="#两个维度一个位置">
    <p class="fig-label">四象限 <span class="k">quadrant</span></p>
    {{chart:quadrant::mini}}
  </a>
</div>
## 十四种形式，一条命令一种

**文档说画什么数据，命令说怎么把它交进来。** CLI 有两条路，背后是同一个渲染器：`textchart apply <file>` 走文档，文档里的 `"type"` 决定画哪种形状；`textchart <form> --item/--row/--series/--point/--task …` 走参数，数据直接写在命令行上。

```console
$ textchart apply demos/gonet-code-stats.json                 # 文档的 "type" 决定形状
$ textchart apply - < chart.json                              # "-" 读标准输入
$ textchart apply demos/gonet-code-stats.json --type stacked  # 同一份数据换一种形状
$ textchart bar --item 开发=10192 --item 测试=12841           # 数据直接写在命令行上
```

形式子命令不接文件，喂给它文件会报错，并指向 `apply`：

```console
$ textchart bar demos/gonet-code-stats.json
```

每种形式有自己的数据参数，因为每种形式的形状不同：

| 形式 | 数据是什么 | 参数 | 文档字段 |
|---|---|---|---|
| `bar` | 几个量比大小 | `--item LABEL=VALUE` | `data` |
| `stacked` | 一个整体由几块组成 | `--item LABEL=VALUE` | `data` |
| `sparkline` | 一串随时间变化的数 | `--series NAME=V1,V2,…` | `series` |
| `line` | 一串随时间变化的数，画全 | `--series NAME=V1,V2,…` `--label NAME` | `series` |
| `dot` | 两个量的关系 | `--point X,Y` | `points` |
| `heatmap` | 二维的分布 | `--row LABEL=V1,V2,…` `--levels N` | `rows` |
| `pictogram` | 一堆数量 | `--item LABEL=VALUE` `--unit N` | `rows` |
| `matrix` | 谁支持谁 | `--col NAME` `--row LABEL=STATE,STATE,…` | `rows` + `cols` + `cells` |
| `gantt` | 一个计划 | `--task LABEL=START,LEN` `--scale NAME` | `tasks` + `scale` |
| `bullet` | 一个值对着一个目标 | `--item LABEL=VALUE,TARGET` | `rows` |
| `diverging` | 有正负的变化 | `--item LABEL=VALUE` | `data` |
| `funnel` | 一串阶段 | `--item LABEL=VALUE` | `data` |
| `boxplot` | 一个量的分布 | `--row LABEL=MIN,Q1,MED,Q3,MAX` | `rows` |
| `quadrant` | 两个维度一个位置 | `--item NAME=X,Y,VALUE` `--group NAME` | `items` |

参数值按**第一个 `=`** 切开，剩下按逗号切——所以标签里可以有逗号。

九个公共选项，每种形式都收：

| 选项 | 作用 |
|---|---|
| `--mode block\|emoji` | 块字符（代码块里安全）或 emoji（表格单元格里用） |
| `--width N` | 画出来的区域有多宽，单位是格（默认 24） |
| `--height N` | 折线图占几行 |
| `--title TEXT` | 标题 |
| `--max N` | 值轴的上界 |
| `--cell` | 只出条形字符，给表格里的一格用（宽 16 格） |
| `--mini` | 只出形状：不要数值列，也不要图例 |
| `--with-source` | 把数据原文一并输出，数字不会丢 |
| `--no-legend` | 不出图例 |

`apply` 也收这九个，另外多一个 `--type`（形式子命令没有）。`--max` 两条路都收，文档里写 `"max"` 也一样。旁边还有两个命令：`textchart validate <file>` 只校验文档不画图，`textchart kinds` 打印十四个形式的名字。

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)
```

CLI 不是必须的。读完规则集的 agent 自己就能画大部分形式，输出本来就是文本。CLI 的价值在别处：同一份数据每次都出同一张图，数字直接来自流水线（CI、发布脚本、定时任务）而不是重敲进提示词；一份文档多个后端都能读——这里是字符，另一头是 draw 的 SVG。

> 完整的字段定义在 [`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md)，可运行的例子在 [`demos/`](https://github.com/textchart/textchart/tree/main/demos)；十二条真咬过人的坑在[规则页](/zh/docs/rules/)。

---

## 几个数比大小

{{fig:gonet-code-stats}}

数据：{{datalink:gonet-code-stats}}

```console
$ textchart bar --item 开发=10192 --item 测试=12841
开发 ███████████████████░░░░░     10,192   44.2%
测试 ████████████████████████     12,841   55.8%
```

**用**：排行、占比、谁大谁小。

**规矩**：条形给不了刻度，**值必须跟在后面**——输出打印精确值，还打印它占总数的比例（只有一行时那比例就是 100%）。非零的值至少占一格，占比再小也不是零。文档里写 `"basis": "total"`，条形就按总和而不是按最大值来画，于是每一根条形是它在整体里的份额。

**别用**：读者要刻度、要交互，或者超过十几行。

**真实场景**：README 顶上放一张「这个仓是什么语言写的」，比写「本项目使用 Go 编写」有信息量。

{{fig:repo-langs}}

**take away**：条形右边那个数不是装饰，是这张图唯一精确的信息。

---

## 一个整体由几块组成

{{fig:gonet-share}}

数据：{{datalink:gonet-share}}

```console
$ textchart stacked --item 开发=10192 --item 测试=12841 --item 构建=697
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ 开发 42.9% 10,192 · ▓ 测试 54.1% 12,841 · ▒ 构建 2.9% 697
```

**用**：构成——「这堆东西一共是什么比例」。

**规矩**：每段一个字符，**图例必须点名每一段**——段与段之间没有别的标记，不给图例没人知道哪段是哪类。图例里同时给出百分比和绝对值。

**别用**：类别超过五六个（图例比图还长），或者读者要比较的是其中两段（堆叠条不适合比中间段）。

**真实场景**：release notes 里说明这一版是「加为主、改其次、删得少」——一条堆叠条比三行文字快。

{{fig:release-notes}}

**take away**：堆叠条比饼图好在哪——它是一行，能塞进表格，也能在终端里对齐。

---

## 一串随时间变化的数

{{fig:build-times}}

数据：{{datalink:build-times}}

```console
$ textchart sparkline --series "join=4.1,4.6,5.2,4.7,5.9,5.1,6.4,5.8"
join ▁▃▄▃▆▄█▆        5.8  [4.1 – 6.4]
```

**用**：趋势。`▁▂▃▄▅▆▇█` 八级高度，一格一个点。

**为什么值得单列**：趋势本来要占一整张图，sparkline 把它变成**表格的一列**——一行一个对象，一列一条趋势，读者能横向比较八条线，不必来回对照八张图。

**规矩**：方块字符是等宽的，代码块里安全；只表达形状，**数值另有一列**（输出里给的是末值与区间 `[min – max]`，中间各点的值在数据原文里）。八到十六个点是阅读经验，不是后端的限制：给多少点就画多少点，一个点一个字形。

**别用**：点少于四个（形状是噪声），或者点之间不是连续过程（离散数据别连线）。

**真实场景**：CI 日志里四个包的测试耗时趋势，一眼看出 `tun` 那条在往上爬。

{{fig:test-duration}}

**take away**：一列 sparkline 抵得上一叠折线图。

---

## 两个量的关系

{{fig:scatter}}

数据：{{datalink:scatter}}

```console
$ textchart dot --point 1,12 --point 4,55 --point 6,78
      78│                       ●
        │
        │              ●
        │
        │
        │
        │
      12│●
        └────────────────────────
         1           6
```

**用**：散点——两个量之间有没有关系。点是 `●`，点与点之间什么都不画。

**规矩**：**离散数据不连线**。点与点之间画线，是在替数据说一句它没说的话（斜率是信息）。去掉连线之后，那几根竖线看着像数据——所以连轴线也不要画粗。

**别用**：数据本身是连续的（那就该用折线）。

**真实场景**：PR 规模与评审时长的关系——大改动评审慢是显然的，但「有多少是例外」只有散点能说。

{{fig:review-scatter}}

**take away**：线是有主张的。没有主张，就只画点。

---

## 二维的分布

{{fig:commit-hours}}

数据：{{datalink:commit-hours}}

```console
$ textchart heatmap --row "12-17=0,0,1,2" --levels 4
12-17 ··░▒
legend: · 0 · ░ 1 · ▒ 2 · ▓ 3 · █ 4
```

**用**：一行时间 × 一列时间，或者一行对象 × 一列维度。格子里的值是**级**（0 到 `levels`），不是原始计数。

**规矩**：

- **不要给每格一列。** 字符自己就是格子的边界，表格的边线只会把热力图切碎。一整行放进**一个单元格**。
- 色阶要单调。字符版的 `·░▒▓█` 是同一个色相，由浅到深；emoji 版能拿到的 `⬜🟦🟩🟨🟧` 是彩虹，只能靠色相排序，排不出明暗。级的顺序本身携带信息时，就用字符版：

  ```console
  $ textchart heatmap --row "12-17=0,0,1,2" --levels 4 --mode emoji
  12-17 ⬜⬜🟦🟩
  legend: ⬜ 0 · 🟦 1 · 🟩 2 · 🟨 3 · 🟧 4
  
```

- `levels` 最多 4 —— 四个字形，级多了两个级会共用一个字形，图例就骗人了。后端会直接拒绝：

  ```console
  $ textchart heatmap --row "12-17=0,1" --levels 5
  heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
  
```

- **图例要给出出现的每一个字形**：只要有一格落在 0 级，图例里就有 `· 0`，接着是 1 到 `levels`。没有名字的字形，谁也读不懂。
- 格子里不要再塞数字——要数字就另开一张表（数据原文里有）。
- 一行画成一串字形，后端既不换行也不截断。一行十二到十六列是窄屏上的阅读经验，不是后端的限制。

**别用**：真的要 24 格以上（换 SVG），或者读者要的是精确值（热力图给不了）。

**真实场景**：一周里 CI 的运行分布，用来决定要不要错峰跑批。

{{fig:ci-duration}}

**take away**：热力图是给"看形状"用的；要数字，就给它一张表。

---

## 一堆数量

{{fig:release-cadence}}

数据：{{datalink:release-cadence}}
```console
$ textchart pictogram --item 周一=34 --item 周二=41 --unit 10
周一 ███         34
周二 ████         41
legend: 1 █ = 10

```

**用**：数量。每个字符代表固定的数量。

**规矩**：**图例必须有**，写明一个字形值多少。单位默认取接近 max/8 的整数（1、2、5 或 10 乘十的幂），最长的一行落在八个字形上下，`--unit` 可以改；一行最多 24 个字形。字形数是值除以单位四舍五入，不足半个单位就一个也没有——精确计数因此留在行尾。

**别用**：数值差距很大（少数几个值会把格子撑爆），或者读者要的是比例而不是个数。

**真实场景**：issue 里贴一周的提交节奏——「周一多、周末几乎没有」比「最近很活跃」有信息。

{{fig:weekly-commits}}

**take away**：象形图给人一个"大概这么多"的感觉；精确值另给。

---

## 谁支持谁

{{fig:platform-matrix}}

数据：{{datalink:platform-matrix}}

```console
$ textchart matrix --col linux --col darwin --row "统计=ok,warn"
      linux darwin
统计      ✓      ▲
legend: ✓ ok · ▲ warn · ✗ no
```

**用**：支持矩阵、兼容性表这类本来就该是表格的东西。

**规矩**：三种状态是 `✓ ok · ▲ warn · ✗ no`，图例三个都写出来——**颜色不能是唯一的编码**，符号承载状态，颜色只是重复它。一行的状态数必须与列数相同，不同就由后端直接报错，不会替它补齐。

**别用**：几乎没有——但要提醒自己：**这本来就该是表格，别用图**。

**真实场景**：issue 里贴的支持矩阵，每个格子一个符号，一眼看出哪个平台还缺。

{{fig:support-matrix}}

**take away**：矩阵是表格的伪装，别给它上色。

---

## 一个计划

{{fig:roadmap}}

数据：{{datalink:roadmap}}

```console
$ textchart gantt --task "设计=0,1" --task "开发=1,2" --scale W1 --scale W2 --scale W3
     W1  W2  W3
设计 ███
开发     ███ ███
```

**用**：任务在时间上的位置。

**规矩**：刻度表头与条形共用同一个格宽（一个刻度三格，后面跟一格空格），否则刻度会飘；**没有确定日期的条目不画**——把未定日期画成确定日期是造假，所以 spec 里给这样的条目打 `"tentative": true`，后端会跳过它并在图下说明跳过了几条：

```console
$ textchart apply demos/roadmap.json
       W1  W2  W3  W4
设计   ███
开发       ███ ███
回归               ███
skipped 1 entry without a fixed date
```

**别用**：条目超过十条，或者刻度比条目还难读。

**真实场景**：版本排期贴在 issue 里。注意「等三方回复」没有确定日期——它被跳过了。

{{fig:release-plan}}

**take away**：甘特图上少画一条，比多画一条假的安全。

---

## 一个值和一个目标

{{fig:gonet-ratio}}

数据：{{datalink:gonet-ratio}}

```console
$ textchart bullet --item "测试=12841,10192"
测试 ██████████████████▏█████   12,841  target 10,192  max 12,841
```

**用**：一个值和一个目标的关系。比「进度条 + 目标线」少一层噪声。

**规矩**：目标是一个**标记**（`▏`），不是另一根条；目标、值、上限三个数字都要给。上限默认由值和目标中较大的那个决定，文档里写了 `max` 就按文档来。

**别用**：没有目标值的时候（那就用横条）。

**真实场景**：各包的覆盖率对着目标线，差多少一眼看出；目标线是竖标记，不是第二条。

{{fig:coverage-budget}}

**take away**：目标线用一根竖标记，别再画一条条。

---

## 有正负的变化

{{fig:latency-sla}}

数据：{{datalink:latency-sla}}

```console
$ textchart diverging --item tls=-84 --item tcp=23
tls ◀███████████│                  -84
tcp             │███░░░░░░░░░       23
```

**用**：相对基线的增减。

**规矩**：零线在中间，**正负的条都从零线往外长**——负值的条要贴着零线收尾，并带一个 `◀`；缩在左边缘会让人以为负得少。两个方向画法不同，不只是颜色不同。

**别用**：全是同号的时候（发散条的优势就没了，用横条）。

**真实场景**：这个 PR 改了哪些文件、加了多少删了多少——负值贴着零线收尾，才看得出删得多的那几个。

{{fig:pr-diff}}

**take away**：发散条的价值在"负的那边"，负值不贴着零线就白画了。

---

## 一串阶段

{{fig:funnel}}

数据：{{datalink:funnel}}

```console
$ textchart funnel --item 访问=10000 --item 下载=3200
访问 ████████████████████████    100%
下载 ████████     32%
```

**用**：每一步剩下多少。

**规矩**：百分比是**相对第一级**的，不是相对上一级——读者会以为是后者，所以要么写清楚，要么只给绝对值。

**别用**：各级之间不是严格的包含关系（比如并列的几种来源）。

**真实场景**：一次发版从合并到公告的留存，卡在哪一步最明显。

{{fig:release-stages}}

**take away**：漏斗里的百分比一定写清楚分母，否则读者会自己脑补一个。

---

## 一个量的分布

{{fig:response-times}}

数据：{{datalink:response-times}}

```console
$ textchart boxplot --row "/api=12,34,58,91,210"
/api ├──██▮████─────────────┤  min 12  q1 34  med 58  q3 91  max 210
```

**用**：中位数、四分位、极值。

**规矩**：min / q1 / med / q3 / max 五个数都要给——箱体本身只给形状。

**别用**：样本太小（几个点算不出分位数）。

**真实场景**：benchmark 的延迟分布——中位数相近时，长尾才是差别。

{{fig:bench-latency}}

**take away**：箱线图是把一组数压成五个数；那五个数要给出来。

---

## 两个维度，一个位置

{{fig:quadrant}}

数据：{{datalink:quadrant}}

```console
$ textchart quadrant --item "热力网格=0.18,0.82,90"
  热力网格
┌──────────────────────────────┐
│              │               │
│      ▓●      │               │
│              │               │
│              │               │
│──────────────┼ ──────────────│
│              │               │
│              │               │
│              │               │
│              │               │
└──────────────────────────────┘
```

**用**：两个维度定一个位置——价值 × 成本、影响 × 难度、频率 × 代价。`x` 从左边的 0 到右边的 1，`y` 从底下的 0 到顶上的 1，网格默认 15 列 9 行，文档里的 `width` / `height` 能改。

**符号和色块各说一件事**：符号标出「这里有个东西」，色块说它有多大（值越大，色块越重）。

**标签分上下两层**：上半部分的标签在图的**上方**，下半部分的在图的**下方**。

只分两层，不分四边——标签放在图的左边或右边，就得按那一侧最宽的标签补空格，而中文是双宽的，一补就歪。上下两层每行都从同一条边开始，没有可错的地方。

**标签按它所在的位置横着摆**，位置不够就换一行。

**别用**：点超过二十个（格子不够，图变成马赛克）；或者读者要精确坐标（字符图给不了刻度）。

**take away**：四象限图的价值是「位置」——标签放在朝向自己的一侧，读者不用来回找。

## 表格里嵌条形

最常用的一种：**表格负责精确值，格子里的字符负责比例感**。

| 语言 | 行数 | 占比 | |
|---|---|---|---|
| Go | 18,420 | 55.7% | {{cell:repo-langs::0}} |
| TypeScript | 9,310 | 28.2% | {{cell:repo-langs::1}} |
| Shell | 2,740 | 8.3% | {{cell:repo-langs::2}} |
| Python | 1,610 | 4.9% | {{cell:repo-langs::3}} |
| 文档 | 980 | 3% | {{cell:repo-langs::4}} |

数据：{{datalink:repo-langs}}

**为什么这样最省事**：表格本来就要给精确值，顺手加一格比例感，读者不用在两个地方之间来回对照。**格子里只放图形，数字在自己的列里**——emoji 一个两格宽，所以格子的宽度就是图形本身的宽度。`--cell` 只打印条形字符，区域宽 16 格，正好是八个 emoji。

## 折线：textchart 自己画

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
- **点少于四个别画**（两个点的"折线"是一条斜杠，没有信息）。
- **离散数据不连线**。
- 宽度默认 40（折线需要地方拐弯），`--width N` 与 `--height N` 可调。

## 挑形式的最后一步

1. **精确值 + 比例感，用表格嵌条**（表格本来就该给精确值）。终端里想放表格，用 `--cell` 拿到那一格该有的字符：

   ```console
   $ textchart apply demos/gonet-code-stats.json --mode emoji --cell
   🟦🟦🟦🟦🟦🟦⬜⬜
   🟦🟦🟦🟦🟦🟦🟦🟦
   🟦⬜⬜⬜⬜⬜⬜⬜
   
```

2. **要交互或要刻度，用 SVG。** draw 读同一份文档，两条路不是二选一——一份数据两个出口，边界写在[边界页](/zh/docs/limits/)。

同一个事实只画一次——表格嵌条和 SVG 图讲同一件事，读者会以为是两个事实。
