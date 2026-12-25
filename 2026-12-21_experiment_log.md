# 实验日志 2026-12-21

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-21（周一） |
| 项目 | A 亚基因组差异峰分析和 ATAC 计数方法比较 |
| 今日目的 | 统一两种材料的峰坐标，评估计数单位、过滤及差异模型对峰变化方向和数量的影响。 |
| 运行目录 | 相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根，../001.work 指同级项目。 |
| 运行概况 | 33 条可核对的调度记录。未关联作业号的步骤按文件证据记录。 |
| 最关键结果 | K92 独立分区结果共 27596 段。ATACtry 的 A 组 AzAz_vs_ZS11 显著区间由 8,186 增至 9,162，共有 8,035 个，方向反转 0 个。 |


## 今日操作

1. 分别读取五种修饰和 ATAC 共 24 份正式 MACS2 结果。在 A01–A10 上按检测类型合并四样本重叠及首尾相接的区间。
2. 生成临时 A-only BAM 和索引，区分原始计数与分析计数，按检测类型检查 PCA、相关性及过滤前后峰数。
3. 设置 ZS11AA 相对 ZS11 的比较，ATAC 材料名沿用 ZS11AA5。分别汇总 DESeq2 与 edgeR，保留两个模型的独立统计。
4. 17:38 留存 TE 引导分段 BED。该分支未替换主分析的 H3K9me2 峰。
5. 在 Ding2/ATACtry 保持原 BAM、共识坐标和比较组，比较完整片段计数与按比对记录计数。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 文件修改时间 | SHA-256 前12位 |
| --- | --- | --- | --- |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/compare.R` | 未记录 | 12-21 18:01:35 | 501eeef81cef |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/compare.sh` | 未记录 | 12-21 18:01:53 | 2700b779f5b3 |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/count.py` | 未记录 | 12-21 18:00:21 | 4787b9cf286d |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/count.sh` | 未记录 | 12-21 18:00:21 | f01a8963e832 |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/models.py` | 未记录 | 12-21 18:00:58 | d57b1e83df9b |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/models.sh` | 未记录 | 12-21 18:00:58 | b292ba68b4db |
| `/share/home/cpliu25/001.work/Ding2/ATACtry/scripts/standard_deseq2.R` | 未记录 | 12-21 18:00:21 | df5b279f65bf |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/011_k92qie/K92.TE_guided.5kb.py` | 未记录 | 12-18 21:39:08 | d6d95d7997c7 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/01_Consensus_peaks/code/01_prepare_peaks.py` | 未记录 | 12-21 17:33:13 | 13896b20ccb0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/01_Consensus_peaks/code/02_merge_peaks.sh` | 未记录 | 12-21 17:33:13 | 8439a84f5219 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/01_Consensus_peaks/code/03_peak_statistics.py` | 未记录 | 12-21 17:34:08 | 25059119685a |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/01_Consensus_peaks/code/04_validate.py` | 未记录 | 12-21 17:34:08 | 64ff71b37569 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/01_Consensus_peaks/code/run_all.sh` | 未记录 | 12-21 17:33:13 | ba4ed99236a6 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/bam.sh` | 未记录 | 12-21 20:38:57 | 17e33c2b3a61 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/check.R` | 未记录 | 12-21 20:45:22 | 5c2ad0853307 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/count.R` | 未记录 | 12-21 20:42:37 | a5434f780276 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/env.sh` | 未记录 | 12-21 20:38:46 | 767b75c4631a |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/finish_bam.sh` | 未记录 | 12-21 20:46:05 | 3256d4631db4 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/part.sh` | 未记录 | 12-21 20:41:13 | e94f48f88cd8 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/preQC.R` | 未记录 | 12-21 21:17:23 | 18c858eb3380 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/run.sh` | 未记录 | 12-21 20:43:00 | 0a4196534abd |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/submit.sh` | 未记录 | 12-21 20:43:31 | b4433a4261c6 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/02_Raw_counts_Dingliang/code/verify.sh` | 未记录 | 12-21 21:18:25 | e5fa2be45691 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/03_Normalization/code/export.R` | 未记录 | 12-21 21:42:14 | 06fefae90bd8 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/03_Normalization/code/norm.R` | 未记录 | 12-21 21:41:28 | 0a8a70c33c33 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/04_Contrast/code/contrast.R` | 未记录 | 12-21 21:44:42 | cec320fa5227 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/05_Analyze/code/analyze.R` | 未记录 | 12-21 21:50:02 | a63143ac7c56 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/05_Analyze/code/check.R` | 未记录 | 12-21 21:51:20 | 026615680962 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/05_Analyze/code/header.R` | 未记录 | 12-21 21:50:02 | 2e6125427766 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/05_Analyze/code/run.sh` | 未记录 | 12-21 21:48:23 | 2e565f0850bf |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/05_Analyze/code/submit.sh` | 未记录 | 12-21 21:50:02 | 36db5692a482 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/report.R` | 未记录 | 12-21 21:57:06 | d7804e0a73f2 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/run.sh` | 未记录 | 12-21 21:57:06 | 90b5dd31fe3d |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/verify.py` | 未记录 | 12-21 21:59:39 | 19bc2264a2a4 |

文件指纹按复核时的脚本计算，用于区分副本，不能代替运行时的 Git 提交号。

## 运行编号 / 状态

| 任务 | Job ID / 标识 | 开始 | 状态 | 结束 | 节点 | 日志 |
| --- | --- | --- | --- | --- | --- | --- |
| count | 43694285 | 18:00:25 | SUCCEEDED | 18:01:53 | agent-ARM-12 | ../001.work/Ding2/ATACtry/run/count.out |
| model | 43694289 | 18:01:55 | SUCCEEDED | 18:03:03 | agent-ARM-10 | ../001.work/Ding2/ATACtry/run/model.out |
| compare | 43694291 | 18:03:04 | SUCCEEDED | 18:03:47 | agent-ARM-35 | ../001.work/Ding2/ATACtry/run/compare.out |
| bam | 43703474 | 20:39:01 | FAILED | 20:41:24 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/bam.out |
| part_ab | 43703480 | 20:41:16 | SUCCEEDED | 20:43:15 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_ab.out |
| part_aa | 43703479 | 20:41:16 | SUCCEEDED | 20:41:49 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_aa.out |
| part_ad | 43703482 | 20:41:16 | SUCCEEDED | 20:43:58 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_ad.out |
| part_ac | 43703481 | 20:41:16 | SUCCEEDED | 20:44:03 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_ac.out |
| part_af | 43703484 | 20:41:17 | SUCCEEDED | 20:42:55 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_af.out |
| part_ae | 43703483 | 20:41:17 | SUCCEEDED | 20:42:57 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/part_ae.out |
| first | 43703485 | 20:41:37 | SUCCEEDED | 20:51:32 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/first.out |
| H3K27me3 | 43703508 | 20:43:35 | SUCCEEDED | 20:48:19 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/H3K27me3.out |
| H3K9me2 | 43703507 | 20:43:35 | SUCCEEDED | 20:47:17 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/H3K9me2.out |
| H3K9ac | 43703506 | 20:43:35 | SUCCEEDED | 20:48:41 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/H3K9ac.out |
| ATAC | 43703505 | 20:43:35 | SUCCEEDED | 20:44:36 | agent-ARM-35 | 002DEpeak/02_Raw_counts_Dingliang/logs/ATAC.out |
| H3K4me3 | 43703510 | 20:44:14 | SUCCEEDED | 20:49:15 | agent-ARM-04 | 002DEpeak/02_Raw_counts_Dingliang/logs/H3K4me3.out |
| H3K4me1 | 43703541 | 20:51:38 | FAILED | 21:00:23 | agent-ARM-35 | 002DEpeak/02_Raw_counts_Dingliang/logs/H3K4me1.out |
| resume | 43703647 | 21:17:03 | SUCCEEDED | 21:26:23 | agent-ARM-35 | 002DEpeak/02_Raw_counts_Dingliang/logs/resume.out |
| preQC | 43703648 | 21:17:26 | SUCCEEDED | 21:18:04 | agent-ARM-10 | 002DEpeak/02_Raw_counts_Dingliang/logs/preQC.out |
| cluster | 43703756 | 21:45:27 | SUCCEEDED | 21:46:10 | agent-ARM-35 | 002DEpeak/04_Contrast/logs/cluster.out |
| H3K27me3 | 43703795 | 21:50:06 | SUCCEEDED | 21:50:36 | agent-ARM-04 | 002DEpeak/05_Analyze/logs/H3K27me3.out |
| H3K4me1 | 43703791 | 21:50:06 | SUCCEEDED | 21:51:15 | agent-ARM-35 | 002DEpeak/05_Analyze/logs/H3K4me1.out |
| ATAC | 43703790 | 21:50:06 | SUCCEEDED | 21:51:07 | agent-ARM-35 | 002DEpeak/05_Analyze/logs/ATAC.out |
| H3K9me2 | 43703794 | 21:50:06 | SUCCEEDED | 21:50:38 | agent-ARM-10 | 002DEpeak/05_Analyze/logs/H3K9me2.out |
| H3K9ac | 43703793 | 21:50:06 | SUCCEEDED | 21:50:39 | agent-ARM-10 | 002DEpeak/05_Analyze/logs/H3K9ac.out |
| H3K4me3 | 43703792 | 21:50:06 | SUCCEEDED | 21:51:03 | agent-ARM-35 | 002DEpeak/05_Analyze/logs/H3K4me3.out |
| check | 43703798 | 21:51:23 | SUCCEEDED | 21:51:49 | agent-ARM-35 | 002DEpeak/05_Analyze/logs/check.out |
| H3K27me3 | 43704448 | 21:57:10 | SUCCEEDED | 21:57:32 | agent-ARM-26 | 002DEpeak/06_Report/logs/H3K27me3.out |
| H3K9me2 | 43704447 | 21:57:10 | SUCCEEDED | 21:57:35 | agent-ARM-26 | 002DEpeak/06_Report/logs/H3K9me2.out |
| H3K9ac | 43704446 | 21:57:10 | SUCCEEDED | 21:57:41 | agent-ARM-15 | 002DEpeak/06_Report/logs/H3K9ac.out |
| H3K4me3 | 43704445 | 21:57:10 | SUCCEEDED | 21:57:42 | agent-ARM-40 | 002DEpeak/06_Report/logs/H3K4me3.out |
| H3K4me1 | 43704444 | 21:57:10 | SUCCEEDED | 21:57:47 | agent-ARM-11 | 002DEpeak/06_Report/logs/H3K4me1.out |
| ATAC | 43704443 | 21:57:10 | SUCCEEDED | 21:57:42 | agent-ARM-35 | 002DEpeak/06_Report/logs/ATAC.out |

## 环境信息

03_Normalization/logs/sessionInfo.txt 记录 R 4.4.3、DiffBind 3.16.0。ATACtry README 记录 bedtools 2.31.1。其余包版本见下方会话摘录。
- GenomicRanges_1.58.0
- limma_3.62.1
- Rsamtools_2.22.0

## 主要参数 / 改动

主流程不额外屏蔽或按长度筛峰。最大 RPKM≥1，ChIP 扣除缩放对照后负值置零。报告脚本按 FDR<0.05、Fold>1 或 <−1 分类。ATACtry 用 multicov 默认设置，padj<0.05、绝对 log2FC≥1，NA 归 Other。计数差异还受孤立读段及片段跨度影响。

## 初步结果 / 异常

独立分段 BED 最短 216 bp，最长 5000 bp，长度之和 64096026 bp。
文件 `002DEpeak/01_Consensus_peaks/statistics/Consensus_peaks_summary.tsv`（修改时间 12-21 17:34:10）

| mark | peaks | bp | A_coverage_pct | mask_overlap_peaks | mask_overlap_bp | outside_mask_bp | effective_A_coverage_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H3K4me1 | 33345 | 46214416 | 10.7029 | 2371 | 275375 | 45939041 | 12.9708 |
| H3K4me3 | 26519 | 22870758 | 5.2967 | 3647 | 289188 | 22581570 | 6.3758 |
| H3K9ac | 34360 | 28017043 | 6.4885 | 1896 | 129688 | 27887355 | 7.8739 |
| H3K9me2 | 20954 | 64096026 | 14.8441 | 3236 | 1369666 | 62726360 | 17.7106 |
| H3K27me3 | 16567 | 41576618 | 9.6288 | 4155 | 1400846 | 40175772 | 11.3435 |
| ATAC | 44178 | 14792321 | 3.4258 | 322 | 11230 | 14781091 | 4.1734 |


文件 `002DEpeak/02_Raw_counts_Dingliang/statistics/filtering_summary.tsv`（修改时间 12-21 21:26:40）

| mark | candidates | kept | removed |
| --- | --- | --- | --- |
| ATAC | 44178 | 44178 | 0 |
| H3K27me3 | 16567 | 16550 | 17 |
| H3K4me1 | 33345 | 33342 | 3 |
| H3K4me3 | 26519 | 26515 | 4 |
| H3K9ac | 34360 | 34355 | 5 |
| H3K9me2 | 27596 | 27595 | 1 |


文件 `../001.work/Ding2/ATACtry/comparison/summary.tsv`（修改时间 12-21 18:03:46）

| sub | m | old_up | new_up | old_down | new_down | old | new | delta | both | old_only | new_only | reversed | agreement | Jaccard | lfc_r |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | AzAz_vs_ZS11 | 3812 | 4493 | 4374 | 4669 | 8186 | 9162 | 976 | 8035 | 151 | 1127 | 0 | 97.48 | 86.28 | 0.9963 |
| A | AzC2_vs_AzAz | 4769 | 5257 | 4923 | 5329 | 9692 | 10586 | 894 | 9513 | 179 | 1073 | 0 | 97.53 | 88.37 | 0.9966 |
| A | AzAzC2C2_vs_AzC2 | 2829 | 3192 | 5160 | 5734 | 7989 | 8926 | 937 | 7828 | 161 | 1098 | 0 | 97.52 | 86.15 | 0.9962 |
| A | AzAzC2C2_vs_ZS11 | 3914 | 4555 | 6778 | 7193 | 10692 | 11748 | 1056 | 10513 | 179 | 1235 | 0 | 97.22 | 88.14 | 0.9964 |
| C | C2C2_vs_ZS11 | 8496 | 10254 | 10508 | 11177 | 19004 | 21431 | 2427 | 18731 | 273 | 2700 | 0 | 95.88 | 86.3 | 0.9973 |
| C | AzC2_vs_C2C2 | 4825 | 5956 | 4265 | 5893 | 9090 | 11849 | 2759 | 8896 | 194 | 2953 | 0 | 95.64 | 73.87 | 0.9945 |
| C | AzAzC2C2_vs_AzC2 | 3854 | 4391 | 5174 | 6164 | 9028 | 10555 | 1527 | 8841 | 187 | 1714 | 0 | 97.37 | 82.3 | 0.9945 |
| C | AzAzC2C2_vs_ZS11 | 7892 | 8944 | 11847 | 12303 | 19739 | 21247 | 1508 | 19498 | 241 | 1749 | 0 | 97.24 | 90.74 | 0.9968 |

agreement 为所有峰分类一致率，Jaccard 为显著集合交集占并集的百分比。FAILED 行保留为尝试记录，不能仅由最终表推断所有任务成功。

## 主要输出文件

- `002DEpeak/011_k92qie/K92.TE_guided.5kb.bed`
- `../001.work/Ding2/ATACtry/comparison/summary.tsv`
- `002DEpeak/05_Analyze`
- `002DEpeak/06_Report`

## 下一步计划

核对不同方法的增减峰数，并分别按峰数和覆盖碱基绘图。

---
补记于 2026-12-25 16:04（服务器北京时间）。依据为所列脚本、输出表及可查的调度日志。文件修改时间不代表提交时间。
