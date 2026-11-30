# AI 工程协作套件（ai-engineering-suite）

作者：勿忘心安（GitHub: lzitong01-wq）。

把三个技能打包成一套「AI 怎么干活」的规矩，按语义联动：

| 用户说的话 | 调用的子技能 | 参考文件 |
| --- | --- | --- |
| 改一下 / 修复 / 优化 / 同步 / 提交 / 推送 | 交付闭环 | `references/delivery-loop.md` |
| 是不是我想错了 / 给我几个选择 / 靠不靠谱 / 复盘一下 / 去 AI 味 | 指挥话术 | `references/command-kit.md` |
| 按规则来 / 老规矩 / 先确认再动手 / 最小改动 | 工程基线 | `references/engineering-baseline.md` |

三个子技能的独立源码分别在 [`auto-sync-push`](https://github.com/lzitong01-wq/auto-sync-push)、[`agent-prompt-kit`](https://github.com/lzitong01-wq/agent-prompt-kit) 和本仓库的 `ai-collab-rules/`；`references/` 是它们的同源副本，方便离线使用。

## 文件

- `SKILL.md` — 总纲与联动规则
- `references/` — 三个子技能全文
- 仓库根目录 `README.md` / `LICENSE` — 仓库说明与 MIT 开源声明

## 开源声明

MIT，见仓库根目录 [LICENSE](../LICENSE)。Copyright (c) 2026 勿忘心安 (lzitong01-wq)。请保留作者署名。
