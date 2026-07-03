# Codex Learning Path

一份自己整理的 **OpenAI Codex CLI** 源码学习笔记 · 交互式 HTML 手册。

## 快速开始

```bash
open index.html      # macOS
xdg-open index.html  # Linux
```

或推到 GitHub 开启 Pages,直接用浏览器访问。

## 目录

| 文件 | 内容 |
| --- | --- |
| `index.html` | 总路径 · 5 个阶段概览 · 每阶段带 CTA 跳到深入手册 |
| `stage-0.html` | 阶段 0 · 先跑起来 —— 安装 / 观测工具 / 子命令地图 / 与生产版隔离 |
| `stage-1.html` | 阶段 1 · Agent 骨架 —— 架构图 + 时序图 + 类型速查 + 5 张 SVG + 亲手实验 |

后续阶段(2 · 工具系统,3 · 沙箱与安全,4 · 多 agent,5 · 前端 & 传输)会陆续补齐。

## 引用的 Codex 版本

学习笔记里所有 `file:line` 引用都基于以下 commit:

- **Codex commit**:[`129ea2aaf5`](https://github.com/openai/codex/commit/129ea2aaf5fb426d8ba683ee53f290742f41dd31)
- **日期**:2026-07-01

如果你在最新的 codex 里对不上行号,先 `git checkout 129ea2aaf5` 再看。之后阶段更新时会同步刷新这个 SHA。

## 交互特色

- 米白 / 松绿两套护眼主题(右上角切换,localStorage 记忆)
- 粘性侧栏 TOC + scrollspy 高亮当前章节
- 顶部进度条 · checklist 完成状态保存在浏览器本地
- 点击任何 `file:line` 一键复制
- 代码块 hover 出现复制按钮,自动去掉 `$` 前缀和注释
- 阶段 1 的时序图 ↔ 流程卡片双向联动,左右布局同时可见

## License

学习内容(HTML / markdown)采用 MIT。引用的 Codex 源码归 OpenAI 所有,请参阅 [openai/codex](https://github.com/openai/codex) 的许可条款。
