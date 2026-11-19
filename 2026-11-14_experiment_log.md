# 实验日志 2026-11-14

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-14（周六） |
| 项目 | ZS11RS3 A/C 同源共线性与 ChIP 父峰原始计数 |
| 今日目的 | 完成 A/C 双向最佳命中及共线性交集，重新输出三类修饰合并父峰的原始计数。 |
| 运行目录 | `D=/share/home/cpliu25/001.work/Ding`；`G=/share/home/cpliu25/003.gene/ZS11_last` |
| 运行概况 | AC 筛选与独立核验通过；三种 ChIP 原始矩阵完成。 |

## 今日操作

### A/C 同源共线性

1. **18:00–18:15** 准备代表蛋白并完成 A→C、C→A 双向 BLASTP。
2. **20:30–20:55** 生成严格互为最佳命中与 MCScanX 交集，独立核验和脚本检查通过。

### ChIP 父峰原始计数

1. **21:05–21:25** 生成三种修饰的合并 BED 和 10 样本/修饰的 raw-count 矩阵。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `G/002ACty/scripts/prepare_proteins.py` | 不适用（非 Git） | 准备代表蛋白 |
| `G/002ACty/scripts/run_blast.py` | 不适用（非 Git） | 双向 BLASTP |
| `G/002ACty/scripts/select_pairs.py` | 不适用（非 Git） | RBH 与共线性筛选 |
| `G/002ACty/scripts/verify_pairs.py` | 不适用（非 Git） | 独立核验 |
| `G/002ACty/code_check.5EZ03hdQ/run_AC.sh` | 不适用（非 Git） | 保留的流程入口检查副本 |
| `D/ChIP_diff_peak/raw_read_counts/count_merged_peaks.py` | 不适用（非 Git） | 合并父峰计数 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 代表蛋白 | 41009601 | 未记录 | 成功 | 18:00 | agent-ARM-35 | `G/002ACty/logs/prepare_41009601.out` |
| A→C／C→A BLASTP | 41009620／41009621 | 未记录 | 成功 | 18:15 | 各见日志 | `G/002ACty/logs/A_vs_C_41009620.out`、`G/002ACty/logs/C_vs_A_41009621.out` |
| RBH 与共线性 | 41017447 | 未记录 | 成功 | 20:31 | agent-ARM-35 | `G/002ACty/logs/select_41017447.out` |
| 独立脚本检查 | 41020511 | 未记录 | 成功 | 20:55 | agent-ARM-04 | `G/002ACty/code_check.5EZ03hdQ/check_41020511.out` |
| ChIP 父峰计数 | 41021566 | 未记录 | 成功 | 21:25 | agent-ARM-04 | `D/ChIP_diff_peak/raw_read_counts/logs/dsub.out` |

## 环境信息

- AC 工具包为 NCBI BLAST+ 2.17.0+（ARM64 包名）及 `G/002ACty/software/MCScanX.tar.gz` 的 MCScanX-master（发行版本、Commit 未记录）。ChIP 运行 provenance 记录 bedtools 2.31.1。Python 与 dsub 运行时版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| A/C 同源共线性 | 阈值 | E-value ≤1×10⁻⁵，单个 HSP 覆盖双方蛋白均 ≥70%，按合格 HSP 最大 bit score 取最佳，严格 RBH 排除并列；MCScanX 每方向最多 5 个合格目标 |
| ChIP 父峰原始计数 | 口径 | 使用当前排除后 BAM，bedtools multicov 默认过滤，按重叠 alignment record 计数 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| A/C 同源共线性 | 严格 RBH 总数／有共线性支持 | 30,531／26,226 对 | `G/002ACty/AC_summary.json` |
| A/C 同源共线性 | MCScanX blocks | 2,015 | 同上 |
| ChIP 父峰原始计数 | K43／K273／K92 区间数 | 61,787／40,537／53,496 | `D/ChIP_diff_peak/raw_read_counts/provenance.json` |

- K92 当日矩阵采用合并后的父峰；后续 TE 与 QIE 两次拆分均另有独立矩阵。

## 主要输出文件

- `G/002ACty/AC_reciprocal_best.tsv`、`G/002ACty/AC_reciprocal_best_syntenic.tsv`、`G/002ACty/AC_validation.json`。
- `D/ChIP_diff_peak/merged_peaks/`、`D/ChIP_diff_peak/raw_read_counts/`。

## 下一步计划

1. 针对长 K92 父峰验证拆分后覆盖守恒与未拆峰计数一致性。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-14 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`G/002ACty/AC_summary.json`、`G/002ACty/AC_validation.json`、`D/ChIP_diff_peak/raw_read_counts/provenance.json`。
