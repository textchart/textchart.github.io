---
title: "一份 JSON，画成字符，也画成 SVG"
nav: "一份 JSON，字符或 SVG"
desc: "spec 只有一份：字符后端和 draw 读的是同一个 JSON。十四种形式里四种能变成 draw 链接，九种不能；`?d=` 里放的就是数据本身。"
group: limits
order: 2
---

一份 JSON，两个后端各画一种：字符后端画成等宽字符，draw 画成 SVG。文档是数据，渲染器才是选择。

「用字符还是用 SVG」不必二选一。终端里用字符，release notes 里用 SVG，两边的数字一致，因为读的是同一份文档。

## 一份文档长什么样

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

三个键是骨架：`spec` 是版本，可选，出现时必须是 `textchart/v1`；`type` 是形状，必填；`title` 是说明，可选，画标题的后端会用它。

其余字段都可选，缺省值就是下面这些：

| 字段 | 默认 | 含义 |
|---|---|---|
| `max` | 最大的那个值 | 值轴的上界 |
| `unit` | 接近 `max / 8` 的整数 | 一个象形图字形值多少 |
| `height` | — | 四象限网格的行数（折线图的行数由 `--height` 给） |
| `levels` | 4 | 热力图有几级色阶，最多 4 |
| `width` | 24 | 画出来的区域有多宽，单位是格 |
| `mode` | `block` | `block`（代码块里安全）或 `emoji`（表格单元格里用） |
| `legend` | `true` | 要不要出图例 |

文档先校验，再画：

```console
$ textchart validate demos/gonet-code-stats.json
ok: demos/gonet-code-stats.json is a valid textchart/v1 (bar)
```

## 两个后端，各画一种

字符那一端，把文档交给 `apply`：

```console
$ textchart apply demos/gonet-code-stats.json
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
```

{{fig:gonet-code-stats}}

SVG 那一端，把同一份文档放进 `?d=`：

```text
https://x-cmd.com/draw?type=bar&d=<URL 编码后的 JSON>
```

{{fig:draw:gonet-code-stats}}

> 数据：{{datalink:gonet-code-stats}}

两边的数字都来自那份 JSON，没有第二遍计算。

## 四种能转的

十四种形式里，只有四种在 draw 那边有对应的图种。其中两种会变形：

| textchart | 形状 | draw | 说明 |
|---|---|---|---|
| `bar` | 横向条形，一行一个条目 | `bar` | 一样——值和占比跟着条形走 |
| `stacked` | 一根条按份额切开 | `pie` | draw 那边是饼图，形状变了；图例点名每一段，带绝对值 |
| `sparkline` | 一行一条序列，`▁▂▃▄▅▆▇█` | `line` | draw 的折线要 x 轴标签，spec 里没有就补序号 |
| `dot` | 散点 | `scatter` | 一样——离散的点，什么都不连 |

折线 `line` 与 `sparkline` 同族，落到 draw 也是折线，只是同样要补 x 轴标签。不补，draw 回一句：

```text
"labels" must be a non-empty array of x-axis labels
```

`stacked` 到 draw 那边会从「一根条」变成「一张饼」——形状变了，读图的人得到的信息没变，但习惯变了。发布出去的图，如果原来是一根条，就别换成饼。

## 九种不能的

`heatmap` `pictogram` `matrix` `gantt` `bullet` `diverging` `funnel` `boxplot` `quadrant`——draw 没有对应的图种。

每一种都是 draw 那边画不出来的形状：

| textchart | 形状 | 规矩 |
|---|---|---|
| `heatmap` | 二维分布 | 一行一线，不是每格一列 |
| `pictogram` | 计数 | 图例说一个字形值多少 |
| `matrix` | 特性 × 平台 | `✓` / `▲` / `✗`，图例必须带 |
| `gantt` | 排期 | 刻度表头；没有确定日期的条目跳过，不画 |
| `bullet` | 一个值对着一个目标 | 目标是条里的一个标记 |
| `diverging` | 有正负的变化 | 零线在中间 |
| `funnel` | 一串阶段 | 每一级是第一级的份额 |
| `boxplot` | 一个量的分布 | min、四分位、中位数、max |
| `quadrant` | 两个量定一个位置 | 带 x / y 和可选的 value |

这九种里，字符是它们唯一的出路。字符后端存在，就是因为 draw 画不出它们。

## `?d=` 就是数据

draw 的链接里，`d=` 后面放的就是数据本身，不是数据的引用、不是数据的编号。链接因此是**可逆**的：谁拿到链接，谁就拿到数据，还能重新渲染、重新缩放，或者直接从链接里读出数字。

三种用法：

```text
https://x-cmd.com/draw?type=bar&d=<URL 编码后的 JSON>      # SVG
https://x-cmd.com/draw?type=bar&format=png&d=<JSON>        # 位图
https://x-cmd.com/draw?type=bar&scale=2&d=<JSON>          # 放大 1–3 倍
```

explore 页在 `/draw/explore?` 后接同一组参数，右边改一格立刻重画。

**托管的 URL 就是公开的 URL**。数据放进链接就是放进互联网，这是[规则页第 10 条](/zh/docs/rules/traps/)。敏感的数据本地渲染，别发链接。

## 谁也不拥有谁

draw 的 `?d=` 载荷和 textchart 的 spec 有重叠，谁也不包含谁：draw 画那些必须有画布的形状，textchart 画 draw 没有图种的形状。关系是 **profile 与扩展，不是归属**：

```
draw 的 ?d= 载荷  ──►  textchart 画它能画的那部分  ──►  字符
        │
        └──────────►  draw 画它  ──►  SVG
```

所以每个后端都按自己的图种拒绝不认识的东西，而且按名字拒绝，不猜：

```console
$ textchart apply /tmp/spec.json
unknown type "nope" — this backend draws: bar, stacked, sparkline, dot, heatmap, pictogram, matrix, gantt, bullet, diverging, funnel, boxplot, line, quadrant
```

不认识 spec 版本、热力图的级数超过字形集，也一样直接报错：

```text
heatmap levels must be 1..=4 — the glyph set has four shades, and two levels sharing a glyph is a lie
```

宁可报错，也不猜。猜错一张图，读者拿到的是假数据。

## 一条命令，两个出口

```console
$ textchart apply demos/gonet-code-stats.json --with-source
开发 ███████████████████░░░░░     10,192   42.9%
测试 ████████████████████████     12,841   54.1%
构建 █░░░░░░░░░░░░░░░░░░░░░░░        697    2.9%
data: {"spec":"textchart/v1","type":"bar","title":"gonet 代码统计 —— v0.6.0","data":[{"label":"开发","value":10192.0},{"label":"测试","value":12841.0},{"label":"构建","value":697.0}]}
```

`--with-source` 把原文档接在图后面，数字不会丢。同一份文档，交给 draw 就是上面那条链接——`d=` 参数就是这份 JSON。

## 记住这一句

JSON 只写一遍。没有渲染器的地方出字符，有渲染器的地方出 SVG。

## 常见问题

### 一份文档能同时喂给两个后端吗？

能。字符后端读它能画的形状，draw 读它能画的形状，谁不认得谁就按名字拒绝。同一份数据，两个出口，数字不会打架。

### 为什么 `stacked` 到 draw 那边变成饼图？

draw 没有堆叠条这种形状，最接近的是饼图。这是一次翻译，不是同一张图——所以转换表里只有四种能转，`stacked` 还得注明「形状变了」。发布出去的图如果原本是一根条，就别在 SVG 那一端换成饼，读者会多读一步。

### 我能把敏感数据放进 `?d=` 吗？

不能。`d=` 就是数据本身，链接托管在 x-cmd.com 上，谁拿到链接谁就拿到数据。敏感的数据在本地渲染。

### draw 的折线为什么总要我补 x 轴标签？

因为 draw 的折线要标出每一列是什么，而 spec 里的 sparkline 只有一串值。补上序号，或者在文档里写 `labels`——不补，draw 直接拒收，不会猜。

### 十四种形式以后会变多吗？

会，多半往扩展那半长：draw 没有图种、字符画得出来的那几种。共享的那四种是子集，不抢权威——这也是两边都敢自己往前长的原因。
