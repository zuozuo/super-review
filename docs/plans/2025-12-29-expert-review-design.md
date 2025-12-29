# Expert Review 设计文档

## 概述

`expert-review` 是一个多角色扮演审查工具，让 AI 扮演不同领域顶级专家的视角来评价同一份内容，通过多样性的观点碰撞产生更全面的洞见。

## 核心定位

| 属性 | 说明 |
|------|------|
| **功能名称** | `expert-review`（专家审查） |
| **触发词** | `expert-review`、`专家审查`、`多角色审查`、`专家评审` |
| **适用内容** | 通用（Prompt、技术文档、设计方案、代码等） |
| **与 super-review 关系** | 独立 skill，并列存在 |

**核心能力：**
- 主 agent 分析待审查内容，识别所属领域
- 自动选择该领域 5 位顶级专家（多样性优先：不同流派/视角）
- 并行启动 5 个 subagent，各自扮演一位专家进行审查
- 每位专家输出独立报告，最后汇总对比

**与 super-review 的区别：**
- **super-review**：多个 AI 模型审查 → 关注"谁在看"（不同模型的能力差异）
- **expert-review**：多个专家视角审查 → 关注"用什么视角看"（同一模型扮演不同角色）

## 执行流程

### Step 1: 确定审查内容

**优先级：**
1. 用户明确指定（文件/文本/commit）
2. 智能推断：
   - 检查 staged changes
   - 检查最近 commit
   - 如都无，询问用户

### Step 2: 领域识别

主 agent 分析内容，识别所属领域。

**示例映射：**
| 内容类型 | 识别领域 |
|----------|----------|
| ML 论文 | machine-learning |
| API 设计文档 | software-architecture |
| Prompt 提示词 | prompt-engineering |
| 前端组件 | frontend-development |
| 商业计划书 | business-strategy |

### Step 3: 专家选择

**选择策略：预设为主 + AI 补位**

1. 查找 `.reviews/experts.yaml` 中该领域的预设专家
2. 如果预设专家不足 5 位，AI 自动补充
3. 补充时遵循多样性原则：避免与预设重复或视角雷同

**多样性原则（AI 选择/补充时遵循）：**
- 覆盖不同流派：理论派、工程派、产品派、批评者、跨界者等
- 避免同质化：不选择观点/背景过于相似的专家
- 考虑互补性：确保能覆盖不同审查维度

**用户确认（默认模式）：**
```
┌────────────────────────────────────────┐
│ 🎭 专家阵容                            │
├────────────────────────────────────────┤
│ 领域：机器学习                          │
│                                        │
│ 1. Ilya Sutskever (理论派)     [预设]   │
│ 2. Andrej Karpathy (工程派)    [预设]   │
│ 3. 吴恩达 (教育派)             [预设]   │
│ 4. Yann LeCun (批评者)         [AI补充] │
│ 5. Fei-Fei Li (跨界者)         [AI补充] │
├────────────────────────────────────────┤
│ [确认执行] [更换专家] [取消]            │
└────────────────────────────────────────┘
```

**跳过确认：** `--skip-confirm`

### Step 4: 并行审查

使用 Task tool 并行启动 5 个 subagent，每个扮演一位专家。

**Subagent Prompt 模板：**
```
你现在是 {{expert.name}}。

## 你的背景
{{expert.perspective}}

## 你的审查风格
请以 {{expert.name}} 的思维方式、知识背景和表达风格来审查以下内容。
考虑：
- 这位专家会关注什么？
- 这位专家的评判标准是什么？
- 这位专家会如何表达观点？

## 待审查内容
{{content}}

## 输出要求
1. 以第一人称（我）输出
2. 体现该专家的独特视角和风格
3. 给出具体的评价和建议
4. 指出优点和可改进之处

请将审查结果写入：{{output_file}}
```

**并行执行：** 5 个 Task tool 调用在单个消息中同时发起。

### Step 5: 汇总报告

读取 5 份独立报告，生成汇总：

1. **提取共识**：多位专家都认同的观点
2. **标注分歧**：专家之间的不同看法，列出各自立场
3. **综合建议**：基于所有专家意见的行动建议

## 配置文件

### 专家预设：`.reviews/experts.yaml`

```yaml
# 领域专家预设配置
# 每个领域可预设若干专家，不足 5 位时 AI 自动补充

domains:
  machine-learning:
    description: "机器学习、深度学习、AI 研究"
    experts:
      - name: "Ilya Sutskever"
        perspective: "理论派，追求简洁优雅的数学本质，关注 scaling laws 和涌现能力"
      - name: "Andrej Karpathy"
        perspective: "工程派，注重实践和教学，擅长把复杂概念讲清楚"
      - name: "吴恩达"
        perspective: "教育派，关注易懂性和普及，强调系统性学习路径"

  prompt-engineering:
    description: "提示词工程、LLM 应用"
    experts:
      - name: "Anthropic 提示词工程师"
        perspective: "安全与对齐优先，注重清晰度和边界控制"
      - name: "OpenAI 研究员"
        perspective: "能力边界探索，追求任务完成效果最大化"

  software-architecture:
    description: "软件架构、系统设计"
    experts:
      - name: "Martin Fowler"
        perspective: "重构与模式，追求代码可读性和可维护性"
      - name: "Robert C. Martin (Uncle Bob)"
        perspective: "SOLID 原则，强调代码整洁和职责分离"

  frontend-development:
    description: "前端开发、UI/UX"
    experts:
      - name: "Dan Abramov"
        perspective: "React 核心思想，关注心智模型和开发者体验"
      - name: "Evan You"
        perspective: "渐进式框架理念，注重 API 简洁性"

  # 可继续添加更多领域...
```

## 输出格式

### 输出目录结构

```
.reviews/<content>_<timestamp>/
├── review_ilya-sutskever.md      # 各专家独立报告
├── review_andrej-karpathy.md
├── review_andrew-ng.md
├── review_yann-lecun.md
├── review_fei-fei-li.md
├── summary.md                    # 汇总报告
└── meta.json                     # 元数据
```

### 独立报告格式（review_*.md）

```markdown
# {{expert.name}} 的审查意见

## 专家视角
{{expert.perspective}}

---

## 审查意见

（以该专家第一人称风格撰写的审查内容）

## 优点

...

## 可改进之处

...

## 具体建议

...
```

### 汇总报告格式（summary.md）

```markdown
## 专家审查汇总

### 审查内容
- 类型：{{content_type}}
- 领域：{{domain}}
- 文件/内容：{{target}}

### 专家阵容

| 专家 | 视角/流派 | 来源 | 状态 | 耗时 |
|------|----------|------|------|------|
| Ilya Sutskever | 理论派 | 预设 | ✅ | 32s |
| Andrej Karpathy | 工程派 | 预设 | ✅ | 28s |
| 吴恩达 | 教育派 | 预设 | ✅ | 35s |
| Yann LeCun | 批评者 | AI补充 | ✅ | 30s |
| Fei-Fei Li | 跨界者 | AI补充 | ✅ | 33s |

### 共识点
（多位专家都认同的观点）

1. **观点 1** [Ilya, Karpathy, 吴恩达]
   - 具体描述...

2. **观点 2** [全员共识]
   - 具体描述...

### 分歧点
（专家之间的不同看法）

1. **话题：XXX**
   - Ilya 认为：...
   - LeCun 认为：...
   - 分歧本质：...

### 综合建议
（基于所有专家意见的行动建议）

1. 优先处理：...
2. 建议改进：...
3. 可以保留：...
```

### 元数据格式（meta.json）

```json
{
  "id": "my-prompt_20251229_143052",
  "timestamp": "2025-12-29T14:30:52+08:00",
  "review_target": {
    "type": "file",
    "value": "prompts/my-prompt.md"
  },
  "domain": "prompt-engineering",
  "experts": [
    {
      "name": "Anthropic 提示词工程师",
      "perspective": "安全与对齐优先",
      "source": "preset",
      "status": "success",
      "duration_seconds": 32.5
    },
    {
      "name": "OpenAI 研究员",
      "perspective": "能力边界探索",
      "source": "preset",
      "status": "success",
      "duration_seconds": 28.1
    },
    {
      "name": "Simon Willison",
      "perspective": "实践应用派",
      "source": "ai_generated",
      "status": "success",
      "duration_seconds": 35.2
    }
  ],
  "summary": {
    "total_experts": 5,
    "success_count": 5,
    "failed_count": 0,
    "timeout_count": 0,
    "consensus_points": 3,
    "divergence_points": 2
  }
}
```

## 使用示例

### 示例 1：审查 Prompt 文件

```bash
expert-review prompts/my-agent-prompt.md
```

执行流程：
1. 读取文件内容
2. 识别领域：prompt-engineering
3. 选择专家（预设 2 位 + AI 补充 3 位）
4. 展示专家阵容，等待确认
5. 并行审查
6. 输出汇总

### 示例 2：审查设计文档（跳过确认）

```bash
专家审查 docs/design/auth-design.md --skip-confirm
```

### 示例 3：审查最近 commit

```bash
expert-review HEAD
```

### 示例 4：智能推断

```bash
多角色审查
```
（无指定内容时，推断 staged changes 或最近 commit）

## 技术实现要点

### 与 super-review 的复用

| 组件 | 复用情况 |
|------|----------|
| 审查内容确定逻辑 | ✅ 完全复用 |
| 结果目录创建 | ✅ 完全复用 |
| 并行 subagent 机制 | ✅ 复用 Task tool 调用模式 |
| 汇总报告生成 | ⚠️ 部分复用（结构不同） |
| 配置文件 | ❌ 独立（experts.yaml vs config.yaml） |
| Prompt 模板 | ❌ 独立（角色扮演 vs 代码审查） |

### Subagent 模型选择

所有专家使用同一模型（建议 `sonnet`），因为：
- 角色扮演主要靠 prompt 差异，而非模型差异
- 统一模型便于对比（排除模型能力变量）
- 成本可控

如需配置，可在 `.reviews/experts.yaml` 中添加全局设置：

```yaml
settings:
  model: sonnet  # 默认使用 sonnet
  timeout: 120
```

## 后续迭代方向（非本期范围）

1. **圆桌讨论模式**：专家可以相互回应，产生多轮对话
2. **自定义专家**：用户临时指定虚构专家或特定人物
3. **专家评分**：为每位专家的审查质量打分
4. **历史学习**：根据用户反馈优化专家选择策略
