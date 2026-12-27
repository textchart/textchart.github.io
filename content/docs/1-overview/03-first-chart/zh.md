---
title: "三分钟画出第一张图"
nav: "三分钟画出第一张图"
desc: "装上 textchart，用一份 JSON 或一行命令行参数，画出第一张字符图。两条命令路、九个公共参数，以及最常撞上的三种错误——每条都是真实输出。"
group: how
order: 3
---

装一个二进制，写一份 JSON，跑一条命令。第一张字符图出来了，三分钟够。

## 装上

```console
$ cargo install textchart
$ textchart apply demos/gonet-code-stats.json
```

后端是 Rust，crate 就是全部工具。一个二进制，不带运行时依赖：一份 spec 进去，字符出来。当前版本 **v0.5.1**，crates.io、NuGet 工具包、GitHub release 三处都发。

## 一份文档长什么样

`textchart/v1` 就是一个 JSON 文件。字段很少：`spec` 是版本，`type` 决定画哪种形状，`title` 是标题，剩下的按形状给数据。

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

这份是仓库里的 `demos/gonet-code-stats.json`。你可以先拿它试手，再换成自己的数据。

## 两条命令路

**一份文档。** `textchart apply <spec.json|->` 读文档，画哪种形状由文档里的 `type` 决定；`-` 从标准输入读，`--type` 覆盖文档自带的形状。

```console
$ textchart apply demos/gonet-code-stats.json
$ textchart apply --type stacked demos/gonet-code-stats.json   # 换一种形状，同一份数据
$ cat demos/gonet-code-stats.json | textchart apply -           # 标准输入
```

**只用参数。** `textchart <form> [flags]` 把数据写在命令行上，不落文件，事后也不用清理。脚本走这条路。

```console
$ textchart bar --item dev=10192 --item test=12841
```

## 第一条命令跑出来的结果

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

三行，一行一条形：图形、精确值、占比。条形没有刻度，精确值和占比全靠右边那两列撑着。

同一份数据，换一条命令路，图形完全一样：

```console
$ textchart bar --item 开发=10192 --item 测试=12841 --item 构建=697
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

## 把数据写在命令行上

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

## 九条公共参数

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

`--type` 不在这九条里。它只属于 `apply`；形式子命令收下 `--type`，只会回一句未知选项。

同一个参数在两条路上未必是同一个意思。`--max` 两条路都收：在 `apply` 上它压过文档自带的 `max` 字段，在形式子命令上它就是值轴的上界。`--width` 两边都收，但 `apply` 上文档自带的 `width` 字段压过它。`--height` 只管折线图；四象限的网格大小取自文档的 `width` 与 `height` 字段（默认 15 × 9），不取自参数。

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

`--with-source` 那一行值得单独看一眼——图后面直接跟着数据，读者不用再去别处找：

```console
$ textchart apply --with-source demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

## 常见的三种错误

**一、把文件塞给形式子命令。** 形式子命令不接文件，它会把你指回 `apply`：

```console
$ textchart bar demos/gonet-code-stats.json
unexpected argument "demos/gonet-code-stats.json" — files go through `textchart apply <file>`
```

**二、文档里忘了写 `type`。** 后端不知道该画哪种形状：

```console
$ echo '{"spec":"textchart/v1"}' | textchart apply -
the document has no "type" — name the shape ("type": "bar") or use a subcommand
```

**三、`type` 写错了。** 报错会把能画的形状一个不落地列出来：

```console
$ echo '{"type":"nope"}' | textchart apply -
unknown type "nope" — this backend draws: bar, stacked, sparkline, dot, heatmap, pictogram, matrix, gantt, bullet, diverging, funnel, boxplot, line, quadrant
```

还有三种拒绝，性质一样：每一次都点名自己缺什么——缺哪个字段、越过了哪条上限、版本对不对。

```console
$ echo '{"type":"heatmap","levels":5,"rows":[{"label":"a","values":[1]}]}' | textchart apply -
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie

$ echo '{"type":"quadrant"}' | textchart apply -
quadrant needs "items": [{"name":…,"x":0.2,"y":0.8}]

$ echo '{"spec":"textchart/v2","type":"bar","data":[{"label":"a","value":1}]}' | textchart apply -
unknown spec version "textchart/v2" (this backend speaks textchart/v1)
```

热力图最多四级：字形集只有四档，再多一级就有两级共用一个字形，图例会说谎。

## 常见问题

### 我该用 `apply` 还是直接写参数？

数据要反复跑、或者要留一份 JSON 在仓库里，用 `apply`。只跑一次、写在脚本里，直接用参数更省事——不落文件，事后也不用清理。两条路背后是同一个渲染器，画出来的东西一样。

### 数据怎么传进去？标签里带逗号行不行？

行。参数按**第一个 `=`**切开，等号右边再按逗号切；逗号只在等号右边才是分隔符，所以标签里带逗号没问题。

### 为什么 `bar` 不收文件？

形状和数据的对应关系写在参数名里（`--item`、`--row`、`--task`…），`bar` 收不了文件。文件能画什么形状由文档的 `type` 决定，那是 `apply` 的活。

### 装在哪？Windows 和 macOS 有吗？

crates.io、NuGet、GitHub release 三处发的是同一个二进制。Windows、macOS、Linux 都有构建产物；没有运行时依赖——它不牵包管理器，也不起第二个进程。

### 每次画出来的图会不会不一样？

不会。用 CLI 画，同一份输入永远是同一张图，一字不差。图会漂的是「每次让模型现画」，那不是 CLI 的用法。
