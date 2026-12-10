# 实验日志 2026-12-08

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-12-08（周二） |
| 项目 | 六个 RNA 样本预处理、ZS11AA A-only 修正；ChIP 双端完整性 |
| 今日目的 | 完成 ZS11 与 ZS11AA RNA 的比对、分亚基因组过滤和 CPM 输出；启动 ChIP 前先完整验证原始及补测批次。 |
| 运行目录 | `U=/share/home/cpliu25/ZS11_BRBAA/002zhikong/RNA`；`C=/share/home/cpliu25/ZS11_BRBAA/002zhikong/CHIP`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`D=/share/home/cpliu25/004.bed`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 作业和样本阶段见下表。 |
| 最关键结果 | RNA 6/6 样本通过质控，3 个 ZS11AA 样本修正为只保留 A01–A10。ChIP 24 个样本的 32 个双端批次全部通过完整性检查。 |

## 今日操作

1. **17:36:46**，作业 43425855 在启动脚本处报 `Permission denied`。**17:38:12–21:10:47**，重提 43425963，先验证 BnRS-225 和 BnRS-226，再完成余下四个样本。
2. **21:10:48–22:01:43**，用已有产物将 BnRS-226、237、238 投影至 A01–A10，并发布修正的 BAM 和 CPM 轨道。其首次 A+C 输出留在 `U/.zs11rs3_qc/superseded_ZS11AA_AC_43425963/`。
3. **21:58:16–22:01:55**，运行 ChIP FASTQ 完整性检查。程序检查 gzip 成员、CRC、截断与尾部数据，验证双端 ID、记录数和序列/质量长度。
4. 当天 ChIP 又有 10 个 FASTQ 写入，至审计共 64 个文件。ATAC 的 8 个补测文件、BS BnBS-99 的 2 个补测文件也有当天入库证据。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `U/zs11_rna_qc_code/zs11_rna_qc.py` | 未记录 | 六样本处理与验证 |
| `U/zs11_rna_qc_code/zs11_rna_qc.dsub.sh` | 未记录 | RNA 提交入口 |
| `U/zs11_rna_qc_code/zs11_restrict_zs11aa_to_a.py` | 未记录 | 三样本 A-only 投影与重发布 |
| `C/.fastq_integrity_20261208/submit_fastq_check.sh` | 未记录 | ChIP FASTQ 审计入口 |
| `C/.fastq_integrity_20261208/run_fastq_integrity.py` | 未记录 | 调度完整性检查和输出校验表 |
| `C/.fastq_integrity_20261208/verify_fastq_pair.cpp` | 未记录 | 双端、gzip 与记录验证 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 开始／记录时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA 首次启动 | 43425855 | 17:36:46 | 失败，命令退出 126 | 17:36:47 | agent-ARM-03 | `U/zs11_rna_qc_code/zs11rs3_rna_qc_43425855.err` |
| RNA 六样本 | 43425963 | 17:38:12 | 成功 | 21:10:47 | agent-ARM-03 | `U/zs11_rna_qc_code/zs11rs3_rna_qc_43425963.out` |
| ZS11AA A-only | 43427938 | 21:10:48 | 成功 | 22:01:43 | agent-ARM-03 | `U/zs11_rna_qc_code/zs11rs3_a_only_43427938.out` |
| ChIP FASTQ | 43428692 | 21:58:16 | 成功 | 22:01:55 | agent-ARM-05 | `C/.fastq_integrity_20261208/fastq_integrity_43428692.out` |

## 环境信息

- RNA 脚本指向 `E`，核查快照为 Python 3.11.16、fastp 1.3.6、HISAT2 2.2.3、samtools 1.24、bedtools 2.31.1、deepTools 3.5.5。RNA manifest 记录 pyBigWig 0.3.22。
- ChIP FASTQ 检查用 Python 包装和 C++ 校验器，编译器和 zlib 的具体版本未记录；dsub 版本未独立记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA 参考 | 序列和过滤 | `G/ZS11RS3.with_organelles.fa`；含 A/C 核染色体及细胞器。`hisat2-build -p 16`，HISAT2 `-p 10`；fastp `-w 8 -Y 0`，samtools 保留 MAPQ≥30 且 proper pair 的目标染色体记录。 |
| RNA 剔除与轨道 | A-only BED 与阶段 | `D/koubed/step08_A_only.exclude.bed`；`bedtools intersect -v -split -ubam`。轨道按实际保留染色体生成 10 bp CPM。ZS11 为 AC，修正后的 ZS11AA 为 A。 |
| ChIP FASTQ | 审计范围 | 24 个生物样本，24 原始批次 + 8 补测批次；共 241,016,510,045 字节，16 workers。 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| ZS11 BnRS-225／232／233 | 应用 BED 后的最终 primary read ends | 38,551,026／48,015,304／54,432,806 | `U/zs11_rna_qc_code/zs11rs3_rna_qc_43425963.out` |
| ZS11AA BnRS-226／237／238 | A-only 修正且应用 BED 后的 primary read ends | 34,769,452／45,472,818／81,970,087 | `U/zs11_rna_qc_code/zs11rs3_a_only_43427938.out` |
| ChIP FASTQ | 通过／总批次 | 32／32，0 失败；217.3 秒 | `C/.fastq_integrity_20261208/ZS11_ChIP_FASTQ_integrity.tsv` |

### 版本沿革

RNA 本日输出先应用 A-only 排除 BED，12 月 9 日另外生成明确不应用该 BED 的报告和轨道。两组 read ends 对应不同 BAM 口径。初次 43425855 未进入分析阶段，六样本结果来自重提及随后修正。

## 主要输出文件

- `U/.zs11rs3_qc/manifest.json`、旧 A+C 输出归档、RNA BAM/BAI 和相应 10 bp CPM 轨道；`C/.fastq_integrity_20261208/ZS11_ChIP_FASTQ_integrity.tsv`。

## 下一步计划

1. 输出 RNA 不应用 BED 的独立结果，启动 ChIP 和 ATAC 正式处理。

---

生成/补记：2026-12-10 20:26（北京时间）。状态截至 2026-12-08 日终（北京时间）。时间来自调度记录或文件时间，按正文所注明的证据解读。
来源：RNA manifest、三个 RNA 调度日志、ChIP 样本及完整性 TSV、当天写入文件的时间属性。
