---
title: "textchart 能做的全部"
desc: "十四种形式、七个参数、四条输出约定、后端拒绝什么——一页看完，每一种都附真实输出。"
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

一个二进制，不带运行时依赖。

## 两种调用方式

**一份文档** —— 由文档里的 `type` 决定画哪种形状：

```console
$ textchart apply demos/gonet-code-stats.json
$ textchart apply --type bar demos/gonet-code-stats.json   # 换一种形状
```

**只用参数** —— 数据直接写在命令行上，不用文件。这是脚本走的路：不必先落一个临时文档，也不用收拾它。

```console
$ textchart bar --item dev=10192 --item test=12841
```

每种形式的参数都不同，因为每种形式的形状都不同：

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

**而且你根本不必用 CLI**：读完这些规矩的 agent 自己就能画。CLI 是给「每次都要同一张图」、以及「数字来自流水线」这两种情况的。

## 十四种形式

每一段都是这个二进制自己画的输出，命令与输出一一对应。

{{capabilities}}

## 参数

| 参数 | 做什么 |
|---|---|
| `--mode block\|emoji` | 方块字符（代码块里安全）或 emoji（给表格单元格） |
| `--width N` | 画出来的区域有多宽（格） |
| `--height N` | 折线图几行；四象限的网格几行 |
| `--cell` | 只出条形那一段——表格里标签与数字另有列时用 |
| `--mini` | 只出形状：没有数字列，没有图例 |
| `--with-source` | 图连着它的数据原文一起输出 |
| `--no-legend` | 不要图例 |
| `--title TEXT` | 标题 |
| `--max N` | 值轴的上界 |

```console
$ textchart apply --mode emoji   demos/gonet-code-stats.json  # emoji 字形
$ textchart apply --cell        demos/gonet-code-stats.json  # 只出条形
$ textchart apply --mini        demos/gonet-code-stats.json  # 只出形状
$ textchart apply --with-source demos/gonet-code-stats.json  # 图 + 数据
$ textchart line --series "tun=4.1,4.6,5.0,4.2" --width 60 --height 10
$ textchart validate demos/gonet-code-stats.json
$ textchart kinds
```

## 输出的约定

1. **数字一定跟着图走。** 条形没有刻度，所以精确值跟在旁边；sparkline 只有形状，所以末值与区间跟在旁边。
2. **颜色永远不是唯一的编码。** 每套字形都带图例；状态那一类还带符号。
3. **离散数据不连线。** 点图就是点——中间画条线，是在替数据说一句它没说的话。
4. **再小的份额也占一格。** 非零的值至少给一格，不然读者会以为那是 0。

## 后端拒绝什么

| 它说 | 为什么 |
|---|---|
| `unknown type "heatmap"` | 画不了就报名字，并把能画的列出来 |
| `the document has no "type"` | 说清形状，或者用 subcmd 给 |
| `heatmap levels must be 1..=4` | 两个级共用一个字形，图例就在骗人 |
| `quadrant needs "items"` | 报出它要哪个字段 |

甘特里**没有确定日期**的条目根本不画——输出里会说明跳过了几条。

## spec

`textchart/v1` 是一份 JSON，好几个后端读它：这里读出字符，draw 读出 SVG（`?d=`），mermaid 读出源码。数据那半是 draw 载荷的受限 profile，扩展那半补上 draw 没有的形状。

- 完整规格：[`spec/README.md`](https://github.com/textchart/textchart/blob/main/spec/README.md)
- 样例文档：[`demos/`](https://github.com/textchart/textchart/tree/main/demos)

## 收一句

**能力清单在这里，规矩在[下一篇](/zh/docs/rules/)，用法在[实战](/zh/docs/practice/)，边界在[最后一章](/zh/docs/limits/)。**
