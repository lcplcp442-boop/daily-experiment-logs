# 实验日志 2026-12-11

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-11（周五） |
| 项目 | BS V1 修复与 ChIP 续跑 |
| 今日目的 | 定位 BnBS-100 流程中断的阶段，验证修复版 calmeth 能否保留有效中间结果并完成质控，再决定是否启动其余样本。 |
| 运行目录 | 下文相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根。按复核时位置列出，历史日志中的 002zhikong 对应现 001zhikong。 |
| 运行概况 | 10 条当日相关调度记录，另见文件及日志证据。 |
| 最关键结果 | BnBS-100 最终续跑成功，Lambda 转化率 99.6099%。另外 3 个 BS 样本启动，ChIP 新增 10 条覆盖轨道。 |


## 今日操作

1. 11:57 准备 V1 脚本和任务表。首跑在 02.Pipeline 中断，另做 initial_flagstat 检查。
2. 17:43 用 Lambda 数据验证 calmeth，记录 24,181 个位点，mC 为 2,357，all_C 为 1,319,735。该小规模测试独立于正式样本。
3. 依次检查 recovery 与 fixed 下的 FAILED.tsv，保留失败现场。17:56 改用 final_resume，从拆分 BAM 继续。
4. 18:25 完成 100 的转化率计算。依赖该任务的 90、91、99 进入 fresh 模式。
5. 并行跟踪 43454055，按样本核实新增 BigWig。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/prepare.sh` | 未记录 | 准备输入 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/config.sh` | 未记录 | 参数 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/run_qc_sample.sh` | 未记录 | 初始流程 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1/Scripts/02.Pipeline.sh` | 未记录 | 原始主流程 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/bs_calmeth_return_fix/validate.sh` | 未记录 | 验证 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/bs_calmeth_return_fix/recover_pipel.sh` | 未记录 | 恢复 |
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
| ChIP 并行 | 43454055 | 12/10 20:28:08 | 跨日运行 | 未结束 | agent-ARM-41 | djob |
| 100 首跑 | 43465848 | 12/11 11:57:40 | FAILED | 15:30:56 | agent-ARM-41 | djob |
| 100 flagstat | 43467916 | 12/11 17:29:16 | SUCCEEDED | 17:29:22 | agent-ARM-10 | djob |
| calmeth 验证 | 43468356 | 12/11 17:43:25 | SUCCEEDED | 17:43:30 | agent-ARM-03 | djob |
| 100 恢复 | 43468399 | 12/11 17:46:07 | FAILED | 17:52:27 | agent-ARM-10 | djob |
| 100 修复复测 | 43468574 | 12/11 17:54:36 | FAILED | 17:54:36 | agent-ARM-10 | djob |
| 100 续跑 | 43468592 | 12/11 17:56:38 | SUCCEEDED | 18:25:36 | agent-ARM-03 | djob |
| 90 新跑 | 43468594 | 12/11 18:25:39 | 跨日运行 | 未结束 | agent-ARM-10 | djob |
| 91 新跑 | 43468596 | 12/11 18:25:39 | 跨日运行 | 未结束 | agent-ARM-10 | djob |
| 99 新跑 | 43468598 | 12/11 18:25:39 | 跨日运行 | 未结束 | agent-ARM-03 | djob |

## 环境信息

沿用 12 月 9—10 日记录的 analy1 环境快照，Python 3.11.16、samtools 1.24、fastp 1.3.6、BWA 0.7.19、bedtools 2.31.1、MACS2 2.2.9.1、deepTools 3.5.5、pyBigWig 0.3.22。仅供环境追溯，未逐作业核实全部工具。BatMeth2 总包版本未记录。修复版 calmeth 位于 001zhikong/BS/bs_calmeth_return_fix/bin/calmeth，复核时 SHA-256 为 f9f2b3846dba9709a4dda885324bc303ae7a22baa1434609e7bad53baef20f77。

## 主要参数 / 改动

final_resume_jobs.tsv 中 100 使用 resume，另外三例均以 43468592 为前置任务。ChIP 沿用 24 CPU、192 GB、4 个并行进程。

## 初步结果 / 异常

100 的首跑、recovery、fixed 阶段返回值依次为 1、139、1。不能由退出码单独判定根因。下表中的细胞器数据与 Lambda 分开统计。
| BnBS编号 | 来源 | mC | 覆盖计数 | 未转化比例 | 转化比例 |
| --- | --- | --- | --- | --- | --- |
| 100 | Lambda | 1964 | 503512 | 0.0039006 | 0.996099 |
| 100 | chloroplast_Bna | 9586 | 1971944 | 0.00486119 | 0.995139 |
| 100 | mitochondrion_Bna | 62317 | 4322688 | 0.0144163 | 0.985584 |

ChIP 当日新增轨道
| 轨道 | 修改时间 |
| --- | --- |
| BnCS-429.bw | 00:07:25 |
| BnCS-417.bw | 01:07:32 |
| BnCS-416.bw | 01:08:20 |
| BnCS-423.bw | 02:32:02 |
| BnCS-430.bw | 03:23:05 |
| BnCS-431.bw | 05:16:25 |
| BnCS-411.bw | 08:23:51 |
| BnCS-413.bw | 10:49:22 |
| BnCS-410.bw | 18:57:31 |
| BnCS-412.bw | 21:09:33 |

## 主要输出文件

- `001zhikong/BS/results_V1/Logs/BnBS-100.final_resume/stages.tsv`
- `001zhikong/BS/results_V1/04.QC/BnBS-100/BnBS-100.conversion.tsv`
- `001zhikong/BS/results_V1/final_resume_jobs.tsv`
- `001zhikong/BS/bs_calmeth_return_fix/logs/validate.43468356.out`
- `001zhikong/CHIP/samples/`

## 下一步计划

检查余下三例的 QC_tables_complete 标记以及 ChIP 峰文件。

---

补记于 2026-12-18（北京时间），按 2026-12-11 日末截取任务状态。来源为 djob、上述脚本、运行日志和结果文件。文件修改时间仅用于定位产物，未据此推定提交时间。
