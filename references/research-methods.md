# 网上调研方法论 — Research Methods

> **关键词索引：** GitHub调研 / 专业规范 / Stars筛选 / 优点提炼 / 缺点甄别 / 合入清单 / 信息源优先级 / 规范提炼
>
> **参考来源（调研方法论引用）：**
> - [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)（26.3k⭐，提示词迭代评估机制）
> - [bsong2015/prompt-frameworks](https://github.com/bsong2015/prompt-frameworks)（57框架知识库）
> - Anthropic Agent Skills（渐进式上下文披露设计）
> - Braintrust AI Evaluation（四维评估体系）
> - [yoshihyoda/prompt-optimizer-skill](https://github.com/yoshihyoda/prompt-optimizer-skill)（评分机制参考）

## 使用说明

调研前先明确调研目标 → 选择合适的搜索策略 → 甄别信息质量 → 提炼合入 → 记录来源。

---

## 一、GitHub 类似技能调研

### 搜索策略

**搜索语法：**
```
site:github.com [技能关键词] "skill" OR "agent" "prompt" "SKILL.md"
site:github.com [领域] "AI skill" framework optimization
```

**筛选标准：**

| 标准 | 权重 | 说明 |
|------|------|------|
| Stars 数 | 高 | ≥100 ⭐优先；10-100 ⭐参考；<10 ⭐快速浏览 |
| 更新时间 | 高 | 6个月内更新优先；1年内可用；>1年需谨慎 |
| README 完整性 | 中 | 是否有完整说明、示例、安装方式 |
| 文件结构 | 中 | 是否有 SKILL.md、references/、scripts/ 等规范结构 |
| Issue/PR 活跃度 | 低 | 反映社区维护程度 |

### 甄别流程

```
Step 1: 克隆/读取目标仓库 README.md 和 SKILL.md
Step 2: 快速扫描结构，确认与待优化技能属于同一领域
Step 3: 精读其 SKILL.md，记录：
  ✅ [优点]: [具体做法] → [可借鉴形式]
  ❌ [缺点/踩坑]: [具体问题] → [如何避免]
Step 4: 分类整理到调研报告
```

### 调研报告格式

```markdown
## GitHub 调研报告 — [技能领域]

### 参考项目（Top 5）

| # | 项目名 | Stars | 链接 | 核心功能 | 优点提炼 | 可借鉴点 |
|---|--------|------|------|---------|---------|----------|
| 1 | ... | 26.3k | url | 迭代优化 | 隐私优先 | 评估对比机制 |
| 2 | ... | ... | ... | ... | ... | ... |

### 优点合入清单
| # | 优点 | 来源项目 | 融入方式 | 涉及文件 |
|---|------|---------|---------|----------|
| 1 | 多模型评估机制 | prompt-optimizer | 新增"模型适配性测试"子流程 | SKILL.md 模块二 |
| 2 | 渐进式信息披露 | prompt-frameworks | references/ 按需读取索引设计 | references/ |

### 缺点/踩坑清单
| # | 踩坑 | 来源项目 | 目标技能规避方案 |
|---|------|---------|----------------|
| 1 | CORS限制 | prompt-optimizer | 注明跨域限制场景 |
```

---

## 二、专业规范调研

### 搜索关键词策略

**按领域选择关键词：**

| 技能领域 | 搜索关键词 |
|----------|-----------|
| 提示词优化 | "prompt engineering best practices" "prompt optimization framework" |
| AI Agent | "agent skill design patterns" "agentic workflow" "MCP" |
| 记忆系统 | "AI memory management" "context window optimization" |
| 工作流 | "agent workflow patterns" "tool calling best practices" |
| 安全 | "AI skill security" "prompt injection defense" "sandboxing" |
| 版本管理 | "semantic versioning AI" "skill changelog standards" |

### 信息源优先级

| 优先级 | 来源 | 说明 |
|--------|------|------|
| P0 | GitHub 热门仓库（≥500 ⭐） | 经过社区验证 |
| P1 | 官方文档（OpenAI/Anthropic/Google） | 权威来源 |
| P1 | 专业博客（知名AI研究者） | 有深度分析 |
| P2 | 社区讨论（Reddit/HN/Discord） | 众包经验 |
| P3 | 一般博客/教程 | 需甄别质量 |

### 规范提炼流程

```
Step 1: 搜索并收集 ≥3 个不同来源的规范描述
Step 2: 识别共识点（多数来源一致认可的做法）
Step 3: 识别争议点（不同来源有分歧的做法）
Step 4: 共识点 → 直接合入技能
Step 5: 争议点 → 作为「专家研讨」议题，交给多角色讨论裁定
Step 6: 整理为 references/ 中的专项文档
```

### 规范文档格式

```markdown
# [领域]专业规范 — 来源汇编

## 核心共识（多来源一致）
| # | 规范 | 来源 | 融入方式 |
|---|------|------|----------|
| 1 | ... | GitHub#xxx / 官方文档 / ... | ... |

## 争议点（来源分歧）
| 争议 | 各方立场 | 推荐做法 |
|------|---------|----------|
| ... | ... | ... |

## 参考来源
1. [来源1名称](链接) — 核心观点：[...]
2. [来源2名称](链接) — 核心观点：[...]
```

---

## 三、调研质量标准

**合格调研标准：**
- ✅ GitHub 参考项目 ≥3 个（热门项目优先）
- ✅ 专业规范来源 ≥2 个（不同类型来源）
- ✅ 每条优缺点有具体原文/截图佐证
- ✅ 每条借鉴点有明确的融入方案（涉及哪个文件、哪个模块）
- ✅ 拒绝借鉴的条目有理由说明

**不合格调研（需返工）：**
- ❌ 只有 1 个参考项目
- ❌ 优点描述泛泛而谈（"功能很全面"等）
- ❌ 没有明确融入方案（"可以考虑"不算）
- ❌ 所有参考项目 Stars 都 <10 ⭐

---

## 四、调研输出规范

最终调研报告必须包含：

1. **GitHub 调研报告**（按上述格式）
2. **专业规范汇编**（按领域整理）
3. **合入清单**（明确每个合入点对应哪个文件）
4. **参考来源列表**（所有引用必须附链接）

调研报告作为独立文件输出，可选择性追加到待优化技能的 references/ 中（新增 `research-YYYY-MM-DD.md`）。
