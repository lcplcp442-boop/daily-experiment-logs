# 实验日志 2026-11-10

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-10（周二） |
| 项目 | 全区间 ChIP／RNA 原始定量与 AC×2 RRPM |
| 今日目的 | 合并三类 ChIP 峰、拆分长 K92 区间，定量并验证组均值 RRPM 阈值复算。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 五个历史作业均成功，生成 12 份 RRPM 与 12 份材料均值矩阵。 |

## 今日操作

1. **10:50–11:27** 合并各修饰的 10 份峰，做 K92 TE 拆分并完成 30 个 ChIP 样本的计数。
2. **11:29–11:39** 对 15 个 RNA 样本做全基因 featureCounts。
3. **16:51–16:52** 重算 RNA 和三种 ChIP RRPM，18:20 完成阈值复核。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `W/prepare_full_count_regions.py` | 不适用（非 Git） | 合并和 K92 TE 拆分，含覆盖及边界检查 |
| `W/count_full_chip_regions.py` | 不适用（非 Git） | 30 个 ChIP 样本计数 |
| `W/count_full_rna.py` | 不适用（非 Git） | 15 个 RNA 样本计数 |
| `W/generate_full_rrpm.py` | 不适用（非 Git） | 12 份矩阵与材料均值 |
| `W/audit_rrpm_thresholds.py` | 不适用（非 Git） | 逐值与阈值类别复核 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 区间构建 | 40947243 | 未记录 | 成功 | 10:50 | agent-ARM-35 | `W/full_count_regions_40947243.out` |
| ChIP 计数 | 40947309 | 未记录 | 成功 | 11:27 | agent-ARM-35 | `W/full_ChIP_counts_40947309.out` |
| RNA 计数 | 40947595 | 未记录 | 成功 | 11:39 | agent-ARM-35 | `W/Ding_RNA_counts_40947595.out` |
| RRPM | 40955557 | 未记录 | 成功 | 16:52 | agent-ARM-35 | `W/Ding_RRPM_ACx2_40955557.out` |
| 阈值审计 | 40957475 | 未记录 | 成功 | 18:20 | agent-ARM-35 | `W/audit_RRPM_thresholds_40957475.out` |

## 环境信息

- 脚本指向的 `E` 在补记时为 featureCounts 2.1.1、bedtools 2.31.1、Python 3.11.16。历史 Python 补丁版、dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA | 计数参数 | exon/gene_id，`-Q 10 --primary -p --countReadPairs -B -C -s 2 -T 8` |
| K92 | 区间构建 | 53,496 个父区间，长区间按 TE 边界拆分，最终最长 5,000 bp |
| RRPM | 归一化 | raw count × spike factor ÷ rice Last reads × 10⁶ × 剂量系数；AzC2 的 A/C 均乘 2，其余乘 1，只应用一次，输出保留 12 位小数 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| K43／K273／K92 | 区间数，每种 10 个样本 | 61,787／40,537／306,771 | `W/full_ChIP_counts_40947309.out` |
| K92 | 拆分前后覆盖 | 均为 216,307,185 bp | `W/full_count_regions_40947243.out` |
| RRPM | 样本、矩阵、均值矩阵 | 45、12、12 | `W/Ding_RRPM_ACx2_40955557.out` |
| RRPM 阈值复核 | 发生分类变化的组均值 | 8 个 assay×亚基因组组合均为 0 | `W/audit_RRPM_thresholds_40957475.out` |

- 以下旧矩阵目录按当时脚本和作业输出记载；补记时当前 Ding 流程已多次重建，历史矩阵的现存性未独立确认。

## 主要输出文件

- `W/full_quantification/regions/` 与 `W/full_quantification/ChIP_counts/matrices/`，作业记录的区间、计数路径。
- `W/Ding/RNA_counts/` 与 `W/Ding/RRPM/`，历史计数及 RRPM 输出位置。

## 下一步计划

1. 根据当次定量批次对 RNA、三类 ChIP 的 A/C 差异结果做完整性复核。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-10 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`W/full_count_regions_40947243.out`、`W/full_ChIP_counts_40947309.out`、`W/Ding_RNA_counts_40947595.out`、`W/Ding_RRPM_ACx2_40955557.out`、`W/audit_RRPM_thresholds_40957475.out`。
