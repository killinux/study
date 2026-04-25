# 11 Agent Memory Retrieval 专题

> 斯坦福小镇中 Retrieval 是连接"记忆"和"行动"的关键桥梁。
> 本文以 MECE 原则梳理这个子方向的完整论文脉络。

---

## MECE 分类总览

Agent Memory Retrieval 可以从两个正交维度进行 MECE 拆分：

```
维度一：检索信号（用什么来检索）
├── A. 语义相关性（Relevance）     → 向量相似度
├── B. 时间衰减（Recency）         → 越近越重要
├── C. 重要性评分（Importance）     → LLM 打分
└── D. 多信号融合（Hybrid）         → 加权组合 A+B+C+更多

维度二：记忆结构（从什么结构里检索）
├── I.   扁平流（Flat Stream）      → 按时间排列的列表
├── II.  分层存储（Hierarchical）    → 短期/长期/归档多层
├── III. 图结构（Graph-based）      → 知识图谱/关系网络
└── IV.  数据库（Database-backed）  → SQL/结构化查询
```

**交叉矩阵**：

| | I. 扁平流 | II. 分层 | III. 图结构 | IV. 数据库 |
|---|---------|---------|-----------|----------|
| **A. 语义** | DPR, Contriever | RAG | AriGraph | - |
| **B. 时间** | 原版小镇 | MemGPT | Zep | - |
| **C. 重要性** | 原版小镇 | Hindsight | - | - |
| **D. 融合** | **原版小镇** ★ | **A-Mem** | **MemR3** | **ChatDB** |

---

## 一、按检索信号分类

### A. 语义相关性检索（Relevance-based）

最基础的方式：把记忆编码为向量，用 cosine similarity 检索最相关的 top-k。

| 论文 | 年份 | 方法 | 链接 |
|------|------|------|------|
| DPR (Dense Passage Retrieval) | 2020 | 双塔编码器，query 和 passage 分别编码后计算相似度 | [arxiv](https://arxiv.org/abs/2004.04906) |
| Contriever | 2022 | 无监督对比学习训练的密集检索器 | [arxiv](https://arxiv.org/abs/2112.09118) |
| Generative Agents (语义维度) | 2023 | 用 text-embedding-ada-002 编码记忆，cosine 检索 | [arxiv](https://arxiv.org/abs/2304.03442) |

**局限**：纯语义检索会捞出"相关但不重要"的记忆，忽略时间和重要性。

### B. 时间衰减检索（Recency-based）

近期记忆权重更高，模拟人类的"近因效应"。

```
recency_score = e^(-λ × hours_since_last_access)
```

| 论文 | 年份 | 方法 | 链接 |
|------|------|------|------|
| Generative Agents (时间维度) | 2023 | 指数衰减函数，衰减因子 0.995 | [arxiv](https://arxiv.org/abs/2304.03442) |
| MemoryBank | 2023 | 引入艾宾浩斯遗忘曲线，动态更新记忆强度 | [arxiv](https://arxiv.org/abs/2305.10250) |
| Temporal Semantic Memory | 2025 | 时间感知的个性化检索，区分长期稳定偏好和短期变化 | [arxiv](https://arxiv.org/abs/2601.07468) |

### C. 重要性评分检索（Importance-based）

用 LLM 对每条记忆打重要性分（1-10），区分琐事和关键事件。

```
Prompt: "On a scale of 1-10, rate the poignancy of: [memory]"
刷牙 → 1, 分手 → 9
```

| 论文 | 年份 | 方法 | 链接 |
|------|------|------|------|
| Generative Agents (重要性维度) | 2023 | LLM 打分 1-10，静态分配 | [arxiv](https://arxiv.org/abs/2304.03442) |
| Hindsight | 2025 | 区分客观事实和主观观点，带置信度分数的动态重要性 | [arxiv](https://arxiv.org/abs/2512.12818) |
| Humanoid Agents | 2023 | 加入生理需求权重（饥饿/能量），影响记忆检索优先级 | [arxiv](https://arxiv.org/abs/2310.05418) |

### D. 多信号融合检索（Hybrid）

**斯坦福小镇的核心创新就在这里**——不是单一信号，而是加权融合：

```
score = α × recency + β × importance + γ × relevance
```

| 论文 | 年份 | 融合方式 | 链接 |
|------|------|---------|------|
| **Generative Agents** ★ | 2023 | 三因子加权（recency + importance + relevance） | [arxiv](https://arxiv.org/abs/2304.03442) |
| SCM (Self-Controlled Memory) | 2023 | 记忆流 + 控制器，动态调整检索策略 | [arxiv](https://arxiv.org/abs/2304.13343) |
| A-Mem | 2025 | Zettelkasten 式关联网络，动态索引 + 语义 + 关系链接 | [arxiv](https://arxiv.org/abs/2502.12110) |
| MemR3 | 2025 | 路由器在 retrieve/reflect/answer 三种动作间切换，带全局证据追踪 | [arxiv](https://arxiv.org/abs/2512.20237) |
| AgeMem | 2026 | 将 LTM/STM 管理作为 tool-based actions 集成到 agent 策略中 | [arxiv](https://arxiv.org/abs/2601.01885) |

---

## 二、按记忆结构分类

### I. 扁平流（Flat Memory Stream）

**斯坦福小镇的原始设计**：所有记忆按时间顺序存在一个列表中，检索时遍历打分。

```
[t1: 起床] → [t2: 做早餐] → [t3: 遇到John] → [t4: 聊天] → ...
```

| 论文 | 年份 | 特点 | 链接 |
|------|------|------|------|
| **Generative Agents** | 2023 | 只追加不删除，三因子检索 | [arxiv](https://arxiv.org/abs/2304.03442) |
| Reflexion | 2023 | episodic memory buffer，存反思文本 | [arxiv](https://arxiv.org/abs/2303.11366) |
| RAISE | 2023 | 双层记忆流（短期对话 + 长期经验） | [arxiv](https://arxiv.org/abs/2401.02777) |

**优点**：简单直观，实现容易
**缺点**：记忆无限增长 → 检索 O(n) 变慢，无法结构化关联

### II. 分层存储（Hierarchical Memory）

受操作系统虚拟内存启发，将记忆分为多个层级：

```
┌─────────────┐  快但小
│ 工作记忆     │  ← 当前上下文窗口（Cache）
├─────────────┤
│ 短期记忆     │  ← 最近的对话/观察（RAM）
├─────────────┤
│ 长期记忆     │  ← 向量数据库存储（Disk）
├─────────────┤
│ 归档/压缩    │  ← 摘要后的历史（Archive）
└─────────────┘  慢但大
```

| 论文 | 年份 | 特点 | 链接 |
|------|------|------|------|
| **MemGPT / Letta** | 2023 | OS 式虚拟内存分页，自动在层级间移动数据 | [arxiv](https://arxiv.org/abs/2310.08560) |
| Mem0 | 2025 | 增量摘要 + 去重 + 事实提取，生产级记忆层 | [arxiv](https://arxiv.org/abs/2504.19413) |
| ByteRover | 2026 | LLM 策展的层次化上下文，自动组织记忆层级 | [arxiv](https://arxiv.org/abs/2604.01599) |
| Hindsight | 2025 | 分离事实/观点，Profile-conditioned 分层存储 | [arxiv](https://arxiv.org/abs/2512.12818) |
| Memory OS | 2025 | 将记忆管理完全抽象为操作系统接口 | [arxiv](https://arxiv.org/abs/2506.06326) |
| Multi-Layered Memory | 2026 | 实验对比不同层级设计对长期上下文保持的影响 | [arxiv](https://arxiv.org/abs/2603.29194) |

### III. 图结构（Graph-based Memory）

用知识图谱或关系网络组织记忆，支持多跳推理和关系查询。

```
[Isabella] ──knows──→ [John]
    │                    │
  works_at            lives_in
    │                    │
    ▼                    ▼
[Café]              [Oak Street]
```

| 论文 | 年份 | 特点 | 链接 |
|------|------|------|------|
| AriGraph | 2024 | 构建融合语义+episodic记忆的图，多跳检索 | [arxiv](https://arxiv.org/abs/2407.04363) |
| Zep | 2025 | 时间感知知识图谱，支持语义+时间混合查询 | [arxiv](https://arxiv.org/abs/2501.13956) |
| Graph-based Agent Memory Survey | 2026 | 系统综述图结构在 Agent 记忆中的角色 | [arxiv](https://arxiv.org/abs/2602.05665) |
| Trainable Graph Memory | 2025 | 可训练的图记忆，从经验中学习策略 | [arxiv](https://arxiv.org/abs/2511.07800) |

**优点**：支持关系推理（"Isabella 认识的人中谁住在 Oak Street？"）
**缺点**：图构建和维护成本高，需要实体/关系抽取

### IV. 数据库支撑（Database-backed Memory）

用结构化数据库存储记忆，通过 SQL 或结构化查询检索。

| 论文 | 年份 | 特点 | 链接 |
|------|------|------|------|
| ChatDB | 2023 | 用 SQL 数据库作为 LLM 的符号记忆，生成 SQL 查询检索 | [arxiv](https://arxiv.org/abs/2306.03901) |

**优点**：精确查询（"昨天下午3点我和谁说过话？"），无模糊匹配
**缺点**：需要预定义 schema，灵活性低

---

## 三、关键综述论文（入口）

| 综述 | 年份 | 关注点 | 链接 |
|------|------|--------|------|
| A Survey on the Memory Mechanism of LLM-based Agents | 2024 | **最推荐的入门综述**，系统覆盖记忆的读/写/管理 | [arxiv](https://arxiv.org/abs/2404.13501) |
| Memory in the Age of AI Agents | 2025 | 从形式/功能/动态三维度分析，区分事实/经验/工作记忆 | [arxiv](https://arxiv.org/abs/2512.13564) |
| From Human Memory to AI Memory | 2025 | 连接认知科学和AI记忆，参数记忆 vs 非参数记忆 | [arxiv](https://arxiv.org/abs/2504.15965) |
| Rethinking Memory Mechanisms of Foundation Agents | 2026 | 最新综述，覆盖规划/工具/多模态场景下的记忆 | [arxiv](https://arxiv.org/abs/2602.06052) |
| Diagnosing Retrieval vs. Utilization Bottlenecks | 2026 | **关键发现**：检索方法比写入策略影响大20个百分点 | [arxiv](https://arxiv.org/abs/2603.02473) |

---

## 四、演进时间线

```
2020  DPR                    密集检索奠基
  │
2022  Contriever             无监督密集检索
  │
2023  ★ Generative Agents    三因子融合检索（开山之作）
  │   Reflexion              episodic memory buffer
  │   MemGPT/Letta           OS式分层记忆
  │   ChatDB                 SQL符号记忆
  │   SCM                    自控制记忆流
  │   MemoryBank             遗忘曲线动态强度
  │
2024  Survey (Memory Mech.)  首篇记忆机制综述
  │   AriGraph               图结构+episodic记忆
  │
2025  A-Mem                  Zettelkasten式自组织
  │   MemR3                  反思式检索路由
  │   Mem0                   生产级记忆层
  │   Hindsight              事实/观点分离
  │   Zep                    时间感知知识图谱
  │   Memory OS              记忆操作系统抽象
  │   Trainable Graph Mem    可训练图记忆
  │   Survey (Age of Agents) 形式/功能/动态综述
  │
2026  AgeMem                 LTM/STM统一策略学习
  │   ByteRover              层次化上下文策展
  │   Retrieval Bottleneck   检索 vs 利用瓶颈诊断
  │   Graph Memory Survey    图记忆综述
  │   Multi-Layered Eval     分层架构实验对比
```

---

## 五、核心发现与趋势

### 发现 1：检索比写入更重要
> "检索方法是决定性因素，不同检索方法的准确率差距达 20 个百分点，而写入策略的差距仅 3-8 个百分点。"  — Diagnosing Retrieval vs. Utilization (2026)

**含义**：优化"怎么找"比优化"怎么存"回报更大。

### 发现 2：从静态评分到动态路由
- **2023 (小镇)**：固定权重的三因子加权
- **2025 (MemR3)**：路由器动态选择 retrieve/reflect/answer
- **2026 (AgeMem)**：将记忆操作作为可学习的 tool actions

趋势：**检索策略本身在变成可学习的**。

### 发现 3：从扁平到结构化
- **2023**：扁平列表 + 向量检索（小镇）
- **2024-25**：图结构 + 关系推理（AriGraph, Zep）
- **2025-26**：多层混合结构（ByteRover, Memory OS）

趋势：**记忆结构在向操作系统和知识图谱的方向演进**。

### 发现 4：反思是高级检索
小镇中的 Reflection 本质上是**对检索结果的再加工**——从具体观察中提炼抽象认知，存回记忆流后在未来被检索到。这不是独立于检索的机制，而是**检索的增强回路**。

---

## 六、推荐阅读路径

```
入门（理解问题）：
  Generative Agents 原文 Section 3.2 → Memory Survey (2404.13501)

深入（掌握方法）：
  扁平流：Generative Agents → Reflexion → SCM
  分层：MemGPT → Mem0 → Memory OS
  图结构：AriGraph → Zep → Graph Memory Survey

前沿（把握趋势）：
  A-Mem → MemR3 → AgeMem → Retrieval Bottleneck 论文
```
