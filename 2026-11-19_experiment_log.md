# 实验日志 2026-11-19

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-19（周四） |
| 项目 | RNA RRPM／ATAC CPM 轨道与跨组学 bigWig 相关性 |
| 今日目的 | 生成两类 10 bp 轨道，并在 A/C 亚基因组分别构建相关性矩阵和热图。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`F=/share/home/cpliu25/001.worktu/fig1`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 15 个 RNA 与 10 个 ATAC 轨道通过校验，A/C 两张各 44 轨道矩阵完成。 |

## 今日操作

### RNA RRPM 与 ATAC CPM

1. **10:15–10:25** 提交并完成 15 个 RNA RRPM、10 个 ATAC CPM 轨道，核验样本和输出。

### 分亚基因组相关性

1. **10:49–10:51** 对 RNA、ATAC 及三种 ChIP 修饰轨道聚合 10 kb 窗口，在 A、C 分别计算 Spearman 相关，写出 PDF、PNG 和 TSV。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `W/BW/logs/RNA_RRPM_10bp.5jcykul1/generate.py` | 不适用（非 Git） | RNA 轨道生成及逐文件校验 |
| `W/BW/logs/ATAC_CPM_10bp.5dzb8st9/generate.py` | 不适用（非 Git） | ATAC 轨道生成及逐文件校验 |
| `F/.bigwig_correlation.zhtcimat/aggregate.py` | 不适用（非 Git） | 读轨道并计算精确的窗口均值 |
| `F/.bigwig_correlation.zhtcimat/plot.R` | 不适用（非 Git） | Spearman 矩阵及热图 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA RRPM bigWig | 42748763 | 未记录 | 成功 | 10:24 | agent-ARM-09 | `W/BW/logs/RNA_RRPM_10bp.5jcykul1/job.out` |
| ATAC CPM bigWig | 42748954 | 未记录 | 成功 | 10:25 | agent-ARM-34 | `W/BW/logs/ATAC_CPM_10bp.5dzb8st9/job.out` |
| 相关性与热图 | 42765012 | 未记录 | 成功 | 10:51 | agent-ARM-02 | `F/.bigwig_correlation.zhtcimat/job.out` |

## 环境信息

- 日志命令清单记录 bamCoverage/deepTools 3.5.5；`E` 补记快照为 Python 3.11.16、pyBigWig 0.3.22、NumPy 1.26.4、R 4.4.3。dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA RRPM | 缩放 | 10 bp，`--normalizeUsing None`，系数为 10⁶ × RNA spike factor ÷ RNA rice Last reads，取 10 位小数 |
| ATAC CPM | 覆盖 | `--normalizeUsing CPM --extendReads --binSize 10` |
| 分亚基因组相关性 | 窗口与纳入条件 | 10 kb 完整窗口，精确均值；A 排除 C2C2、C 排除 AzAz，删除所有入选轨道均为零的窗口后算 Spearman |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA／ATAC | 通过验证／输入轨道 | 15／15；10／10 | 两批 `validation.tsv` |
| A | 有效窗口／完整窗口；相关系数范围 | 42,554／43,174；−0.4842 至 0.9890 | `F/.bigwig_correlation.zhtcimat/job.out` |
| C | 有效窗口／完整窗口；相关系数范围 | 58,459／58,580；−0.4801 至 0.9912 | 同一作业日志 |

- A、C 的同 assay 轨道相关中位数分别为 0.9472、0.9194；跨 assay 分别为 0.6391、0.4793。

## 主要输出文件

- `W/BW/`，RNA `*.Brassica.exclA.RRPM.bw` 和 ATAC `*.exclA.10bp.CPM.bw`；逐样本完整路径见两批 validation.tsv。
- `F/fig1_bigwig_correlation.pdf`、`F/fig1_bigwig_correlation.png`、`F/fig1_bigwig_correlation.tsv`。

## 下一步计划

1. 需要解释组间相关性时，使用归档的样本顺序、亚基因组过滤规则与矩阵逐项核对。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-19 11:08（北京时间）。当日证据检索截至 2026-11-19 11:08。
来源：`W/BW/logs/RNA_RRPM_10bp.5jcykul1/`、`W/BW/logs/ATAC_CPM_10bp.5dzb8st9/`、`F/.bigwig_correlation.zhtcimat/`。

## 2026-11-19 11:08 后补记

### 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-19（周四） |
| 项目 | 全样本 bigWig 相关性热图修订；未切分 K92 差异峰 |
| 今日目的 | 用全部样本轨道重算全 A+C Spearman 相关性，并补做未切分 H3K9me2 父峰的 A/C 差异分析。 |
| 运行目录 | `O=/share/home/cpliu25/001.work/Dingold`；`F=/share/home/cpliu25/001.worktu`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 全样本热图及未切分 K92 的 8 个比较均完成。 |
| 最关键结果 | 55 条轨道的 A+C 热图保留 101,013 个有效窗口；未切分 K92 八个比较全部完成，A 的 AzAz vs ZS11 检出 7,039／17,781 个差异父峰。 |

### 今日操作

1. **17:16** 以 10 kb 窗口信号重算 55 条轨道的 Spearman 矩阵，随后修订配色并于 17:22 输出热图。
2. **21:26–21:27** 启动未切分 K92 父峰分析，更新其比较脚本和清单并验证 8 个比较。

### 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `F/fig1/.heatmap_revision._n56nroa/run.sh` | 不适用（非 Git） | 热图提交入口 |
| `F/fig1/.heatmap_revision._n56nroa/calculate.R` | 不适用（非 Git） | 相关矩阵 |
| `F/fig1/fig1_bigwig_heatmap.R` | 不适用（非 Git） | 已留档的热图渲染脚本 |
| `O/1/DESeq2/run_K92_unsplit/run_unsplit.py` | 不适用（非 Git） | 未切分 K92 分析入口 |

### 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 全样本热图 | 42885399 | 未记录 | 成功 | 17:16 | agent-ARM-28 | `F/fig1/.heatmap_revision._n56nroa/job.out` |
| 未切分 K92 | 42928229 | 21:26（提交文件） | 成功 | 21:27 | agent-ARM-24 | `O/1/DESeq2/run_K92_unsplit/dsub.out` |

### 环境信息

- R 4.4.3、DESeq2 1.46.0 为 `R` 的补记环境快照。热图脚本直接调用该环境的 `Rscript`。Bash、Python 和 dsub 的历史运行版本未记录。

### 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 热图 | 窗口 | A+C 染色体，沿用 10 kb 完整窗口，排除全部轨道都为零的窗口 |
| K92 | 输入单元 | 未切分的合并父峰，A 17,781 个、C 35,715 个，每亚基因组 4 个比较 |

### 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| 全样本热图 | 轨道数、有效窗口／总窗口 | 55；101,013／101,754 | `F/fig1/.heatmap_revision._n56nroa/job.out` |
| 未切分 K92 | A/C 比较数 | 4／4 | `O/1/DESeq2/run_K92_unsplit/validation.json` |
| K92 A AzAz vs ZS11 | 差异区间／受检区间 | 7,039／17,781 | 同一验证表 |

- 热图沿用午前作业聚合的窗口信号。此处 K92 使用父峰，后续切分版本需按各自区间清单解释。

#### 全样本热图的输入与校验

- 输入是 `F/fig1/.heatmap_revision._n56nroa/` 下留存的 `samples.tsv`、`chromosomes.tsv` 与 `means.bin`。`calculate.R` 按 assay、材料、重复生成 55 个唯一列名，按染色体清单重建窗口矩阵。基于有效窗口计算 55 × 55 Spearman 矩阵，检查所有值有限、矩阵对称且对角线为 1。
- 101,754 个 10 kb 完整窗口中，741 个所有轨道均为零，计算保留 101,013 个。日志还记录 C2C2 在 A、AzAz 在 C 的非零窗口计数均为 0。17:16 的计算和 17:22 的配色修订对应不同的操作，相关矩阵与最终图各有留档。
- 调度申请 2 CPU、4096 MB，日志运行计数 22 秒；精确提交时刻未记录。

#### 未切分 K92 的输入、分组和逐比较结果

- 归档根目录为 `O/1`。计数矩阵 `O/1/ChIP_diff_peak/raw_read_counts/K92_raw_read_counts.tsv`、父峰 BED `O/1/ChIP_diff_peak/merged_peaks/K92_merged_peaks.bed`、定量系数 `O/1/RRPM/sample_factors.tsv` 和样本清单 `O/1/ChIP_diff_peak/raw_read_counts/sample_manifest.tsv` 分别用于配对整数 counts、坐标核对、spike-in 和重复顺序检查。数据的运行时路径与三个输入的 SHA-256 见 `O/1/DESeq2/run_K92_unsplit/input_provenance.json`。
- 核对 10 个 K92 样本与系数表匹配，每材料 2 个重复。A 只纳入含 A 的 4 个材料，C 只纳入含 C 的 4 个材料。将合并父峰按染色体分出 A01–A10 和 C01–C09，以每拷贝口径运行 8 个比较。逐比较 R 脚本保存在 `O/1/DESeq2/run_K92_unsplit/scripts/A/` 和 `O/1/DESeq2/run_K92_unsplit/scripts/C/`。
- 差异区间合计为 Gain、Loss、Up、Down 之和。以下取自 `O/1/DESeq2/run_K92_unsplit/validation.json`。

| 亚基因组 | 比较 | 受检峰 | Gain | Loss | Up | Down | 差异合计 | Low signal | Stable |
|---|---|---|---|---|---|---|---|---|---|
| A | AzAz_vs_ZS11 | 17,781 | 714 | 4,361 | 561 | 1,403 | 7,039 | 2,702 | 8,040 |
| A | AzC2_vs_AzAz | 17,781 | 302 | 3,181 | 146 | 1,038 | 4,667 | 7,212 | 5,902 |
| A | AzAzC2C2_vs_AzC2 | 17,781 | 3,567 | 722 | 1,658 | 255 | 6,202 | 6,663 | 4,916 |
| A | AzAzC2C2_vs_ZS11 | 17,781 | 1,115 | 4,988 | 1,003 | 1,067 | 8,173 | 2,096 | 7,512 |
| C | C2C2_vs_ZS11 | 35,715 | 455 | 12,495 | 300 | 7,798 | 21,048 | 2,983 | 11,684 |
| C | AzC2_vs_C2C2 | 35,715 | 611 | 2,149 | 362 | 1,684 | 4,806 | 15,219 | 15,690 |
| C | AzAzC2C2_vs_AzC2 | 35,715 | 2,565 | 1,345 | 3,500 | 572 | 7,982 | 14,664 | 13,069 |
| C | AzAzC2C2_vs_ZS11 | 35,715 | 702 | 12,916 | 556 | 6,204 | 20,378 | 2,650 | 12,687 |

### 主要输出文件

- `F/fig1/fig1_bigwig_heatmap.tsv`、`F/fig1/fig1_bigwig_heatmap.pdf`、`F/fig1/fig1_bigwig_heatmap.png`。
- `O/1/DESeq2/run_K92_unsplit/input_provenance.json` 和 `O/1/DESeq2/run_K92_unsplit/validation.json`。

### 下一步计划

1. 保留未切分 K92 批次，与切分版及后续分类规则逐项对应。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-19 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：`F/fig1/.heatmap_revision._n56nroa/`、`O/1/DESeq2/run_K92_unsplit/`。
