---
title: "textchart 能做的全部"
nav: "能力清单"
desc: "十四种形式、九个公共参数、四条输出约定，以及后端拒绝什么——每一条都对着真实输出。"
group: how
order: 5
---

<!--
这一页是「能做什么」的完整清单：形式、参数、输出约定、拒绝什么。
十四种形式的输出由后端生成，与 README 同一份，不会漂。
-->

## 装上，跑起来

```console
$ cargo install textchart
$ textchart apply demos/gonet-code-stats.json
```

后端是 Rust，crate 就是全部工具：一份 spec 进去，字符出来，一个二进制，不带运行时依赖。当前版本 v0.5.0，crates.io、NuGet 工具包、GitHub release 三处都发。

## 两种调用方式

**一份文档。** `textchart apply <spec.json|->` 读文档，画哪种形状由文档里的 `type` 决定；`-` 从标准输入读，`--type` 覆盖文档自带的形状。

```console
$ textchart apply demos/gonet-code-stats.json
$ textchart apply --type stacked demos/gonet-code-stats.json   # 换一种形状，同一份数据
$ cat demos/gonet-code-stats.json | textchart apply -           # 标准输入
```

**只用参数。** `textchart <form> [flags]` 把数据写在命令行上，不落文件，事后也不用清理。这是脚本走的路。

```console
$ textchart bar --item dev=10192 --item test=12841
```

形式子命令不接文件。塞给它一个文件，它会把你指回 `apply`：

```console
$ textchart bar demos/gonet-code-stats.json
```

每种形式的形状不同，数据参数也就不同：

| 形式 | 数据参数 |
|---|---|
| `bar` `stacked` `diverging` `funnel` | `--item LABEL=VALUE` |
| `pictogram` | `--item LABEL=VALUE` `--unit N` |
| `bullet` | `--item LABEL=VALUE,TARGET` |
| `sparkline` `line` | `--series NAME=V1,V2,…` `--label NAME` |
| `dot` | `--point X,Y` |
| `heatmap` | `--row LABEL=V1,V2,…` `--levels N` |
| `matrix` | `--col NAME` `--row LABEL=STATE,STATE,…` |
| `gantt` | `--task LABEL=START,LEN` `--scale NAME` |
| `boxplot` | `--row LABEL=MIN,Q1,MED,Q3,MAX` |
| `quadrant` | `--item NAME=X,Y,VALUE` `--group NAME` |

参数值在**第一个 `=`**处切开：等号前是标签，可以带逗号；等号后面的值若还带几个数字，再按逗号切。`--point X,Y` 是例外，不带等号，两个数字直接用逗号隔开。`--levels`、`--unit`、`--max` 只收一个裸数字。

**而且你根本不必用 CLI。** 读完这些规则的 agent 自己就能画——输出本来就是文本。CLI 的价值集中在三处：每次都要同一张图，输出不随模型漂移；数字来自流水线，CI、发布脚本、定时任务都算；文档本身就是干活的单位，一份 JSON，好几个后端读它。

## 十四种形式

每一段都是这个二进制自己画的输出，命令与输出一一对应。

{{capabilities}}

## 参数

| 参数 | 做什么 |
|---|---|
| `--mode block\|emoji` | 方块字形（代码块里安全）或 emoji（给表格单元格） |
| `--width N` | 画出来的区域有多宽，以格计。默认 24 格，折线图 40 格 |
| `--height N` | 折线图占几行；0 表示按数据范围自动定 |
| `--title TEXT` | 标题。折线图把它画在图下，其余形式不画标题 |
| `--max N` | 值轴的上界 |
| `--cell` | 只出条形那一段——表格里标签与数字另有列时用。宽 16 格，`--width` 改不动它，只有文档自带的 `width` 字段能改 |
| `--mini` | 只出形状：没有数字列，没有图例——热力图与状态矩阵除外，它们要留着说明字形的图例 |
| `--with-source` | 图后面接上它那份 spec，数字不会丢 |
| `--no-legend` | 不要图例 |

这是九条公共参数。`--type` 不在其中，它只在 `apply` 上有；形式子命令收下 `--type`，只会回一句未知选项。

同一个参数在两条路上未必是同一个意思。`--max` 两条路都收：在 `apply` 上它压过文档自带的 `max` 字段，在形式子命令上它就是值轴的上界。`--width` 两边都收，但 `apply` 上文档自带的 `width` 字段压过它。`--height` 只管折线图；四象限的网格大小取自文档的 `width` 与 `height` 字段（默认 15 × 9），不取自参数。

`--mode emoji` 给十四种里的十三种准备了 emoji 字形，唯独 `line` 没有。这十三种里又有三种——`sparkline`、`dot`、`boxplot`——换过去与字符版逐字相同，因为形状由高度或点承载，emoji 里没有对应的字形；真正会换字形的只有十种。折线同样不换，它靠高度与框线。换成 emoji 要付的代价，见 [emoji 版](/zh/docs/emojichart/)。

```console
$ textchart apply --mode emoji   demos/gonet-code-stats.json  # emoji 字形
$ textchart apply --cell        demos/gonet-code-stats.json  # 只出条形
$ textchart apply --mini        demos/gonet-code-stats.json  # 只出形状
$ textchart apply --with-source demos/gonet-code-stats.json  # 图 + 数据
$ textchart line --series "tun=4.1,4.6,5.0,4.2" --width 60 --height 10
$ textchart bar --item dev=10192 --item test=12841 --max 20000
$ textchart validate demos/gonet-code-stats.json
$ textchart kinds
$ textchart --help
$ textchart bar --help
```

## 输出的约定

1. **数字跟着图走。** 条形没有刻度，精确值与占比就跟在旁边；sparkline 只画形状，末值与区间跟在旁边。
2. **颜色不是唯一的编码。** 状态字形自带符号——字符版是 `✓ ok · ▲ warn · ✗ no`，emoji 版是 `✅ ok · ⚠ warn · ❌ no`——不认颜色也读得出状态。四张图还带图例，把各自的字形说明白：堆叠条标占比，热力图标色阶，状态矩阵标状态，象形图标一个格子值多少。
3. **离散数据不连线。** 点图就是点——两点之间连一条线，是在替数据说一句它没说的话。
4. **再小的占比也占一格。** 非零的值至少给一格，不然读者会以为那是 0。

热力图另有一条规矩：色阶一级一个字形，图例要把出现的每一级都列出来；某个格子四舍五入落到 0 时，图例里还得补上 `· 0`——一个字形如果图例里没有对应条目，读者就无从读懂。

## 后端拒绝什么

```console
$ echo '{"type":"nope"}' | textchart apply -
unknown type "nope" — this backend draws: bar, stacked, sparkline, dot, heatmap, pictogram, matrix, gantt, bullet, diverging, funnel, boxplot, line, quadrant

$ echo '{"spec":"textchart/v1"}' | textchart apply -
the document has no "type" — name the shape ("type": "bar") or use a subcommand

$ echo '{"type":"heatmap","levels":5,"rows":[{"label":"a","values":[1]}]}' | textchart apply -
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie

$ echo '{"type":"quadrant"}' | textchart apply -
quadrant needs "items": [{"name":…,"x":0.2,"y":0.8}]

$ echo '{"spec":"textchart/v2","type":"bar","data":[{"label":"a","value":1}]}' | textchart apply -
unknown spec version "textchart/v2" (this backend speaks textchart/v1)
```

每一次拒绝都点名它缺什么：能画哪些形状、缺哪个字段、越过了哪条上限。热力图最多四级，因为字形集只有四档——两级共用一个字形，图例就会说谎。

甘特里没定日期的条目根本不画，输出会说明跳过了几条。这不算错误，图照出。

```console
$ echo '{"type":"gantt","scale":["W1","W2"],"tasks":[{"label":"design","start":0,"len":1},{"label":"third party","start":1,"len":1,"tentative":true}]}' | textchart apply -
            W1  W2
design      ███
skipped 1 entry without a fixed date
```

## spec

`textchart/v1` 是一份 JSON，好几个后端读它：这里读出字符，draw 读出 SVG（`?d=`），mermaid 读出源码——本站为 bar 与 sparkline 文档生成。数据那半是 draw 载荷的受限 profile，扩展那半补上 draw 没有的形状。两者是 profile 与扩展的关系，谁也不拥有谁。

- 完整规格：[`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md)
- 样例文档：[`demos/`](https://github.com/textchart/textchart/tree/main/demos)

## 收一句

**能力清单在这里，规矩在[下一篇](/zh/docs/rules/)，用法在[实战](/zh/docs/practice/)，边界在[最后一章](/zh/docs/limits/)。**
