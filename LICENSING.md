# LICENSING — 分区双轨授权

本仓库同时包含**本人原创**内容与**上游开源衍生**代码，二者许可不同，按文件/段落分区适用。

---

## 1. 归属与许可对照表

| 路径 / 内容 | 归属 | 适用许可 |
|---|---|---|
| `README.md` | Weitao Guo（原创） | **MIT-0** |
| `LICENSING.md` | Weitao Guo（原创） | **MIT-0** |
| `LICENSE-MIT-0` | Weitao Guo（原创） | — （许可正文本身） |
| `notebooks/arc3-form-d1-t55.ipynb` 中由本人修改的参数（`SERVER_STARTUP_TIMEOUT` 720→3300s、`ARC3_HTTP_RETRY_INITIAL_SECONDS` 900→3600s）及配套注释 | Weitao Guo（原创） | **MIT-0** |
| `notebooks/arc3-form-d1-t55.ipynb` 其余部分（Duck harness、调度启发式、评分封装等） | Daniel Franzen / Tufa Labs 等上游作者 | **Apache-2.0** |
| `notebooks/arc3-slm-plus-v2.ipynb` 全文（本人未改动逻辑，仅沿用上游参数修复） | Vickyfym 等上游作者 | **Apache-2.0** |
| `THIRD_PARTY.md` | Weitao Guo（原创文档） | **MIT-0** |
| `LICENSE`（Apache License 2.0 全文） | Apache Software Foundation | 随上游代码保留 |

**简言之**：取用本仓库的**分析结论、超时修复参数、文档** → MIT-0，无条件、无署名要求。
取用**notebook 主体代码** → 遵守 Apache-2.0（保留版权与许可声明，见 `THIRD_PARTY.md`）。

---

## 2. 为什么这样分

### 2.1 竞赛规则要求

ARC Prize 2026 官方规则对参赛者自撰代码的许可要求为：

> "all code and methods **authored by the submitter** must be made open source under a
> **permissive public domain license (eg. CC0 or MIT-0)**"

并要求在**收到官方私有榜评分之前**完成开源：

> "Participants must open source their solutions **before receiving official private evaluation scores**."

规则同时对**第三方代码**另有口径（Apache-2.0 等常规宽松许可可接受）。因此对衍生自上游的部分，
保留 Apache-2.0 才符合上游许可条款；对本人原创部分，统一适用 MIT-0。

### 2.2 上游许可约束

上游组件（Tufa Labs Duck harness、Daniel Franzen M2 补丁、Vickyfym lalalia 基座）均为 Apache-2.0。
Apache-2.0 要求衍生分发时保留其版权、许可与 NOTICE 声明，故不得将衍生代码改用 MIT-0 重新授权。
本仓库因此不做「整仓换许可」，而是**按来源分区**：谁的代码，用谁的许可。

---

## 3. MIT-0 全文

见 [`LICENSE-MIT-0`](LICENSE-MIT-0)。要点：无条件授予使用、复制、修改、合并、发布、再许可、销售的权利，
**不要求署名**，不提供任何担保。

---

## 4. 时间线

| 日期 | 事件 |
|---|---|
| 2026-10-08 | 首条 ARC-AGI-3 提交 |
| 2026-11-03 | 本仓库首次公开（当时整仓标注 Apache-2.0） |
| 2026-11-03 | Final Submission 选定：`arc3-form-d1-t55`（public 32.61）+ `arc3-slm-plus-55min-startup-fix`（public 26.95） |
| **2026-12-04** | **本文件加入：原创部分改授 MIT-0，与上游 Apache-2.0 分区。此时 `privateScore` 仍为空，私榜评分尚未下发。** |
| 2026-12-04 | 竞赛官方公布日（Results announced） |

---

## 5. 联系方式

如需就许可范围提出澄清或更正，请开 GitHub Issue，或通过 Kaggle 联系 `weitaoguo`。
