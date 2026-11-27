# 实验日志 2026-11-25

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-25（周三） |
| 项目 | A 亚基因组火山图与差异集合重叠；ChIP 峰信号剖面；ATAC 差异开放区间 |
| 今日目的 | 比较两种归一化下的差异结果，生成峰周围 RRPM 剖面，并从 ATAC 原始片段构建共识峰和差异分析。 |
| 运行目录 | `D=/share/home/cpliu25/001.work/Ding2`；`F=/share/home/cpliu25/001.worktu`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 火山图、重叠汇总和三种 ChIP 剖面已输出；8 个 ATAC 比较成功。 |
| 最关键结果 | ATAC 得到 A 50,782、C 72,188 个共识峰；AzAzC2C2 vs ZS11 检出 A 10,692、C 19,739 个差异开放区间。三种 ChIP 剖面完成。 |

## 今日操作

### 绘图与汇总

1. **20:29–21:19** 输出 A 亚基因组 RNA 与 ChIP 火山图及 Up/Down 集合交并集，随后制作 RNA 标签版与 ChIP 重叠图。所列时刻来自文件时间。
2. **22:04–22:25** 按三种修饰提取 A01–A10 信号并完成剖面。

### ATAC

1. **23:04–23:31** 处理 10 个样本，调用峰、合并共识区间、计数并完成 A/C 各 4 个 DESeq2 比较。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `F/2/R_volcano_pure_style/generate_volcano_a.R` | 不适用（非 Git） | 火山图 |
| `F/2/R_venn_overlap/generate_venn_a.R` | 不适用（非 Git） | RNA 重叠 |
| `F/2/R_venn_overlap/area_proportional_leaders/redesign_venn_a_leaders.R` | 不适用（非 Git） | RNA 重叠图修订 |
| `F/2/R_venn_overlap/ChIP_A/generate_chip_venn_a.R` | 不适用（非 Git） | ChIP 重叠 |
| `F/chip_profile/run_profile.sh` | 不适用（非 Git） | computeMatrix 与 plotProfile |
| `D/ATAC/scripts/run_atac.py` | 不适用（非 Git） | ATAC 峰、共识区间、定量及调度入口 |
| `D/ATAC/scripts/standard_deseq2.R` | 不适用（非 Git） | ATAC 差异模型 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 火山与重叠图 | 未记录 | 不适用 | 产物已见 | 21:19（相关脚本/汇总时间） | 未记录 | `F/2/R_volcano_pure_style/`、`F/2/R_venn_overlap/` |
| ChIP 剖面 | 本地脚本 | 未记录 | 成功 | 22:25 | 未记录 | `F/chip_profile/COMPLETE`、`F/chip_profile/run.log` |
| ATAC 共识峰与差异 | 43062280 | 23:04（提交文件） | 成功 | 23:31 | agent-ARM-10 | `D/ATAC/run/dsub.out` |

## 环境信息

- 剖面日志记录 deepTools computeMatrix 3.5.5；ATAC method.json 记录 MACS2 2.2.9.1。补记环境快照 `E` 为 samtools 1.24、bedtools 2.31.1、Python 3.11.16；`R` 为 R 4.4.3、DESeq2 1.46.0、ggplot2 4.0.3。绘图具体运行环境及 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 火山及重叠 | 对照 | Ding2/1 与 Nospikein/2，按方向比较各版本既有差异标签 |
| ChIP 剖面 | 轨道和窗口 | 材料均值 RRPM；50 bp bin，缺失为 0。K92/K273 两侧 5 kb、峰体缩放到 2 kb；K43 峰中心 ±2 kb |
| ATAC | 输入、峰和模型 | 配对片段 MAPQ≥30；MACS2 BEDPE、q=0.01；重叠或首尾相接的样本峰取并集，片段重叠至少 1 bp 计数；默认 median-ratio，padj <0.05，绝对 log2FC ≥1 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA AzAz vs ZS11 | 两种归一化共享上调基因数／两者上调并集 | 1,769／3,433 | `F/2/R_venn_overlap/A_RNA_overlap_summary.tsv` |
| ChIP 剖面 | K92／K273／K43 A 区间数 | 27,312／16,425／27,134 | `F/chip_profile/parameters.tsv` |
| ATAC | A／C 共识峰及成功比较数 | 50,782／72,188；8/8 | `D/ATAC/classification_summary.tsv` |
| ATAC AzAzC2C2 vs ZS11 | A／C 差异区间数 | 10,692／19,739 | 同一分类汇总 |

- 图表复用 Ding2/1 与 Nospikein/2 各自的差异筛选标签，交集按实际入选集合计算。

### A 亚基因组差异图的样本、统计与结果

- 五套火山图分别为 RNA、K43、K273、K92 未切分及 K92QIE 切分。每套并排展示四个 A 亚基因组比较及两种归一化结果，RNA 每组 3 个样本，ChIP 每组 2 个。横轴 log2FC，纵轴 −log10(padj)。`F/2/R_volcano_pure_style/A_volcano_panel_summary.tsv` 保存每个面板的输入数、有效点数、padj 缺失和为零的点数及分类计数。
- 重叠统计按比较和方向，以共享数除并集计 Jaccard。RNA 用基因 ID，ChIP 用同一套区间标识。ChIP 四套峰集的逐方向统计见 `F/2/R_venn_overlap/ChIP_A/A_ChIP_overlap_summary.tsv`，RNA 共享/独有的基因 ID 见 `F/2/R_venn_overlap/A_RNA_overlap_gene_ids.tsv`。下表为 RNA 的全部 8 个方向结果；Ding2/1 是有 spike-in 的 per-copy 模型且保留 RRPM 筛选。

| 比较 | 方向 | Ding2/1 | Nospikein/2 | 共享 | 并集 | Jaccard |
|---|---|---|---|---|---|---|
| AzAz_vs_ZS11 | Up | 1,769 | 3,433 | 1,769 | 3,433 | 0.515293 |
| AzAz_vs_ZS11 | Down | 3,114 | 4,325 | 2,704 | 4,735 | 0.571067 |
| AzC2_vs_AzAz | Up | 2,222 | 2,675 | 1,645 | 3,252 | 0.505843 |
| AzC2_vs_AzAz | Down | 1,263 | 2,427 | 1,263 | 2,427 | 0.520396 |
| AzAzC2C2_vs_AzC2 | Up | 812 | 1,594 | 812 | 1,594 | 0.50941 |
| AzAzC2C2_vs_AzC2 | Down | 2,404 | 2,902 | 2,024 | 3,282 | 0.616697 |
| AzAzC2C2_vs_ZS11 | Up | 1,539 | 2,925 | 1,539 | 2,925 | 0.526154 |
| AzAzC2C2_vs_ZS11 | Down | 3,696 | 4,990 | 3,430 | 5,256 | 0.652588 |

### ChIP 剖面复现细节

- 轨道来自 `B/Merged/RRPM/` 的材料均值，每种修饰使用 AzAz、AzC2、AzAzC2C2、ZS11 四条，具体文件见 `F/chip_profile/tracks.tsv`。区间从 `D/1/ChIP_diff_peak/merged_peaks/` 选 A01–A10，H3K9me2 用 `K92QIE/K92_peak_gene_split.bed`，H3K27me3、H3K4me3 分别用 `K273_merged_peaks.bed` 和 `K43_merged_peaks.bed`。
- K43 使用 `computeMatrix reference-point --referencePoint center`，峰中心左右 2 kb；K273 和 K92 使用 `scale-regions`，两侧各 5 kb、峰体 2 kb。统一 `--binSize 50 --missingDataAsZero --sortRegions keep`，逐 bin 对所有输入峰求算术平均，再用 `plotProfile` 输出 PDF、PNG 和制图 TSV。

### ATAC 配对片段、峰调用与差异可及性

- 样本表 `W/reads_after_exclusion_ordered.tsv` 给出 5 个材料各 2 个重复；BAM 路径、大小/mtime、染色体集和有效基因组大小见 `D/ATAC/method.json`。AzAz 仅用 A01–A10，C2C2 仅用 C01–C09，其余材料使用两套染色体。MACS2 有效基因组大小分别为 330,645,022、512,482,597、829,253,921。
- `samtools quickcheck` 后用 pysam 按染色体、QNAME 配对，双方须满足 proper pair、MAPQ ≥ 30 且通过掩码 `0xF0C`，一对写成一个片段。峰调用参数为 `macs2 callpeak -t FRAGMENTS -f BEDPE --nomodel --keep-dup all -q 0.01 -g EFFECTIVE_GENOME_SIZE`，各样本实际命令保存在 `D/ATAC/peaks/<样本>/macs2.log`。
- `bedtools merge -i UNION -c 4 -o distinct` 合并重叠或相接峰并保留支持样本，得到 `D/ATAC/consensus_peaks.bed`。随后使用 `bedtools intersect -a CONSENSUS -b FRAGMENTS -c -sorted -g CHROM_SIZES`，生成 `D/ATAC/raw_fragment_counts.tsv`。各比较保留 `inputs/config.json`、`inputs/features.tsv`、`inputs/raw_counts.tsv` 与 `results/` 下的模型、差异 BED、统计表、归一化计数和 size factors。
- 实际会话 `D/ATAC/A/AzAz_vs_ZS11/results/method_and_session.txt` 证实 R 4.4.3、DESeq2 1.46.0、jsonlite 2.0.0；ATAC 用到的 pysam 在 `E` 的环境快照为 0.24.0。样本质控取自 `D/ATAC/peak_and_fragment_qc.tsv`，下列孤立记录统计的是未找到合格配对端的比对数。

| 样本 | 材料 | A 片段 | C 片段 | A 孤立记录 | C 孤立记录 | A 样本峰 | C 样本峰 |
|---|---|---|---|---|---|---|---|
| iATAC-252 | AzAz | 15,252,061 | 0 | 337,878 | 0 | 40,596 | 0 |
| iATAC-253 | AzAz | 8,193,487 | 0 | 102,578 | 0 | 40,469 | 0 |
| BSAS-195 | C2C2 | 0 | 4,455,794 | 0 | 13,114 | 0 | 47,157 |
| BSAS-196 | C2C2 | 0 | 6,511,985 | 0 | 13,989 | 0 | 55,987 |
| iATAC-248 | AzC2 | 6,776,945 | 8,826,599 | 180,218 | 55,771 | 36,525 | 48,194 |
| iATAC-249 | AzC2 | 5,375,968 | 7,074,489 | 123,913 | 39,053 | 35,591 | 47,175 |
| iATAC-254 | AzAzC2C2 | 5,995,480 | 8,041,378 | 133,552 | 45,248 | 34,750 | 46,452 |
| iATAC-255 | AzAzC2C2 | 7,452,910 | 9,933,407 | 151,842 | 50,943 | 37,308 | 49,991 |
| iATAC-256 | ZS11 | 5,378,252 | 7,623,637 | 134,831 | 239 | 34,515 | 47,754 |
| iATAC-257 | ZS11 | 4,507,869 | 6,748,471 | 104,193 | 200 | 33,964 | 47,952 |

| 亚基因组 | 比较 | 受检峰 | Up | Down | Other | 差异合计 |
|---|---|---|---|---|---|---|
| A | AzAz_vs_ZS11 | 50,782 | 3,812 | 4,374 | 42,596 | 8,186 |
| A | AzC2_vs_AzAz | 50,782 | 4,769 | 4,923 | 41,090 | 9,692 |
| A | AzAzC2C2_vs_AzC2 | 50,782 | 2,829 | 5,160 | 42,793 | 7,989 |
| A | AzAzC2C2_vs_ZS11 | 50,782 | 3,914 | 6,778 | 40,090 | 10,692 |
| C | C2C2_vs_ZS11 | 72,188 | 8,496 | 10,508 | 53,184 | 19,004 |
| C | AzC2_vs_C2C2 | 72,188 | 4,825 | 4,265 | 63,098 | 9,090 |
| C | AzAzC2C2_vs_AzC2 | 72,188 | 3,854 | 5,174 | 63,160 | 9,028 |
| C | AzAzC2C2_vs_ZS11 | 72,188 | 7,892 | 11,847 | 52,449 | 19,739 |

## 主要输出文件

- `F/2/R_volcano_pure_style/`、`F/2/R_venn_overlap/` 和 `F/chip_profile/`。
- `D/ATAC/classification_summary.tsv`、`D/ATAC/A/`、`D/ATAC/C/`。

## 下一步计划

1. 按峰数与覆盖碱基数分别汇总 A 亚基因组变化。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-25 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：作图汇总、`F/chip_profile/parameters.tsv`、`D/ATAC/method.json` 和 ATAC 调度日志。
