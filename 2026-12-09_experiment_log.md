# 实验日志 2026-12-09

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-12-09（周三） |
| 项目 | RNA 不应用 BED 的 QC；BS/ATAC 原始数据校验；ChIP、ATAC 正式处理 |
| 今日目的 | 从既有 RNA 比对结果生成不应用区域排除的终版交付，确认 BS/ATAC 输入完整，启动配对 ChIP 和 ATAC 的对照处理。 |
| 运行目录 | `Q=/share/home/cpliu25/ZS11_BRBAA/002zhikong`；`U=/share/home/cpliu25/ZS11_BRBAA/002zhikong/RNA`；`C=/share/home/cpliu25/ZS11_BRBAA/002zhikong/CHIP`；`T=/share/home/cpliu25/ZS11_BRBAA/002zhikong/ATAC`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 作业和样本阶段见下表。 |
| 最关键结果 | RNA 6 个样本发布不应用 BED 的 QC 和 10 bp CPM。BS 5 个双端批次与 ATAC 8 个双端批次全部通过检查；ChIP、ATAC 正式任务跨夜。 |

## 今日操作

1. **15:29:21–15:38:23**，基于已有全参考排序 BAM 和亚基因组 MAPQ30 BAM 重算 RNA 质控与覆盖值。ZS11 的 3 个样本保留 A+C，ZS11AA 的 3 个样本保留 A；六个样本均不应用区域排除 BED。
2. **15:33:58–15:39:51**，核验 BS 的四个原始批次以及 BnBS-99 的一个补测批次。**15:35:09–15:42:38**，核验 ATAC 的四个原始和四个补测批次。
3. **15:42:36**，ChIP 单作业开始，日终发布 BnCS-420、421、434 的样本 QC。**16:03:39**，ATAC 正式任务开始，日终已发布 BXAS-25、BXAS-26 的样本 QC，其余跨日。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `U/zs11_rna_qc_code/zs11_rna_no_bed.py` | 未记录 | 复算不应用 BED 的 QC 并输出 10 bp CPM |
| `Q/.bs_integrity.DNfJGNTe/check_bs_fastq_integrity.py` | 未记录 | BS 原始/补测 FASTQ 校验 |
| `T/.fastq_integrity_20261209.WMVhHmjM/zs11_atac_fastq_audit.py` | 未记录 | ATAC FASTQ 校验 |
| `C/.chip_run.2CyJK8TF/submit_chip.sh` | 未记录 | ChIP 调度入口 |
| `C/.chip_run.2CyJK8TF/ZS11_ChIP_pipeline.sh` | 未记录 | ChIP 样本预处理、Input、峰与 FRiP |
| `T/.atac_run.2dZWFUuG/ZS11_ATAC_pipeline.sh` | 未记录 | ATAC 串行样本处理和质控报告 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 开始／记录时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA no-BED | 43432568 | 15:29:21 | 成功 | 15:38:23 | agent-ARM-36 | `U/zs11_rna_qc_code/zs11rs3_no_bed_43432568.out` |
| BS 双端完整性 | 43432577 | 15:33:58 | 成功 | 15:39:51 | agent-ARM-10 | `Q/.bs_integrity.DNfJGNTe/validate_43432577.out` |
| ATAC 双端完整性 | 43432578 | 15:35:09 | 成功 | 15:42:38 | agent-ARM-03 | `T/.fastq_integrity_20261209.WMVhHmjM/audit_43432578.out` |
| ChIP 正式任务 | 43432584 | 15:42:36 | 当日跨夜 | 未完成 | agent-ARM-03 | `C/.chip_run.2CyJK8TF/chip_43432584.out` |
| ATAC 正式任务 | 43432654 | 16:03:39 | 当日跨夜 | 12 月 10 日 02:40:36 | agent-ARM-03 | `T/.atac_run.2dZWFUuG/atac_43432654.out` |

## 环境信息

- `E` 补记环境为 Python 3.11.16、fastp 1.3.6、BWA 0.7.19、samtools 1.24、bedtools 2.31.1、MACS2 2.2.9.1、deepTools 3.5.5、pyBigWig 0.3.22。RNA 复用前一天 HISAT2 2.2.3 所在环境的分析产物。
- ATAC 脚本注明 Picard 3.5.0，并在 BWA 后补 read group。ChIP/ATAC 的 Picard 日志均记录 OpenJDK 17.0.18；khmer、run_spp.R 和 dsub 版本未独立确认。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA | 输入、轨道 | 复用 `.sorted.bam`、`.bna.MAPQ30.bam` 与 fastp 报告，`bamCoverage --normalizeUsing CPM --binSize 10 --skipNonCoveredRegions --numberOfProcessors 8`。 |
| BS / ATAC 双端 | 结构与原始范围 | 检查 pair 名称、记录数、长度及可解压性。BS 另记录无未识别 FASTQ 和无无效配对目录。 |
| ATAC／ChIP | 共同的预处理口径 | 同样本补测按端合并，fastp、BWA MEM、Picard 去重、samtools 目标核染色体和 MAPQ≥30 / proper pair，CPM 10 bp、`-e`。参考 `G/ZS11RS3.with_organelles.fa`；MACS2 有效基因组大小记录为 829,253,921。 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA no-BED | 已出样本及 BigWig | 6／6 | `U/qc_summary.tsv`、`U/ZS11_RNA_QC_no_bed.xlsx` |
| BS FASTQ | 通过／全部双端批次 | 5／5 | `Q/.bs_integrity.DNfJGNTe/report.json` |
| ATAC FASTQ | 通过／全部双端批次 | 8／8，名称不匹配和未配对记录均 0 | `T/.fastq_integrity_20261209.WMVhHmjM/ATAC_fastq_integrity.tsv` |
| 当日样本产物 | ChIP／ATAC 已写样本 QC | 3／2 | `C/samples/`、`T/samples/` |

### RNA 不应用 BED 的最终计数

各列为读段端数。全参考 mapped 含核染色体及细胞器；最终数据已做目标染色体及 MAPQ30 等筛选。以下直接取 `U/qc_summary.tsv`，六行的 `bed_applied` 均为 False。

| 样本 | 材料 | 原始 | 清洁 | 全参考 mapped | 最终 A | 最终 C | 合计 |
|---|---|---:|---:|---:|---:|---:|---:|
| BnRS-225 | ZS11 | 50,333,134 | 49,943,254 | 44,906,609 | 20,617,214 | 20,860,674 | 41,477,888 |
| BnRS-232 | ZS11 | 58,473,246 | 57,970,208 | 56,024,905 | 26,203,054 | 25,523,804 | 51,726,858 |
| BnRS-233 | ZS11 | 66,117,522 | 65,630,374 | 63,503,736 | 29,692,224 | 28,929,466 | 58,621,690 |
| BnRS-226 | ZS11AA | 56,976,612 | 56,678,656 | 48,784,988 | 37,651,282 | 0 | 37,651,282 |
| BnRS-237 | ZS11AA | 73,917,296 | 73,273,592 | 63,951,146 | 49,423,692 | 0 | 49,423,692 |
| BnRS-238 | ZS11AA | 133,092,376 | 131,989,400 | 115,503,111 | 89,140,724 | 0 | 89,140,724 |

ChIP 正式清单含 ZS11、ZS11AA 各 12 个样本。每材料含 INPUT、H3K4me1、H3K4me3、H3K9ac、H3K9me2、H3K27me3，每类两个重复。ATAC 的 BXAS-25／26 为 ZS11，BSAS-181／182 的脚本标签为 ZS11AA5。

## 主要输出文件

- `U/qc_summary.tsv`、`U/ZS11_RNA_QC_no_bed.xlsx` 与 6 条 no-BED CPM；`C/.chip_run.2CyJK8TF/ZS11_ChIP_samples.tsv`、两个 FASTQ 完整性报告；ChIP 和 ATAC 的 `samples/`。

## 下一步计划

1. 核对跨日 ATAC 的完整结果；确认 BS 的新到补测批次和正式核甲基化、Lambda 转化率。

---

生成/补记：2026-12-10 20:26（北京时间）。状态截至 2026-12-09 日终（北京时间）。时间来自调度记录或文件时间，按正文所注明的证据解读。
来源：RNA no-BED 汇总、各 djob 起止记录、四项调度日志、样本 QC 文件时间。
