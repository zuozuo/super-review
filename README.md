# Multiple Review

基于 Claude Code subagent 并发能力的多模型并行代码审查工具。

## 概述

本项目包含 `super-review` Claude Code skill，可以同时启动多个 reviewer 进行代码审查：

- Claude Code (opus/sonnet/haiku)
- OpenAI Codex
- Google Gemini CLI

## 安装

1. 将 skill 复制到 Claude Code skills 目录：

```bash
cp -r ~/.claude/skills/super-review ~/.claude/skills/
```

2. 复制示例配置到项目：

```bash
cp .reviews/config.yaml.example .reviews/config.yaml
```

3. 根据需要修改 `.reviews/config.yaml`

## 使用

触发词：
- `super-review`
- `超级审查`
- `并行审查`
- `全面 review`

示例：
- `super-review src/main.py` - 审查指定文件
- `超级审查最近三个 commit` - 审查 commits
- `并行审查` - 智能推断审查内容

## 配置

详见 `.reviews/config.yaml.example`

## 输出

结果保存在 `.reviews/<content>_<timestamp>/` 目录：
- `review_*.md` - 各 reviewer 的审查结果
- `summary.md` - 汇总报告
- `meta.json` - 元数据和评分

## 文档

- [设计文档](docs/plans/2025-12-28-super-review-design.md)
- [实现计划](docs/plans/2025-12-28-super-review-impl.md)
