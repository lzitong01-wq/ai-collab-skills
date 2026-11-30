# ai-collab-skills

> 作者：勿忘心安（GitHub: [lzitong01-wq](https://github.com/lzitong01-wq)）

补齐此前只存在本机、没有收录进 GitHub 的两个自建 Agent Skill。它们已经在支付宝 SkillPay、腾讯 SkillHub、虾评上架，这个仓库是对应的**源码公开版**。

## 里面有什么

| 目录 | 技能 | 说明 |
| --- | --- | --- |
| `ai-collab-rules/` | AI 工程协作规则 | 跨项目默认工程协作基线：先校准目标再动手、决策透明、文档与实现一致、最小改动、按任务类型选择性验收 |
| `ai-engineering-suite/` | AI 工程协作套件（三合一） | 把交付闭环、18 条指挥话术、工程基线打包成一个可按语义联动的技能 |

## 为什么单独建一个仓库

其余 7 个技能分别在 [`auto-sync-push`](https://github.com/lzitong01-wq/auto-sync-push)、[`agent-prompt-kit`](https://github.com/lzitong01-wq/agent-prompt-kit)、[`chinese-ai-skills`](https://github.com/lzitong01-wq/chinese-ai-skills)、[`ngo-activity-ops-solution`](https://github.com/lzitong01-wq/ngo-activity-ops-solution)、[`mcd-best-deal`](https://github.com/lzitong01-wq/mcd-best-deal) 里。这两个此前只在本机技能目录与平台商品包里，现在补齐源码，方便溯源、反馈和复用。

## 安装

把对应目录复制到你的 Agent Skills 目录（**目录名要和 SKILL.md 里的 `name` 一致**）：

| 平台 | 路径 |
| --- | --- |
| WorkBuddy | `~/.workbuddy/skills/<name>/` |
| Claude Code | `~/.claude/skills/<name>/` |
| Codex | `~/.agents/skills/<name>/` |

```bash
git clone https://github.com/lzitong01-wq/ai-collab-skills.git
cp -r ai-collab-skills/ai-collab-rules ~/.workbuddy/skills/
```

安装后需**重开会话**，技能描述才会重新加载生效。

## 与平台商品的关系

各平台商品提供的是**整理好的即用包、中文说明与后续更新**；本仓库提供源码，内容一致但附带平台适配的 README。商品页里的使用条款只约束该商品包本身，不改变本仓库源码的 MIT 授权。

## 开源声明

本仓库采用 **MIT License**，完整条款见 [LICENSE](LICENSE)。

Copyright (c) 2026 勿忘心安 (lzitong01-wq)

- 可自由使用、复制、修改、合并、发布、分发与商用；
- 唯一条件是保留版权声明与许可声明；
- 作者不作任何担保。

请保留作者署名，勿冒称原创。

## 反馈

在仓库提 Issue，或到对应平台的商品页反馈。
