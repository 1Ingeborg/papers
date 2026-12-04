# Meta-Harness（**COLM 2026**）

![image-20261202224006969](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261202224006969.png)

## **Abstract**

目前 Harness 在很大程度上仍依赖人工设计，而现有的文本优化器（Text Optimizer）并不适合这一场景，因为它们对反馈信息（feedback）进行了**过度压缩：要么不保留历史记忆，要么仅依赖标量分数（Scalar Score），要么将反馈限制在简短的模板或摘要之中**。

我们提出了 **Meta-Harness**，**一个用于搜索 Harness 代码的外层优化系统（Outer-loop System）**。该系统采用一个具备 Agent 能力的候选生成器（Agentic Proposer），通过文件系统访问所有历史候选harness的源代码、评估分数和执行轨迹。

---

个人理解：

**Meta-Harness 更准确地说是一种 Autonomous Harness Optimization（自主 Harness 优化）框架，而不是严格意义上的 Recursive Self-Improvement（递归自我改进）框架。**

它的 Harness 可以变得越来越强，但负责优化 Harness 的 Proposer 本身并没有被进化。所以 Proposer 选择了一个强大的外部harness 和 模型（Claude Code + Opus 4.6）

本质上是一种真正的 Agentic Search + Agentic Optimization

## **Introduction**

Harness Engineering 十分重要，它在很大程度上仍依赖人工完成：开发人员检查失败案例、调整启发式策略，并在少量设计方案上进行迭代。在本文中，我们研究这一过程本身是否能够实现自动化。

一个自然的切入点是近期有关**文本优化（Text Optimization）** 的研究，因为 Harness Engineering 同样涉及利用先前尝试所产生的反馈，迭代改进文本和代码产物。然而，这些方法并不适合 Harness Engineering，因为它们通常依赖短时间跨度的反馈，或者经过高度压缩的反馈：

- 一些方法仅以当前候选方案为条件进行优化 [OPRO; TextGrad]；；
- 一些方法主要依赖标量分数（Scalar Scores）[AlphaEvolve]；**（但实际上，Meta-Harness也要依赖标量分数）**
- 另一些方法则将反馈限制为简短的模板或由 LLM 生成的摘要 [GEPA]。

Harness 的作用具有长时间跨度（Long Horizon）：关于存储什么信息、何时检索信息以及如何呈现信息的一次决策，可能在许多推理步骤之后才对模型行为产生影响。

**经过压缩的反馈往往会丢失关键的信息，使优化器无法将下游的失败追溯到早期的 Harness 决策。**

在若干具有代表性的Text Optimization所研究的任务中，每个优化步骤可获得的上下文信息量仅为 100 至 30,000 Tokens（见表 1），远远低于 Harness 搜索所涉及的信息规模。

![image-20261201130923922](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201130923922.png)

---

**Table 1：文本优化方法及其设置的比较**

| 方法                  | 历史访问范围 | 日志内容                    | 每轮评估产生的 Token 数 |
| --------------------- | ------------ | --------------------------- | ----------------------- |
| OPRO [51]             | 历史窗口     | 历史（候选解，分数）对      | 2K                      |
| TextGrad [53]         | 最近一次     | 当前优化对象的文本反馈      | 15K                     |
| AlphaEvolve [35]      | 历史窗口     | 程序数据库与评估分数        | 22K                     |
| GEPA [1]              | 摘要         | 来自 Rollout 轨迹的反思反馈 | 8K                      |
| Feedback Descent [26] | 摘要         | 比较结果与文本反馈          | 12K                     |
| TTT-Discover [54]     | 历史窗口     | 先前候选解的片段            | 26K                     |
| **Meta-Harness**      | **完整历史** | **所有日志与分数**          | **10M**                 |



![image-20261201131219092](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201131219092.png)

为了解决这一局限，我们提出了 **Meta-Harness**，一种通过端到端搜索优化 Harness 的 Agentic Harness（见图 2）。

它的 Proposer 是一个外部强大的 Coding Agent。而选择 Coding Agent 而不是原始 LLM 非常重要，因为历史经验的信息量很快就会超过模型的上下文窗口限制。因此，**Proposer 必须自主决定检查哪些信息，并通过与代码库直接交互来验证代码修改。** Meta-Harness 的关键设计选择是：**通过文件系统（Filesystem）开放完整的历史经验，使 Proposer 能够有选择地检查历史原始代码和执行轨迹，而不是基于经过压缩的候选方案摘要进行优化。** 对于每一个历史候选 Harness，文件系统都会保存其**源代码、评估分数和执行轨迹**。Proposer 使用 `grep` 和 `cat` 等标准文件操作检索这些信息，而不是将所有信息作为单个 Prompt 一次性输入模型。

---

TextGrad 和 GEPA，它们着重研究的是**如何生成有价值的优化feedback**。

而 Meta-Harness 换了一个思路：不提前规定feedback应该是什么，而是让 Agent 自己从原始数据中寻找反馈。

## **Related Work**

**Search（搜索）**

Meta-Harness 并试图减少人类对整个搜索过程的预先约束，将更多决策交给 Coding Agent。跟 DGM 和 HGM之类的启发式搜索不一样，Meta-Harness 可以理解成使用了 agentic search

| 论文                                                         | 时间 | 搜索对象            | 搜索机制                 |
| ------------------------------------------------------------ | ---- | ------------------- | ------------------------ |
| [Evolution through Large Models（ELM）](https://arxiv.org/abs/2206.08896?utm_source=chatgpt.com) [27] | 2022 | 程序代码            | LLM Mutation + Evolution |
| [FunSearch](https://www.nature.com/articles/s41586-023-06924-6?utm_source=chatgpt.com) [39] | 2023 | 固定框架中的函数    | Evolutionary Search      |
| [Automated Design of Agentic Systems（ADAS）](https://arxiv.org/abs/2408.08435?utm_source=chatgpt.com) [20] | 2024 | Agent 设计          | Meta Agent Search        |
| [AFlow](https://arxiv.org/abs/2410.10762?utm_source=chatgpt.com) [58] | 2024 | Agent Workflow      | MCTS                     |
| [MemEvolve](https://arxiv.org/abs/2512.18746?utm_source=chatgpt.com) [57] | 2025 | Memory 内容与架构   | Meta-Evolution           |
| [ALMA](https://arxiv.org/abs/2602.07755?utm_source=chatgpt.com) [50] | 2026 | Agent Memory Design | Open-ended Search        |
| **Meta-Harness**                                             | 2026 | 完整任务 Harness    | Agentic Search           |

这种思路跟 ADAS 的想法很像

## **Meta-Harness: A Harness for Optimizing Harnesses**

Meta-Harness 的核心思想是：在 Harness 优化过程中，允许 Proposer 通过文件系统有选择地检查历史代码和执行轨迹，比依赖有损摘要（Lossy Summaries）或额外的人工设计搜索结构更加有效。

Meta-Harness 本身也是一个 Harness（因此得名），因为它决定了 Proposer 模型在搜索过程中能够看到哪些信息。除非特别说明，**下文中的 Harness 均指正在被优化的 Harness**。

### **Objective**

我们的目标很简单：找到一个 Harness，使底层模型在目标任务分布（target task distribution）上获得最佳性能。

其他没什么好说的，就是定义问题之类的，感觉没什么。

### **Meta-Harness Search Loop（Meta-Harness 搜索循环）**

Meta-Harness 使用一个 Coding Agent 作为 Proposer，并允许其访问一个不断扩展的文件系统 $\mathcal D$，该文件系统充当反馈。与之前将改进逻辑放在人工设计的搜索循环中的系统不同，**Meta-Harness 将诊断和候选生成的决策委托完全都给 Coding Agent 本身。** 它可以自主决定：

- 检查哪些历史产物；
- 解决哪些失败模式（Failure Modes）；
- 进行局部修改，还是进行更大规模的代码重写。

每一个经过评估的 Harness 都会产生一个目录，其中包含Harness的源代码、评估分数和执行轨迹。文件系统的规模通常远远超过 Proposer 的上下文窗口。因此，Proposer 通过 `grep` 和 `cat` 等终端工具查询文件系统，而不是将所有信息作为单个 Prompt 输入。

Meta-Harness 维护一个 Harness 种群（Population） $\mathcal H$，以及由已经被评估过的 Harness 构成的 Pareto Frontier，但**不施加任何父节点选择规则（Parent-selection Rule）**。（感觉这里就是可以体现 agentic search，但是是不是太粗了，不够颗粒度？）

我们运行固定轮数的进化搜索，最后对 Pareto Frontier 上的 Harness 进行测试集评估。这种简洁性是有意为之的：通过将诊断和代码编辑决策交给 Proposer，**而不是将搜索启发式策略硬编码到系统中**，Meta-Harness 能够随着 Coding Agent 能力的增强而自动得到改进。注意：Proposer 永远不会看到测试集的评估结果。它的反馈仅来自搜索集（Search Set），以及在搜索集上执行评估时记录的执行轨迹。

![image-20261201141456157](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201141456157.png)

这个算法流程图跟图片差不多，没有很多区别。

### **Advantages of Code-space Search（代码空间搜索的优势）**

Harness 优化发生在代码空间（Code Space）中。在这一空间里，对检索、记忆或 Prompt 构造逻辑的微小修改，可能在许多步骤之后才对系统行为产生影响。这使得局部搜索启发式策略（Local Search Heuristics）并不适合这一问题（比如说 DGM 和 HGM 之类的方法）。

在搜索轨迹和日志当中，我们可以看到，Proposer 广泛地阅读Harness的历史代码和日志，然后利用这些轨迹识别存在混杂因素的代码修改（Confounded Edits），分离可能具有因果影响的改动，并在连续出现性能退化（Regression）之后转向更加稳妥的修改策略。因此，Proposer 能够在**算法结构层面**修改 Harness，包括调整检索、记忆或 Prompt 构造逻辑，甚至完全重写整个程序，而不是仅仅填充模板或应用预定义的变异算子（Mutation Operators）。

在实践中，Proposer 经常从一个性能较强的历史 Harness 开始修改，但这是一种**自然涌现的策略（Emergent Strategy）**，而不是硬编码的规则。

尽管搜索空间非常庞大，将 Harness 表示为程序本身提供了一种自然的正则化偏置（Regularization Bias）：Coding Model 倾向于生成逻辑连贯的算法，而不是脆弱的硬编码解决方案。（感觉这个挺有意思的，不是if else，而是真正的选择了算法角度，看看后面的 RRSI 是咋说的）

### **Practical Implementation（实际实现）**

在我们的实验中，每一个 Harness 都是一个单文件 Python 程序，用于修改特定任务的 Prompt、检索、记忆以及流程编排逻辑。

实验中的 Proposer $P$ 采用 **Claude Code + Opus 4.6**。

Proposer 由一个极简的领域特定 Skill（Domain-specific Skill）进行引导，该 Skill 描述了：

- 应当在哪里编写新的 Harness；
- 如何检查历史 Harness 及其执行轨迹；
- 哪些文件可以修改，以及哪些文件不允许修改。

## **Experiments**

我们在三个任务领域对 Meta-Harness 进行评估：在线文本分类（Online Text Classification）、数学推理（Mathematical Reasoning）以及智能体编程（Agentic Coding）。

在每个领域中，我们使用标准评估指标，将 Meta-Harness 搜索发现的 Harness 与适用于该领域的基线方法进行比较。具体实验设置将在相应的小节中介绍。

我们主要与两类方法进行比较：

- **人工设计策略（Human-designed Strategies）：** 各领域中由人工精心设计的 Harness，代表当前上下文构建技术的最先进水平。我们将在相应小节中介绍这些基线。
- **程序搜索方法（Program-search Methods）：** 利用反馈和奖励信号搜索候选 Harness 的方法，但这些方法最初是针对规模小于 Harness Engineering 的优化场景设计的。

### **Online Text Classification（在线文本分类）**

整个实验可以拆解为四个问题：

- Meta-Harness 搜索出来的 Harness 是否优于其他论文的 Harness？
- Meta-Harness 是否比其他搜索算法更擅长搜索 Harness？
- Meta-Harness 为什么能够取得更好的搜索效果？

#### **研究问题：自动搜索出来的 Harness，是否比人工设计的 Harness 更好？**

使用 **GPT-OSS-120B** 作为文本分类的基础 LLM。我们进行了 20 轮进化迭代，每轮生成两个候选方案，共产生 **40 个候选 Harness**。

**三个数据集用的是同一个初始harness，也就是同一份 Python 代码。三个数据集各跑一次，每次的记忆是分开的。**

| 数据集                 | 任务描述                   | 类别数量 |
| ---------------------- | -------------------------- | -------- |
| LawBench（Law）        | 根据案件描述预测刑事罪名   | 215      |
| Symptom2Disease（S2D） | 根据症状描述预测疾病       | 22       |
| USPTO-50k              | 根据产物分子预测前体反应物 | 180      |

## ![image-20261201165535389](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201165535389.png)

Ctx 表示额外输入的上下文 Token 数量，以千为单位。

#### **研究问题：Meta-Harness 是否比其他 LLM-driven Search 方法更擅长搜索 Harness？**

让不同搜索算法执行相同的 Harness 优化任务，并使用相同的 Proposer 模型配置和候选评估预算。（**需要注意的细节是，这里的 best performance都是在 search set 搜索集上面的表现效果，不是在 test 上面的，上面的result是在test的**）

| 搜索算法     | 搜索策略                               |
| ------------ | -------------------------------------- |
| Best-of-N    | 从初始方案独立生成候选，不进行迭代搜索 |
| GEPA         | Reflection + Pareto Evolution          |
| OpenEvolve   | 进化式程序搜索                         |
| TTT-Discover | PUCT 候选选择策略                      |
| Meta-Harness | 完整历史访问 + Agent 自主搜索          |

![image-20261201172302430](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201172302430.png)

![image-20261201174309350](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201174309350.png)

#### **研究问题：为什么 Meta-Harness 的搜索效果更好？（** 消融实验 **）**

![image-20261201172440154](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201172440154.png)

感觉这个是最重要的，说明了全部给 Proposer 确实比较好

#### 其他实验

1.  Accuracy–Context Tradeoffs（**准确率与上下文成本的权衡**）：

Meta-Harness 并不只寻找准确率最高的 Harness，还希望降低 Context Cost，这是一个多目标优化问题。

作者没有将这两个指标强行合并为一个 Reward，而是维护 Pareto Frontier。

![image-20261201173157421](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201173157421.png)

2. Out-of-distribution(OOD) taskevaluation（**OOD 泛化实验**）

作者将搜索得到的 Harness 直接应用于另外九个未参与搜索的数据集，不重新进行 Harness 优化。

![image-20261201174153019](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201174153019.png)

### **Harnesses for Retrieval-Augmented Reasoning（用于检索增强推理的 Harness）**

我们研究了一种相对非标准的数学奥林匹克竞赛解题设置，即**增强模型从大型语料库中检索示例的能力**。原则上，我们有充分的理由认为检索能够帮助数学推理，因为数学问题的解法通常共享可复用的证明模式。因此，可作为参考的推理轨迹可能包含模型在推理阶段可以利用的信息。（有点牵强啊，不懂为什么要研究 Retrieval 这方向的）

检索语料库包含来自八个开源数据集的至少 500,000 道已求解数学问题，进行了一定的过滤筛选。

GPT-OSS-20B作为搜索阶段的基础 LLM。我们使用 Meta-Harness，在由 250 道奥林匹克竞赛难度数学题组成的搜索集上，对 Harness 进行 40 轮优化迭代，产生了 **109 个候选检索 Harness**。（搜索集来自：OlympiadBench；Omni-MATH Hard。）

随后，我们在 200 道此前未见过的 IMO 难度数学题上评估该 Harness。这些数学题来自 IMO-AnswerBench、IMO-ProofBench 和 ArXivMath 。

![image-20261201180938173](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201180938173.png)

![image-20261201181227578](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201181227578.png)

### **Evaluating Agentic Coding Harnesses on TerminalBench-2**

TerminalBench-2 使用 89 个具有挑战性的任务对 LLM Agent 进行评估。

我们使用两个强大的开源基线初始化搜索过程：Terminus 2，Terminus-KIRA。

由于TerminalBench-2 是很难的 Long-horizon 任务，所以使用 Claude Opus 4.6 和 Haiku 4.5 进行搜索和评估。**需要注意的是 search set 和 test set 是同一个。**

![image-20261201182229090](./Image/Meta-Harness%EF%BC%88COLM%202026%EF%BC%89/image-20261201182229090.png)
