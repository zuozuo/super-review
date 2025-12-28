# Super Review 设计文档

## 概述

**super-review** 是一个 Claude Code skill，利用 Task tool 的 subagent 并发能力，同时启动多个 reviewer（Claude Code 不同模型、Codex、Gemini CLI）对代码进行并行审查。

### 核心特点

- 基于 Claude Code 原生 subagent 并发，无需外部依赖
- 支持 Claude Code（opus/sonnet/haiku）、Codex、Gemini CLI
- 配置文件管理 reviewer 列表、CLI 命令、prompt 模板、超时等
- 预置 prompt 模板（复用 revv），支持用户覆盖
- 结果写入 `.reviews/<content>_<timestamp>/` 目录
- 主 agent 汇总去重，只关注 P0/P1 问题

### 触发词

- super-review
- 超级审查
- 并行审查
- 全面 review

---

## 执行流程

### 1. 确定审查内容

**优先级：**
1. 用户明确指定（文件/目录/commit/commit 范围）
2. 智能推断：
   - 有 staged changes → 审查 staged
   - 无 staged 但有最近 commit → 审查 HEAD
   - 否则 → 询问用户

**推断后必须向用户确认。**

### 2. 收集背景信息

从以下来源提取业务背景：
- 用户在 prompt 中的描述
- commit messages
- PR 描述（如有）
- 相关的 PRD/设计文档

整理为结构化背景：
- **purpose**：这次修改要实现什么目标
- **scope**：修改范围概述
- **requirements**：具体需求或约束
- **related_docs**：相关文档路径

### 3. 读取配置

从 `.reviews/config.yaml` 读取配置。如不存在，使用默认配置。

### 4. 选择 Prompt 模板

根据审查内容类型智能选择：

| 内容类型 | 模板 |
|---------|------|
| 后端代码（.py, .go, .java 等） | backend-code |
| 前端代码（.tsx, .vue, .css 等） | frontend-code |
| PRD/产品文档 | prd |
| 教程文档 | beginner-tutorial |
| 其他 | generic |

审查 commit 时，根据 commit 涉及的文件类型选择对应模板。

预置模板位于 skill 目录的 `prompts/` 下。

### 5. 创建结果目录

```
.reviews/<content_name>_<YYYYMMDD_HHMMSS>/
```

例如：`.reviews/login_20251228_143052/`

### 6. 并发启动 Reviewers

对每个 `enabled: true` 的 reviewer，使用 Task tool 启动 subagent。

**传递给 subagent 的信息：**

```yaml
review_target:
  type: "commits"  # 或 "files"
  value: "HEAD~3..HEAD"  # 或 ["src/auth/", "src/models/user.py"]

background:
  purpose: "实现用户登录功能"
  scope: "新增登录 API、JWT 验证中间件、用户模型"
  requirements: "需要支持手机号+验证码登录"
  related_docs:
    - docs/prd/login.md

prompt_template: "commit-review"
output_file: ".reviews/login_20251228_143052/review_claude-opus.md"
```

**Subagent 任务：**
1. 根据 review_target 获取要审查的内容（git show / 读取文件）
2. 自主研究项目结构、理解代码上下文
3. 结合 background 理解业务目标
4. 按 prompt_template 要求完成审查
5. 在结果末尾给出 content_score（0-10）及理由
6. 将结果写入 output_file
7. 返回执行状态和耗时

**重要：所有 subagent 必须并行启动（单个消息多个 Task 调用）。**

### 7. 汇总结果

读取所有 `review_*.md`，执行：

1. **去重**：识别多个 reviewer 提出的相同/相似问题
2. **分级**：按 P0/P1/P2 分类
3. **过滤**：只保留 P0 和 P1 问题
4. **评分**：对每个 reviewer 的审查质量打 reviewer_score
5. **写入**：生成 `summary.md` 和 `meta.json`

### 8. 输出结果

向用户展示：
- 各 reviewer 执行状态和耗时
- P0/P1 问题汇总
- 结果目录路径

---

## 配置文件格式

`.reviews/config.yaml`：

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

---

## 默认配置

如果 `.reviews/config.yaml` 不存在：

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
```

---

## 评分标准

### content_score（内容评分）

由 reviewer 给出，0-10 分，评估被审内容质量。

### reviewer_score（审查质量评分）

由主 agent 汇总时评估，0-10 分：

| 分数 | 标准 |
|-----|------|
| 9-10 | 分析极其深入，问题发现全面，建议具体可执行 |
| 7-8 | 分析到位，问题识别准确，建议有价值 |
| 5-6 | 基本完成审查，但深度或建议质量一般 |
| 3-4 | 审查不够深入或遗漏重要问题 |
| 1-2 | 未能完成有效审查或输出异常 |

---

## meta.json 结构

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

  "prompt_template": "commit-review",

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

---

## 目录结构

### Skill 目录

```
~/.claude/skills/super-review/
├── SKILL.md                    # skill 主文件
└── prompts/                    # 预置模板（从 revv 复制）
    ├── generic.md
    ├── backend-code.md
    ├── frontend-code.md
    ├── prd.md
    ├── beginner-tutorial.md
    ├── expert-tutorial-review.md
    ├── code-vs-prd.md
    ├── code-vs-design.md
    └── ui-compliance.md
```

### 项目目录（使用时生成）

```
.reviews/
├── config.yaml                 # 用户配置（可选）
└── login_20251228_143052/      # 某次审查结果
    ├── review_claude-opus.md
    ├── review_claude-sonnet.md
    ├── review_codex.md
    ├── review_gemini.md
    ├── summary.md
    └── meta.json
```

---

## 预置模板来源

从 `/Users/yonghuizuo/workspace/revv/src/revv/prompts` 复制以下模板：

- generic.md
- backend-code.md
- frontend-code.md
- prd.md
- beginner-tutorial.md
- expert-tutorial-review.md
- code-vs-prd.md
- code-vs-design.md
- ui-compliance.md
