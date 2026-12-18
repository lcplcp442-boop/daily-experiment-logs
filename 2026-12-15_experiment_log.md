# 实验日志 2026-12-15

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-15（周二） |
| 项目 | ZS11AA 与 ZS11 的染色质差异及重复一致性 |
| 今日目的 | 在共同可比较的 A 染色体区域，评估五种组蛋白修饰和染色质开放程度的变化，并检查重复一致性和归一化对结论的影响。 |
| 运行目录 | 下文相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根。按复核时位置列出，历史日志中的 002zhikong 对应现 001zhikong。 |
| 运行概况 | 1 条当日相关调度记录，另见文件及日志证据。 |
| 最关键结果 | H3K9me2 差异峰比例最高（48.20%），其中 6,811 个降低、5,890 个升高。ATAC 有 3,160 个降低、2,237 个升高。H3K9ac 方向对归一化敏感。 |


## 今日操作

1. 00:28:46 确认 ChIP 扣除完成，逐样本核查残留重叠。
2. 按 groups.tsv 合并轨道并验证，verify.log 末行记录 Verified 16 34。旧表相对路径含 002zhikong，复用时核对实际位置。
3. 构建组内可重复峰，合并两材料候选区，用 featureCounts 计数并按检测类型独立分析。INPUT 单独评估背景。
4. 分别按峰数和覆盖碱基统计差异，绘制分布图。
5. 对 30 条未合并轨道按 5 kb 窗口提取信号，剔除完全被屏蔽和全部为零的窗口。排除 INPUT，分别计算 Pearson 与 Spearman。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/Last_bed_exclusion/code/submit_chip_bed.sh` | 未记录 | 提交扣除 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/Last_bed_exclusion/code/ZS11_ChIP_BED.py` | 未记录 | 过滤及统计 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/BW_merge/merge.py` | 未记录 | 合并 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/BW_merge/verify.py` | 未记录 | 验证 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/counts.sh` | 未记录 | 计数 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/finish.sh` | 未记录 | 汇总 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/analyse.R` | 未记录 | 差异分析 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/background.sh` | 未记录 | INPUT背景 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/qc.R` | 未记录 | 敏感性 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/Fig2_ATAC/count.sh` | 未记录 | ATAC计数 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/Fig2_ATAC/run.sh` | 未记录 | 运行 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/DEG/Fig2_ATAC/ATAC.R` | 未记录 | ATAC差异 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figure/figures.R` | 未记录 | 碱基统计 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figure/pies_by_peak.R` | 未记录 | 峰统计 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figure/Fig2_ATAC/plot.R` | 未记录 | ATAC制图 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figure/Fig2_ATAC/plot_by_peak.R` | 未记录 | 峰占比 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figureS/bw相关性/Pearson/代码/extract.py` | 未记录 | 窗口提取 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figureS/bw相关性/Pearson/代码/plot.R` | 未记录 | 相关性绘图 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figureS/bw相关性/Spearman/代码/extract.py` | 未记录 | 窗口提取 |
| `/share/home/cpliu25/ZS11_BRBAA/002work/figureS/bw相关性/Spearman/代码/plot.R` | 未记录 | 相关性绘图 |

## 运行编号 / 状态

| 任务 | Job_ID | 开始时间 | 状态 | 当日完成时间 | 节点 | 依据 |
| --- | --- | --- | --- | --- | --- | --- |
| ChIP 扣除 | 43519484 | 12/14 16:11:54 | SUCCEEDED | 00:28:46 | agent-ARM-37 | djob |

## 环境信息

DEG/results/session.txt 记录 R 4.4.3、DESeq2 1.46.0。408.fc 文件头记录 featureCounts 2.1.1。沿用 12 月 9—10 日记录的 analy1 环境快照，Python 3.11.16、samtools 1.24、fastp 1.3.6、BWA 0.7.19、bedtools 2.31.1、MACS2 2.2.9.1、deepTools 3.5.5、pyBigWig 0.3.22。仅供环境追溯，未逐作业核实全部工具。

## 主要参数 / 改动

窄峰两重复双向重叠至少 50%，宽峰取共享碱基。屏蔽 Step08 后合并重叠或相邻区间。ChIP 使用 MAPQ≥30 主比对，按片段计数（-p --countReadPairs -B -C）。至少两库计数≥10。校正 P<0.05 且绝对 log2FC≥1 为差异，正值表示 ZS11AA 较高。未达阈值不等同于表达相等。Pearson 使用 log2(x+1)，ATAC 的 ZS11AA5 在相关图归入 ZS11AA。

## 初步结果 / 异常

差异峰比例分母为有效峰数，差异覆盖按碱基计。
| 类型 | 候选 | 有效 | 过滤 | 稳定 | 降低 | 升高 | 差异峰% | 差异碱基% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ATAC | 36643 | 36364 | 279 | 30967 | 3160 | 2237 | 14.84 | 13.91 |
| H3K27me3 | 21758 | 21506 | 252 | 13776 | 4007 | 3723 | 35.94 | 22.44 |
| H3K4me1 | 34045 | 34045 | 0 | 31681 | 1384 | 980 | 6.94 | 4.66 |
| H3K4me3 | 27149 | 27147 | 2 | 23807 | 1929 | 1411 | 12.3 | 9.21 |
| H3K9ac | 29570 | 29570 | 0 | 25714 | 1822 | 2034 | 13.04 | 10.95 |
| H3K9me2 | 26751 | 26352 | 399 | 13651 | 6811 | 5890 | 48.2 | 36.03 |

H3K9ac 升高与降低覆盖分别为 5.95% 和 5.00%，按 A 区深度校正后变为 3.15% 和 10.21%。每组仅两个 ChIP 重复且无外源校准，不能据此断言整体修饰量增加。
| 方法 | 材料 | 检测 | 重复间平均相关系数 |
| --- | --- | --- | --- |
| Pearson | ZS11 | ATAC | 0.98672 |
| Pearson | ZS11AA | ATAC | 0.99011 |
| Pearson | ZS11 | H3K27me3 | 0.99863 |
| Pearson | ZS11AA | H3K27me3 | 0.99891 |
| Pearson | ZS11 | H3K4me1 | 0.99927 |
| Pearson | ZS11AA | H3K4me1 | 0.99817 |
| Pearson | ZS11 | H3K4me3 | 0.99827 |
| Pearson | ZS11AA | H3K4me3 | 0.99905 |
| Pearson | ZS11 | H3K9ac | 0.9964 |
| Pearson | ZS11AA | H3K9ac | 0.99179 |
| Pearson | ZS11 | H3K9me2 | 0.99405 |
| Pearson | ZS11AA | H3K9me2 | 0.99299 |
| Pearson | ZS11 | RNA | 0.96393 |
| Pearson | ZS11AA | RNA | 0.99055 |
| Spearman | ZS11 | ATAC | 0.94833 |
| Spearman | ZS11AA | ATAC | 0.96317 |
| Spearman | ZS11 | H3K27me3 | 0.96289 |
| Spearman | ZS11AA | H3K27me3 | 0.98177 |
| Spearman | ZS11 | H3K4me1 | 0.98255 |
| Spearman | ZS11AA | H3K4me1 | 0.99125 |
| Spearman | ZS11 | H3K4me3 | 0.93987 |
| Spearman | ZS11AA | H3K4me3 | 0.9804 |
| Spearman | ZS11 | H3K9ac | 0.98059 |
| Spearman | ZS11AA | H3K9ac | 0.99137 |
| Spearman | ZS11 | H3K9me2 | 0.93971 |
| Spearman | ZS11AA | H3K9me2 | 0.97104 |
| Spearman | ZS11 | RNA | 0.95124 |
| Spearman | ZS11AA | RNA | 0.95621 |

ChIP 主比对 reads
| 样本 | 材料 | 标记 | 扣除前 | 扣除后 | 移除% | 残留重叠 |
| --- | --- | --- | --- | --- | --- | --- |
| BnCS-420 | ZS11 | INPUT | 26622958 | 24301089 | 8.72 | 0 |
| BnCS-421 | ZS11 | INPUT | 14063963 | 12860072 | 8.56 | 0 |
| BnCS-434 | ZS11AA | INPUT | 11075268 | 10313411 | 6.88 | 0 |
| BnCS-435 | ZS11AA | INPUT | 6947560 | 6456411 | 7.07 | 0 |
| BnCS-414 | ZS11 | H3K4me1 | 197130809 | 182394920 | 7.48 | 0 |
| BnCS-415 | ZS11 | H3K4me1 | 207737432 | 192200068 | 7.48 | 0 |
| BnCS-428 | ZS11AA | H3K4me1 | 105086198 | 98725670 | 6.05 | 0 |
| BnCS-429 | ZS11AA | H3K4me1 | 77345598 | 72651461 | 6.07 | 0 |
| BnCS-408 | ZS11 | H3K4me3 | 57818926 | 54681068 | 5.43 | 0 |
| BnCS-409 | ZS11 | H3K4me3 | 57523988 | 54437716 | 5.37 | 0 |
| BnCS-422 | ZS11AA | H3K4me3 | 61108456 | 58256377 | 4.67 | 0 |
| BnCS-423 | ZS11AA | H3K4me3 | 54248724 | 51672057 | 4.75 | 0 |
| BnCS-416 | ZS11 | H3K9ac | 67473685 | 63349712 | 6.11 | 0 |
| BnCS-417 | ZS11 | H3K9ac | 69154337 | 64903294 | 6.15 | 0 |
| BnCS-430 | ZS11AA | H3K9ac | 56926035 | 53676481 | 5.71 | 0 |
| BnCS-431 | ZS11AA | H3K9ac | 45701388 | 43153683 | 5.57 | 0 |
| BnCS-410 | ZS11 | H3K9me2 | 81896518 | 72498190 | 11.48 | 0 |
| BnCS-411 | ZS11 | H3K9me2 | 34985124 | 31043406 | 11.27 | 0 |
| BnCS-424 | ZS11AA | H3K9me2 | 38197213 | 34947655 | 8.51 | 0 |
| BnCS-425 | ZS11AA | H3K9me2 | 22951323 | 20881838 | 9.02 | 0 |
| BnCS-412 | ZS11 | H3K27me3 | 53555735 | 50146655 | 6.37 | 0 |
| BnCS-413 | ZS11 | H3K27me3 | 57824628 | 54113746 | 6.42 | 0 |
| BnCS-426 | ZS11AA | H3K27me3 | 45414586 | 43299069 | 4.66 | 0 |
| BnCS-427 | ZS11AA | H3K27me3 | 56547180 | 53874395 | 4.73 | 0 |


| 样本 | 材料 | 标记 | 峰内reads | 最终reads | FRiP比例 |
| --- | --- | --- | --- | --- | --- |
| BnCS-414 | ZS11 | H3K4me1 | 141714145 | 182394920 | 0.77696322 |
| BnCS-415 | ZS11 | H3K4me1 | 151254725 | 192200068 | 0.78696499 |
| BnCS-428 | ZS11AA | H3K4me1 | 67482148 | 98725670 | 0.68353193 |
| BnCS-429 | ZS11AA | H3K4me1 | 50061437 | 72651461 | 0.68906305 |
| BnCS-408 | ZS11 | H3K4me3 | 48235556 | 54681068 | 0.88212535 |
| BnCS-409 | ZS11 | H3K4me3 | 47926266 | 54437716 | 0.88038716 |
| BnCS-422 | ZS11AA | H3K4me3 | 49209667 | 58256377 | 0.84470867 |
| BnCS-423 | ZS11AA | H3K4me3 | 43051804 | 51672057 | 0.83317380 |
| BnCS-416 | ZS11 | H3K9ac | 37528435 | 63349712 | 0.59240104 |
| BnCS-417 | ZS11 | H3K9ac | 38300403 | 64903294 | 0.59011493 |
| BnCS-430 | ZS11AA | H3K9ac | 21189117 | 53676481 | 0.39475608 |
| BnCS-431 | ZS11AA | H3K9ac | 19671731 | 43153683 | 0.45585289 |
| BnCS-410 | ZS11 | H3K9me2 | 53584923 | 72498190 | 0.73912084 |
| BnCS-411 | ZS11 | H3K9me2 | 18982546 | 31043406 | 0.61148400 |
| BnCS-424 | ZS11AA | H3K9me2 | 28919093 | 34947655 | 0.82749738 |
| BnCS-425 | ZS11AA | H3K9me2 | 16548653 | 20881838 | 0.79249025 |
| BnCS-412 | ZS11 | H3K27me3 | 41546760 | 50146655 | 0.82850511 |
| BnCS-413 | ZS11 | H3K27me3 | 44538737 | 54113746 | 0.82305773 |
| BnCS-426 | ZS11AA | H3K27me3 | 36371654 | 43299069 | 0.84001007 |
| BnCS-427 | ZS11AA | H3K27me3 | 44607783 | 53874395 | 0.82799599 |

## 主要输出文件

- `001zhikong/CHIP/Last_bed_exclusion/BED_before_after.tsv`
- `001zhikong/CHIP/Last_bed_exclusion/FRiP.tsv`
- `002work/DEG/DEG_summary_by_assay.tsv`
- `002work/DEG/differential_BED/summary.tsv`
- `002work/BW_merge/verify.log`
- `002work/figure/`
- `002work/figureS/bw相关性/`

## 下一步计划

优先复核 H3K9ac 的深度敏感性，并把差异峰与后续甲基化结果按相同坐标比较。

---

补记于 2026-12-18（北京时间），按 2026-12-15 日末截取任务状态。来源为 djob、上述脚本、运行日志和结果文件。文件修改时间仅用于定位产物，未据此推定提交时间。
