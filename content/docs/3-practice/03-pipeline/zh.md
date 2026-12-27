---
title: "每次发布，产出同一张图"
nav: "每次发布同一张图"
desc: "让流水线产出的图不漂：口径先钉死、两条命令路选一条、让二进制画图、数据跟图一起留档——每一步都有对应的命令。"
group: practice
order: 3
---

<!--
读者画像：初级=发版脚本里要打印一张图；高级=要保证上个月 release notes 的数字和这个月的真能比。
价值：一条能跑半年、跑完还能拿来比的流水线。
-->

手画的图，换个人再画一次就变形——宽度不同，标签不同，字形集来自另一个版本的工具。脚本画的图不会变形，这就是脚本化的全部理由。

四步，顺序也是这四步：口径先钉死，选一条命令路，让二进制画图，数据跟图一起留档。

## 第一步：钉口径，不是钉图

两次运行要能比，前提是产生它们的规则一样。所以规则写在仓库里，写在数数的脚本旁边，不写在某个读 release notes 的人的脑子里：

- 只统计 **git 跟踪的文件**（`git ls-files`）——不数 `dist/out/` 的产物，不数 `node_modules/`。
- **物理行**，不是去注释后的行——要能跟 `wc -l` 对得上。
- `vendor/` **单独一行**，不进主表：它有 211 万行，是其余全部的 89 倍，塞进同一张表会把三类压成一条线。

被数的三类长这样：

| 类别 | 收什么 | 数字 |
|---|---|---|
| 开发 | `internal/**/*.go`、`cmd/**/*.go` 里非 `_test.go` 的部分 | 55 文件 / 10,192 行 |
| 测试 | `**/*_test.go`、`test/`（e2e 脚本） | 62 文件 / 12,841 行 |
| 构建 | `dist/`（发版脚本 + Cloudflare Worker + wrangler 配置）、`go.mod`、`go.sum`、`.gitignore` | 7 文件 / 697 行 |

对那个 Go 项目跑一次统计，是 124 个文件、23,730 行。每期 release notes 里的每个数字都是这样一次运行的读数，让这些读数可以比的，是口径。

口径一漂，跨版本的可比就没了——画得再仔细也补不回来。

## 第二步：两条路，不能互换

**一条是文档。** `textchart apply <spec.json|->` 读文档，画哪种形状由文档里的 `type` 决定；`-` 读标准输入，`--type` 覆盖文档自带的形状。

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

**一条是参数。** `textchart <form> [flags]` 把数据写在命令行上，不落文件，事后也不用清理：

```console
$ textchart bar --item 开发=10192 --item 测试=12841 --item 构建=697
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

同一张图，同一份字节。形式子命令不接文件，喂给它一个文件，它会报错并把你指回 `apply`：

```console
$ textchart bar demos/gonet-code-stats.json
unexpected argument "demos/gonet-code-stats.json" — files go through `textchart apply <file>`
```

脚本还要把数字写到别处去——发到 release notes、存进归档、喂给另一个工具——就用**文档**：一个文件，好几个后端都读它。数据已经在手上、跑完不留东西的脚本，就用**参数**。

每种形式有自己的数据参数，因为每种形式的形状不同：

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

参数值按**第一个 `=`** 切开：等号前是标签，可以带逗号；后面若还有几个数，再按逗号切。`--point X,Y` 是例外，两个数直接用逗号隔开，不带等号；`--levels`、`--unit`、`--max` 只收一个裸数字。

## 脚本真正会用的九个参数

| 参数 | 做什么 |
|---|---|
| `--mode block\|emoji` | 方块字形（代码块里安全）或 emoji（给表格单元格） |
| `--width N` | 画出来的区域有多宽，以格计。默认 24 格，折线图 40 格 |
| `--height N` | 折线图占几行；0 表示按数据范围自动定 |
| `--title TEXT` | 标题。折线图把它画在图下，其余形式不画标题 |
| `--max N` | 值轴的上界 |
| `--cell` | 只出条形那一段——表格里标签与数字另有列时用。恒为 16 格宽，`--width` 改不动它，只有文档自带的 `width` 字段能改 |
| `--mini` | 只出形状：没有数字列，没有图例——热力图与状态矩阵除外，它们要留着说明字形的图例 |
| `--with-source` | 图后面接上它那份 spec，数字不会丢 |
| `--no-legend` | 不要图例 |

同一个参数在两条路上未必是同一个意思。`--type` 只有 `apply` 有，形式子命令收下它只会回一句未知选项；`--max` 两条路都收，在 `apply` 上它压过文档自带的 `max` 字段。在 `apply` 上，文档自带的 `width` 字段压过 `--width`；四象限的网格大小取自文档的 `width` 与 `height` 字段（默认 15 × 9），不取自参数。

同一份数据换一种形状，`--type` 就够：

```console
$ textchart apply --type stacked demos/gonet-code-stats.json
██████████▓▓▓▓▓▓▓▓▓▓▓▓▓▒
legend: █ 开发 42.9% 10,192 · ▓ 测试 54.1% 12,841 · ▒ 构建 2.9% 697
```

## 第三步：为什么每次都是同一张图

因为画图的是二进制。它是一个 Rust 程序，没有运行时依赖，同样的输入就写出同样的字节：同样的字形，同样的列宽，同样的百分比四舍五入。隔一周跑两次，得到两个一模一样的文件，两者的 diff 就是数据的 diff。

有两样东西还能让图变样，所以要钉，而不是指望：

- **版本。** 字形集在二进制里，新版本可能画出一条略不同的条形。把版本钉住——crate 现在是 0.5.1——升级要升级得有意。
- **参数。** 宽度、模式、上界都是输入。参数从一处传出去，不要每个调用方各传各的。

让 agent「照着再画一张」，它多半会画出一张不一样的：数字可能对，形状还是会飘。二进制不飘。

本站也是这条规矩：页面上的图都在构建期由后端画出来，CI 重新渲染一遍快照，动了就失败。页面永远不会显示一张今天的后端画不出来的图。

## 第四步：数据跟图一起留档

没有数据的图是一句断言，有数据的图是一份记录。`--with-source` 把文档接在图后面，进归档的那个文件就带着产生它的那份数字：

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

文档在画之前先校验一遍，坏文件让这一步失败，而不是让一张错的图发出去：

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)
```

于是一个发版脚本就是几行，归档的东西是文档加上输出：

```bash
#!/bin/sh
set -eu
textchart validate stats/code-stats.json
textchart apply stats/code-stats.json --with-source > out/code-stats.txt
```

把 `stats/code-stats.json` 一起提交，下次就有得比：同样的口径、同样的版本、同样的参数、同样的文档结构。release notes、CI 日志和 README 读的都是这一份文档，[四个去处](/zh/docs/practice/where-charts-go/)讲的就是它们各自取哪一种形状。

## 给 agent：同一套规则，离线读

站上的规则打包成了给 agent 离线读的 skill：[skill](/skills/textchart/)。

读完它就够画图了——输出本来就是文本，agent 不装 CLI 也能画。CLI 值得存在的地方有三处：每次都要同一张图，输出不随模型漂移；数字来自流水线，CI、发版脚本、定时任务都算；文档本身是干活的单位，一份 JSON，好几个后端读它。

这一页给你的，是半年后还能拿出来比的一条流水线：口径钉住了，版本钉住了，参数钉住了，数据跟图一起存着。

## FAQ

### 要装 CLI 吗，还是让 agent 画就行？

agent 读完规则就能画，输出都是文本。CLI 值得存在的地方有三处：每次都要同一张图（输出不随模型漂移）、数字来自流水线、文档本身是干活的单位。

### 脚本该用文档还是参数？

脚本还要把数字写到别处去——发到 release notes、存进归档、喂给另一个后端——就用文档，一个文件好几个读者用。数据已经在脚本里、跑完不留东西，就用参数。

### 怎么知道两次跑的是同一套口径？

口径写在仓库里、写在数数的脚本旁边；归档里存的是数据连着图——`--with-source` 把文档接在图后面，后一次跑的结果可以跟前一次逐字段比。

### 图变了，数据没变，动的是什么？

要么是二进制升级了（字形集在里面），要么是参数变了，最常见的是宽度或模式。把版本钉住，参数从一处传出去。

### release notes 里的数字从哪来？

从 CI 日志读的那同一份文档。[四个去处](/zh/docs/practice/where-charts-go/)讲清了每个地方取哪一种形状；规则只有一条：数字由文档定，渲染器由介质定。
