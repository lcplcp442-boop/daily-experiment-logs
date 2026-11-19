# 实验日志 2026-11-09

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-09（周一） |
| 项目 | 一对一峰–基因定量与 ChIP 新旧信号比较 |
| 今日目的 | 完成一对一映射的 raw count、RRPM 和按材料汇总，比较 30 个 ChIP 样本的重 callpeak 和 bigWig。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`O=/share/home/cpliu25/001.work/oneduione`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 一对一、定量、重 callpeak 与 bigWig 比较完成。首次 bigWig 比较中止，续跑完成。 |

## 今日操作

1. **02:24** 一对一映射和 K273 排除完成。
2. **11:22–11:58** 完成 RNA 与 K43 配对 raw counts、RRPM 和材料总量汇总。
3. **16:55–18:15** 用当前 BAM 重 callpeak；17:27 完成 30 条 RRPM bigWig，首次比较中止后由续跑任务完成 30 条比较。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `O/scripts/callpeak_exclA.py` | 不适用（非 Git） | 重 callpeak |
| `O/scripts/select_one_to_one.sh` | 不适用（非 Git） | 筛选一对一及 K273 排除 |
| `O/scripts/quantify_raw_counts.py` | 不适用（非 Git） | RNA/ChIP 原始定量 |
| `O/scripts/calculate_rrpm.py` | 不适用（非 Git） | 一对一 RRPM |
| `W/BW/scripts/recall_BW_and_compare.py` | 不适用（非 Git） | 重 callpeak 及峰比较 |
| `W/BW/scripts/generate_rrpm_bigwigs.py` | 不适用（非 Git） | ChIP RRPM bigWig |
| `W/compare_old_new_bigwigs.py` | 不适用（非 Git） | 新旧 bigWig 比较 |
| `W/compare_old_new_bigwigs_optimized.py` | 不适用（非 Git） | 续跑比较脚本 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 一对一映射 | 40920006 | 未记录 | 成功 | 02:24 | agent-ARM-35 | `O/logs/job_40920006.out` |
| 一对一定量／RRPM | 40924775／40925101 | 未记录 | 成功 | 11:22／11:45 | agent-ARM-35 | `O/logs/counts_40924775.out`、`O/logs/rrpm_40925101.out` |
| ChIP 重 callpeak | 40929309 | 未记录 | 成功 | 18:15 | agent-ARM-04 | `W/BW_recall_40929309.out` |
| ChIP RRPM bigWig | 40929602 | 未记录 | 成功 | 17:27 | agent-ARM-19 | `W/BW_bigwig_40929602.out` |
| bigWig 比较／续跑 | 40929678／40929728 | 未记录 | 已终止／成功 | 17:26／17:37 | agent-ARM-35 | `W/BW_compare_40929678.out`、`W/BW_compare_resume_40929728.out` |

## 环境信息

- MACS2 2.2.9.1（重 callpeak 脚本运行前校验），featureCounts 2.1.1（原始输出表头）。`E` 补记快照为 bedtools 2.31.1、deepTools 3.5.5、pyBigWig 0.3.22、Python 3.11.16；运行时未另行留档的版本以该快照标注。dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA/K43 | 计数 | RNA 按 exon/gene_id、MAPQ≥10、primary、配对及反向链计数；K43 对所选 BED 逐样本 multicov |
| ChIP 轨道 | 归一化 | 10 bp、28 线程/轨道、2 workers，使用 INPUT 推导的 spike factor × 10⁶ / assay rice Last reads |
| 新旧轨道 | 口径 | AzAz 比 A、C2C2 比 C、其余比 A+C；缺失按零，逐区间按碱基长度加权 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| K43–基因 | 一对一关系／排除 K273 后保留 | 39,835／28,521（A 13,073、C 15,448） | `O/results/mapping/summary.txt` |
| RNA/K43 | 配对定量的样本数 | RNA 15、K43 10 | `O/results/quantification/qc/validation.tsv` |
| ChIP 重 callpeak | 新峰数（每种修饰 10 个样本合计） | K43 419,276；K273 244,926；K92 269,774 | `W/BW/comparison/summary_by_mark.tsv` |
| 新旧 bigWig | 超过浮点容差的样本／比较样本 | 24／30；最低 Pearson 0.998032 | `W/BW/bw_comparison/summary_by_mark.tsv` |

- 6 个 C2C2 ChIP 样本在容差内一致。其余 24 个的差异在匹配缩放精度后仍存在。峰比较与轨道比较均为描述性核对。

## 主要输出文件

- `O/results/quantification/`、`O/results/RRPM/`，配对计数及 RRPM。
- `O/results/RRPM/material_totals/各材料AC总量.xlsx`，材料总量。
- `W/BW/status.json`、`W/BW/bigwig_status.json`、`W/BW/bw_comparison/per_sample.tsv`，峰与轨道结果。

## 下一步计划

1. 以重 callpeak 为输入合并三种修饰峰，并明确 K92 拆分验证标准。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-09 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`O/logs/`、`W/BW/metadata/`、`W/BW/bw_comparison/新旧BW比较说明.md`。
