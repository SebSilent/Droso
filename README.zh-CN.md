[**English**](README.md) | **简体中文** | [Español](README.es.md)

[English](README.md) | **简体中文**

# Droso

Droso 是一个决策过程运行在重构 *Drosophila* 连接组分段上的智能体。语言、记忆、规划与程序合成实现为该底层之上的器官，各自持有状态，并随智能体自身的运行活动被更新。

本项目是研究，不是成品声明。下面每一条结论都对应仓库里的测试或产物。

## 底层（Substrate）

图由 BANC v888 源表构建（`connectome/data`）。构建需要这些表，缺失即失败。

| 组件 | 数量 | 作用 |
|---|---|---|
| 神经元 | 12,867 | 带符号核心图的节点 |
| 突触 | 173,294 | 带符号连接 |
| Kenyon 细胞 | 4,419 | 输入的稀疏编码 |
| 蘑菇体输出神经元 | 85，分为 12 池 | 决策输出 |
| 多巴胺能神经元 | 83 | 可塑性信号 |
| 投射神经元 | 382 | 感觉输入通路 |
| 中央复合体 | 961 入，709 出 | 朝向相关回路 |

核心图是完整 BANC 重建的一个子集，后者约含 188,000 个神经元。动力学在**发放率**层面仿真，采用三因子可塑性规则（资格迹、多巴胺、时序），不是单神经元生物物理。`build_core_graph(control=True)` 会构建一个度分布匹配的对照图。

可塑性突触权重按运行实例保存，数量超过 20,000。被筛出的图每个进程加载一次并共享。

## 决策循环

1. 输入文本用确定性哈希（blake2b）编码成 Kenyon 细胞群上的稀疏模式。
2. 活动沿实测的突触权重传播。
3. 85 个蘑菇体输出神经元在 12 个池中做赢者通吃投票，并由当前持有的目标调制。
4. 多巴胺能群体按结果放电，三因子规则更新那次决策中活跃的突触。

## 语言

词义存放在由 Hebb 学习更新的语义联想矩阵中。序列器官据此与短期上下文逐词产出输出。目标器官在与感觉输入同一类神经元上持有目标（衰减半衰期 180 秒），该目标同时进入决策与语言产出。

角色还原（判断被回忆句子中谁对谁做了什么），对由智能体自身行动形成的记忆，比对读来的文本更可靠。

### 问答

一次 `lang.respond()` 会完成听见（SAN 更新、皮层绑定、序列学习）。疑问句交给 `answer()`，它选择一个角色，通过 `binder.recall` 取回命题，然后要么通过解绑定还原缺失角色，要么按以下顺序尝试专用路径：

| 路径 | 触发条件 | 行为 |
|---|---|---|
| echo | 声明过的原样重复 | 复述该记忆 |
| glossary | 关于先前用过的词 | 返回那个更早的词 |
| ordinal | `which … first/second/last` | 按位置选择 |
| disjunction | 给出两个候选 | 依据记忆择一 |
| record | 关于讲述记录本身 | 计数或报告不存在 |
| quantity | `how many X`、`did any X` | 在讲述过的数字上做算术 |
| description | 主语是限定描述 | 未进入代码树：已实现后回退 |

`first`/`last` 提示词按集合匹配（`COUNT_FIRST_CUES`、`COUNT_LAST_CUES`），而不是逐个词匹配。

## 推理与框架

任务求解由 `organs/harness.py` 组织成两层，并记录是哪一层解出了每个任务。

第一层检查精确匹配：已按该任务键归档的事实，或已对同类任务验证过的过程，直接重放，不做搜索。

第二层在第一层无果时运行。候选来自已知过程的组合、一小组原始操作，以及带类型占位的程序文法。当候选缺少本地没有的事实时，被送往外部模型的正是这个缺口。

每次尝试在执行之前都会经过连接组：`engine.decide()` 建立三因子规则所需的资格迹，执行结果通过 `teach()` 作为奖赏回灌。

两层都会报告是哪个分支解出了任务，因此不靠外部帮助解出的比例是被测量出来的，而不是估的。

## 证据与升级

候选过程只有在特定证据下才被升级为可信状态。

| 证据 | 权重 |
|---|---|
| 通过的测试执行到了候选内部的代码行 | 0.35 |
| 任务自身的断言接受该候选 | 0.35 |
| 跑起来没有报错，但内部没有被执行 | 0.15 |
| 仅能解析 | 0.00 |
| 仅能编译 | 0.00 |

累计权重达到 0.70 以上才算可信。重复的相同证据不再叠加。这道门槛适用于所有候选，包括外部模型给出的答案。

## 事实存储与外部知识

事实以三段键归档：概念、主体，以及答案的取值类型（后者从任务自身的断言读取）。

外部模型只提供本地系统无法推导的事实，而送出去的就是尝试求解时遇到的那个具体缺口。其回答只有在通过证据门槛后才被接受。调用及其结果会被记录，本地解、语料辅助解与外部辅助解分开报告。

外部接口使用 OpenAI 兼容的 chat 协议。

## 种群与合并

多个独立实例可以在不同任务子集上并行运行，之后合并（`tools/population_experiment.py`）。这个测试的早期版本看起来显示合并有收益；当测量被更正为使用与在进程相同的持久状态后，任务子集不再独立，收益也不再成立。该实验的状态记为**未解决**。

## 状态管理

为智能体打分的工具进程（适应度评分、课程运行、种群实验）都以只读方式加载在用的持久状态。除活动 house 之外的任何进程，其写权限在代码路径上被拒绝。这条规则来自一次有记录的事故：一个拥有不受限写权限的测量工具覆盖了累积的记忆文件，其中大部分要靠血统机制找回。

## 已知未决事项

有一个测试调用了代码库中并未定义的 `_oracle_sandbox_hook`。是否存在某条在用路径让外部模型直接执行动作（而不是返回另行验证的文本），仍未解决。知识通道只接受文本答案。

## 测量

```bash
HYBRIDLLM_OFFLINE=1 python tools/task_battery.py
HYBRIDLLM_OFFLINE=1 python tools/fitness.py --repeat 6
```

### 留出脚本集

六份脚本、每份四个提问（共 24 个）。`--independent` 为每个提问新建一个 house，于是一个提问不会影响另一个：

```bash
python tools/heldout_eval.py --independent --only count-frequency
```

脚本为：`count-frequency`、`order-first-last`、`conjunction-and-absence`、`exact-repeat`、`hop-and-inventory`、`quantity-change`。

每次运行会打印每份脚本的 `SCORE n/4 = x.xxx`，并（除非给出 `--journal`）为每个提问向 `state/fitness/heldout_independent.jsonl` 追加一行。失败的提问会带上它停在哪一阶段（`stage=recall`、`stage=shape_arbiter`、`stage=gating` 等）。评分按期望答案 token，因此包含该词的完整句子也算通过。

### 守卫脚本

八份脚本，各四次调用，两两成对，输出写入文件：

```bash
python tools/script_benchmark.py --only reference,accumulation > state/fitness/g.txt 2>&1
```

配对：`reference,accumulation`、`discrimination,role_chain`、`switch_back,override`、`session_context,where_kept`。

### 筛选框架

`tools/run_generation.py` 给大脑打分，而不是给代码切片打分：由器官本就会读取的那些标量组成基因组，按每个提问套用到新建的 house 上，并在冻结的 24 题加 18 个改写版本上评分。适应度是一个元组，硬约束排在最前：冻结集通过数不得减少，没有加权求和。契约见 `docs/selection_design.md`。

```bash
python tools/run_generation.py --snapshot
python tools/run_generation.py --generation 0 --lines 3
python tools/run_generation.py --freeze-baseline --generation 0
```

每个大脑在 `state/selection/generation_N.jsonl` 留下一行，带它的基因组、父本、两组通过集、每个失败及其阶段，以及测量时的 git、解释器与在用状态的封印。第 0 代是同一基因组的三个克隆：三者都是 19/24 与 4/18，失败阶段完全一致，没有任何提问改变归属，这就是仪器的噪声底被测量出来而不是被假定。

## 快照数字

下表是带出处的快照，请以重新测量为准，不要当作当前值。

| 度量 | 数值 |
|---|---|
| 词表 | 11,555 词（在用状态，`f2e1748`） |
| 记忆中的命题 | 约 60,000 |
| 已验证过程 | 约 680 |
| 本地解出的编码任务（首接触集） | 0 / 10（`state/fitness/heldout_firstcontact.json`） |
| 综合适应度 | 0.6834，在 `SAN_ROW_CAP=1024` 下（`state/fitness/baseline_cap1024.json`） |
| 测试套件 | 1,167 收集 / 1,167 执行，1,164 通过、0 失败、3 跳过，退出码 0（`experiments/G0-prime/results/suite_manifest.json`） |
| 留出 24 题，仅靠器官 | 19/24（在 `f2e1748`） |
| 守卫脚本 | 8/8，热启动与冷启动均为 1.00，差值 +0.00（在 `f2e1748`） |

## 关于实验记录

英文 README 里那部分逐条的实验记录（E8 至 E24 的预注册与否证、ten generations 的筛选结果、六个被排除的因素、E23 那个有效却不可部署的修复，以及 ELECTRIC 教学模式的各次实测）保留在英文原文中：
[README.md](README.md#evaluation-including-the-negative-results)。
这些内容包含大量精确的阶段名、覆盖率数值与文件路径，为避免在翻译中失真，未在此重写。

## 数据致谢与引用

连线来自 BANC v888 版本的脑与腹神经索连接组。

- Bates AS, Phelps JS, Kim M, Yang HHJ, et al. Distributed control circuits across a brain and cord connectome. *Nature* (2026)，开放获取。
  https://doi.org/10.1038/s41586-026-10735-w
- BANC v888 数据存档：Harvard Dataverse，
  https://doi.org/10.7910/DVN/7WTH1N（CC BY 4.0）

## 许可

代码以 MIT 许可发布。Copyright (c) 2026 Silent。见
[LICENSE](https://github.com/SebSilent/Droso/blob/main/LICENSE)。

BANC v888 连接组数据由其作者以 CC BY 4.0 授权。

---

如果这个项目有用，可以在 Ko-fi 上支持：https://ko-fi.com/sebsilent

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M8R529O1PE)

> 中文内容由翻译工具协助整理，技术表述以英文 README 为准。
