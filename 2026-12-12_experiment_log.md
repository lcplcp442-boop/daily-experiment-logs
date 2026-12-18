# 实验日志 2026-12-12

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-12（周六） |
| 项目 | BS V1 与 ChIP 初始峰集 |
| 今日目的 | 核查剩余 BS 样本的分阶段完成情况和 Lambda 转化率，确认 ChIP 各修饰的峰集能否进入质量评价。 |
| 运行目录 | 下文相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根。按复核时位置列出，历史日志中的 002zhikong 对应现 001zhikong。 |
| 运行概况 | 4 条当日相关调度记录，另见文件及日志证据。 |
| 最关键结果 | 4 个 BS 样本均完成 V1 质控，Lambda 转化率约 99.61%–99.78%。ChIP 并行任务于 22:26:43 成功结束。 |


## 今日操作

1. 按三个 final_resume 日志核对 BAM 拆分、去重复、过滤、QC 和转化率计算。
2. 用 Lambda 的 mC 与覆盖计数核对转化率，另列叶绿体、线粒体结果。
3. 核对最后 4 个 ChIP 轨道，检查 MACS2 输出，按峰类型逐文件计数。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/run_qc_sample.fixed.sh` | 未记录 | 调度修复流程 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/02.Pipeline.fixed.sh` | 未记录 | 比对与甲基化处理 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/03.Split_BAM.sh` | 未记录 | 拆分比对 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/04.Remove_duplicates.fixed.sh` | 未记录 | 去重 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/05.Filter_BAM.sh` | 未记录 | 过滤 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/06.QC.sh` | 未记录 | 质量统计 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/07.Conversion.fixed.sh` | 未记录 | 转化率 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/submit_chip_parallel_retry.sh` | 未记录 | 并行提交 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF/ZS11_ChIP_pipeline.parallel.sh` | 未记录 | 样本处理及调用峰 |

## 运行编号 / 状态

| 任务 | Job_ID | 开始时间 | 状态 | 当日完成时间 | 节点 | 依据 |
| --- | --- | --- | --- | --- | --- | --- |
| ChIP 并行 | 43454055 | 12/10 20:28:08 | SUCCEEDED | 22:26:43 | agent-ARM-41 | djob |
| 90 新跑 | 43468594 | 12/11 18:25:39 | SUCCEEDED | 05:03:37 | agent-ARM-10 | djob |
| 91 新跑 | 43468596 | 12/11 18:25:39 | SUCCEEDED | 05:38:09 | agent-ARM-10 | djob |
| 99 新跑 | 43468598 | 12/11 18:25:39 | SUCCEEDED | 02:38:16 | agent-ARM-03 | djob |

## 环境信息

沿用 12 月 9—10 日记录的 analy1 环境快照，Python 3.11.16、samtools 1.24、fastp 1.3.6、BWA 0.7.19、bedtools 2.31.1、MACS2 2.2.9.1、deepTools 3.5.5、pyBigWig 0.3.22。仅供环境追溯，未逐作业核实全部工具。BatMeth2 总包版本未记录。修复版 calmeth 位于 001zhikong/BS/bs_calmeth_return_fix/bin/calmeth，复核时 SHA-256 为 f9f2b3846dba9709a4dda885324bc303ae7a22baa1434609e7bad53baef20f77。

## 主要参数 / 改动

Lambda 转化率为 1 − mC/覆盖计数。ChIP 沿用 MAPQ≥30，轨道为 CPM、10 bp。窄峰与宽峰分别统计，不重复计入 gappedPeak。

## 初步结果 / 异常

| BnBS编号 | 来源 | mC | 覆盖计数 | 未转化比例 | 转化比例 |
| --- | --- | --- | --- | --- | --- |
| 90 | Lambda | 11746 | 3406346 | 0.00344827 | 0.996552 |
| 90 | chloroplast_Bna | 7777 | 2310374 | 0.00336612 | 0.996634 |
| 90 | mitochondrion_Bna | 38721 | 9909847 | 0.00390733 | 0.996093 |
| 91 | Lambda | 6267 | 2830076 | 0.00221443 | 0.997786 |
| 91 | chloroplast_Bna | 5366 | 2314045 | 0.00231888 | 0.997681 |
| 91 | mitochondrion_Bna | 25194 | 9676737 | 0.00260356 | 0.997396 |
| 99 | Lambda | 3567 | 1118607 | 0.00318879 | 0.996811 |
| 99 | chloroplast_Bna | 9886 | 2189220 | 0.00451576 | 0.995484 |
| 99 | mitochondrion_Bna | 95836 | 7176354 | 0.0133544 | 0.986646 |


| 样本 | 阶段开始时间 | 阶段 |
| --- | --- | --- |
| 99 | 01:39:34 | 03.Split_BAM |
| 99 | 02:01:24 | 04.Remove_duplicates.fixed |
| 99 | 02:29:27 | 05.Filter_BAM |
| 99 | 02:34:00 | 06.QC |
| 99 | 02:37:41 | 07.Conversion.fixed |
| 99 | 02:38:16 | QC_tables_complete |
| 90 | 02:45:22 | 03.Split_BAM |
| 90 | 03:35:48 | 04.Remove_duplicates.fixed |
| 90 | 04:39:56 | 05.Filter_BAM |
| 90 | 04:52:53 | 06.QC |
| 90 | 05:01:53 | 07.Conversion.fixed |
| 90 | 05:03:37 | QC_tables_complete |
| 91 | 03:12:22 | 03.Split_BAM |
| 91 | 04:05:39 | 04.Remove_duplicates.fixed |
| 91 | 05:13:48 | 05.Filter_BAM |
| 91 | 05:27:07 | 06.QC |
| 91 | 05:36:26 | 07.Conversion.fixed |
| 91 | 05:38:09 | QC_tables_complete |


| 轨道 | 修改时间 |
| --- | --- |
| BnCS-425.bw | 00:06:15 |
| BnCS-427.bw | 03:04:45 |
| BnCS-424.bw | 15:21:34 |
| BnCS-426.bw | 17:43:01 |


| 样本 | 峰类型 | 文件行数 |
| --- | --- | --- |
| BnCS-408 | .narrowPeak | 56410 |
| BnCS-409 | .narrowPeak | 56729 |
| BnCS-410 | .broadPeak | 53826 |
| BnCS-411 | .broadPeak | 54472 |
| BnCS-412 | .broadPeak | 33018 |
| BnCS-413 | .broadPeak | 32986 |
| BnCS-414 | .narrowPeak | 59222 |
| BnCS-415 | .narrowPeak | 59772 |
| BnCS-416 | .narrowPeak | 66831 |
| BnCS-417 | .narrowPeak | 68085 |
| BnCS-422 | .narrowPeak | 24809 |
| BnCS-423 | .narrowPeak | 24567 |
| BnCS-424 | .broadPeak | 18118 |
| BnCS-425 | .broadPeak | 18943 |
| BnCS-426 | .broadPeak | 14064 |
| BnCS-427 | .broadPeak | 14639 |
| BnCS-428 | .narrowPeak | 29903 |
| BnCS-429 | .narrowPeak | 30153 |
| BnCS-430 | .narrowPeak | 28282 |
| BnCS-431 | .narrowPeak | 27445 |

峰行数来自原始 peaks 目录，不代表扣除低覆盖区后的结果。

## 主要输出文件

- `001zhikong/BS/results_V1/04.QC/`
- `001zhikong/BS/results_V1/Logs/`
- `001zhikong/CHIP/.chip_run.2CyJK8TF/chip_parallel_43454055.out`
- `001zhikong/CHIP/peaks/`
- `001zhikong/CHIP/samples/`

## 下一步计划

重新核实主比对计数、峰内 reads 分母和 FRiP。

---

补记于 2026-12-18（北京时间），按 2026-12-12 日末截取任务状态。来源为 djob、上述脚本、运行日志和结果文件。文件修改时间仅用于定位产物，未据此推定提交时间。
