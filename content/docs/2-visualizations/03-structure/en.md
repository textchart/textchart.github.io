---
title: "Draw architecture and dependencies with plain characters"
nav: "Architecture and dependency diagrams"
desc: "ASCII structure diagrams for GitHub — a character reference, a directory tree, a verb × module reachability matrix and a dependency box diagram, with the width rules and the split with mermaid."
group: how
order: 3
---

<!--
Third article: ASCII structure diagrams (architecture / trees / matrices).
First is characters for data (textchart), second is emoji (emojichart).
-->

A data chart answers "how much": a shape plus the numbers behind it, and every value has to travel with the shape. A structure chart answers "**who connects to whom**": it needs only shape and hierarchy. The two do not share a character set.

The difference is also in who draws them. A data chart is drawn by the backend — the site build re-runs it and CI compares the snapshot, so it cannot drift from the numbers. A structure diagram is text: hand-written, pasted into a README, an issue, a release note or a commit message, and it renders wherever a monospace font does.

## A character reference

| for | characters | notes |
|---|---|---|
| boxes | `┌ ─ ┐ │ └ ┘` | light; `━ ┃ ┏ ┓ ┗ ┛` heavy; `╭ ╮ ╰ ╯` rounded |
| splits | `├ ┤ ┬ ┴ ┼` | dividers inside a box or a table |
| trees | `├─ └─ │` | directory trees, call chains |
| arrows | `→ ← ↔ ─▶ ▸ ▶` | dependency direction; `⇢` for a dashed one |
| blocks | `█ ▓ ▒ ░ ▌ ▐` | area — that is a data chart's business |
| states | `✓ ▲ ✗` | the ok / warn / no set: `✓ ok · ▲ warn · ✗ no` |
| levels | `● ○ ·` | main / key / shared in a reachability matrix |

**Width**: every box-drawing character is **one cell wide** (like a Latin letter), so it lines up. Chinese characters are **two cells wide** — a box holding Chinese needs its width counted. The backend measures display width rather than character count, for the charts it draws ([the width rules](/docs/rules/width-and-glyphs/)).

## Three kinds of structure, three ways to draw them

### One, a tree: hierarchy

Directory trees, call chains, "who contains whom". The easiest to get right, because a hierarchy already is a tree's shape:

```text
ai/
├── AGENTS.md            # the collaboration charter
├── README.md            # the architecture, for humans
├── story/               # events and working facts
│   ├── INDEX.md
│   └── 2026/ 12/ 25/    # year / month / day / HH-MM-SS-slug
├── wiki/                # knowledge distilled from them
└── skills/              # the skill library
    ├── index.tsv        # the skill register
    └── textchart/       # charts in plain text
```

**How**: indent two spaces per level, `└─` for the last entry and `├─` for the rest; put the comment after two spaces.

**The trap**: indent with spaces, not tabs (a tab's width depends on the editor); **past four levels a tree stops being readable** — switch to a table.

### Two, a matrix: who touches what

For "what does this project do, and what does each action actually touch". This is the real structure of **spinip** — a Zig tool that pins edge IPs — computed from the verb branches in `src/main.zig`: **8 verbs × 9 modules**.

```text
verb     cache  cidr  prober  doh  sites  atomic  sudo  flush  service
──────────────────────────────────────────────────────────────────────
info     ●      ○
check    ·      ○     ●       ○
test     ·      ·     ●       ○    ○
apply    ·      ·     ·       ·           ●       ○     ○
host     ·                                ●
clean    ·                                ●       ○     ○
site                               ●
service                                                        ●
```

`●` main, `○` key, `·` shared; an empty cell means the verb cannot reach that module at all. **A symbol in the cell beats a tick and a cross** — "it touches it" is not a conclusion; "what it does when it touches it" is.

**What this matrix proves**:

- **`info` cannot reach `doh` / `prober` / `atomic`** — "a bare command probes nothing and never asks for sudo" is not a matter of discipline, it is **structurally out of reach**.
- **`check` and `apply` share a branch**: `check` returns on the `untouched` path; only `apply` calls `atomic.writeHosts` (→ `sudo.run`).
- **`atomic` is the only module that touches the hosts file, and `sudo` sits on its write path**: `apply` writes the pins and `clean` removes them — one sudo each, when the file is root-owned — while `host` only reads the pin list.

**The words in the table, the shape in the diagram** — what each cell actually does is a row of prose; the diagram keeps the shape:

| verb | main module | key coupling | shared reach |
|---|---|---|---|
| `info` | `cache.zig` reads the cache | `cidr.zig` expands preset names | — |
| `check` | `prober.zig` probes and ranks | `cidr.zig` preset table, `doh.zig` dns baseline | `cache.zig` |
| `test` | `prober.zig` measures one domain | `doh.zig` resolves the domain, `sites.zig` fills the probe path | `cidr.zig`, `cache.zig` |
| `apply` | `atomic.zig` writes hosts | `sudo.zig` elevates, once, `flush.zig` flushes the resolver cache | `prober.zig`, `doh.zig`, `cidr.zig`, `cache.zig` |
| `host` | `atomic.zig` reads the pin list | — | `cache.zig` |
| `clean` | `atomic.zig` removes the marked block | `flush.zig` flushes the resolver cache, `sudo.zig` elevates when the hosts file is root-owned | `cache.zig` |
| `site` | `sites.zig` prints the site library | — | — |
| `service` | `service.zig` schedules the service | — | — |

Eight verbs and nine modules: the empty cells carry as much information as the full ones, because each empty cell is a promise the code already keeps.

**A matrix is where ASCII is strongest**: it is a table, so it lines up by itself and it diffs by itself.

**The trap**: keep the column names short; rows are verbs, columns are modules — the other way round the reader cannot follow.

The method and more examples: [code-structure-matrix](https://github.com/edwinjhlee/ai/blob/main/skills/code-structure-matrix/SKILL.md).

### Three, boxes: subsystems and dependencies

```text
┌─────────┐        ┌─────────┐        ┌─────────┐
│ client  │───────▶│ worker  │───────▶│ origin  │
└─────────┘        └─────────┘        └─────────┘
      ▲                  │
      └──────────────────┘
        SVG returns
```

**How**:

- each box is as wide as its **longest word** — count Chinese as two;
- leave **at least two cells** between boxes so the arrow fits;
- write the relationship **above or below** the arrow, never inside it;
- give a return path its own line; do not let two arrows share one.

**The trap**: **box-drawing characters can be missing from older fonts** (tofu boxes). A monospace font (SF Mono, Menlo, Consolas) avoids it.

## Putting it on GitHub

````markdown
```text
┌─────────┐        ┌─────────┐
│ client  │───────▶│ worker  │
└─────────┘        └─────────┘
```
````

- Use ` ```text `, not ` ``` ` — the latter may apply syntax highlighting and paint the box lines in colours.
- **Keep the diagram under 80 columns.** GitHub sets no column limit of its own: a code block wider than the viewport scrolls sideways, and a phone is narrower still. 80 columns is this project's convention — it also fits a terminal and a diff view without scrolling.
- **No emoji** in trees, matrices or boxes — emoji width is not fixed: the same glyph can take one cell in one terminal and two in another, so a frame whose right edge depends on it breaks. Emoji only where there is no frame.

## How it splits work with mermaid

| | ASCII | mermaid |
|---|---|---|
| on GitHub | you see it directly | GitHub renders it (nowhere else does) |
| needs a renderer | no | yes |
| editable | any time — it is text | edit the source |
| interactive | no | possible (not on GitHub) |
| good for | hierarchy, matrices, simple dependencies | state machines, sequences, complex topology |

**In one line**: simple structure in ASCII (it shows up everywhere), complex structure in mermaid (prettier on GitHub). **Do not switch ASCII to mermaid to look more professional** — you lose the copy anywhere else.

## When not to use ASCII

- **More than a dozen nodes** — the canvas cannot hold it and the reader cannot finish it. Reduce: split by subsystem (see [code-structure-matrix](https://github.com/edwinjhlee/ai/blob/main/skills/code-structure-matrix/SKILL.md)).
- **When you need meaning beyond direction** (sequence, state transitions, lifecycle) — use mermaid or SVG.
- **When the diagram carries numbers** — that is [the data charts](/docs/visualizations/all-forms/), not this.

## The tool (not built yet)

The character backend that draws the data charts is **one Rust binary with no runtime dependencies** — version 0.5.1, published on crates.io, as a NuGet tool package and as a GitHub release. It draws the **fourteen data forms**: `bar`, `stacked`, `sparkline`, `line`, `dot`, `heatmap`, `pictogram`, `matrix`, `gantt`, `bullet`, `diverging`, `funnel`, `boxplot`, `quadrant`. The figures on the data-chart pages are that backend's own output, re-rendered at build time and compared against a snapshot in CI.

Its `matrix` form is a **state grid** — `✓ ok`, `▲ warn`, `✗ no` — not a reachability matrix of modules; the matrix above is a different thing.

draw's structure spec (`n=` nodes, `e=` edges, `b=` boundaries) draws architecture (`archmap`), sequence, ER and class diagrams — but it draws SVG.

**Rendering a structure spec into characters is not built yet.** Until it is, every structure diagram on this page is hand-written ASCII, while the charts on the other pages are generated.

## The one line to remember

**Simple structure in characters, complex structure in mermaid.** The value of an ASCII diagram is not that it looks good — it is that it shows up everywhere: a README, an issue, a commit message, a terminal.

## Frequently asked

### Box-drawing characters or ASCII art like `+-----+`?

Box-drawing characters. `─` and `│` are one cell wide and join cleanly, so the frame closes; `+` and `-` are typography pretending to be a frame, and every joint has to be counted by hand. Keep `+` for prose, use `┌┐└┘` for structure.

### Why no emoji inside a diagram?

Because emoji width is not fixed: the same glyph can take one cell in one terminal and two in another. A frame whose right edge depends on a glyph's width breaks in the second font. Emoji belong in table cells, where the table does the aligning.

### ASCII or mermaid?

Simple structure in ASCII — hierarchies, matrices, a couple of dependencies — because it shows up everywhere, including in a terminal and a commit message. Mermaid for state machines, sequences and anything with real topology, because GitHub renders it. Do not switch a readable ASCII diagram to mermaid only to look more polished: you lose the copy anywhere else.

### How wide should a diagram be?

Under 80 columns. GitHub sets no limit, but a wide code block scrolls sideways and a phone is narrower still. 80 columns also fits a terminal and a diff view without scrolling.

### Why is the matrix a diagram at all — why not just a table?

Both, in that order: the table gives the precision (a reader will quote a specific row), the diagram gives the shape (where the coupling clusters). The table is the words; the diagram is the shape. And the empty cells in the diagram are the point — they show what a verb cannot reach.
