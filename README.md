# ARC Prize 2026 — ARC-AGI-3 · weitaoguo 参赛方案

> **许可（双轨 Licensing）**
> 本人原创贡献（本 README、`LICENSING.md`、启动超时修复与参数调优、分析结论）以 **MIT-0** 授权 → 见 [`LICENSE-MIT-0`](LICENSE-MIT-0)。
> 衍生自上游代码的部分（两份 notebook 的 harness 主体）保持上游的 **Apache-2.0** → 见 [`LICENSE`](LICENSE) 与 [`THIRD_PARTY.md`](THIRD_PARTY.md)。
> 完整范围划分见 [`LICENSING.md`](LICENSING.md)。

本仓库是 **Kaggle ARC Prize 2026 · ARC-AGI-3** 赛道参赛者 `weitaoguo` 的方案开源，用于满足竞赛规则中的开源要求：

> "participants eligible for a prize will be removed from the competition if they do not open source their solutions."

---

## 1. 最终提交

| 槽位 | 提交 ref | 内核 | 公开分 | 说明 |
|---|---|---|---|---|
| ① | 57414713 | `arc3-form-d1-t55` v1 | **32.61** | dfranzen M2 基座，启动超时修复版 |
| ② | 57653227 | `arc3-slm-plus-55min-startup-fix` v2 | **26.95** | lalalia 强记忆基座 + form_priority 补丁 |

**最终公开榜**：#303 / 5070（前 6.0%），铜牌线 #508 = 31.62。

私有榜评分机制：Kaggle 用私有测试集重跑这两份，**取较高分**；跑崩的 kernel 会被丢弃。

---

## 2. 方案架构

### 基础组件（均为公开可用组件）

| 组件 | 来源 |
|---|---|
| Agent harness | Tufa Labs Duck harness + Daniel Franzen "Milestone-2" 补丁 |
| 调度器 | 上游 Duck 默认调度；部分变体尝试过 shiiin9 的 D'（详见 §4 结论） |
| 推理模型 | `dfranzen/intel-qwen3.8-flash-next-w4a16-autoround` |
| 推理引擎 | SGLang / Pennyroyal（竞赛镜像内置） |
| 运行环境 | Kaggle Notebook，RTX PRO 6000（`g4-standard-48`），9 小时上限，无联网 |

### 评分公式（官方，用于理解优化目标）

单关：`s_i = min(1.15, (h_i / a_i)²)`，其中 `h_i` = 人类基准动作数，`a_i` = agent 动作数。
整局：`S = 100 × min(Σ(i·s_i)/W, Σ_{已通关} i / W)`，`W = n(n+1)/2`。
总分 = 各游戏 `S` 的算术平均。

⇒ **得分 ≈ 9 小时预算内能覆盖多少游戏 × 每游戏动作效率。**

---

## 3. 我们的贡献

### 3.1 启动超时诊断与修复（本方案唯一的实质性代码改动）

**问题**：所有 0.00 分的提交都来自同一原因——模型冷启动时间超过 harness 的等待上限。

**量化**：harness 有两层等待，容易被误解为只有一层：

```
第 1 层  SERVER_STARTUP_TIMEOUT     = 720s   (等 /health 返回 200)
第 2 层  ARC3_HTTP_RETRY_INITIAL    = 900s   (每个 agent 首次请求前的宽限)
─────────────────────────────────────────────
总容忍 = 27 分钟
```

而模型冷启动实测 **18 ~ 37 分钟**（两次独立观测）。**27 < 37 → 结构性不足**，不是概率问题。

**修复**（`notebooks/arc3-form-d1-t55.ipynb`）：

```python
SERVER_STARTUP_TIMEOUT = 55 * 60        # 720  -> 3300 秒
os.environ['ARC3_HTTP_RETRY_INITIAL_SECONDS'] = '3600'   # 900 -> 3600 秒
```

**效果**：总容忍 27 分钟 → 115 分钟，余量 78 分钟。

**实测对照**（同一账号）：

| 内核 | 总容忍 | 提交数 | 0.00 次数 |
|---|---|---|---|
| form_d1 原版（720s） | 27 min | 8 | **2**（另有 1 次 10.32 半启动） |
| 三个修复版（3300s） | 70 ~ 115 min | 6 | **0** |

### 3.2 参数消融：`analyzer_timeout`

在 lalalia 基座上把 `bm.solver.analyzer_timeout` 从 900s 提到 3600s（当初动机是"对齐某公开方案"），同账号对照：

- 900s 版：**26.95**
- 3600s 版：**25.51**（−1.44）

⇒ **该参数不是瓶颈**。合理解释：9 小时预算固定，单关分析放宽后会挤占其他游戏的探索时间，覆盖率下降。

### 3.3 调度器补丁的对照结论

有两条不同的补丁常被混淆，我们用同账号实测区分：

| 补丁 | 实测 | 结论 |
|---|---|---|
| shiiin9 D'（`A·M·C+B·φ` 公式） | 引用作者的公开对照：lalalia 无补丁 33.94 → 加 D' 23.57（−10.37） | **负收益，不采用** |
| form_priority（`eff_const=100` 那套） | 我方：lalalia 25.59/23.06 → +form_priority 26.95/25.51（+1.5 均值） | 小幅正收益，采用 |

### 3.4 选票决策（Final Submission 选择）

在"两份取 max、出错丢弃"的机制下，第二槽的价值是**兜底**。我们按"私有榜铜线敏感性"建模：

| 私有铜线 | 同内核双份（32.61+30.64） | 异内核（32.61+26.95） |
|---|---|---|
| ≤25 | 75~86% | **100%** |
| 27 | **61%** | 37.5% |
| 31.6 | **23.4%** | 12.5% |

因 32.61 那份的内核存在 25% 归零率（720s），双份同内核的双零风险为 6.25%，且**0 分不可逆**（排名垫底 = 必然无牌）。最终选择 **32.61 + 26.95**：上不封顶、下有保底、永不 0 分。

### 3.5 平台故障期的识别

赛程末期 RTX 6000 实例出现启动时间 10~60 分钟随机、慢实例后段再慢 ~10% 的现象（社区第 3 名独立实测，多帖侧证）。这解释了同期集体性的分数下滑与 0 分聚集，**不代表方案本身退化**。

---

## 4. 实验记录

全部 21 次提交的分数分布（同一账号、同一竞赛）：

| 内核族 | 发数 | 分数 | 中位 | 归零率 |
|---|---|---|---|---|
| form_d1（720s） | 8 | 32.61 / 30.64 / 27.05 / 25.18 / 24.22 / 10.32 / 0.00 / 0.00 | 26.1 | **25%** |
| slm-plus（3300s） | 2 | 26.95 / 25.51 | 26.2 | **0%** |
| form-d1-t55（3300s） | 2 | 26.31 / 22.14 | 24.2 | **0%** |
| lalalia-final（3300s） | 2 | 25.59 / 23.06 | 24.3 | **0%** |
| d-prime 系（2400s） | 3 | 27.53 / 24.44 / 24.99 | 24.99 | 0% |
| d-prime v1 | 2 | 27.91 / 26.16 | 27.0 | 0% |
| 其他 | 2 | 0.00 / 0.00 | — | — |

**主要观察**：
1. 同一内核的单次波动极大（σ ≈ 3.8），**单次高分多为上尾抽样**，不代表能力均值。
2. **启动超时是唯一可被工程手段消除的失败源**——修复后归零率归零。
3. 不同基座（dfranzen 原版 vs lalalia 强记忆）在同一预算下表现相近，差异主要在抽样。

---

## 5. 复现

1. 在 Kaggle 上以 **ARC-AGI-3** 竞赛上下文新建 Notebook，加速器选 **RTX PRO 6000**，**关闭联网**。
2. 上传 `notebooks/arc3-form-d1-t55.ipynb`（或 `arc3-slm-plus-v2.ipynb`）。
3. 挂载竞赛数据与模型 `dfranzen/intel-qwen3.8-flash-next-w4a16-autoround`。
4. 全量运行（约 9 小时），产物 `submission.parquet` 自动生成。
5. 提交后由 Kaggle 在私有测试集上重跑评分。

> 注意：`SERVER_STARTUP_TIMEOUT` 必须 ≥ 3300 秒。设为 720 秒会导致模型未就绪即开始交互，产出全零提交。

---

## 6. 许可与署名

本仓库按「原创 / 衍生」**分区双轨**授权：

| 范围 | 内容 | 许可 |
|---|---|---|
| **本人原创** | 本 `README.md`、`LICENSING.md`、`LICENSE-MIT-0`；§3.1 的启动超时诊断与修复（`SERVER_STARTUP_TIMEOUT` 720→3300、`ARC3_HTTP_RETRY_INITIAL_SECONDS` 900→3600）；§3.2 / §3.3 / §3.4 / §3.5 的消融与选票分析结论 | **MIT-0** — 见 `LICENSE-MIT-0`（无条件、无署名要求，等同公有领域） |
| **上游衍生** | `notebooks/arc3-form-d1-t55.ipynb`、`notebooks/arc3-slm-plus-v2.ipynb` 中的 harness / 调度 / 记忆主体代码 | **Apache-2.0** — 见 `LICENSE`，署名见 `THIRD_PARTY.md` |

上游衍生部分因其原始许可为 Apache-2.0，按其条款保留声明，未作更宽授权；本人原创部分以 MIT-0
授权，即无条件、无署名要求、可用于任何目的，符合 ARC Prize 对参赛者自撰代码
「permissive public domain license (eg. CC0 or MIT-0)」的要求。

如需仅取用本人原创的改动（而非完整 notebook），可直接适用 `LICENSE-MIT-0` 条款，无需署名。

- **第三方组件署名**：见 [`THIRD_PARTY.md`](THIRD_PARTY.md)。

### 贡献归属说明（重要）

本方案的核心 harness、调度启发式与模型均来自公开的开源项目，**我们未对算法本身做出创新**。我们的工作集中在：

1. 启动超时机制的分析与修复（使方案在真实冷启动分布下可稳定运行）；
2. 参数消融（`analyzer_timeout`、调度补丁）的对照实验；
3. 提交选择的风险建模；
4. 平台故障期的成因识别。

我们的两份 Final Submission 分数分别为 **32.61 / 26.95**，均未达到竞赛奖金线所需的水平；本仓库主要用于满足开源义务与记录实验过程。

---

## 7. 引用

```bibtex
@misc{weitaoguo_arcprize2026_agi3,
  title  = {ARC Prize 2026 ARC-AGI-3 solution: startup-timeout-fixed Duck harness},
  author = {weitaoguo},
  year   = {2026},
  note   = {Kaggle competition submission; baseline harness by Daniel Franzen and Tufa Labs}
}
```
