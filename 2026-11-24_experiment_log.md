# 实验日志 2026-11-24

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-24（周二） |
| 项目 | 无 spike-in DESeq2 对照与 ChIP RRPM 轨道读段延伸 |
| 今日目的 | 建立采用 DESeq2 默认 size factors 的对照分析；统一 30 个 ChIP RRPM 单样本轨道的读段延伸口径。 |
| 运行目录 | `B=/share/home/cpliu25/001.work/BW`；`N=/share/home/cpliu25/001.work/Nospikein/2`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 40 个无 spike-in 模型通过校验；30 条 ChIP RRPM 已重建，CPM 均与延伸口径一致。 |

## 今日操作

1. **10:47–11:03** 重建 30 条加 extendReads 的 ChIP RRPM bigWig，核对已有 CPM 的覆盖。
2. **11:02–11:07** 运行默认 median-ratio、独立过滤 alpha 0.10 的无 spike-in DESeq2，对输入顺序、归一化和分类做校验。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `B/logs/ChIP_extendReads_DWwWLK/regenerate.py` | 不适用（非 Git） | ChIP RRPM 重建和 CPM 核验 |
| `N/run/prepare.py` | 不适用（非 Git） | 准备输入 |
| `N/scripts/standard_deseq2.R` | 不适用（非 Git） | 默认 median-ratio 差异分析 |
| `N/run/run_all.py` | 不适用（非 Git） | 批处理入口 |
| `N/run/verify.py` | 不适用（非 Git） | 独立验证 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| ChIP RRPM 重建 | 43043508 | 10:47（提交文件） | 成功 | 11:03 | agent-ARM-43 | `B/logs/ChIP_extendReads_DWwWLK/job.out` |
| 无 spike-in 对照 | 43043629 | 11:02（提交文件） | 成功 | 11:07 | agent-ARM-39 | `N/run/dsub.out` |

## 环境信息

- R 4.4.3、DESeq2 1.46.0（`R` 快照），deepTools 3.5.5、Python 3.11.16、pyBigWig 0.3.22、pysam 0.24.0（`E` 快照）。历史运行补丁版本和 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 对照模型 | 归一化与阈值 | 原始 counts，median-ratio，无 spike-in、无拷贝校正，独立过滤 alpha 0.10；最终 padj <0.05 且绝对 log2FC ≥1，不设 RRPM/CPM 筛选 |
| K92 | 区间版本 | 对照中标记 K92_TE_split 的输入以 K92QIE 最新区间为准，A 27,312、C 61,500 |
| ChIP RRPM | 覆盖参数 | 10 bp，沿用 RRPM 系数并启用 extendReads |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| 无 spike-in 对照 | 通过／总模型数；验证归一化计数单元格 | 40／40（32 ChIP、8 RNA）；7,306,104 | `N/validation.json` |
| ChIP RRPM 与 CPM | 重建 RRPM／需重建 CPM | 30／0 | `B/logs/ChIP_extendReads_DWwWLK/verified.json` |

- `N/run/replaced_run.json` 记载上一版使用 alpha 0.05，本日志记录经验证的 alpha 0.10 版。

## 主要输出文件

- `N/classification_summary.tsv`、`N/input_provenance.json`、`N/validation.json`。
- `B/` 的 30 条样本 RRPM bigWig，逐样本路径见 `B/logs/ChIP_extendReads_DWwWLK/verified.json`。

## 下一步计划

1. 比较两种归一化下 A 亚基因组差异集合的重叠。

---

生成/补记：2026-11-27 17:10（北京时间）；状态截至：2026-11-24 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：`N/method.json`、`N/validation.json`、`B/logs/ChIP_extendReads_DWwWLK/`。
