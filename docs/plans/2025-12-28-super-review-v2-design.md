# Super Review V2 设计文档

## 概述

Super Review V2 是对现有 super-review skill 的重大升级，核心变化：

1. **统一审查模板** - 用一个通用模板替代多个专用模板
2. **三阶段审查** - 一致性审查 + UI 一致性审查 + 探索性审查
3. **智能范围推断** - 主 Agent 自动推断审查范围
4. **三评分体系** - compliance_score + ui_compliance_score + quality_score
5. **固定文档路径规范** - 项目必须遵守的文档路径约定（纪律）

## 设计理念

### 为什么用统一模板？

> "与其为每种内容设计专门模板，不如设计一个通用审查框架，让 LLM reviewer 自己理解内容类型并适应。"
>
> — 参考 Foundation Model 思路

旧方案（多模板）：
```
内容 → 选择模板 → 使用对应模板审查
后端代码 → backend-code.md
前端代码 → frontend-code.md
设计文档 → ??? (没有，fallback 到 generic)
```

新方案（统一模板）：
```
任何内容 → 统一审查流程 → reviewer 自适应执行三阶段
```

### 三种审查诉求

| 诉求 | 描述 | 性质 |
|------|------|------|
| **一致性审查** | 代码实现是否符合设计文档（PRD/架构） | 对比任务，有参照物 |
| **UI 一致性审查** | 前端代码是否符合 UI 设计规范 | 对比任务，有参照物 |
| **探索性审查** | 让 reviewer 自由发现问题 | 开放任务，依赖经验 |

合并成一个流程：三个阶段顺序执行。

---

## 固定文档路径规范（纪律）

**这是项目开发纪律，不容改变。**

| 文档类型 | 固定路径 | 说明 |
|----------|----------|------|
| UI 设计规范 | `docs/design/ui-spec.md` | 前端 UI 一致性审查的参照 |
| 设计文档 | `docs/design/` | 架构设计、技术设计 |
| 开发计划 | `docs/plans/` | 开发计划、实现方案 |
| PRD 文档 | `docs/prd/` | 产品需求文档（可选） |

**主 Agent 行为：**
1. 启动审查前，检查这些固定路径是否存在对应文档
2. 如果缺少必要文档（如前端变更但无 ui-spec.md），向用户确认后再继续
3. 将所有固定路径信息传递给 reviewers

---

## 核心设计

### 1. 审查范围确定

**来源优先级：**

| 优先级 | 来源 | 场景 |
|--------|------|------|
| 1 | 外部注入 (`--context`) | Workflow 调用 |
| 2 | 自主推断 | 用户手动调用 |

**自主推断的信息来源：**

| 优先级 | 来源 | 提取的信息 |
|--------|------|-----------|
| 1 | Commit message / PR description | 本次变更的目标 |
| 2 | `docs/plans/` 开发计划文档 | 当前阶段、任务范围 |
| 3 | `docs/design/` 设计文档 (PRD/架构) | 参照物，用于一致性审查 |
| 4 | 代码变更涉及的目录结构 | 推断影响的模块 |

**审查范围结构：**

```yaml
review_scope:
  # 本次变更的目标
  objective: "实现用户登录 API"

  # 包含的内容
  includes:
    - 登录 API 端点
    - 密码验证逻辑
    - JWT token 生成

  # 明确不在范围内的
  excludes:
    - 密码找回（Phase 2）
    - 邮箱验证（Phase 2）

  # 参照文档（如有）
  reference_docs:
    - docs/design/auth-design.md
    - docs/prd/user-auth-prd.md
```

### 2. 执行模式

| 调用方式 | 行为 |
|----------|------|
| `super-review HEAD` | 推断范围 → **展示确认** → 执行 |
| `super-review HEAD --skip-confirm` | 推断范围 → **直接执行** |
| `super-review HEAD --context:{...}` | 使用注入范围 → **直接执行** |

**默认模式（需确认）：**

```
┌────────────────────────────────────────┐
│ 📋 审查范围                            │
├────────────────────────────────────────┤
│ 目标: 实现用户登录 API                  │
│ 参照: docs/design/auth-design.md       │
│ 不含: 密码找回、邮箱验证                │
├────────────────────────────────────────┤
│ [确认执行] [修正范围] [取消]            │
└────────────────────────────────────────┘
```

### 3. 三阶段审查流程

```
┌─────────────────────────────────────────────┐
│  Phase 1: 一致性审查 (Compliance)           │
│  "实现是否符合设计？"                        │
├─────────────────────────────────────────────┤
│  1. 识别参照文档（docs/design/ 或 docs/plans/）│
│  2. 提取设计要点清单                         │
│  3. 逐项核对实现情况：                       │
│     - ✅ 已实现                              │
│     - ❌ 未实现（且在范围内）                │
│     - ⏭️ 跳过（不在本次范围内）              │
│     - ⚠️ 实现有偏差                         │
│  4. 输出：还原度评分 (compliance_score)      │
│                                             │
│  ⚠️ 如果没有参照文档，跳过此阶段             │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  Phase 2: UI 一致性审查 (UI Compliance)      │
│  "前端代码是否符合 UI 规范？"                │
├─────────────────────────────────────────────┤
│  触发条件：变更涉及前端文件                  │
│  (.tsx, .jsx, .vue, .css, .scss 等)         │
│                                             │
│  1. 读取 docs/design/ui-spec.md             │
│  2. 严格核对前端代码是否符合规范：           │
│     - 色彩系统                              │
│     - 字体排版                              │
│     - 间距系统                              │
│     - 组件使用                              │
│     - 图标与图片                            │
│  3. 输出：UI 还原度评分 (ui_compliance_score)│
│                                             │
│  ⚠️ 如果无前端变更或无 ui-spec.md，跳过     │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  Phase 3: 探索性审查 (Exploratory)          │
│  "还有什么问题是设计没覆盖的？"              │
├─────────────────────────────────────────────┤
│  必查维度：                                  │
│  - 正确性：逻辑是否正确？                    │
│  - 安全性：有无漏洞、敏感信息泄露？           │
│                                             │
│  可选维度（reviewer 自行判断）：             │
│  - 性能：有无明显瓶颈？                      │
│  - 可维护性：代码是否清晰易读？              │
│  - 边界情况：异常处理是否完善？              │
│  - 一致性：与项目现有风格是否一致？           │
│                                             │
│  4. 输出：质量评分 (quality_score)           │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  Output: 统一报告                           │
│  - P0/P1/P2 问题分级                        │
│  - compliance_score + ui_compliance_score   │
│    + quality_score                          │
└─────────────────────────────────────────────┘
```

### 4. 审查维度分层

| 层级 | 维度 | 要求 |
|------|------|------|
| **必查** | 正确性 | 逻辑是否正确？ |
| **必查** | 安全性 | 有无漏洞、敏感信息泄露？ |
| **可选** | 性能 | 有无明显瓶颈？ |
| **可选** | 可维护性 | 代码是否清晰易读？ |
| **可选** | 边界情况 | 异常处理是否完善？ |
| **可选** | 一致性 | 与项目现有风格是否一致？ |

### 5. 三评分体系

| 评分 | 含义 | 来源 |
|------|------|------|
| `compliance_score` | 对设计文档的还原度 | Phase 1 一致性审查 |
| `ui_compliance_score` | 对 UI 设计规范的还原度 | Phase 2 UI 一致性审查 |
| `quality_score` | 代码/内容质量 | Phase 3 探索性审查 |

**说明：**
- 如果没有参照文档（跳过 Phase 1），`compliance_score` 为 `null` 或 `N/A`
- 如果无前端变更或无 ui-spec.md（跳过 Phase 2），`ui_compliance_score` 为 `null` 或 `N/A`
- 三个评分独立，不做综合

---

## 完整 Reviewer Prompt

每个 reviewer 收到的完整 prompt 模板：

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

---

## 统一审查模板

`unified-review.md` 模板内容：

```markdown
# 审查模板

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

---

## 汇总报告格式

### 评分总览

```markdown
| Reviewer | Compliance | UI Compliance | Quality |
|----------|------------|---------------|---------|
| opus     | 8/10       | 7/10          | 7/10    |
| sonnet   | 9/10       | 8/10          | 6/10    |
| codex    | 7/10       | N/A           | 5/10    |
| gemini   | N/A        | N/A           | 8/10    |

**平均分**
- compliance_score: 8.0/10 (3/4 reviewers)
- ui_compliance_score: 7.5/10 (2/4 reviewers)
- quality_score: 6.5/10 (4/4 reviewers)
```

### meta.json 结构更新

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
    "includes": ["登录 API", "JWT 验证"],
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
      "ui_compliance_score_reason": "色彩系统使用正确，但间距有 2 处违规",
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
    "avg_compliance_score": 8.0,
    "avg_ui_compliance_score": 7.5,
    "avg_quality_score": 7.0,
    "p0_issues": 1,
    "p1_issues": 3
  }
}
```

---

## 执行流程更新

### 完整流程

```
┌─────────────────────────────────────────────┐
│  1. 确定审查内容                             │
│     - 用户指定 或 智能推断                   │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  2. 确定审查范围                             │
│     - 外部注入 > 自主推断                    │
│     - 来源：commit msg → 计划文档 → 设计文档  │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  3. 检查固定文档路径                          │
│     - 检查 docs/design/ui-spec.md           │
│     - 检查 docs/design/ 设计文档             │
│     - 检查 docs/plans/ 计划文档              │
│     - 如有缺失，向用户确认是否继续            │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  4. 确认范围（默认模式）                     │
│     - --skip-confirm 或 --context 跳过       │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  5. 检查 CLI 工具可用性                      │
│     - 跳过不可用的 reviewer                  │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  6. 创建结果目录                             │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  7. 并发启动 Reviewers                       │
│     - 传递完整 prompt（含固定路径信息）       │
│     - 每个 reviewer 自动执行三阶段审查       │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  8. 汇总结果                                 │
│     - 去重、分级、只保留 P0/P1               │
│     - 汇总三评分                             │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  9. 写入 meta.json + summary.md              │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  10. 输出结果给用户                          │
└─────────────────────────────────────────────┘
```

---

## 与 V1 的变化对比

| 方面 | V1 | V2 |
|------|----|----|
| 模板策略 | 多个专用模板，按内容类型选择 | 单一统一模板，reviewer 自适应 |
| 审查流程 | 单阶段 | 三阶段：一致性 + UI 一致性 + 探索性 |
| 范围确定 | 用户指定或简单推断 | 主 Agent 智能推断，支持外部注入 |
| 用户确认 | 只确认审查内容 | 确认完整审查范围 |
| 评分体系 | content_score 单一评分 | compliance_score + ui_compliance_score + quality_score |
| 执行模式 | 单一模式 | 默认确认 / --skip-confirm / --context |
| 文档路径 | 无约定 | 固定路径规范（纪律） |

---

## 模板策略

### 统一审查模板（用于代码审查）

V2 使用统一的 `unified-review.md` 模板进行代码审查，替代原有的多个开发相关模板。

**已删除的开发相关模板：**
- `backend-code.md` - 后端代码审查
- `frontend-code.md` - 前端代码审查
- `code-vs-design.md` - 代码 vs 设计文档对比
- `code-vs-prd.md` - 代码 vs PRD 对比
- `generic.md` - 通用代码审查

### 保留的专用模板（用于非代码内容）

以下模板保留，用于特定类型的非代码内容审查：

| 模板 | 用途 |
|------|------|
| `prd.md` | PRD 产品需求文档审查 |
| `beginner-tutorial.md` | 新手教程审查 |
| `expert-tutorial-review.md` | 专家教程审查 |
| `ui-compliance.md` | UI 一致性检查（独立使用） |

### 模板选择逻辑

```
审查内容类型判断：
├── 代码/Commit → 使用 unified-review.md（三阶段审查）
├── PRD 文档 → 使用 prd.md
├── 教程文档 → 使用 beginner-tutorial.md 或 expert-tutorial-review.md
└── UI 设计稿（独立审查）→ 使用 ui-compliance.md
```

---

## 待实现

1. 创建统一审查模板文件 (`unified-review.md`)
2. 更新 SKILL.md 执行流程和模板选择逻辑
3. 添加固定文档路径检查逻辑
4. 更新 meta.json 结构（添加 ui_compliance_score, fixed_paths）
5. 更新 summary.md 生成逻辑
6. 添加 --skip-confirm 和 --context 参数支持
