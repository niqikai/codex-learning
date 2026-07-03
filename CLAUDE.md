# Codex Learning Path · Working Notes

## What this repo is

Interactive HTML learning guides for the OpenAI Codex CLI source code.
**Not** the codex source itself — that's a separate upstream repo (read-only reference).

## Where the codex source lives

`/Users/I543625/IdeaProjects/open-agent/codex/`

All `file:line` references in the HTMLs point into that tree. When adding new
content, Read source files there via absolute paths.

## Codex version reference

Notes are based on commit `129ea2aaf5` (2026-07-01). If a `file:line` no longer
matches, that's why — either update the reference to a newer commit, or
`git checkout 129ea2aaf5` on the codex side.

## Files

- `index.html` — 5-stage overview + CTAs into each deep-dive
- `shared.css` — scaffolding styles used by `stage-N.html` (see below)
- `stage-0.html` — 阶段 0 · 先跑起来 (安装 / 观测 / 子命令 / 隔离)
- `stage-1.html` — 阶段 1 · Agent 骨架 (架构图 + 时序图 + 类型速查 + 5 SVG + 实验)
- Stage 2/3/4/5 will be added as `stage-N.html`

## CSS split

`shared.css` holds every scaffolding style that's reused across stages:
theme tokens (米白 / 松绿 vars), topbar, layout, sidebar, hero, section,
code / path / terminal / rust-block, diagrams (`.diagram-*` + SVG classes),
flow / turn-split / sticky-diagram, callouts, tabs, iso-details, tables,
checklist, cmd-grid, toast, to-top, footer.

Each `stage-N.html` links it in `<head>`:

```html
<link rel="stylesheet" href="shared.css">
```

**Rule:** put anything scaffolding-shaped in `shared.css`. Only put a CSS
rule inline in a page's `<style>` block when it's genuinely unique to that
page. `index.html` still keeps its own inline `<style>` for its
distinctive terminal-hero layout — refactor if it grows.

## Naming & style conventions

- Files: `stage-N.html`, kebab-case
- Content: 中文 for prose, English for code identifiers
- Two themes (米白 / 松绿) via CSS variables; toggle stored in `localStorage`
- Shared UI patterns across all HTMLs — reuse scaffolding from `stage-1.html`:
  - `.section` with `id` + `data-stage` (drives sidebar scrollspy)
  - `.diagram-wrap` for SVGs (theme-aware via CSS vars)
  - `.iso-details` for `<details>` folds (progressive disclosure)
  - `.checklist` for exit-criteria (localStorage under `codex-stageN-check`)
  - `.seq-step` / `.flow-step` bidirectional linking pattern (see stage-1 §1)
  - `.turn-split` grid for sticky-left + scroll-right layouts

## Diagram convention · 编号 + 标题 + 描述

Every diagram (SVG inside `.diagram-wrap`) MUST have a `.diagram-title` bar
above the SVG, in the form:

```html
<div class="diagram-wrap">
  <div class="diagram-title">
    <span class="num">图 X.Y</span>标题<span class="desc">— 一句话描述</span>
  </div>
  <svg class="diag-svg" ...>...</svg>
  <div class="diagram-caption">...（可选,补充解读）</div>
</div>
```

- **X** = section-badge number (章节序号, 1..N within the page)
- **Y** = order of the diagram inside that section (从 1 开始)
- **标题**: 4–8 字, 说清楚"这张图讲什么"(bold, 主色)
- **描述**: 一句话点出关键结构 / 步骤数 / 对比维度 (muted, 跟在破折号后)
- Reuse the existing `.diagram-title` CSS in `stage-1.html` — don't restyle
- The optional `.diagram-caption` below the SVG is for a longer takeaway
  (italic, muted), separate from the title bar. Not every diagram needs one.

## User's local setup

- Has `codex-dev` alias for source-built codex (see `stage-0.html` Tab C)
  → `alias codex-dev='cargo run -q --release --manifest-path ~/IdeaProjects/open-agent/codex/codex-rs/Cargo.toml --bin codex --'`
- Production `codex` binary + `codex-dev` share `~/.codex/` (single account)
- HTMLs are fully self-contained — no external CDN/assets, all `file://` friendly

## When starting a new stage

1. Kick off a Workflow with parallel readers over the stage's target files
   (see stage-1 for the pattern: 4 agents × ~800 words each with `file:line`)
2. Match the visual scaffold from an existing stage
3. Add a CTA in `index.html`'s stage card linking to the new page
4. Update this file's "Files" section
