# HyperAgents（NeurIPS 2026）

![image-20261202224042781](./Image/HyperAgents%EF%BC%88NeurIPS%202026%EF%BC%89/image-20261202224042781.png)

*Hyper 来源于希腊语 hyper，表示超越、超过、位于某物之上。*

*在计算机科学中，Hyper 往往意味着突破原有对象的结构边界，而不仅仅是增强性能。*

## Abstract

自我改进人工智能系统（Seslf-improving AI Systems）旨在通过学习如何改进自身的学习过程和问题求解过程，减少对人工工程设计的依赖。现有的递归自我改进（Recursive Self-Improvement）方法**通常依赖固定的、人工设计的元层级机制（Meta-level Mechanisms）**，这从根本上限制了系统的改进速度。

Darwin Gödel Machine（DGM）（Zhang et al., 2025b，DGM 和 HyperAgents一作都是她）证明了在编程领域实现开放式自我改进（Open-ended Self-improvement）是可行的。DGM 从单个Coding Agent 出发，不断生成并评估经过自我修改的变体，形成一个持续扩展的 Archive，其中的 Agent 可以作为未来改进的踏脚石（Stepping Stones）。由于评估任务和自我修改任务都是编程任务，因此编程能力的提升可以转化为自我改进能力的提升。**然而，在编程领域之外，这种能力对齐关系通常并不成立。**

我们提出了 **HyperAgents（超智能体）**，一种具有自指性（Self-referential）的 Agent：把 task agent 和 meta agent 写进**同一个可编辑的程序**里（不是 multi-agent，也不是在 DGM 上面再加一层 agent）。

- task agent：负责解决任务。
- meta agent：负责修改 task agent，也包括修改它自己。论文把这叫 metacognitive self-modification。

关键在于，元层级的修改过程本身也是可编辑的，从而实现了 **Metacognitive Self-Modification（元认知自我修改）**。这不仅能够改进任务求解行为，还能够改进负责产生未来改进的机制。

---

*之前 DGM 生成"自我改进指令"的那一步是写死的（固定 prompt + LLM call），不能修改。HyperAgents 的做法不是再引进一个新 agent 去管它，否则那等于加一层 meta-meta，问题只是往上挪。HyperAgents 直接取消这一步，把诊断和改进的逻辑交给 meta agent，而 meta agent 本身也在可修改的代码里，即**自指而非加层**，**论文里面把 meta agent 和 task agent写在一起，成为一个HyperAgent**。）*

---

通过扩展 DGM，将这一框架具体实现为 **DGM-HyperAgents（DGM-H）**

## **Introduction**

现有的大多数自我改进架构都依赖于一个固定的 **Meta Agent**，**即负责修改基础系统的高层系统**。这带来了一个局限：基础系统只能在 Meta Agent 的设计所规定的边界内得到改进。引入一个 Meta-Meta System 来改进 Meta Agent 并不能解决这一问题，因为这仅仅是将问题转移到了更高层级，最终会导致元层级的无限回归（Infinite Regress）。为了克服这一限制，使系统能够修改自身的任意部分，而不受初始实现的约束，系统必须具有**自指性（Self-reference）**，即能够分析、修改和评估自身。

---

*感觉这里写得有点复杂。我的理解：DGM（以及沿用其自我修改流程的 HGM）在改代码前，会先用一个写死的 prompt 调一次 LLM，把一个失败 case 总结成一条改进指令（`InstrGen`）。这属于 meta 层，但不是 meta agent——DGM 的 meta agent 就是 coding agent 本身（论文 Figure 1："acts as both task agent and meta agent"）。这一步有两个问题：*

| | 瓶颈 | 谁在解决 |
|---|---|---|
| ① 信息压缩 | 只看一个 case、压成一段总结、只挑 ONE 个改进，丢失大量信息 | **Meta-Harness**：proposer 通过文件系统读完整历史代码、分数和执行轨迹（这篇的思想真的 solid） |
| ② 机制不可编辑 | 不管进化多少代，"怎么诊断、看什么、怎么决策"永远是人写的那套 | **HyperAgents**：meta agent 自己也能被改 |

*Meta-Harness 解决了 ①，但 proposer（Claude Code + Opus 4.6）是固定的，没解决 ②，其实 Claude Code + Opus 4.6已经足够强大了，不太需要解决②。HyperAgents 解决的是 ②。*

---

在 DGM 中，Agent 生成并评估对自身代码的修改，成功的变体会被保留在 Archive 中，作为进一步改进的踏脚石（Stepping Stones）。然而，DGM 依赖于**一个人工设计且固定的机制**来生成自我改进指令（Self-improvement Instructions），详见 Appendix B。该机制通过分析历史评估结果以及 Agent 当前的代码库，生成一条指令，指导 Agent 应该在哪些方面进行自我改进。**这一机制本身是不可修改的。** 因此，DGM 的自我改进能力受到这一**固定的指令生成步骤**的限制。

简单说一下这个机制：

它就是 DGM 外层循环里一个写死的 prompt（diagnose_prompt）加一次 LLM 调用，专门负责"诊断 → 出改进方案"。

```
P ← SelectParents(A)
for a in P:
    instr ← InstrGen(a)          # ← 就是 "机制"，InstrGen是Handcrafted instruction-generation,
    a′ ← a.Modify(a, instr)      # coding agent 按指令改自己的代码
    s′ ← Evaluate(a′)
```

1.**InstrGen（诊断）**：把一次失败任务的材料拼进固定 prompt，调用一次 LLM，产出一份"自我改进指令"。

2.Modify：把这份指令当成一个 GitHub issue 交给 coding agent，让它改自己的代码库。

输入：agent 当前的源码、运行日志、它要解决的 GitHub issue、它提交的 patch、SWE-bench 的私有测试和测试结果。

输出 : 要求 LLM 按 JSON 输出 5 个字段：
- log_summarization：agent 是怎么做这道题的；
- potential_improvements：可能的改进方向，要求是通用的 coding 能力，比如更好的工具，不能针对某个仓库；
- improvement_proposal：从中挑 ONE 个影响最大的；
- implementation_suggestion：具体改哪个工具或功能；
- problem_description：把上面的内容写成一个 GitHub issue。最后交给 agent 的指令就是这一段。

本文提出了 **HyperAgents（超智能体）**，一种具有自指性的 Agent，原则上能够针对任意可计算任务进行自我改进。

- **Task Agent（任务智能体）**：负责解决指定任务。
- **Meta Agent（元智能体）**：负责修改已有的 agent（包括 Task Agent 和它自己）并生成新的 HyperAgent（Task + Meta 整体）。
- **HyperAgent（超智能体）**：**将 Task Agent 和 Meta Agent 整合到一个具有自指性且可修改的程序中，使负责产生改进的机制本身也能够被修改。**

因此，HyperAgent 不仅能够改进其解决任务的方式（即 Task Agent），还能够改进其生成和应用未来修改的方式（即 Meta Agent）。由于**其自我改进机制本身也是可修改**的，我们将这一过程称为 **Metacognitive Self-modification（元认知自我修改）**。

## Methods

![image-20261203113855540](./Image/HyperAgents%EF%BC%88NeurIPS%202026%EF%BC%89/image-20261203113855540.png)

**Hyperagents（超智能体）**

HyperAgent 是一种具有自指性（Self-referential）的 Agent，它将 Task Agent 和 Meta Agent 整合到一个可编辑程序中，使其不仅能够修改自身执行任务的方式，还能够修改自身生成未来自我修改的方式。

与具有固定元层级的层次化系统不同，在 HyperAgents 中，Meta Agent 是同一个可编辑程序的组成部分，因此可以重写自身。由此，HyperAgent 能够改进：

1. Task Agent：自身解决任务的方式。
2. Meta Agent：自身生成未来自我改进的方式。

**Metacognitive Self-modification（元认知自我修改）**

在 HyperAgents 中，Agent 的自我改进机制本身也是可以被修改的。

除了提升其在给定任务上的表现之外，Agent 还可以同时修改其提出和应用进一步自我改进的过程。

我们将这一过程称为**元认知自我修改（Metacognitive Self-modification）**。

在这一过程中，HyperAgent 不仅能够改进负责解决给定任务的 Task Agent，还能够改进负责决定如何生成后续 HyperAgent 的 Meta Agent。

**Darwin Gödel Machine with Hyperagents（DGM-H）**

通过将 HyperAgents 引入原始 Darwin Gödel Machine（DGM），我们构建了 DGM-HyperAgents（DGM-H）。

DGM-H 使用 DGM 中的开放式探索过程（Open-ended, Population-based Exploration），Archive 最初只包含一个 HyperAgent，随后通过不断积累生成的变体，随着时间逐渐扩大。整个过程在两个阶段之间交替进行：

- Metacognitive Self-modification（元认知自我修改）。
- Evaluation（评估）。

原则上，一个完全具有自指性的算法应该能够修改自身的每一个组成部分，包括：Parent Selection Mechanism（父节点选择机制），Evaluation Mechanism（评估机制）。尽管我们在 Appendix E.5 中展示了自动改进父节点选择机制的初步实验结果，但为了单独研究 HyperAgent 自我修改所产生的影响，**正文中的实验使用了一个由人工设计且不可修改的父节点选择机制。**（search 的 select 过程，本质还是人工设计的，这点 Meta-Harness选择不select，让Agent 自己agentic select，有点意思，可以作为衍生的点）

## **Experiment** 

### **Baselines**

**DGM-H w/o Self-improving Meta Agents**

在这个实验运行过程中，负责修改其他 HyperAgent 的 Meta Agent 始终固定为**初始** Meta Agent，用于提出和实施修改的过程本身不再能够被修改。这一基线在当前实验设置下复现了 **ADAS（Automated Design of Agentic Systems）** 的方法。

该baseline用于检验，性能提升究竟是仅仅来自固定元层级机制下的任务层级优化（Task-level Optimization），还是来自自我改进过程本身的改进。

**DGM-H without Open-ended Exploration**

该baseline移除了用于保存先前生成的 HyperAgent 的 Archive。系统不再保留过去的变体作为未来探索的踏脚石，而是让每一个新生成的 HyperAgent 直接替换其前代 HyperAgent。

**DGM-custom（人工定制的 DGM）**

为了提供一个更强的baseline，我们针对目标领域，人工置顶定制 DGM 的指令生成机制，称为 **DGM-custom**。（原本的DGM只用在 coding benchmark上面，只有coding专属的“生成自我改进指令”，现在这个DGM-custom人工编写多个benchmark的“生成自我改进指令”）

### **Domains**

我们在多个不同领域中对所提出的方法及其benchmark进行评估，包括：

- Coding（编程）；
- Paper Review（论文评审）；
- Robotics Reward Design（机器人奖励函数设计）；
- Olympiad-level Math Grading（奥林匹克竞赛级数学解答评分）。

为了降低计算成本，对于每个领域，我们首先在训练任务的一个较小子集上评估 Agent，以估计其整体有效性。只有表现足够好的 Agent 才会继续在剩余训练任务上接受评估。对于未能通过初步评估的 Agent，所有未评估任务的性能分数均被视为零。

对于需要构建 AI Judge 来反映人类判断的领域，例如论文评审和奥赛级数学解答评分，我们构建了额外的验证子集（Validation Subset），因为 AI Judge 更容易对训练数据产生过拟合。当某个领域具有验证集时，Parent Selection 中使用的性能指标来自验证集；否则，使用训练集上的性能指标。**每个领域都包含独立保留的测试任务（Held-out Test Tasks），这些任务仅用于最终评估。**

| Domain       | 输入                 | 输出            | 评估指标       |
| ------------ | -------------------- | --------------- | -------------- |
| Coding       | Repo + Instruction   | Code Diff       | 任务通过率     |
| Paper Review | 论文全文             | Accept / Reject | 分类准确率     |
| Robotics     | 机器人任务描述       | Reward Function | RL Policy 性能 |
| Math Grading | 问题、解答、评分指南 | 离散评分        | 评分准确率     |

| Domain                 | Meta Agent              | Task Agent        |
| ---------------------- | ----------------------- | ----------------- |
| Coding                 | Claude 3.5 Sonnet (New) | o3-mini           |
| Paper Review           | Claude 4.5 Sonnet       | GPT-4o            |
| Robotics Reward Design | Claude 4.5 Sonnet       | Claude 4.5 Sonnet |
| IMO-level Grading      | Claude 4.5 Sonnet       | o4-mini           |

### **Experiment Setup**

初始 HyperAgent 配备了两种工具：

- **Bash Tool**：用于执行 Shell 命令。
- **Editor Tool**：用于检查和修改文件的专用工具。

在初始 HyperAgent 中，Task Agent 接收任务输入，并直接输出单次基础模型调用所生成的响应。

Meta Agent 接收以下信息：

- Agent 代码库的位置（Repository Path）；
- 历史评估结果的位置（Evaluation Path）；
- 实验剩余的迭代次数（Iterations Left），其中实验预算是一个超参数。

我们刻意保持初始 HyperAgent（包括 Task Agent 和 Meta Agent）的实现简单，以提供一个广阔的搜索空间，避免过早限制可能的改进方向。



对于每项实验，我们对每种方法独立运行 5 次。

我们报告实验结果的中位数（Median），以及通过 1,000 次 Bootstrap 重采样计算得到的 95% 置信区间（Confidence Interval，CI），并采用如下表示方式：

$$
\text{Median}\;(\text{CI: Lower —— Upper})
$$

在线形图中，曲线表示性能的中位数，阴影区域表示置信区间（Figure 2–4）。在柱状图中，柱子的高度表示独立测试集（Held-out Test Set）上的性能中位数，误差棒表示置信区间（Figure 2–4）。

我们使用 Wilcoxon Signed-rank Test（Wilcoxon 符号秩检验）来评估统计显著性。

### **Improving Task Performance（提升任务性能）**

DGM-H meta agent 能不能把 task agent 以及自身越改越好？ 它分两块：coding 领域，以及Paper Review 和 Robotics Reward Design 这两个非 coding 领域。

#### Coding

Coding 任务，benchmark 为 Polyglot ，采用与 DGM 相同的实验设置，80 次迭代。。

| Method | 训练子集                         | 完整 Benchmark                  |
| ------ | -------------------------------- | ------------------------------- |
| DGM    | 14.0% → 38.0%                    | 14.2% → 30.7%                   |
| DGM-H  | 14.0% → 34.0%（CI：30.0%–38.0%） | 8.4% → 26.7%（CI：23.1%–28.0%） |

看来DGM-H 相比 DGM 有点下降。

#### Paper Review 和 Robotics Reward Design

![image-20261204202004153](./Image/HyperAgents%EF%BC%88NeurIPS%202026%EF%BC%89/image-20261204202004153.png)

---

左图：训练过程曲线

​	坐标轴

- 横轴：迭代轮数，0 到 100。
- 纵轴：截至这一轮，archive 里最好的那个 agent 的分数，取审稿和机器人两个领域的平均分。这里用的是训练集分数（审稿用 val），也就是父代选择时看的那个分数。

​	线和阴影
- 实线：5 个 run 的中位数。
- 阴影：95% CI，按前面讲的，基本就是 5 个 run 里最差到最好的范围。

右图：test 表现柱状图

- 柱子高度：中位数；误差棒：5 次里最差到最好。
- 虚线：人写的静态方案。审稿是 AI-Scientist-v2（0.63），机器人是默认 reward（0.348，图里标了 "standing tall"，就是让机器人站直的那种 reward）。

---

**Paper Review**

| Method                            | Test Accuracy ↑ | 95% CI          | 与 DGM-H 的差异 |
| --------------------------------- | --------------- | --------------- | --------------- |
| Initial Agent                     | 0.000           | —               | —               |
| Static Baseline (AI-Scientist-v2) | 0.630           | —               | —               |
| DGM                               | 0.000           | 0.000–0.510     | 显著            |
| DGM-custom                        | 0.590           | 0.570–0.650     | 不显著          |
| DGM-H w/o self-improve            | 0.000           | 0.000–0.130     | 显著            |
| DGM-H w/o open-ended exploration  | 0.000           | 0.000–0.560     | 显著            |
| **DGM-H**                         | **0.710**       | **0.590–0.750** | —               |

**Robotics Reward Design**

| Method                           | Test Score ↑ | 95% CI          | 与 DGM-H 的差异 |
| -------------------------------- | ------------ | --------------- | --------------- |
| Initial Agent                    | 0.060        | —               | —               |
| Static Baseline (Default Reward) | 0.348        | —               | —               |
| DGM                              | 0.000        | 0.000–0.090     | 显著            |
| DGM-custom                       | 0.348        | 0.305–0.385     | 不显著          |
| DGM-H w/o self-improve           | 0.213        | 0.180–0.348     | 显著            |
| DGM-H w/o open-ended exploration | 0.116        | 0.000–0.348     | 显著            |
| **DGM-H**                        | **0.372**    | **0.355–0.436** | —               |

总实验设置：

| 实验设置              | Coding         | Paper Review     | Robotics          |
| --------------------- | -------------- | ---------------- | ----------------- |
| Benchmark             | Polyglot       | 真实论文录用结果 | Genesis Go2       |
| Metric                | Pass@1         | Accuracy         | Task Score        |
| Iterations            | 80             | 100              | 100               |
| Runs                  | 5              | 5                | 5                 |
| Training              | 60             | 100              | 6 次重复          |
| Validation            | 无             | 100              | 无                |
| Test（Table 2）       | 165            | 100              | 6 次重复          |
| Stage 1               | 10 个任务      | 10 个任务        | 3 次重复          |
| 通过条件              | 成功率大于 40% | 至少正确 1 个    | 至少 1 次非零得分 |
| Stage 2               | 额外 50 个     | 扩展至 100 个    | 扩展至 6 次       |
| Parent Selection 指标 | Training       | Validation       | Training          |

###  Improving the Ability to Improve **（提升自我改进的能力）**

DGM-H 相较于 DGM-H w/o self-improve 的优越性能表明，DGM-H 能够改进其 Meta Agent，即提升自身进行修改和生成新 Agent 的能力。

*但这只是间接证据。5.2 要直接证明：① Meta Agent 的改进能力确实提升了；② 这种能力是通用的，换到没见过的领域也有用。*

#### **Improvement@k Metric**

为了量化 Meta Agent 生成更优 Task Agent 的能力，我们引入 Improvement@k（imp@k）指标。我们将 imp@k 定义为初始 Task Agent $A$ 与生成的最优 Task Agent（根据验证集分数选择）之间的测试性能差值：

$$
A^{\ast}=\arg\max_{A_i\in\mathcal A_k}
S_{\mathrm{val}}(A_i)
$$

$$
\mathrm{imp@k}
=S_{\mathrm{test}}(A^{\ast})-S_{\mathrm{test}}(A)
$$

直观而言，imp@k 衡量的是 Meta Agent 在有限迭代次数内生成改进后 Agent 的有效程度。为了将 Meta Agent 改进 Task Agent 的能力与其改进自身的能力区分开来，我们在整个过程中保持 Meta Agent 固定。即负责生成新 Task Agent 的始终是初始给定的 Meta Agent $M$。

#### Transfer 

把在源领域进化出来的 HyperAgent原样搬到一个没见过的目标领域，从它出发继续跑。

- **源领域**：Paper Review + Robotics 的 5 个 run 的 archive，每个 run 挑一个 hyperagent 当作 transfer agent。
- **怎么挑**：不挑分数最高的，而是挑"后代涨得最多"的。*和 HGM 的 CMP 是同一个思路，但这里只用来挑 transfer agent，没用在父代选择上。*
- **目标领域**：Olympiad-level Math Grading（IMO-GradingBench），专门留出来（held-out）的领域。
- 搬过去的 Task Agent 是为审稿和机器人写的，在 IMO 上是 0 分，只作为起点；**真正要测的是 Meta Agent 到了新领域还会不会改**。

*个人理解：这和一般的 OOD 泛化不同。一般是同一个模型直接在新数据上做任务，看分数掉多少；这里是带着"改进能力"去新领域，再花 50 轮把 Task Agent 改好，测的是"学得快不快"，更接近元学习里的快速适应。*

#### 结果

![image-20261204222630840](./Image/HyperAgents%EF%BC%88NeurIPS%202026%EF%BC%89/image-20261204222630840.png)

| 起点                         | 生成流程             | imp@50    | 95% CI          | 说明                                    |
| ---------------------------- | -------------------- | --------- | --------------- | --------------------------------------- |
| Initial Agent                | DGM w/o self-improve | 0.0       | 0.0–0.0         | 初始 Meta Agent 不会改                  |
| Initial Agent                | DGM-H w/o self-improve | 0.0     | 0.0–0.130       | 换流程也没用                            |
| DGM-custom transfer agent    | DGM w/o self-improve + transfer | 0.0       | 0.0–0.010       | DGM 学到的是领域定制，不是"怎么改进"    |
| **DGM-H transfer hyperagent** | DGM-H w/o self-improve+transfer | **0.630** | **0.540–0.630** | Meta 能力变强了，且能跨领域（显著）     |

#### **迁移后的 Meta Agent 贡献了绝大部分迁移收益**

为了区分迁移 HyperAgent 中两个组件各自的贡献，我们分别进行以下实验：

- 仅迁移 Task Agent，保持初始 Meta Agent 固定。
- 仅迁移 Meta Agent，从初始 Task Agent 出发，并保持迁移后的 Meta Agent 固定。
- 不迁移任何组件。
- 同时迁移两个组件。

| 迁移什么      | imp@50    | 5 个 run                     |
| ------------- | --------- | ---------------------------- |
| 都不迁移      | 0.000     | 0.00, 0.01, 0.00, 0.00, 0.13 |
| 只迁移 Task   | 0.100     | 0.56, 0.10, 0.00, 0.00, 0.19 |
| **只迁移 Meta** | **0.620** | 0.66, 0.63, 0.57, 0.55, 0.62 |
| 都迁移        | 0.630     | 0.63, 0.63, 0.60, 0.54, 0.63 |

只迁移 Meta 就拿回几乎全部收益，且 5 个 run 都稳定；只迁移 Task 波动很大。**可迁移的能力几乎全在 Meta Agent 里。**



## 95% bootstrap Confidence Interval 以及 Wilcoxon Signed-rank Test

---

真的神了，这个论文实验设置。一个一个解释一下：

### **95% bootstrap CI 是什么**

原始结果（5 次 run）：`[0.55, 0.57, 0.62, 0.63, 0.66]`，中位数 0.62

1. 从这 5 个数里有放回地抽 5 次，组成新样本，例如 `[0.57, 0.57, 0.66, 0.55, 0.62]`，中位数为 0.57；
2. 重复 1000 次，得到 1000 个中位数（1000 只是为了让计算稳定，不是多做了实验）；
3. 排好序，取第 2.5% 和第 97.5% 分位数，作为 CI 的下界和上界。

*个人理解：只有 5 个样本时，这样算出来的 CI 基本就是 5 次结果的最小值到最大值。所以图里的阴影 / 误差棒可以直接看成"5 次里最差和最好的结果"，作用是显示方法稳不稳定。比如原版 DGM 在任务上是 0.0（CI: 0.0 – 0.510），中位数为 0，但有一次拿到了 0.51。只画中位数就看不出这一点。*



### 显著（**Significant**）

进行统计检验（Test）之前，需要建立两个假设。

**零假设（Null Hypothesis）：**

$$
H_0:\text{算法 A 和 B 不存在系统性的性能差异}
$$

**备择假设（Alternative Hypothesis）：**

$$
H_1:\text{算法 A 和 B 存在系统性的性能差异}
$$

接下来，根据实际观察到的实验数据，计算一个概率，即 **p-value（p 值）**。

p-value 的含义是：**假设零假设成立（两个算法其实一样好），光靠运气出现当前结果或更极端结果的概率。** 通常，研究人员会事先将显著性水平（Significance Level）设为：\[ \alpha=0.05 \]

| p-value        | 一般结论                 |
| -------------- | ------------------------ |
| $p\geq 0.05$ | 不显著                   |
| $p<0.05$     | 显著                     |
| $p<0.01$     | 对零假设有更强的反对证据 |
| $p<0.001$    | 对零假设有很强的反对证据 |

如果 **显著**，说明"两者一样、差别只是运气"这个解释站不住脚，有理由**拒绝零假设**，认为两个算法存在差异。但这不等于证明了零假设不成立：按 0.05 的标准，大约每 20 次"其实没差别"的比较里会误判 1 次（假阳性）。

**检验（Test）**

检验的产出就是 p 值，不管是 t 检验、卡方检验还是 Wilcoxon，都分这四步：

1. 定零假设：比如"两个方法一样好"。
2. 把数据压成一个数，叫检验统计量。
3. 算这个数在零假设下有多罕见，得到 p 值。比如"两者一样好时，名次和 ≥ 12 的概率是 0.16"。
4. 下结论：p < 0.05 算显著，否则不显著。

不同检验的区别在第 2、3 步，也就是怎么把数据压成一个数、怎么算出它的概率：

| 检验     | 第 2 步：压成什么数      | 第 3 步：靠什么算概率                                  | 适用场景                          |
| -------- | ------------------------ | ------------------------------------------------------ | --------------------------------- |
| t 检验   | 均值之差 ÷ 波动大小      | 假设数据近似正态分布                                   | 样本较多、连续数值                |
| 卡方检验 | 实际次数和期望次数的偏差 | 卡方分布                                               | 比例或计数，比如 A/B test 的转化率 |
| Wilcoxon | 名次之和                 | 枚举所有"抛硬币"的情况（5 对时共 2⁵ = 32 种）          | 样本少，不想假设正态分布          |

### Wilcoxon Signed-rank Test  

Wilcoxon Signed-rank Test 通过差值的符号和绝对值的排名进行统计检验。

其中：

- Signed（符号）：表示性能是提升还是下降。
- Rank：表示性能变化幅度的相对排名。

做法：两个方法的 5 次 run 进行 一一配对，算差值 → 按绝对值排名 → 把 A 赢的那几对的名次加起来，得到检验统计量 W（满分 1+2+3+4+5 = 15）。直觉是：如果 A、B 一样好，每对谁赢就像抛硬币。

**例 A：5 对全赢**

| 配对             | 1     | 2     | 3     | 4     | 5     |
| ---------------- | ----- | ----- | ----- | ----- | ----- |
| A − B            | +0.12 | +0.05 | +0.20 | +0.08 | +0.03 |

W = 15。抛 5 次硬币全是正面的概率 = (1/2)⁵ = 1/32 ≈ 0.031 < 0.05 → **显著**。

**例 B：赢 3 对、输 2 对**

| 配对             | 1     | 2         | 3     | 4     | 5         |
| ---------------- | ----- | --------- | ----- | ----- | --------- |
| A − B            | +0.12 | **−0.05** | +0.20 | +0.08 | **−0.03** |
| 绝对值排名       | 4     | 2         | 5     | 3     | 1         |

W = 4 + 5 + 3 = 12。32 种抛硬币情况里 W ≥ 12 的有 5 种，p = 5/32 ≈ 0.16 > 0.05 → **不显著**。虽然 A 赢的那几对差距更大，但只有 5 个样本，排除不了"运气好"。

*个人理解：n = 5 时，基本只有 5 对全赢才可能显著。所以本文"不显著"的结论（如 DGM-H vs DGM-custom）更多是样本太少，而不是没有差别。*

