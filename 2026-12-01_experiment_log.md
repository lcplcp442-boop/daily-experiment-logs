# 实验日志 2026-12-01

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-12-01（周二） |
| 项目 | ChromHMM 训练前硬掩膜复算；AC 同源对及表达矩阵整理 |
| 今日目的 | 让 HMM 学习和解码均避开排除区间，输出可追踪的四材料状态变化。同时建立 AC 同源基因与 A 侧 K43 一对一集合的对应表，为基因表达和修饰联合定量准备配对输入。 |
| 运行目录 | `H=/share/home/cpliu25/001.worktu/chromhmm_A_4marks`；`J=/share/home/cpliu25/001.worktu/chromhmm_A_4marks/strict_pretraining_mask`；`A=/share/home/cpliu25/001.work2/ACgene`；`W=/share/home/cpliu25/001.work`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 5 项作业或操作，编号与核验状态见下表。 |
| 最关键结果 | 硬掩膜版保留 1,702,283 个 200 bp 窗口，分为 105,306 个独立 HMM 块，最终选 8 状态。整理 30,531 对 AC 同源基因，其中 A 端符合 K43 一对一集合的有 10,441 对。 |

## 今日操作

1. **17:14–17:22** A01 硬掩膜试跑、全 A 4／6／8 状态训练和报告依次完成。沿用上一日二值结果，从训练及解码输入剔除任何与 step08 BED 重叠的窗口，将连续有效块分别作为序列。
2. **17:37–18:10** 发布 Low_signal 放在 U8 的状态版本，将统一映射应用于模型、轨迹、转换表及注释，输出四材料 alluvial 图。`H/results` 指到 `J/results_low_signal_last`。
3. **18:11–21:43** 整理 AC 同源配对、K43 一对一不含 K273 的基因表与交集，导出全量 A/C 列表和 A 侧 K43 筛中的配对 A/C 列表。
4. **22:19** 输出 A、C 两侧五材料基因表达的每拷贝 RRPM 均值表，供次日按同源对计算 HEB。时刻按产物时间记录。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `J/scripts/chromhmm_hardmask.py` | 未记录 | 硬掩膜、训练序列分块、坐标恢复与审计 |
| `J/scripts/run_chromhmm_hardmask.sh` | 未记录 | A01、全 A 与报告作业入口 |
| `J/scripts/hard_mask_report.py` | 未记录 | 状态报告和模型选择 |
| `J/scripts/chromhmm_low_signal_last.py` | 未记录 | 低信号状态重新编号 |
| `J/results_low_signal_last/alluvial_native_coverage_order/chromhmm_alluvial_native_coverage_order.R` | 未记录 | 按原生覆盖顺序绘制轨迹 |
| `J/software/alluvial_R_lib_job/compile_and_plot.sh` | 未记录 | alluvial 包安装与绘图的首次调度入口 |
| AC 清单／RNA 提取当日入口未定位 | 未记录 | 文件、上游对照和逐行核验详见结果 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| A01 硬掩膜 | 43303119 | 17:14 | 成功 | 17:14 | agent-ARM-03 | `J/logs/pilot.out` |
| 全 A 硬掩膜模型 | 43303121 | 17:14 | 成功 | 17:20 | agent-ARM-41 | `J/logs/full.out` |
| 硬掩膜报告 | 43303122 | 17:14 | 成功 | 17:22 | agent-ARM-35 | `J/logs/report.out` |
| alluvial 首次作业 | 43303743 | 见 plot.job | 失败，退出码 10001 | 见作业日志 | agent-ARM-11 | `J/software/alluvial_R_lib_job/plot.err` |
| AC 配对和表达矩阵 | 未记录 | 未记录 | 产物已核验 | 22:19 | 未记录 | `A/gene/` 和 `A/表达量/` |

## 环境信息

- ChromHMM 1.28（留档 JAR `Version`）。硬掩膜训练脚本可调用编译后的本地复用 worker 内核，源码参照 `c38e1b44943c522b4ac03292c3bea2af8509161f`。`J/software/kernel_verification.txt` 记录拆分序列测试下模型、发射和转移表与官方 JAR 字节一致。
- Python 3.11.16、pysam 0.24.0、NumPy 1.26.4 为 `E` 补记环境；绘图脚本用 ggplot2、ggalluvial，`R` 补记环境为 R 4.4.3、ggplot2 4.0.3；当次 ggalluvial 和 AC 提取运行时版本未独立定位。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 硬掩膜 | 窗口及坐标 | 200 bp；与 `W/rebuild_metadata_20261106_220104/step08_A_only.exclude.bed` 重叠即排除。每个连续可用块独立训练或解码，排除窗及无观察的末端部分窗恢复为 NA |
| 模型选择 | 判据 | 重复中位 κ 距最佳不超过 0.05，最小状态覆盖 ≥0.15%，任何状态对至少一标记发射概率差 ≥0.15，选择满足条件的最大 K |
| AC 筛选 | 配对单位 | 按 `G/002ACty/AC_reciprocal_best.tsv` 的 A_gene、C_gene 原始顺序，按 A 端命中 K43 一对一集合筛配对，保留匹配的 C 端；表达表沿用 5 材料 per-copy RRPM |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| 硬掩膜范围 | A01–A10 全长／mask 窗口 | 431,794,145 bp／456,682 个 | `J/results_low_signal_last/mask_windows.tsv` |
| 有效输入 | 每材料窗口／独立块数 | 1,702,283／105,306 | `J/results_low_signal_last/training_input_audit.tsv` |
| 状态轨迹 | 共同有效范围；全程 U8 | 340,456,600 bp；187,399,200 bp（55.0435%） | `J/results_low_signal_last/trajectory_summary.tsv` |
| AC 配对 | 全量对／A 端符合 K43 子集 | 30,531／10,441 | `A/gene/001allgene/AC_homolog_gene_pairs.tsv`、`A/gene/002Agene/001AChomolog_K4311_A.tsv` |
| K43 交集 | K43 清单基因／与同源基因集合交集 | 28,521／21,390 个基因 ID | `A/gene/001allgene/K43_one_to_one_genes.without_K273.tsv`、`AC_K43_gene_intersection.without_K273.tsv` |
| 活跃表达输入 | A、C 表行数 | 各 30,531 基因，每行 5 材料 | `A/表达量/` |

### 硬掩膜模型和结果口径

| 状态数 | 重复中位 κ | 最低重复 κ | 最小状态覆盖 | 状态对最小的最大标记差 | 是否采用 |
|---|---:|---:|---:|---:|---|
| 4 | 0.90447 | 0.87551 | 5.9351% | 0.73132 | 否 |
| 6 | 0.89196 | 0.87060 | 0.5145% | 0.76625 | 否 |
| 8 | 0.88425 | 0.86494 | 0.5042% | 0.76570 | 是 |

8 状态报告的 ZS11、AA、AC、AACC 重复 κ 分别为 0.8649、0.8937、0.8748、0.9006。4 状态运行 63 轮，6 和 8 状态均达 100 轮上限。E2 → U8 为标签变更，保留原拟合和基因组分配。状态名称根据发射概率与 TSS 等注释暂定。已有 RNA 差异和甲基化用于状态关联注释。

### 相邻阶段状态转换与绘图异常

| 阶段 | 共同有效 bp | 状态变化 bp | 变化比例 | 所有重复支持的变化 bp |
|---|---:|---:|---:|---:|
| ZS11 → AA | 340,456,600 | 47,844,000 | 14.0529% | 21,935,800 |
| AA → AC | 340,456,600 | 43,313,800 | 12.7223% | 21,115,200 |
| AC → AACC | 340,456,600 | 42,454,000 | 12.4697% | 21,068,600 |

三条转换的分母均是共同有效 340,456,600 bp，来源 `J/results_low_signal_last/transition_summary.tsv`。全程四组轨迹表有 1,699 种观测到的状态组合。alluvial 首次提交的错误日志显示 ggalluvial 未能安装或载入，退出码 10001。18:10 的最终 PDF、PNG 和 TIFF 已留档，未定位到对应的成功调度回执和实际所用 ggalluvial 版本。

### 配对清单复核

30,531 对的 A/C ID 与互为最佳匹配源表逐行一致。10,441 对均满足 A 端筛选，C 端也独立命中 K43 一对一集的为 7,842 对。C 侧名单保留其余同源成员，以便下一步统计其候选峰。可对照的既有表达矩阵为 `W/Ding2/1/RNA/RRPM/RNA_per_copy_RRPM.average.txt`。

## 主要输出文件

- `H/results/` 的模型、`segments/`、`adjacent_transitions/`、`state_id_mapping.tsv`、`trajectory_summary.tsv`、`model_selection.tsv` 及 alluvial PDF、PNG、TIFF；`A/gene/` 下的全量与子集列表以及 `A/表达量/` 的 A、C 表。

## 下一步计划

1. 基于子集构建 RNA 与 K43 的每样本计数、每拷贝 RRPM 和材料均值矩阵；基于全量同源对计算 HEB。

---

生成/补记：2026-12-04 21:44（北京时间）；状态截至：2026-12-01 日终（北京时间）。调度未留存精确时刻时，时间取作业回执、日志或产物文件时间。
来源：`J/logs/`、`J/results_low_signal_last/README.md` 和各统计表；`A/gene/`、`A/表达量/`、`G/002ACty/AC_reciprocal_best.tsv`。
