# textchart.github.io

The textchart site: **data keeps its shape in plain text**.

- Live: https://textchart.github.io
- The code repository (the crate, the spec, the examples): [textchart/textchart](https://github.com/textchart/textchart)

## What lives where

This repository is the site: the pages, the chrome, the build. The character
backend, the spec and the example documents live in
[textchart/textchart](https://github.com/textchart/textchart) — the site borrows
them at build time rather than owning a copy.

```
content/docs/<lang>/<slug>.md   the pages
content/pages/<lang>/index.md   the landing page
src/layout.html, src/style.css  the chrome
src/site.json                   nav, groups, repo
scripts/build.mjs               the only producer of the pages
```

A page does not contain a chart. It asks for one by name:

```markdown
{{fig:gonet-code-stats}}        the characters, from the backend
{{fig:emoji:gonet-code-stats}}  the same, in emoji
{{fig:draw:gonet-code-stats}}   the SVG of the same document
{{fig:spec:gonet-code-stats}}   the document itself
{{fig:line:tun-latency}}        the line chart
{{capabilities}}                the whole capability list
```

The build puts the backend's real output there, so a page cannot show a chart
the backend would not draw today.

## Build

```bash
npm install
git clone --depth 1 https://github.com/textchart/textchart.git ../textchart
cargo build --release --manifest-path ../textchart/backend/Cargo.toml
TEXTCHART_DEMOS=../textchart/demos node ../textchart/scripts/render-demos.mjs
TEXTCHART_DEMOS=../textchart/demos npm run build
```

`TEXTCHART_OUT` writes the site somewhere else — CI builds into `out/` and hands
that to GitHub Pages.

## Deploy

`.github/workflows/pages.yml` builds and deploys on every push to `main`.
