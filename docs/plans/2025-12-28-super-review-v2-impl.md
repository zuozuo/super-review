# Super Review V2 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 升级 super-review skill，实现统一审查模板、三阶段审查流程、智能范围推断、三评分体系、固定文档路径规范。

**Architecture:** 替换现有多模板策略为单一统一模板；主 Agent 负责范围推断、固定路径检查和确认；每个 reviewer 自动执行三阶段审查（一致性 + UI 一致性 + 探索性）；输出三评分（compliance_score + ui_compliance_score + quality_score）。

**Tech Stack:** Claude Code Skill (SKILL.md), Bash, YAML config

---

## Task 1: 创建统一审查模板

**Files:**
- Create: `~/.claude/skills/super-review/prompts/unified-review.md`

**Step 1: 创建统一模板文件**

```markdown
# 统一审查模板

## 输入

- **审查内容**: {{target}}
- **审查范围**:
  - 目标: {{scope.objective}}
  - 包含: {{scope.includes}}
  - 不含: {{scope.excludes}}
- **参照文档**: {{scope.reference_docs}} (如有)
- **UI 规范**: docs/design/ui-spec.md (如有)

---

## Phase 1: 一致性审查

> 如果没有参照文档，跳过此阶段，compliance_score 为 N/A

### 步骤

1. 读取参照文档，提取设计要点清单
2. 逐项核对实现情况：
   - ✅ 已实现
   - ❌ 未实现（且在范围内）
   - ⏭️ 跳过（不在本次范围内）
   - ⚠️ 实现有偏差（说明偏差内容）
3. 计算还原度

### 输出

- 设计要点核对表
- compliance_score: X/10
- 评分理由

---

## Phase 2: UI 一致性审查

> 如果无前端文件变更或无 ui-spec.md，跳过此阶段，ui_compliance_score 为 N/A

### 触发条件

变更涉及以下文件类型：
- `.tsx`, `.jsx`, `.vue`
- `.css`, `.scss`, `.less`
- `.html` (带 UI 元素)

### 步骤

1. 读取 `docs/design/ui-spec.md`
2. 严格核对前端代码是否符合规范：
   - **色彩系统**: 是否使用规范定义的颜色变量
   - **字体排版**: 字号、行高、字重是否符合规范
   - **间距系统**: padding、margin 是否使用规范值
   - **组件使用**: 是否使用规范定义的组件
   - **图标与图片**: 是否符合规范的使用方式

### 输出

- UI 违规项清单
- ui_compliance_score: X/10
- 评分理由

---

## Phase 3: 探索性审查

> 在审查范围内，自由发现问题

### 必查维度

- **正确性**: 逻辑是否正确？是否有 bug？
- **安全性**: 有无漏洞？敏感信息是否泄露？

### 可选维度（根据内容类型自行判断）

- **性能**: 有无明显瓶颈？
- **可维护性**: 代码是否清晰易读？
- **边界情况**: 异常处理是否完善？
- **一致性**: 与项目现有风格是否一致？

### 输出

- 问题列表（按严重程度分级）
- quality_score: X/10
- 评分理由

---

## 问题分级标准

| 级别 | 定义 | 处理要求 |
|------|------|----------|
| P0 | 致命问题，阻塞发布 | 必须立即修复 |
| P1 | 严重问题，影响质量 | 应该在发布前修复 |
| P2 | 建议优化 | 可以后续处理 |

## 问题输出格式

每个问题包含：
- **位置**: 文件:行号
- **问题描述**: 具体问题
- **影响**: 会造成什么后果
- **修复建议**: 如何修复

---

## 最终输出

### 评分汇总

- compliance_score: X/10 (或 N/A)
- ui_compliance_score: X/10 (或 N/A)
- quality_score: X/10

### 问题汇总

按 P0 → P1 → P2 顺序列出所有问题
```

**Step 2: 验证文件创建成功**

Run: `cat ~/.claude/skills/super-review/prompts/unified-review.md | head -20`
Expected: 显示模板开头内容

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/prompts/unified-review.md
git commit -m "feat(super-review): add unified review template for v2"
```

---

## Task 2: 更新 SKILL.md - 新增固定文档路径检查

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 在 "2. 收集背景信息" 后添加 "2.5 检查固定文档路径" 章节**

```markdown
### 2.5 检查固定文档路径

**固定路径规范（项目纪律）：**

| 文档类型 | 固定路径 | 说明 |
|----------|----------|------|
| UI 设计规范 | `docs/design/ui-spec.md` | 前端 UI 一致性审查的参照 |
| 设计文档 | `docs/design/` | 架构设计、技术设计 |
| 开发计划 | `docs/plans/` | 开发计划、实现方案 |

**检查步骤：**

1. 检查变更是否涉及前端文件（.tsx, .jsx, .vue, .css, .scss 等）
2. 如果涉及前端，检查 `docs/design/ui-spec.md` 是否存在
3. 检查 `docs/design/` 和 `docs/plans/` 目录是否存在设计文档
4. 如果必要文档缺失，向用户确认是否继续

**用户确认场景：**

```
┌────────────────────────────────────────┐
│ ⚠️ 文档路径检查                         │
├────────────────────────────────────────┤
│ 发现前端文件变更，但缺少 UI 规范：       │
│ - docs/design/ui-spec.md (不存在)       │
│                                        │
│ 将跳过 UI 一致性审查阶段。继续？         │
├────────────────────────────────────────┤
│ [继续] [取消]                           │
└────────────────────────────────────────┘
```
```

**Step 2: 验证修改**

Run: `grep -A 5 "2.5 检查固定文档路径" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示新增章节标题和内容

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): add fixed document path checking"
```

---

## Task 3: 更新 SKILL.md - 新增范围推断逻辑

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 在 "2.5 检查固定文档路径" 后添加 "2.6 确定审查范围" 章节**

```markdown
### 2.6 确定审查范围

**范围来源优先级：**

| 优先级 | 来源 | 场景 |
|--------|------|------|
| 1 | 外部注入 (`--context`) | Workflow 调用 |
| 2 | 自主推断 | 用户手动调用 |

**自主推断信息来源：**

| 优先级 | 来源 | 提取的信息 |
|--------|------|-----------|
| 1 | Commit message / PR description | 本次变更的目标 |
| 2 | `docs/plans/` 开发计划文档 | 当前阶段、任务范围 |
| 3 | `docs/design/` 设计文档 (PRD/架构) | 参照物，用于一致性审查 |
| 4 | 代码变更涉及的目录结构 | 推断影响的模块 |

**推断步骤：**

1. **从 commit message 提取目标**：
   ```bash
   git log -1 --format=%B HEAD
   ```

2. **查找相关计划文档**：
   ```bash
   # 查找最近修改的计划文档
   ls -t docs/plans/*.md 2>/dev/null | head -3
   ```

3. **查找相关设计文档**：
   ```bash
   # 根据变更文件路径推断相关设计文档
   # 例如：src/auth/ 变更 → 查找 docs/design/auth*.md
   ```

4. **分析变更涉及的目录**：
   ```bash
   git diff --name-only HEAD~1..HEAD | xargs dirname | sort -u
   ```

**审查范围结构：**

```yaml
review_scope:
  objective: "本次变更的目标"
  includes:
    - "包含的功能点1"
    - "包含的功能点2"
  excludes:
    - "明确不在范围内的内容"
  reference_docs:
    - "docs/design/xxx.md"
    - "docs/plans/xxx.md"
```
```

**Step 2: 验证修改**

Run: `grep -A 5 "2.6 确定审查范围" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示新增章节标题和内容

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): add review scope inference logic"
```

---

## Task 4: 更新 SKILL.md - 添加确认机制

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 添加 "2.7 确认审查范围" 章节**

```markdown
### 2.7 确认审查范围

**执行模式：**

| 调用方式 | 行为 |
|----------|------|
| `super-review HEAD` | 推断范围 → **展示确认** → 执行 |
| `super-review HEAD --skip-confirm` | 推断范围 → **直接执行** |
| `super-review HEAD --context:{...}` | 使用注入范围 → **直接执行** |

**默认模式（需确认）：**

推断完成后，向用户展示范围摘要并等待确认：

```
┌────────────────────────────────────────┐
│ 📋 审查范围                            │
├────────────────────────────────────────┤
│ 目标: {{scope.objective}}              │
│ 参照: {{scope.reference_docs}}         │
│ 不含: {{scope.excludes}}               │
├────────────────────────────────────────┤
│ [确认执行] [修正范围] [取消]            │
└────────────────────────────────────────┘
```

**跳过确认的场景：**

1. 用户明确指定 `--skip-confirm`
2. 通过 `--context` 注入完整范围
3. 在 Workflow 中被调用（检测到上下文）

**注入范围格式示例：**

```bash
super-review HEAD --context:'{"objective":"实现登录API","includes":["登录端点","JWT验证"],"excludes":["密码找回"],"reference_docs":["docs/design/auth.md"]}'
```
```

**Step 2: 验证修改**

Run: `grep -A 3 "2.7 确认审查范围" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示新增章节标题

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): add scope confirmation mechanism"
```

---

## Task 5: 更新 SKILL.md - 修改审查流程为三阶段

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 更新 "4. 选择 Prompt 模板" 章节**

替换为：

```markdown
### 4. 选择 Prompt 模板

**V2 变更：使用统一审查模板**

不再根据内容类型选择不同模板，统一使用 `unified-review.md`。

**模板位置：** `~/.claude/skills/super-review/prompts/unified-review.md`

**模板特点：**
- 三阶段审查：一致性审查 → UI 一致性审查 → 探索性审查
- 三评分：compliance_score + ui_compliance_score + quality_score
- 自适应：reviewer 根据内容类型自行判断适用的审查维度

**旧模板保留：** `prompts/` 目录下的其他模板暂时保留，用于特定类型审查。
```

**Step 2: 验证修改**

Run: `grep -A 5 "4. 选择 Prompt 模板" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示更新后的内容

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): switch to unified review template"
```

---

## Task 6: 更新 SKILL.md - 修改 subagent prompt 模板

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 更新 "6. 并发启动 Reviewers" 中的 prompt 模板**

找到 "传递给 subagent 的 prompt 模板" 部分，替换为：

```markdown
**传递给 subagent 的 prompt 模板：**

```
你是一个代码审查专家，请对以下内容进行三阶段审查。

## 审查目标

类型：{{review_target.type}}  # commits / files
目标：{{review_target.value}}  # HEAD~1..HEAD / src/auth/login.py

## 审查范围

目标：{{review_scope.objective}}
包含：{{review_scope.includes}}
不含：{{review_scope.excludes}}

## 项目文档路径（固定规范）

- UI 设计规范: docs/design/ui-spec.md
- 设计文档目录: docs/design/
- 开发计划目录: docs/plans/

## 审查流程

### Phase 1: 一致性审查
参照 docs/design/ 或 docs/plans/ 中的设计文档：
1. 读取相关设计文档，提取设计要点清单
2. 逐项核对实现情况（✅已实现 / ❌未实现 / ⏭️跳过 / ⚠️有偏差）
3. 输出 compliance_score (0-10) 及理由

如果没有相关设计文档，跳过此阶段，compliance_score 为 N/A。

### Phase 2: UI 一致性审查
如果变更涉及前端文件（.tsx, .jsx, .vue, .css, .scss 等），执行此阶段：
1. 读取 docs/design/ui-spec.md
2. 严格核对前端代码是否符合 UI 设计规范：
   - 色彩系统
   - 字体排版
   - 间距系统
   - 组件使用
   - 图标与图片
3. 输出 ui_compliance_score (0-10) 及理由

如果无前端文件变更或 ui-spec.md 不存在，跳过此阶段，ui_compliance_score 为 N/A。

### Phase 3: 探索性审查
在审查范围内自由发现问题：
- **必查**：正确性、安全性
- **可选**：性能、可维护性、边界情况、一致性（根据内容类型判断）

输出 quality_score (0-10) 及理由。

## 输出格式
1. Phase 1 结果（一致性核对表 + compliance_score）
2. Phase 2 结果（UI 违规项清单 + ui_compliance_score）
3. Phase 3 结果（问题列表按 P0/P1/P2 分级 + quality_score）
4. 将完整结果写入：{{output_file}}

## 开始审查
请先获取审查目标的具体内容，然后按上述流程完成审查。
```
```

**Step 2: 验证修改**

Run: `grep -A 10 "传递给 subagent 的 prompt 模板" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示更新后的三阶段审查模板

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): update subagent prompt for three-phase review"
```

---

## Task 7: 更新 SKILL.md - 修改汇总逻辑

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 更新 "7. 汇总结果" 章节**

替换汇总步骤：

```markdown
### 7. 汇总结果

等待所有 subagent 完成后，读取所有 `review_*.md` 文件进行汇总。

**汇总步骤：**

1. **读取结果**：读取 `.reviews/<dir>/review_*.md` 所有文件
2. **提取评分**：
   - 从每个结果中提取 `compliance_score` 及理由
   - 从每个结果中提取 `ui_compliance_score` 及理由
   - 从每个结果中提取 `quality_score` 及理由
3. **去重**：识别多个 reviewer 提出的相同/相似问题，合并为一条
4. **分级**：按 P0/P1/P2 分类所有问题
5. **过滤**：只保留 P0 和 P1 问题
6. **评分**：对每个 reviewer 的审查质量打 `reviewer_score`

**评分汇总格式：**

```markdown
| Reviewer | Compliance | UI Compliance | Quality | Reviewer Score |
|----------|------------|---------------|---------|----------------|
| opus     | 8/10       | 7/10          | 7/10    | 8.5/10         |
| sonnet   | 9/10       | 8/10          | 6/10    | 7.0/10         |
| codex    | N/A        | N/A           | 5/10    | 6.5/10         |
| gemini   | 7/10       | N/A           | 8/10    | 6.0/10         |

**平均分**
- compliance_score: 8.0/10 (3/4 reviewers)
- ui_compliance_score: 7.5/10 (2/4 reviewers)
- quality_score: 6.5/10 (4/4 reviewers)
```

**生成文件：**
- `summary.md`：汇总报告，包含评分总览和 P0/P1 问题列表
- `meta.json`：元数据，包含所有评分和统计信息
```

**Step 2: 验证修改**

Run: `grep -A 5 "7. 汇总结果" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示更新后的汇总逻辑

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): update summary logic for triple scoring"
```

---

## Task 8: 更新 SKILL.md - 修改 meta.json 结构

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 更新 "8. 写入 meta.json" 章节中的 JSON 结构**

替换为新的 meta.json 结构：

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

  "review_scope": {
    "objective": "实现用户登录 API",
    "includes": ["登录 API 端点", "JWT 验证中间件"],
    "excludes": ["密码找回", "邮箱验证"],
    "reference_docs": ["docs/design/auth-design.md"]
  },

  "fixed_paths": {
    "ui_spec": "docs/design/ui-spec.md",
    "design_dir": "docs/design/",
    "plans_dir": "docs/plans/"
  },

  "execution_mode": "confirm",

  "reviewers": {
    "claude-opus": {
      "status": "success",
      "duration_seconds": 45.2,
      "compliance_score": 8.0,
      "compliance_score_reason": "设计要点 8/10 已实现",
      "ui_compliance_score": 7.0,
      "ui_compliance_score_reason": "色彩系统正确，间距有 2 处违规",
      "quality_score": 7.5,
      "quality_score_reason": "代码结构清晰，但缺少错误处理",
      "reviewer_score": 8.5,
      "reviewer_score_reason": "分析全面，建议具体可执行"
    },
    "gemini": {
      "status": "success",
      "duration_seconds": 38.1,
      "compliance_score": null,
      "compliance_score_reason": "跳过一致性审查（未找到参照文档）",
      "ui_compliance_score": null,
      "ui_compliance_score_reason": "跳过 UI 审查（无前端变更）",
      "quality_score": 8.0,
      "quality_score_reason": "整体质量良好",
      "reviewer_score": 6.5,
      "reviewer_score_reason": "发现问题较少"
    }
  },

  "summary": {
    "total_reviewers": 4,
    "success_count": 4,
    "failed_count": 0,
    "timeout_count": 0,
    "skipped_count": 0,
    "avg_compliance_score": 8.0,
    "avg_ui_compliance_score": 7.5,
    "avg_quality_score": 7.0,
    "p0_issues": 1,
    "p1_issues": 3
  }
}
```

**字段说明：**

| 字段 | 说明 |
|------|------|
| `review_scope` | 新增，记录推断/注入的审查范围 |
| `fixed_paths` | 新增，记录固定文档路径 |
| `execution_mode` | 新增，记录执行模式 (confirm/skip-confirm/context-injected) |
| `compliance_score` | 新增，一致性评分 (可为 null) |
| `ui_compliance_score` | 新增，UI 一致性评分 (可为 null) |
| `quality_score` | 替换原 content_score |
```

**Step 2: 验证修改**

Run: `grep -A 3 '"fixed_paths"' ~/.claude/skills/super-review/SKILL.md`
Expected: 显示新的 fixed_paths 字段

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): update meta.json structure for v2"
```

---

## Task 9: 更新 SKILL.md - 修改输出格式

**Files:**
- Modify: `~/.claude/skills/super-review/SKILL.md`

**Step 1: 更新 "9. 输出结果" 章节**

替换为：

```markdown
### 9. 输出结果

审查完成后，向用户展示：

**执行状态汇总：**

```
## 审查完成

| Reviewer | 状态 | 耗时 | Compliance | UI Compliance | Quality |
|----------|------|------|------------|---------------|---------|
| claude-opus | ✅ success | 45.2s | 8/10 | 7/10 | 7.5/10 |
| claude-sonnet | ✅ success | 32.1s | 9/10 | 8/10 | 6/10 |
| codex | ⏭️ skipped | - | - | - | - |
| gemini | ✅ success | 38.1s | N/A | N/A | 8/10 |

**平均分**
- compliance_score: 8.5/10 (2/3 reviewers)
- ui_compliance_score: 7.5/10 (2/3 reviewers)
- quality_score: 7.2/10 (3/3 reviewers)

注：codex 跳过原因：CLI not found
```

**P0/P1 问题汇总：**

```
## P0 致命问题（共 1 个）

1. **SQL 注入风险** [claude-opus, claude-sonnet]
   - 位置：`src/auth/login.py:45`
   - 影响：攻击者可执行任意 SQL
   - 建议：使用参数化查询

## P1 严重问题（共 3 个）

1. **缺少输入验证** [claude-opus, gemini]
   ...
```

**结果目录：**

```
结果已保存到：.reviews/login_20251228_143052/
```
```

**Step 2: 验证修改**

Run: `grep -A 5 "9. 输出结果" ~/.claude/skills/super-review/SKILL.md`
Expected: 显示更新后的输出格式

**Step 3: Commit**

```bash
git add ~/.claude/skills/super-review/SKILL.md
git commit -m "feat(super-review): update output format for triple scoring"
```

---

## Task 10: 更新配置文件示例

**Files:**
- Modify: `/Users/yonghuizuo/workspace/multiple_review/.reviews/config.yaml.example`

**Step 1: 读取现有配置文件**

Run: `cat /Users/yonghuizuo/workspace/multiple_review/.reviews/config.yaml.example`

**Step 2: 更新配置文件，添加 v2 相关配置**

```yaml
# Super Review V2 配置文件

output_dir: .reviews
default_timeout: 180

# 执行模式：confirm (默认) | skip-confirm
default_mode: confirm

# 审查模板 (V2 使用统一模板)
template: unified-review

# 固定文档路径（项目纪律）
fixed_paths:
  ui_spec: docs/design/ui-spec.md
  design_dir: docs/design/
  plans_dir: docs/plans/

reviewers:
  claude-opus:
    enabled: true
    command: "claude --model opus --print '{{prompt}}'"
    timeout: 300

  claude-sonnet:
    enabled: true
    command: "claude --model sonnet --print '{{prompt}}'"
    timeout: 180

  codex:
    enabled: true
    command: "codex --quiet '{{prompt}}'"
    timeout: 180

  gemini:
    enabled: true
    command: "gemini '{{prompt}}'"
    timeout: 180

# 范围推断配置
scope_inference:
  # 计划文档目录
  plans_dir: docs/plans
  # 设计文档目录
  design_dir: docs/design
  # PRD 文档目录
  prd_dir: docs/prd
```

**Step 3: Commit**

```bash
git add /Users/yonghuizuo/workspace/multiple_review/.reviews/config.yaml.example
git commit -m "feat(super-review): update config example for v2"
```

---

## Task 11: 验证模板清理结果

**说明：** 开发相关模板已删除，本任务验证清理结果。

**已删除的模板：**
- `backend-code.md` - 后端代码审查
- `frontend-code.md` - 前端代码审查
- `code-vs-design.md` - 代码 vs 设计文档对比
- `code-vs-prd.md` - 代码 vs PRD 对比
- `generic.md` - 通用代码审查

**保留的模板：**
- `prd.md` - PRD 文档审查
- `beginner-tutorial.md` - 新手教程审查
- `expert-tutorial-review.md` - 专家教程审查
- `ui-compliance.md` - UI 一致性检查

**Step 1: 验证模板目录内容**

Run: `ls ~/.claude/skills/super-review/prompts/`
Expected: 只显示 4 个保留的模板 + unified-review.md（待创建）

**Step 2: 无需 Commit**

模板删除已在之前完成。

---

## Task 12: 创建模板说明文件

**Files:**
- Create: `~/.claude/skills/super-review/prompts/README.md`

**Step 1: 创建说明文件**

```markdown
# Super Review 模板目录

## 统一审查模板（V2）

- `unified-review.md` - 用于代码/Commit 的三阶段审查（一致性 + UI 一致性 + 探索性）

## 专用模板（保留）

以下模板用于特定类型的非代码内容审查：

| 模板 | 用途 |
|------|------|
| `prd.md` | PRD 产品需求文档审查 |
| `beginner-tutorial.md` | 新手教程审查 |
| `expert-tutorial-review.md` | 专家教程审查 |
| `ui-compliance.md` | UI 一致性检查（独立使用） |

## 模板选择逻辑

- 代码/Commit → `unified-review.md`（三阶段审查）
- PRD 文档 → `prd.md`
- 教程文档 → `beginner-tutorial.md` 或 `expert-tutorial-review.md`
- UI 设计稿（独立审查）→ `ui-compliance.md`
```

**Step 2: Commit**

```bash
git add ~/.claude/skills/super-review/prompts/README.md
git commit -m "docs(super-review): add prompts directory README"
```

---

## Task 13: 更新项目 README

**Files:**
- Modify: `/Users/yonghuizuo/workspace/multiple_review/README.md`

**Step 1: 读取现有 README**

Run: `cat /Users/yonghuizuo/workspace/multiple_review/README.md`

**Step 2: 更新 README，添加 V2 特性说明**

在现有内容基础上添加：

```markdown
## V2 新特性

### 统一审查模板

不再按内容类型选择不同模板，使用统一的三阶段审查流程：

1. **一致性审查 (Phase 1)**: 检查代码是否符合设计文档
2. **UI 一致性审查 (Phase 2)**: 检查前端代码是否符合 UI 规范
3. **探索性审查 (Phase 3)**: 自由发现问题（安全、性能、可维护性等）

### 固定文档路径规范

项目必须遵守以下文档路径约定：

| 文档类型 | 固定路径 |
|----------|----------|
| UI 设计规范 | `docs/design/ui-spec.md` |
| 设计文档 | `docs/design/` |
| 开发计划 | `docs/plans/` |

### 智能范围推断

主 Agent 自动从以下来源推断审查范围：
- Commit message
- `docs/plans/` 开发计划文档
- `docs/design/` 设计文档
- 代码变更目录结构

### 三评分体系

| 评分 | 含义 |
|------|------|
| `compliance_score` | 对设计文档的还原度 |
| `ui_compliance_score` | 对 UI 设计规范的还原度 |
| `quality_score` | 代码/内容质量 |

### 执行模式

```bash
# 默认：推断范围后确认
super-review HEAD

# 跳过确认
super-review HEAD --skip-confirm

# Workflow 注入范围
super-review HEAD --context:'{"objective":"..."}'
```
```

**Step 3: Commit**

```bash
git add /Users/yonghuizuo/workspace/multiple_review/README.md
git commit -m "docs: update README for super-review v2"
```

---

## Task 14: 集成测试 - 手动验证

**Step 1: 测试默认模式（需确认）**

在项目目录执行：
```bash
# 触发 super-review
# 预期：显示范围确认界面
```

**Step 2: 测试 --skip-confirm 模式**

```bash
# 预期：直接执行，不显示确认界面
```

**Step 3: 测试 --context 模式**

```bash
# 预期：使用注入的范围，直接执行
```

**Step 4: 验证输出**

检查：
- `summary.md` 包含三评分表格
- `meta.json` 包含新的 `review_scope`, `fixed_paths` 和 `execution_mode` 字段
- 每个 reviewer 结果包含 `compliance_score`, `ui_compliance_score` 和 `quality_score`

---

## 任务总结

| Task | 描述 |
|------|------|
| 1 | 创建统一审查模板 |
| 2 | 添加固定文档路径检查 |
| 3 | 添加范围推断逻辑 |
| 4 | 添加确认机制 |
| 5 | 修改模板选择逻辑 |
| 6 | 更新 subagent prompt（三阶段） |
| 7 | 更新汇总逻辑（三评分） |
| 8 | 更新 meta.json 结构 |
| 9 | 更新输出格式 |
| 10 | 更新配置文件示例 |
| 11 | 验证模板清理结果 |
| 12 | 创建模板说明文件 |
| 13 | 更新 README |
| 14 | 集成测试 |

**总计：14 个任务**
