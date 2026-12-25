# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

自建的 Agent Skill 技能包合集。每个 skill 一个独立目录，包含 `SKILL.md`、参考模板与说明，可直接放入 Claude Code / Codex 等支持 Agent Skills 的 `skills/` 目录使用。

A collection of self-built Agent Skills. Each skill lives in its own folder with `SKILL.md`, reference templates and docs.

## 为什么做这个 skill

安排长任务时，如果只靠一个会话把任务一项一项串行处理，往往要等很久才能拿到结果，token 消耗也不低。这个 skill 主要解决两件事：

- **能并行就不串行**：父 Agent 先判断是否值得拆分，把互不依赖的子任务并行派发，缩短长任务的总耗时；一两步就能做完的任务仍由当前会话直接处理，不为了走流程硬拆。
- **按角色分配模型**：资料检索和日常执行交给性价比高的模型；决策、验收检查这些关键节点再交给更贵的顶尖模型，把预算花在刀刃上。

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
