# 实验日志 2026-11-24

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-24（周二） |
| 项目 | 无 spike-in DESeq2 对照与 ChIP RRPM 轨道读段延伸 |
| 今日目的 | 建立采用 DESeq2 默认 size factors 的对照分析；统一 30 个 ChIP RRPM 单样本轨道的读段延伸口径。 |
| 运行目录 | `B=/share/home/cpliu25/001.work/BW`；`N=/share/home/cpliu25/001.work/Nospikein/2`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 40 个无 spike-in 模型通过校验；30 条 ChIP RRPM 已重建，CPM 均与延伸口径一致。 |
| 最关键结果 | 40 个无 spike-in 模型全部通过，复核 7,306,104 个归一化计数单元格；30 条 ChIP RRPM 轨道重建，30 条既有 ChIP CPM 的延伸覆盖均一致。 |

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

### 无 spike-in 对照的完整结果和脚本口径

- `N/run/prepare.py` 从 `D/1` 读原始整数 counts，从 `D/2` 读取特征次序和分类对照，输入校验和见 `N/input_provenance.json`。每个比较的样本、输入文件、参数及结果位置见 `N/parameter_manifest.tsv`。`N/scripts/standard_deseq2.R` 逐比较使用 `design = ~ group`，DESeq2 默认 median-ratio size factor，结果使用默认独立过滤和 alpha 0.10。筛选使用 padj < 0.05 和绝对 log2FC ≥ 1。原始计数无预过滤，不使用外源水稻、拷贝数、RRPM 或 CPM 阈值。
- `N/run/verify.py` 核对源文件哈希、特征顺序、size factor、归一化矩阵和组均值，并验证分类和筛选名单。7,306,104 次校验按“比较 × 特征 × 样本”计，其中同一特征可出现在多个比较。下表“有 padj”以对应比较的输入特征总数为分母，从 `N/classification_summary.tsv` 读取。
- 例如 A 的 K43 AzC2 vs AzAz，Ding2/2 有 7,098 个差异峰，无 spike-in 有 3,895 个，共享 3,033 个。Ding2/2 独有 4,065 个，无 spike-in 独有 862 个。逐比较重叠见 `N/comparison_vs_Ding2.tsv`；这里使用的是 Ding2/2，11 月 25 日制图对照使用 Ding2/1。
- 运行会话日志 `N/ChIP/A/K43/AzAz_vs_ZS11/results/method_and_session.txt` 记录 R 4.4.3、DESeq2 1.46.0 和 jsonlite 2.0.0。逐比较结果目录保存全特征表、Up/Down 名单、归一化计数、size factor 和状态汇总。ChIP 另有差异峰 BED。

| 亚基因组 | 测定／峰集 | 比较 | 输入特征 | 有 padj | Up | Down | Other |
|---|---|---|---|---|---|---|---|
| A | K43 | AzAz_vs_ZS11 | 27,134 | 27,121 | 1,843 | 2,266 | 23,025 |
| A | K43 | AzC2_vs_AzAz | 27,134 | 27,107 | 1,874 | 2,021 | 23,239 |
| A | K43 | AzAzC2C2_vs_AzC2 | 27,134 | 27,083 | 1,482 | 2,393 | 23,259 |
| A | K43 | AzAzC2C2_vs_ZS11 | 27,134 | 27,119 | 1,943 | 3,305 | 21,886 |
| A | K273 | AzAz_vs_ZS11 | 16,425 | 16,422 | 3,364 | 2,819 | 10,242 |
| A | K273 | AzC2_vs_AzAz | 16,425 | 16,418 | 2,109 | 2,470 | 11,846 |
| A | K273 | AzAzC2C2_vs_AzC2 | 16,425 | 16,389 | 1,961 | 2,338 | 12,126 |
| A | K273 | AzAzC2C2_vs_ZS11 | 16,425 | 16,415 | 3,407 | 3,485 | 9,533 |
| A | K92_unsplit | AzAz_vs_ZS11 | 17,781 | 17,778 | 2,444 | 4,713 | 10,624 |
| A | K92_unsplit | AzC2_vs_AzAz | 17,781 | 16,650 | 1,629 | 4,852 | 11,300 |
| A | K92_unsplit | AzAzC2C2_vs_AzC2 | 17,781 | 15,774 | 3,903 | 2,471 | 11,407 |
| A | K92_unsplit | AzAzC2C2_vs_ZS11 | 17,781 | 17,773 | 2,563 | 6,503 | 8,715 |
| A | K92_TE_split | AzAz_vs_ZS11 | 27,312 | 27,309 | 3,187 | 5,621 | 18,504 |
| A | K92_TE_split | AzC2_vs_AzAz | 27,312 | 26,162 | 1,970 | 6,653 | 18,689 |
| A | K92_TE_split | AzAzC2C2_vs_AzC2 | 27,312 | 25,245 | 5,239 | 3,576 | 18,497 |
| A | K92_TE_split | AzAzC2C2_vs_ZS11 | 27,312 | 27,304 | 3,180 | 8,656 | 15,476 |
| A | RNA | AzAz_vs_ZS11 | 67,744 | 32,602 | 3,433 | 4,325 | 59,986 |
| A | RNA | AzC2_vs_AzAz | 67,744 | 31,600 | 2,675 | 2,427 | 62,642 |
| A | RNA | AzAzC2C2_vs_AzC2 | 67,744 | 30,334 | 1,594 | 2,902 | 63,248 |
| A | RNA | AzAzC2C2_vs_ZS11 | 67,744 | 32,175 | 2,925 | 4,990 | 59,829 |
| C | K43 | C2C2_vs_ZS11 | 34,653 | 34,602 | 3,932 | 5,157 | 25,564 |
| C | K43 | AzC2_vs_C2C2 | 34,653 | 34,207 | 2,189 | 2,277 | 30,187 |
| C | K43 | AzAzC2C2_vs_AzC2 | 34,653 | 34,108 | 2,265 | 2,322 | 30,066 |
| C | K43 | AzAzC2C2_vs_ZS11 | 34,653 | 34,569 | 4,275 | 5,317 | 25,061 |
| C | K273 | C2C2_vs_ZS11 | 24,112 | 24,104 | 6,717 | 5,082 | 12,313 |
| C | K273 | AzC2_vs_C2C2 | 24,112 | 23,972 | 2,379 | 3,111 | 18,622 |
| C | K273 | AzAzC2C2_vs_AzC2 | 24,112 | 23,947 | 2,572 | 2,619 | 18,921 |
| C | K273 | AzAzC2C2_vs_ZS11 | 24,112 | 24,103 | 6,496 | 5,531 | 12,085 |
| C | K92_unsplit | C2C2_vs_ZS11 | 35,715 | 35,712 | 4,259 | 13,210 | 18,246 |
| C | K92_unsplit | AzC2_vs_C2C2 | 35,715 | 33,331 | 2,538 | 3,159 | 30,018 |
| C | K92_unsplit | AzAzC2C2_vs_AzC2 | 35,715 | 31,993 | 2,485 | 4,151 | 29,079 |
| C | K92_unsplit | AzAzC2C2_vs_ZS11 | 35,715 | 35,710 | 4,973 | 15,109 | 15,633 |
| C | K92_TE_split | C2C2_vs_ZS11 | 61,500 | 61,497 | 5,087 | 21,085 | 35,328 |
| C | K92_TE_split | AzC2_vs_C2C2 | 61,500 | 57,205 | 3,764 | 5,076 | 52,660 |
| C | K92_TE_split | AzAzC2C2_vs_AzC2 | 61,500 | 57,234 | 3,919 | 6,927 | 50,654 |
| C | K92_TE_split | AzAzC2C2_vs_ZS11 | 61,500 | 61,495 | 6,081 | 24,298 | 31,121 |
| C | RNA | C2C2_vs_ZS11 | 73,589 | 39,140 | 4,548 | 6,618 | 62,423 |
| C | RNA | AzC2_vs_C2C2 | 73,589 | 36,315 | 2,793 | 2,368 | 68,428 |
| C | RNA | AzAzC2C2_vs_AzC2 | 73,589 | 35,678 | 1,901 | 2,344 | 69,344 |
| C | RNA | AzAzC2C2_vs_ZS11 | 73,589 | 37,757 | 4,313 | 6,571 | 62,705 |

### ChIP RRPM 轨道的更新和保留范围

- `B/logs/ChIP_extendReads_DWwWLK/regenerate.py` 读取 `B/metadata/bigwig_commands_latest.json` 中的 30 条原 RRPM 参数，沿用每样本 BAM 和 spike-in scale factor，在 10 bp 覆盖命令中启用 `-e / --extendReads` 后重建。已有 CPM 若与同口径覆盖一致则沿用。30 条 CPM 全部一致，0 条重建。
- 旧 RRPM 轨道归档于 `B/logs/ChIP_extendReads_DWwWLK/previous_bigwigs/`。脚本记录 RNA 和已生成合并轨道的文件状态，核对这些产物在该作业前后保持一致。更新文件与 CPM 对应关系见 `verified.json`。

## 主要输出文件

- `N/classification_summary.tsv`、`N/input_provenance.json`、`N/validation.json`。
- `B/` 的 30 条样本 RRPM bigWig，逐样本路径见 `B/logs/ChIP_extendReads_DWwWLK/verified.json`。

## 下一步计划

1. 比较两种归一化下 A 亚基因组差异集合的重叠。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-24 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：`N/method.json`、`N/validation.json`、`B/logs/ChIP_extendReads_DWwWLK/`。
