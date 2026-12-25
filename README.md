# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

自建的 Agent Skill 技能包合集。每个 skill 一个独立目录，包含 `SKILL.md`、参考模板与说明，可直接放入 Claude Code / Codex 等支持 Agent Skills 的 `skills/` 目录使用。

A collection of self-built Agent Skills. Each skill lives in its own folder with `SKILL.md`, reference templates and docs.

## 为什么做这个 skill

安排长任务时，如果只靠一个会话把任务一项一项串行处理，往往要等很久才拿到结果，token 消耗也高。这个 skill 让父 Agent 先判断是否值得拆分，再把任务拆成可并行的轮次与子任务，并允许按角色指定不同模型：

- 查资料、日常执行 → 用性价比高的模型；
- 决策、检查与验收 → 只在关键节点交给更贵的顶尖模型。

这样既缩短长任务的整体耗时，也把贵模型的 token 花在刀刃上。

## 目录

| Skill | 说明 | 版本 |
|---|---|---|
| [parent-agent-orchestration](skills/parent-agent-orchestration/) | 父 Agent 分派编排：判断是否委派、按依赖与权限拆轮次、按用户指定模型分派、收五项回执并独立验收、跨会话续接与四段汇报 | v1.1.3 |

### [parent-agent-orchestration](skills/parent-agent-orchestration/) 输入 / 输出

- **输入**：任务目标与验收标准、范围边界（只读/可写、是否可碰线上）、材料位置与输出落点、各派发角色使用的模型（未指定会先问）、需要人工确认的环节。
- **输出**：是否委派的判断与技能检查结论、轮次表与子任务 brief、每个子任务的五项回执汇总与验收结论、四段式汇报（最终结论 / 已完成 / 未完成 / 待人工确认），跨会话时附续接摘要。

## 使用方式

1. 下载或克隆本仓库。
2. 把需要的 skill 目录复制到你的 Agent skills 目录，例如：
   - Claude Code 项目级：`.claude/skills/<skill-name>/`
   - Claude Code 用户级：`~/.claude/skills/<skill-name>/`
   - Codex 用户级：`~/.codex/skills/<skill-name>/`
3. 在对话中用自然语言或 `$<skill-name>` 触发（例如 `$parent-agent-orchestration`）。

## 许可

[MIT](LICENSE) © 2026 Shelldy-wz
