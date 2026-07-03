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
- `stage-0.html` — 阶段 0 · 先跑起来 (安装 / 观测 / 子命令 / 隔离)
- `stage-1.html` — 阶段 1 · Agent 骨架 (架构图 + 时序图 + 类型速查 + 5 SVG + 实验)
- Stage 2/3/4/5 will be added as `stage-N.html`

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
