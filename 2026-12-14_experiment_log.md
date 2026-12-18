# 实验日志 2026-12-14

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-14（周一） |
| 项目 | A 亚基因组低覆盖区筛选和多组学质控 |
| 今日目的 | 识别 AzAz 相对 AzAzCzCz 的候选覆盖缺失区，降低覆盖差异对 ZS11AA 与 ZS11 的组学比较造成的偏倚，并复核 ChIP 主比对及峰内计数。 |
| 运行目录 | 下文相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根。按复核时位置列出，历史日志中的 002zhikong 对应现 001zhikong。 |
| 运行概况 | 20 条当日相关调度记录，另见文件及日志证据。 |
| 最关键结果 | Step08 得到 137,121 个区间，共 77,620,655 bp，占 A01–A10 的 17.98%。RNA、ATAC 和 BS 生成扣除结果，ChIP 扣除跨日。 |


## 今日操作

1. 基于 100 bp 深度文件计算两材料 A 染色体平均深度，先筛低覆盖，再排除着丝粒。合并特异低覆盖与零覆盖候选区，计算 Step09 补集。
2. 复核 ChIP QC。43516309 由用户终止。43517218 在 BnCS-416 峰重叠统计管道返回 141，保留失败日志，分别检查重跑状态。
3. 对 RNA 与 ATAC 核查 A 区域扣除前后 reads 及残留重叠，ATAC 另做峰计数复核。
4. 对 BS 分开汇总 pipel 和正式核基因组口径，生成扣除后的最终 BAM 与 Last_reads 表。
5. 16:11:54 启动 ChIP 扣除，次日再确认最终表。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| `/share/home/cpliu25/004.bed/koubed/Step08_生成过程与复刻说明.md` | 未记录 | 内嵌 Python 复刻代码 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/submit_chip_qc.sh` | 未记录 | 提交质控 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/ZS11_ChIP_QC.py` | 未记录 | 主比对统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/submit_chip_peak_qc.sh` | 未记录 | 提交峰统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/ZS11_ChIP_peak_QC.py` | 未记录 | 峰内计数 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/Last_bed_exclusion/code/submit_chip_bed.sh` | 未记录 | 提交扣除 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/Last_bed_exclusion/code/ZS11_ChIP_BED.py` | 未记录 | 过滤及统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/RNA/zs11_rna_qc_code/zs11_step08_exclusion.py` | 未记录 | 扣除 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/RNA/zs11_rna_qc_code/zs11_step08_workbook.py` | 未记录 | 汇总 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/ATAC/bed_exclusion/ZS11_ATAC_BED.sh` | 未记录 | 扣除 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/ATAC/bed_exclusion/.peak_recount.GOHG0Jte/recount.sh` | 未记录 | 重计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/run_v1_formal_summary.py` | 未记录 | 正式核统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/summarize_v1_pipel_qc.py` | 未记录 | 原流程统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1_bed_excluded/Scripts/bs_v1_bed_last_reads.sh` | 未记录 | BS过滤 |

## 运行编号 / 状态

| 任务 | Job_ID | 开始时间 | 状态 | 当日完成时间 | 节点 | 依据 |
| --- | --- | --- | --- | --- | --- | --- |
| ChIP QC | 43516309 | 12/14 11:51:51 | FAILED | 11:59:01 | agent-ARM-38 | djob |
| 进度检查 | 43516317 | 12/14 11:57:11 | SUCCEEDED | 11:57:12 | agent-ARM-38 | djob |
| BS 核计数 | 43516319 | 12/14 11:58:16 | SUCCEEDED | 12:02:31 | agent-ARM-10 | djob |
| 进度检查 | 43516320 | 12/14 11:58:31 | SUCCEEDED | 11:58:31 | agent-ARM-38 | djob |
| ChIP QC 重跑 | 43516321 | 12/14 11:59:19 | SUCCEEDED | 12:09:40 | agent-ARM-16 | djob |
| ATAC 扣除 | 43517095 | 12/14 14:14:20 | SUCCEEDED | 14:26:33 | agent-ARM-36 | djob |
| RNA 扣除 | 43517172 | 12/14 14:25:06 | SUCCEEDED | 15:07:51 | agent-ARM-06 | djob |
| 峰 QC | 43517218 | 12/14 14:37:53 | FAILED | 14:46:05 | agent-ARM-43 | djob |
| 峰 QC 重跑 | 43518474 | 12/14 14:48:26 | SUCCEEDED | 14:50:40 | agent-ARM-43 | djob |
| 相交比较 | 43519292 | 12/14 15:50:24 | SUCCEEDED | 15:51:55 | agent-ARM-25 | djob |
| ATAC 重计 | 43519481 | 12/14 16:10:43 | SUCCEEDED | 16:11:11 | agent-ARM-30 | djob |
| ChIP 扣除 | 43519484 | 12/14 16:11:54 | 跨日运行 | 未结束 | agent-ARM-37 | djob |
| BS 正式统计 90 | 43520221 | 12/14 16:45:50 | SUCCEEDED | 17:02:46 | agent-ARM-35 | djob |
| BS 正式统计 91 | 43520222 | 12/14 16:45:50 | SUCCEEDED | 17:02:59 | agent-ARM-10 | djob |
| BS 正式统计 99 | 43520223 | 12/14 16:45:50 | SUCCEEDED | 16:51:21 | agent-ARM-04 | djob |
| BS 正式统计 100 | 43520224 | 12/14 16:45:51 | SUCCEEDED | 16:49:04 | agent-ARM-03 | djob |
| BS 扣除 90 | 43520405 | 12/14 17:23:51 | SUCCEEDED | 17:51:00 | agent-ARM-11 | djob |
| BS 扣除 91 | 43520406 | 12/14 17:23:51 | SUCCEEDED | 17:52:08 | agent-ARM-39 | djob |
| BS 扣除 99 | 43520407 | 12/14 17:23:51 | SUCCEEDED | 17:33:47 | agent-ARM-39 | djob |
| BS 扣除 100 | 43520408 | 12/14 17:23:51 | SUCCEEDED | 17:28:56 | agent-ARM-39 | djob |

## 环境信息

沿用 12 月 9—10 日记录的 analy1 环境快照，Python 3.11.16、samtools 1.24、fastp 1.3.6、BWA 0.7.19、bedtools 2.31.1、MACS2 2.2.9.1、deepTools 3.5.5、pyBigWig 0.3.22。仅供环境追溯，未逐作业核实全部工具。Step08 说明仅确认 Python 3，未记录 mosdepth 版本。

## 主要参数 / 改动

AzAz、AzAzCzCz 全 A 平均深度分别为 41.612686×、26.905750×，各取 50% 为阈值，即 20.806343×、13.452875×。均值含零覆盖和着丝粒。总长 431,794,145 bp，扣除后理论补集 354,173,490 bp。候选缺失仍可能受比对差异影响。

## 初步结果 / 异常

RNA
| 样本 | 材料 | 靶区 | 扣除前 | 扣除后 | 移除 | 残留 |
| --- | --- | --- | --- | --- | --- | --- |
| BnRS-225 | ZS11 | AC | 41477888 | 38551026 | 2926862 | 0 |
| BnRS-232 | ZS11 | AC | 51726858 | 48015304 | 3711554 | 0 |
| BnRS-233 | ZS11 | AC | 58621690 | 54432806 | 4188884 | 0 |
| BnRS-226 | ZS11AA | A | 37651282 | 34769452 | 2881830 | 0 |
| BnRS-237 | ZS11AA | A | 49423692 | 45472818 | 3950874 | 0 |
| BnRS-238 | ZS11AA | A | 89140724 | 81970087 | 7170637 | 0 |

ATAC
| 样本 | 材料 | 扣除前 | 扣除后 | 移除 | 残留 | 峰数 | FRiP比例 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BXAS-25 | ZS11 | 10391038 | 9854187 | 536851 | 0 | 74708 | 0.63850645 |
| BXAS-26 | ZS11 | 11893322 | 11284519 | 608803 | 0 | 76601 | 0.64306099 |
| BSAS-181 | ZS11AA5 | 7108909 | 6728396 | 380513 | 0 | 41206 | 0.74037884 |
| BSAS-182 | ZS11AA5 | 7356248 | 6963804 | 392444 | 0 | 36843 | 0.71122148 |

BS
| 样本 | 最终reads |
| --- | --- |
| BnBS-90 | 122235079 |
| BnBS-91 | 127055654 |
| BnBS-99 | 42843227 |
| BnBS-100 | 20458221 |

ChIP 扣除前
| 样本 | 组别 | 标记 | 峰内reads | 最终reads | FRiP比例 |
| --- | --- | --- | --- | --- | --- |
| BnCS-414 | ZS11 | H3K4me1 | 154193704 | 197130809 | 0.78218978 |
| BnCS-415 | ZS11 | H3K4me1 | 164279841 | 207737432 | 0.79080520 |
| BnCS-428 | ZS11AA | H3K4me1 | 71675209 | 105086198 | 0.68206111 |
| BnCS-429 | ZS11AA | H3K4me1 | 53245485 | 77345598 | 0.68841002 |
| BnCS-408 | ZS11 | H3K4me3 | 51012163 | 57818926 | 0.88227448 |
| BnCS-409 | ZS11 | H3K4me3 | 50644678 | 57523988 | 0.88040972 |
| BnCS-422 | ZS11AA | H3K4me3 | 51613868 | 61108456 | 0.84462726 |
| BnCS-423 | ZS11AA | H3K4me3 | 45184589 | 54248724 | 0.83291524 |
| BnCS-416 | ZS11 | H3K9ac | 39885633 | 67473685 | 0.59112872 |
| BnCS-417 | ZS11 | H3K9ac | 40621384 | 69154337 | 0.58740183 |
| BnCS-430 | ZS11AA | H3K9ac | 22352611 | 56926035 | 0.39266060 |
| BnCS-431 | ZS11AA | H3K9ac | 20773529 | 45701388 | 0.45454919 |
| BnCS-410 | ZS11 | H3K9me2 | 58489211 | 81896518 | 0.71418434 |
| BnCS-411 | ZS11 | H3K9me2 | 20871724 | 34985124 | 0.59658854 |
| BnCS-424 | ZS11AA | H3K9me2 | 31287903 | 38197213 | 0.81911481 |
| BnCS-425 | ZS11AA | H3K9me2 | 17942670 | 22951323 | 0.78177062 |
| BnCS-412 | ZS11 | H3K27me3 | 44464439 | 53555735 | 0.83024608 |
| BnCS-413 | ZS11 | H3K27me3 | 47645663 | 57824628 | 0.82396834 |
| BnCS-426 | ZS11AA | H3K27me3 | 38099744 | 45414586 | 0.83893188 |
| BnCS-427 | ZS11AA | H3K27me3 | 46704045 | 56547180 | 0.82593058 |

## 主要输出文件

- `/share/home/cpliu25/004.bed/koubed/step08_AzAz_candidate_coverage_loss_vs_AzAzCzCz.bed`
- `/share/home/cpliu25/004.bed/koubed/step09_A01-A10_minus_Step08_common_regions.bed`
- `001zhikong/RNA/Last_bed_exclusion/qc_summary_exclA.tsv`
- `001zhikong/ATAC/bed_exclusion/ATAC_QC_BED.tsv`
- `001zhikong/BS/results_V1_bed_excluded/Last_reads.tsv`
- `001zhikong/BS/results_V1/BS_QC_summary_final_nuclear.tsv`
- `001zhikong/CHIP/CHIP_QC.tsv`
- `001zhikong/CHIP/FRiP.tsv`

## 下一步计划

检查 ChIP 过滤后残留重叠，区分主比对 reads 和全部 alignment records。

---

补记于 2026-12-18（北京时间），按 2026-12-14 日末截取任务状态。来源为 djob、上述脚本、运行日志和结果文件。文件修改时间仅用于定位产物，未据此推定提交时间。
