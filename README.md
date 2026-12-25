# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

自建的 Agent Skill 技能包合集。每个 skill 一个独立目录，包含 `SKILL.md`、参考模板与说明，可直接放入 Claude Code / Codex 等支持 Agent Skills 的 `skills/` 目录使用。

A collection of self-built Agent Skills. Each skill lives in its own folder with `SKILL.md`, reference templates and docs.

## 目录

| Skill | 说明 | 版本 |
|---|---|---|
| [parent-agent-orchestration](skills/parent-agent-orchestration/) | 父 Agent 分派编排：判断是否委派、按依赖与权限拆轮次、按用户指定模型分派、收五项回执并独立验收、跨会话续接与四段汇报 | v1.1.3 |

## 使用方式

1. 下载或克隆本仓库。
2. 把需要的 skill 目录复制到你的 Agent skills 目录，例如：
   - 项目级：`.claude/skills/<skill-name>/`
   - 用户级：`~/.claude/skills/<skill-name>/`
3. 在对话中用自然语言或 `$<skill-name>` 触发（例如 `$parent-agent-orchestration`）。

## 许可

[MIT](LICENSE) © 2026 Shelldy-wz
