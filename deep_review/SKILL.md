---
name: deep-review
description: 深度审查技能（deep-review, 多模型审查, revv）。当用户请求 review/审查/评审 代码、文档、设计方案、PR、教程时使用此技能。触发词：review, 审查, 评审, 帮我看看, code review, design review, PR review
---

# Deep Review

使用 revv 多模型并行审查工具进行深度审查。

## 进度显示

执行 revv 命令时，**必须使用 `--verbose` 参数**以便在终端中显示详细的执行进度。

revv 会实时输出：
- 各 reviewer 的运行状态（pending/running/success/failed/timeout）
- 当前耗时和超时时间
- 费用统计

**示例输出**：
```
[14:32:15] claude-sonnet     | ########........ RUNNING (1m23s) 123/180s
[14:32:15] gemini            | #################### SUCCESS (0m58s) $0.0123
[14:32:15] grok              | ########........ RUNNING (1m18s) 78/180s
```

## 前置检查

首先检查 revv 是否已安装：

```bash
which revv
```

如果未安装，执行以下步骤：

```bash
git clone git@github.com:zuozuo/revv.git ~/.revv/code
cd ~/.revv/code
pip install -e .
```

## 获取最新命令信息

在执行审查前，先获取最新的命令信息：

```bash
revv list-prompts   # 查看可用模板
revv --help         # 查看命令帮助
```

## 审查流程

### 1. 确定审查内容
- 文件路径或目录
- Git diff（暂存区、最近提交等）
- 指定的代码片段

### 2. 选择审查模板
根据 `revv list-prompts` 的输出，选择合适的模板 ID。

### 3. 执行审查

**重要**：
- 始终使用 `--no-summary` 参数，由 Agent 自行汇总结果
- 始终使用 `--verbose` 或 `-v` 参数，以便显示详细进度

```bash
# 审查文件或目录
revv review --content <path> --review-prompt <template-id> --yes --no-summary --verbose

# 审查 Git commit（推荐方式）
revv review --commits HEAD~1..HEAD --review-prompt commit-review --yes --no-summary --verbose

# 审查单个 commit
revv review --commits <commit-id> --review-prompt commit-review --yes --no-summary --verbose

# 审查多个 commit
revv review --commits HEAD~3..HEAD --review-prompt commit-review --yes --no-summary --verbose

# 审查分支差异
revv review --commits main..feature --review-prompt commit-review --yes --no-summary --verbose

# 审查暂存区（从 stdin 读取）
git diff --staged | revv review --content - --review-prompt <template-id> --yes --no-summary --verbose

# 带前置知识的审查（可多次指定 -P）
revv review --content <path> --review-prompt <template-id> -P <知识文件1> -P <知识目录2> --yes --no-summary --verbose
```

**注意**：审查 Git commit 时，优先使用 `--commits` 参数而不是 `git diff | revv`，因为：
- `--commits` 会自动获取完整的 commit 信息（message、author、changed files 等）
- 专用的 `commit-review` 模板针对 commit 审查进行了优化
- 支持一次审查多个 commit

### 4. 读取审查结果
revv 执行后，读取输出目录中的各个 reviewer 结果文件（`review_*.md`）。

### 5. 自行汇总并处理
1. 汇总各 reviewer 的审查意见
2. **只处理 P0 和 P1 级别问题**（必须修复）
3. 忽略 P2 及以下级别问题
4. 根据问题修改代码并提交

### 6. 写入评分到 meta.json

在汇总完成后，将评分信息写入 review 结果目录的 `meta.json` 文件。

#### 需要写入的评分信息

1. **每个 tool 的评分**（在 `tools.<tool_id>` 下添加）：
   - `content_score`: 该 reviewer 对被审内容的评分（0-10 分，从 review 结果中提取）
   - `content_score_reason`: 评分理由
   - `reviewer_score`: 对该 reviewer 表现的评分（0-10 分，由汇总时评估）
   - `reviewer_score_reason`: 评分理由

2. **汇总统计**（在根级别添加）：
   - `content_scores_avg`: 所有有效 content_score 的平均值
   - `reviewer_scores`: 各 reviewer 评分汇总对象

#### 评分标准

**content_score**（从 reviewer 输出中提取）：
- 查找 "内容评分" 章节中的评分表格或文本
- 格式示例：`| 总分 | 7.5 | 整体逻辑清晰 |` 或 `**评分**：7.5`

**reviewer_score**（汇总时评估各 reviewer 的表现）：
- 9-10 分：分析极其深入，问题发现全面，建议具体可执行
- 7-8 分：分析到位，问题识别准确，建议有价值
- 5-6 分：基本完成审查，但分析深度或建议质量一般
- 3-4 分：审查不够深入或遗漏重要问题
- 1-2 分：未能完成有效审查或输出异常

#### meta.json 格式示例

```json
{
  "id": "2025-12-25_165623_996",
  "tools": {
    "claude-opus": {
      "status": "success",
      "duration": 31.6,
      "cost": 0,
      "content_score": 8.0,
      "content_score_reason": "结构清晰，示例丰富",
      "reviewer_score": 8.5,
      "reviewer_score_reason": "分析全面，建议具体"
    }
  },
  "content_scores_avg": 7.8,
  "reviewer_scores": {
    "claude-opus": {"score": 8.5, "reason": "分析全面，建议具体"}
  }
}
```

#### 操作步骤

1. 读取 review 结果目录中的 `meta.json`
2. 从各 `review_*.md` 文件中提取 content_score 和 content_score_reason
3. 根据汇总分析，为每个 reviewer 评定 reviewer_score 和 reviewer_score_reason
4. 更新 `meta.json` 中的 `tools` 字段，添加评分信息
5. 计算 `content_scores_avg`（所有有效 content_score 的平均值）
6. 构建 `reviewer_scores` 汇总对象
7. 写回 `meta.json`
8. 根据 review 结果进行优化，只关注 P0 和 P1 级别的问题

## 特殊场景

### 小白教程审查（两轮流程）
1. 第一轮：使用新手视角模板审查，优化后提交
2. 第二轮：使用专家视角模板审查，优化后提交

### 需要参考文档的审查
部分模板需要提供 `--reference` 参数指定参考文档（如 PRD、设计规范等）。
运行 `revv list-prompts` 查看哪些模板需要参考文档。

## 辅助命令

### 查看可用模板

```bash
revv list-prompts
```

### 查看历史审查

```bash
revv history                    # 列出所有历史
revv history -n 5               # 只显示最近 5 条
revv history --path "*.py"      # 按内容路径过滤（支持通配符）
revv history --json             # 输出 JSON 格式
```

### 查看审查详情

```bash
revv show                       # 查看最近一次审查详情
revv show <review_id>           # 查看指定 review
revv show --summary             # 只显示 summary
revv show --open                # 打开结果目录
```

### 查看评分统计

```bash
revv scores                     # 统计最近 10 次 review
revv scores -n 20               # 统计最近 20 次
revv scores --json              # 输出 JSON 格式
```

## 示例

审查当前目录下的后端代码：

```bash
# 1. 查看可用模板
revv list-prompts

# 2. 执行审查（跳过自动汇总）
revv review --content ./backend --review-prompt backend-code --no-summary --yes --verbose

# 3. 读取各 reviewer 结果（路径会在 revv 输出中显示）
# 结果文件位于 ~/.revv/reviews/<timestamp>/review_*.md

# 4. 自行汇总并处理 P0/P1 问题
```
