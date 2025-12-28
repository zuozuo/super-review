# Super Review 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 创建一个 Claude Code skill，利用 subagent 并发能力实现多模型并行代码审查。

**Architecture:** Skill 文件定义审查流程，主 agent 负责内容确定、配置读取、subagent 调度和结果汇总。subagent 通过 Bash 调用各 CLI 工具执行审查。

**Tech Stack:** Claude Code Skill (Markdown)、YAML 配置、Bash CLI

---

## Task 1: 创建 Skill 目录结构

**Files:**
- Create: `~/.claude/skills/super-review/SKILL.md`
- Create: `~/.claude/skills/super-review/prompts/` (目录)

**Step 1: 创建 skill 目录**

```bash
mkdir -p ~/.claude/skills/super-review/prompts
```

**Step 2: 验证目录创建成功**

Run: `ls -la ~/.claude/skills/super-review/`
Expected: 显示 prompts 目录

**Step 3: Commit**

```bash
# 本任务无需 commit，只是创建空目录
```

---

## Task 2: 复制预置 Prompt 模板

**Files:**
- Copy from: `/Users/yonghuizuo/workspace/revv/src/revv/prompts/*.md`
- Copy to: `~/.claude/skills/super-review/prompts/`

**Step 1: 复制所有 prompt 模板**

```bash
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/generic.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/backend-code.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/frontend-code.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/prd.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/beginner-tutorial.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/expert-tutorial-review.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/code-vs-prd.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/code-vs-design.md ~/.claude/skills/super-review/prompts/
cp /Users/yonghuizuo/workspace/revv/src/revv/prompts/ui-compliance.md ~/.claude/skills/super-review/prompts/
```

**Step 2: 验证复制成功**

Run: `ls ~/.claude/skills/super-review/prompts/`
Expected: 显示 9 个 .md 文件

**Step 3: Commit**

```bash
# 本任务无需 commit，模板文件在 skill 目录
```

---

## Task 3: 创建 SKILL.md 主文件 - 元数据和概述

**Files:**
- Create: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 创建 SKILL.md 文件头部**

```markdown
---
name: super-review
description: 超级审查技能（super-review, 并行审查, 全面 review）。利用 Claude Code subagent 并发能力，同时启动多个 reviewer（Claude Code 不同模型、Codex、Gemini CLI）进行并行代码审查。触发词：super-review, 超级审查, 并行审查, 全面 review
---

# Super Review

使用 Claude Code 原生 subagent 并发能力进行多模型并行审查。

## 核心能力

- 并发启动多个 reviewer（Claude Code opus/sonnet/haiku、Codex、Gemini CLI）
- 智能选择 prompt 模板
- 结果去重、分级、汇总
- 只关注 P0/P1 问题
```

**Step 2: 验证文件创建**

Run: `head -20 ~/.claude/skills/super-review/SKILL.md`
Expected: 显示元数据和概述

---

## Task 4: 添加执行流程 - 确定审查内容

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加内容确定流程**

在 SKILL.md 末尾追加：

```markdown

## 执行流程

### 1. 确定审查内容

**优先级：**
1. 用户明确指定（文件/目录/commit/commit 范围）
2. 智能推断：
   - 检查 staged changes：`git diff --cached --name-only`
   - 检查最近 commit：`git log -1 --format=%H`
   - 如都无，询问用户

**推断逻辑：**
```bash
# 检查 staged changes
staged=$(git diff --cached --name-only)
if [ -n "$staged" ]; then
    echo "发现 staged changes，建议审查这些变更"
fi

# 检查最近 commit
last_commit=$(git log -1 --format=%H 2>/dev/null)
if [ -n "$last_commit" ]; then
    echo "发现最近 commit: $last_commit"
fi
```

**推断后必须向用户确认：**
- "检测到有 staged changes，是否审查这些变更？"
- "检测到最近的 commit [hash]，是否审查该 commit？"
```

**Step 2: 验证追加成功**

Run: `grep -A 5 "确定审查内容" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示审查内容确定流程

---

## Task 5: 添加执行流程 - 收集背景信息

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加背景信息收集流程**

在 SKILL.md 末尾追加：

```markdown

### 2. 收集背景信息

从以下来源提取业务背景：
- 用户在 prompt 中的描述
- commit messages（如审查 commit）
- PR 描述（如有）
- 相关文档（CLAUDE.md、README.md、docs/ 目录）

**整理为结构化背景：**
- **purpose**：这次修改要实现什么目标
- **scope**：修改范围概述
- **requirements**：具体需求或约束
- **related_docs**：相关文档路径列表

**获取 commit message 示例：**
```bash
# 单个 commit
git log -1 --format=%B <commit-id>

# 多个 commit
git log --format="- %s" HEAD~3..HEAD
```

**注意**：背景信息是业务层面的（做什么、为什么），不是技术层面的（用什么语言、框架），技术信息 reviewer 自己从代码中获取。
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "收集背景信息" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示背景信息收集流程

---

## Task 6: 添加执行流程 - 读取配置

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加配置读取流程**

在 SKILL.md 末尾追加：

```markdown

### 3. 读取配置

从 `.reviews/config.yaml` 读取配置。如不存在，使用默认配置。

**配置文件格式：**
```yaml
output_dir: .reviews
default_timeout: 180

reviewers:
  claude-opus:
    enabled: true
    command: "claude --model opus --print '{{prompt}}' '{{content}}'"
    timeout: 300

  claude-sonnet:
    enabled: true
    command: "claude --model sonnet --print '{{prompt}}' '{{content}}'"

  codex:
    enabled: true
    command: "codex --quiet '{{prompt}}' '{{content}}'"

  gemini:
    enabled: true
    command: "gemini '{{prompt}}' '{{content}}'"

prompts:
  my-custom:
    path: .reviews/prompts/my-custom.md
```

**默认配置（当 config.yaml 不存在时）：**
- claude-opus: enabled, timeout 300s
- claude-sonnet: enabled, timeout 180s
- codex: enabled, timeout 180s
- gemini: enabled, timeout 180s
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "读取配置" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示配置读取流程

---

## Task 7: 添加执行流程 - 选择 Prompt 模板

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加模板选择流程**

在 SKILL.md 末尾追加：

```markdown

### 4. 选择 Prompt 模板

根据审查内容类型智能选择预置模板。

**模板选择规则：**

| 内容类型 | 模板文件 | 判断依据 |
|---------|---------|---------|
| 后端代码 | backend-code.md | .py, .go, .java, .rs, .rb, .php |
| 前端代码 | frontend-code.md | .tsx, .jsx, .vue, .svelte, .css, .scss |
| PRD/产品文档 | prd.md | 文件名含 prd/PRD，或在 docs/prd/ 目录 |
| 教程文档 | beginner-tutorial.md | 文件名含 tutorial/guide |
| 其他 | generic.md | 默认 |

**混合类型处理：**
- 如 commit 涉及多种文件类型，使用 generic.md
- 如审查目录包含前后端代码，使用 generic.md

**预置模板位置：** `~/.claude/skills/super-review/prompts/`

**用户自定义模板：** 在 `.reviews/config.yaml` 的 `prompts` 部分配置
```

**Step 2: 验证追加成功**

Run: `grep -A 5 "选择 Prompt 模板" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示模板选择规则表格

---

## Task 8: 添加执行流程 - 创建结果目录

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加结果目录创建流程**

在 SKILL.md 末尾追加：

```markdown

### 5. 创建结果目录

**目录命名格式：**
```
.reviews/<content_name>_<YYYYMMDD_HHMMSS>/
```

**命名规则：**
- 文件：使用文件名（去除路径和扩展名）
- 目录：使用目录名
- commit：使用 commit message 前 20 字符（中文友好）
- 多文件/多 commit：使用 "multi" 或主题词

**示例：**
```
.reviews/login_20251228_143052/
.reviews/src_auth_20251228_150000/
.reviews/fix_用户登录_20251228_160000/
```

**创建目录：**
```bash
review_dir=".reviews/${content_name}_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$review_dir"
```
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "创建结果目录" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示目录创建流程

---

## Task 9: 添加执行流程 - 并发启动 Reviewers

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加并发执行流程**

在 SKILL.md 末尾追加：

```markdown

### 6. 并发启动 Reviewers

对每个 `enabled: true` 的 reviewer，使用 Task tool 启动 subagent。

**重要：所有 subagent 必须在单个消息中并行启动（多个 Task tool 调用）。**

**传递给 subagent 的 prompt 模板：**

```
你是一个代码审查专家，请对以下内容进行审查。

## 审查目标

类型：{{review_target.type}}  # "files" 或 "commits"
目标：{{review_target.value}}  # 文件路径列表或 commit 范围

## 业务背景

目标：{{background.purpose}}
范围：{{background.scope}}
需求：{{background.requirements}}
参考文档：{{background.related_docs}}

## 审查要求

请按照以下 prompt 模板的要求进行审查：

{{prompt_template_content}}

## 输出要求

1. 按 P0/P1/P2 级别列出问题
2. 在结果末尾给出 content_score（0-10 分）及评分理由
3. 将完整结果写入：{{output_file}}

## 开始审查

请先获取审查目标的具体内容（git show / 读取文件），然后自主研究项目结构和上下文，完成审查。
```

**Subagent 执行步骤：**
1. 根据 review_target 获取内容（git show / 读取文件）
2. 自主研究项目结构、理解代码上下文
3. 结合 background 理解业务目标
4. 按 prompt_template 要求完成审查
5. 在结果末尾给出 content_score 和理由
6. 将结果写入 output_file
7. 返回执行状态和耗时

**Task tool 调用示例：**
```
对每个 reviewer 并行调用 Task tool：
- subagent_type: "general-purpose"
- prompt: [上述模板填充后的内容]
```
```

**Step 2: 验证追加成功**

Run: `grep -A 5 "并发启动 Reviewers" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示并发执行流程

---

## Task 10: 添加执行流程 - 汇总结果

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加结果汇总流程**

在 SKILL.md 末尾追加：

```markdown

### 7. 汇总结果

等待所有 subagent 完成后，读取所有 `review_*.md` 文件进行汇总。

**汇总步骤：**

1. **读取结果**：读取 `.reviews/<dir>/review_*.md` 所有文件
2. **提取评分**：从每个结果中提取 content_score 和理由
3. **去重**：识别多个 reviewer 提出的相同/相似问题，合并为一条
4. **分级**：按 P0/P1/P2 分类所有问题
5. **过滤**：只保留 P0 和 P1 问题
6. **评分**：对每个 reviewer 的审查质量打 reviewer_score

**reviewer_score 评分标准：**

| 分数 | 标准 |
|-----|------|
| 9-10 | 分析极其深入，问题发现全面，建议具体可执行 |
| 7-8 | 分析到位，问题识别准确，建议有价值 |
| 5-6 | 基本完成审查，但深度或建议质量一般 |
| 3-4 | 审查不够深入或遗漏重要问题 |
| 1-2 | 未能完成有效审查或输出异常 |
| 0 | 超时或执行失败 |

**生成文件：**
- `summary.md`：汇总报告，包含 P0/P1 问题列表
- `meta.json`：元数据，包含所有评分和统计信息
```

**Step 2: 验证追加成功**

Run: `grep -A 5 "汇总结果" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示汇总流程

---

## Task 11: 添加 meta.json 结构定义

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加 meta.json 结构**

在 SKILL.md 末尾追加：

```markdown

### 8. 写入 meta.json

**meta.json 完整结构：**

```json
{
  "id": "login_20251228_143052",
  "timestamp": "2025-12-28T14:30:52+08:00",

  "review_target": {
    "type": "commits",
    "value": "HEAD~3..HEAD"
  },

  "background": {
    "purpose": "实现用户登录功能",
    "scope": "新增登录 API、JWT 验证中间件、用户模型",
    "requirements": "需要支持手机号+验证码登录",
    "related_docs": ["docs/prd/login.md"]
  },

  "prompt_template": "backend-code",

  "reviewers": {
    "claude-opus": {
      "status": "success",
      "duration_seconds": 45.2,
      "content_score": 7.5,
      "content_score_reason": "代码结构清晰，但缺少错误处理",
      "reviewer_score": 8.5,
      "reviewer_score_reason": "分析全面，建议具体可执行"
    },
    "claude-sonnet": {
      "status": "success",
      "duration_seconds": 32.1,
      "content_score": 7.0,
      "content_score_reason": "逻辑正确，命名可优化",
      "reviewer_score": 7.0,
      "reviewer_score_reason": "基本到位，但部分建议较泛"
    },
    "codex": {
      "status": "success",
      "duration_seconds": 28.5,
      "content_score": 8.0,
      "content_score_reason": "整体质量良好",
      "reviewer_score": 6.5,
      "reviewer_score_reason": "发现问题较少，深度一般"
    },
    "gemini": {
      "status": "timeout",
      "duration_seconds": 180,
      "content_score": null,
      "content_score_reason": null,
      "reviewer_score": 0,
      "reviewer_score_reason": "超时未完成"
    }
  },

  "summary": {
    "total_reviewers": 4,
    "success_count": 3,
    "failed_count": 0,
    "timeout_count": 1,
    "avg_content_score": 7.5,
    "avg_reviewer_score": 5.5,
    "p0_issues": 1,
    "p1_issues": 3
  }
}
```

**status 取值：**
- `success`：审查成功完成
- `failed`：执行出错
- `timeout`：超时未完成
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "meta.json" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示 meta.json 相关内容

---

## Task 12: 添加输出结果说明

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加输出说明**

在 SKILL.md 末尾追加：

```markdown

### 9. 输出结果

审查完成后，向用户展示：

**执行状态汇总：**
```
## 审查完成

| Reviewer | 状态 | 耗时 | 内容评分 |
|----------|------|------|---------|
| claude-opus | ✅ success | 45.2s | 7.5 |
| claude-sonnet | ✅ success | 32.1s | 7.0 |
| codex | ✅ success | 28.5s | 8.0 |
| gemini | ⏰ timeout | 180s | - |
```

**P0/P1 问题汇总：**
```
## P0 致命问题（共 1 个）

1. **SQL 注入风险** [claude-opus, claude-sonnet]
   - 位置：`src/auth/login.py:45`
   - 影响：攻击者可执行任意 SQL
   - 建议：使用参数化查询

## P1 严重问题（共 3 个）

1. **缺少输入验证** [claude-opus, codex]
   ...
```

**结果目录：**
```
结果已保存到：.reviews/login_20251228_143052/
```
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "输出结果" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示输出说明

---

## Task 13: 添加示例用法

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 追加示例用法**

在 SKILL.md 末尾追加：

```markdown

---

## 使用示例

### 示例 1：审查指定文件

用户：`super-review src/auth/login.py`

执行：
1. 确定审查内容：`src/auth/login.py`
2. 收集背景：从用户 prompt 和项目文档提取
3. 选择模板：backend-code.md（.py 文件）
4. 启动 reviewers 并汇总

### 示例 2：审查最近 commit

用户：`超级审查最近三个 commit`

执行：
1. 确定审查内容：`HEAD~3..HEAD`
2. 收集背景：从 commit messages 提取
3. 选择模板：根据涉及文件类型选择
4. 启动 reviewers 并汇总

### 示例 3：智能推断

用户：`并行审查`（无指定内容）

执行：
1. 检测 staged changes → 询问确认
2. 如无 staged，检测最近 commit → 询问确认
3. 用户确认后继续流程
```

**Step 2: 验证追加成功**

Run: `grep -A 3 "使用示例" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示使用示例

---

## Task 14: 验证完整 SKILL.md

**Files:**
- Verify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 检查文件完整性**

Run: `wc -l ~/.claude/skills/super-review/SKILL.md`
Expected: 约 300-400 行

**Step 2: 检查关键章节**

Run: `grep "^###" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示所有 9 个执行流程步骤

**Step 3: 验证 skill 可被识别**

Run: `head -10 ~/.claude/skills/super-review/SKILL.md`
Expected: 显示正确的 YAML frontmatter

---

## Task 15: 创建示例配置文件

**Files:**
- Create: `/Users/yonghuizuo/workspace/multiple_review/.reviews/config.yaml.example`

**Step 1: 创建示例配置**

```yaml
# Super Review 配置文件示例
# 复制此文件到 .reviews/config.yaml 并根据需要修改

# 输出目录（默认 .reviews）
output_dir: .reviews

# 默认超时时间（秒）
default_timeout: 180

# Reviewer 配置
reviewers:
  # Claude Code Opus
  claude-opus:
    enabled: true
    command: "claude --model opus --print '{{prompt}}' '{{content}}'"
    timeout: 300

  # Claude Code Sonnet
  claude-sonnet:
    enabled: true
    command: "claude --model sonnet --print '{{prompt}}' '{{content}}'"
    timeout: 180

  # Claude Code Haiku（默认禁用，速度快但深度一般）
  claude-haiku:
    enabled: false
    command: "claude --model haiku --print '{{prompt}}' '{{content}}'"
    timeout: 120

  # OpenAI Codex
  codex:
    enabled: true
    command: "codex --quiet '{{prompt}}' '{{content}}'"
    timeout: 180

  # Google Gemini CLI
  gemini:
    enabled: true
    command: "gemini '{{prompt}}' '{{content}}'"
    timeout: 180

# 自定义 Prompt 模板（可选）
# prompts:
#   my-custom:
#     path: .reviews/prompts/my-custom.md
```

**Step 2: 创建 .reviews 目录**

```bash
mkdir -p /Users/yonghuizuo/workspace/multiple_review/.reviews
```

**Step 3: 验证文件创建**

Run: `ls /Users/yonghuizuo/workspace/multiple_review/.reviews/`
Expected: 显示 config.yaml.example

**Step 4: Commit**

```bash
cd /Users/yonghuizuo/workspace/multiple_review
git add .reviews/config.yaml.example
git commit -m "feat: add super-review example config"
```

---

## Task 16: 更新项目 README 或文档

**Files:**
- Create: `/Users/yonghuizuo/workspace/multiple_review/README.md`

**Step 1: 创建 README**

```markdown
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
```

**Step 2: 验证文件创建**

Run: `head -20 /Users/yonghuizuo/workspace/multiple_review/README.md`
Expected: 显示 README 内容

**Step 3: Commit**

```bash
cd /Users/yonghuizuo/workspace/multiple_review
git add README.md
git commit -m "docs: add project README"
```

---

## Task 17: 最终验证

**Step 1: 验证 skill 目录结构**

Run: `find ~/.claude/skills/super-review -type f | head -20`
Expected: 显示 SKILL.md 和 prompts/*.md 文件

**Step 2: 验证项目目录结构**

Run: `find /Users/yonghuizuo/workspace/multiple_review -type f -name "*.md" -o -name "*.yaml*" | grep -v .git`
Expected: 显示 README.md, config.yaml.example, docs/plans/*.md

**Step 3: 验证 git 状态**

Run: `cd /Users/yonghuizuo/workspace/multiple_review && git log --oneline -5`
Expected: 显示新增的 commits

---

## 完成

实现计划完成。skill 已创建并可使用。

**测试方法：**
1. 打开任意项目目录
2. 输入 `super-review` 或 `超级审查`
3. 观察 skill 是否正确触发并执行流程
