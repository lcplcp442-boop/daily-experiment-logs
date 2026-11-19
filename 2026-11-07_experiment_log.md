# 实验日志 2026-11-07

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-07（周六） |
| 项目 | 逐比对排除完成及 primary alignment 重新计数 |
| 今日目的 | 确认 75 个排除任务和分组汇总，统一结果的 primary alignment 统计口径。 |
| 运行目录 | `M=/share/home/cpliu25/001.work/rebuild_metadata_20261106_220104`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 逐比对排除与分组汇总完成，primary 重计数和 RNA 全流程重计数完成。 |

## 今日操作

1. **03:28** 75 个输入的逐比对排除完成，按组宽表写出 15 行。
2. **15:41–15:48** 重计排除前后 primary alignments，并更新染色体及按组统计。
3. **17:42–17:44** 对 15 个 RNA 样本补计 clean 和 mapped reads 等阶段；17:43 开始清理口径不符的旧统计文件，清单留档。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `M/summarize_exclusion_groups.py` | 不适用（非 Git） | 按材料汇总 |
| `M/primary_recount_20261107_154131/recount_primary_exclusion.py` | 不适用（非 Git） | 各 BAM 阶段 primary 重计数 |
| `M/primary_recount_20261107_154131/submit.sh` | 不适用（非 Git） | primary 重计数作业入口 |
| `M/rna_primary_recount_20261107_174235/recount_rna_full.py` | 不适用（非 Git） | RNA 15 样本分阶段统计 |
| `M/rna_primary_recount_20261107_174235/submit.sh` | 不适用（非 Git） | RNA 统计作业入口 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 逐比对排除 | 40894440 | 2026-11-06，确切提交时刻未记录 | 成功 | 03:28 | agent-ARM-43 | `M/job_40894440.out` |
| 按组排序汇总 | 40894448 | 未记录 | 成功 | 03:28 | agent-ARM-35 | `M/ordered_summary_40894448.out` |
| primary 重计数 | 40900950 | 未记录，15:41 已启动 | 成功 | 15:48 | agent-ARM-32 | `M/primary_recount_20261107_154131/job_40900950.out` |
| RNA 分阶段统计 | 40902093 | 未记录，17:42 已启动 | 成功 | 17:44 | agent-ARM-35 | `M/rna_primary_recount_20261107_174235/job_40902093.out` |

## 环境信息

- samtools 1.24、bedtools 2.31.1（上一日运行的 `M/method.json`）。重计数使用 Python 3.11 系列（缓存文件名），运行时补丁版本未记录；`E` 补记时为 3.11.16。dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 逐比对排除 | 覆盖范围 | INPUT、K43、K273、K92、ATAC、BS 各 10 份及 RNA 15 份 |
| 计数口径 | 单位 | 按 primary alignment 统计排除前后记录；与初版全部比对记录的分母不同 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| 有序排除汇总 | 样本行／宽表行 | 75／15 | `M/ordered_summary_40894448.out` |
| RNA BnRS-508 | clean／mapped reads | 73,135,570／68,120,288 | `M/rna_primary_recount_20261107_174235/job_40902093.out` |

- 初版统计与最终 primary 统计不可直接比较，移除的旧统计文件留有 `M/deleted_incorrect_statistics.json` 清单。

## 主要输出文件

- `M/primary_recount_20261107_154131/reads_after_exclusion_ordered.tsv`，有序 primary 计数。
- `M/primary_recount_20261107_154131/chromosome_before_after_primary.tsv`，分染色体计数。
- `M/rna_primary_recount_20261107_174235/`，RNA 各阶段统计及运行日志。

## 下一步计划

1. 从 BAM 独立抽样计数并与汇总表核对。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-07 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`M/job_40894440.out`、`M/ordered_summary_40894448.out`、两个重计数作业日志。
