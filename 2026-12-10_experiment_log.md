# 实验日志 2026-12-10

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-12-10（周四） |
| 项目 | ATAC 跨夜收尾；BS 亚硫酸氢盐测序甲基化与 Lambda 转化率；ChIP 进度 |
| 今日目的 | 核对 ATAC 四个样本的开放峰与质控，验证补测 BS 输入，完成四个 BS 样本的核甲基化与 Lambda 转化评估，同时记录尚在运行的 ChIP。 |
| 运行目录 | `P=/share/home/cpliu25`；`Q=/share/home/cpliu25/ZS11_BRBAA/002zhikong`；`C=/share/home/cpliu25/ZS11_BRBAA/002zhikong/CHIP`；`T=/share/home/cpliu25/ZS11_BRBAA/002zhikong/ATAC`；`B=/share/home/cpliu25/ZS11_BRBAA/002zhikong/BS`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 作业和样本阶段见下表。 |
| 最关键结果 | ATAC 4/4 样本完成，FRiP 为 62.39%–73.42%。BS 从保留的 BAM 恢复，4/4 样本完成，Lambda 转化率 99.6099%–99.7786%。ChIP 原任务已终止，并行重提 43453926 在运行，6/24 样本已发布 QC。 |

## 今日操作

1. **00:05–02:40:36**，ATAC 完成 BSAS-181 和 BSAS-182，提交汇总 `ATAC_QC.tsv`，四个样本均有峰与 BigWig。
2. **10:28:47–10:45:09**，检查 BnBS-90-J、91-J 补测。两批共 220,298,997 个双端记录，配对 ID 不一致或未配对数均为 0。
3. **11:20–11:27**，Lambda 诊断首次出现 calmeth abort（134），转换 SAM 的探测退出 1。调试探测 43444101 成功，测试数据得 24,181 个位点、2,357 mC／1,319,735 all_C，转化 99.821404%。该诊断值来自探测样本，四个正式值见下表。
4. **11:24:14 起**，四个 BS 样本启动。原 calmeth 在核甲基化阶段均退出 134，保留之前生成的 BAM。BnBS-100 的首次恢复又退出 1；随后用 `calmeth_lambda` 和修订恢复脚本处理四个样本。**18:33:38–18:33:47**，汇总作业计算正式 Lambda 值并发布四样本 QC。
5. ChIP 今天新增 BnCS-435、414、415 的 QC。观察到 BnCS-428 在 `.staging/`，未见正式峰文件或总 FRiP 报告。
6. **20:23:37** 并行重提 43453926 启动，先等待输出目录锁。**20:24:14** 原作业 43432584 结束，调度日志记录人为终止（退出码 10003，djob 标为 FAILED）。20:26 并行重提仍在运行。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `T/.atac_run.2dZWFUuG/ZS11_ATAC_pipeline.sh` | 未记录 | ATAC 样本处理、MACS2、FRiP 与写出 QC |
| `Q/.bs_integrity.DNfJGNTe/check_bs_fastq_integrity.py` | 未记录 | 已留存的 BS 校验入口；新到批次以独立日志为证 |
| `B/.lambda_check.22DnZolw/check.sh` | 未记录 | 首次 Lambda 探测 |
| `B/.lambda_sam_check.pgac9k2O/check.sh` | 未记录 | SAM 路线探测 |
| `B/.lambda_debug.VlyVwNlh/check.sh` | 未记录 | 调试编译与探测 |
| `B/results/code/ZS11_BS_pipeline.sh` | 未记录 | 四样本原始任务 |
| `B/results/code/ZS11_BS_resume.sh` | 未记录 | 复用 BAM，恢复核甲基化 |
| `B/results/code/ZS11_BS_finalize.sh` | 未记录 | 各样本 Lambda 计算与汇总 |
| `B/results/code/ZS11_BS_collect.py` | 未记录 | 汇总计数及转化率 |
| `C/.chip_run.2CyJK8TF/ZS11_ChIP_pipeline.sh` | 未记录 | 跨日 ChIP 样本处理 |
| `C/.chip_run.2CyJK8TF/submit_chip_parallel.sh` | 未记录 | 并行重提入口 |
| `C/.chip_run.2CyJK8TF/ZS11_ChIP_pipeline.parallel.sh` | 未记录 | 核验已发布样本及可复用暂存 BAM，续跑剩余处理 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 开始／记录时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| ATAC 四样本 | 43432654 | 12 月 9 日 16:03:39 | 成功 | 02:40:36 | agent-ARM-03 | `T/.atac_run.2dZWFUuG/atac_43432654.out` |
| BS 补测完整性 | 43443230 | 10:28:47 | 成功 | 10:45:09 | agent-ARM-35 | `Q/.bs_integrity.dn7ekgRK/validate_43443230.out` |
| Lambda 探测 | 43444083／43444100／43444101 | 11:20–11:27 内 | 失败 134／失败 1／成功 | 11:21／11:25／11:27 | agent-ARM-35 | `B/.lambda_check.22DnZolw/`、`B/.lambda_sam_check.pgac9k2O/`、`B/.lambda_debug.VlyVwNlh/` |
| BS 原任务 90／91／99／100 | 43444095／43444096／43444097／43444098 | 11:24:14 | 核 calmeth 阶段均失败（134） | 17:47:04／18:02:22／15:58:38／13:45:24 | ARM-36／27／27／38 | `B/results/logs/` 各样本 stderr |
| BnBS-100 首次恢复 | 43450307 | 15:47:41 | 失败（1） | 15:47:41 | agent-ARM-11 | `B/results/logs/BnBS-100_resume_43450307.err` |
| BS 恢复 90／91／99／100 | 43450308／43450309／43450310／43450319 | 17:47:06／18:02:24／15:58:39／15:49:47 | 成功 | 18:17:47／18:33:36／16:08:51／15:55:20 | ARM-03／03／35／35 | `B/results/logs/` 的各 resume 日志 |
| 正式 Lambda 与总表 | 43450320 | 18:33:38 | 成功 | 18:33:47 | agent-ARM-04 | `B/results/logs/finalize_43450320.out` |
| ChIP 原任务 | 43432584 | 12 月 9 日 15:42:36 | 人为终止，退出码 10003 | 20:24:14 | agent-ARM-03 | `C/.chip_run.2CyJK8TF/chip_43432584.err`、djob |
| ChIP 并行重提 | 43453926 | 20:23:37 | 运行中，日志显示等待输出目录锁 | 未完成 | agent-ARM-41 | `C/.chip_run.2CyJK8TF/chip_parallel_43453926.out`、djob |

## 环境信息

- ATAC 与 ChIP 软件见 12 月 9 日。BS 取 `G/001hebing/ZS11.Lambda.fa` 作为核/细胞器及 Lambda 参考。BatMeth2 路径为 `P/tools/BatMeth2-master/scripts/`；实际 bwame 日志显示 **0.7.17-r1198-dirty**，BatMeth2 总包和 calmeth 独立发行版本未留档。恢复用本地 `B/results/code/calmeth_lambda`。
- BS 脚本所用 `E` 环境快照为 fastp 1.3.6、samtools 1.24、Python 3.11.16；Picard 使用 `P/tools/picard.jar`，BS 作业未单独采集 JAR 版本。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| ATAC | MACS2 与 FRiP | `macs2 callpeak -f BAMPE -q 0.01`。read 与峰至少重叠其长度 20% 时计入峰内，FRiP 分母为 `Last reads`。覆盖为延伸后的 10 bp CPM。 |
| BS | 输入及核输出 | BnBS-90、91、99 各合并原始加 J 补测，100 仅原始。ZS11 按 A+C，ZS11AA 按 A；去重并筛 MAPQ20 的 BAM 用于 Last reads 和覆盖。核 calmeth 的输入为保存的 `gene.sort.bam`，参数 `-n 2 -r -R 200 -as 1`。 |
| BS | Lambda | 从保留的 Lambda 比对计算转化率，转化率为 100×(1−Lambda mC／all_C)。单样本的转换计数和核甲基化各上下文汇总见正式 TSV。 |
| ChIP 并行重提 | 资源与续跑约束 | 24 CPU、192 GB。先验证已发布 BAM、BAI、BigWig 和 QC；若暂存 BAM 及配套统计完整则从该阶段续跑。用输出目录锁避免同时写入。 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| ATAC | 样本数与 FRiP 范围 | 4／4；62.3917%–73.4157% | `T/ATAC_QC.tsv` |
| BS | 成功样本与 Lambda 转化率范围 | 4／4；99.60993978%–99.77855718% | `B/results/BS_QC_summary.tsv` |
| ChIP | 发布样本 QC／清单样本 | 6／24；BnCS-428 暂存 | `C/samples/`、`C/.staging/` |

### ATAC 各样本终版指标

| 样本 | 材料 | 清洁 read ends | Last reads | MACS2 peaks | 峰内 reads | FRiP |
|---|---|---:|---:|---:|---:|---:|
| BXAS-25 | ZS11 | 125,465,344 | 10,391,038 | 73,501 | 6,483,149 | 62.3917% |
| BXAS-26 | ZS11 | 144,842,594 | 11,893,322 | 79,534 | 7,604,428 | 63.9386% |
| BSAS-181 | ZS11AA5 | 108,760,796 | 7,108,909 | 42,908 | 5,219,057 | 73.4157% |
| BSAS-182 | ZS11AA5 | 111,559,788 | 7,356,248 | 38,338 | 5,183,785 | 70.4678% |

### BS 正式输出和转换率

| 样本 | 材料 | Clean read ends | Last reads | 核覆盖 | Lambda mC／all_C | 转化率 |
|---|---|---:|---:|---:|---:|---:|
| BnBS-90 | ZS11 | 233,817,488 | 133,746,256 | 18.8073× | 11,746／3,406,346 | 99.65517% |
| BnBS-91 | ZS11 | 247,673,906 | 139,163,769 | 19.5766× | 6,267／2,830,076 | 99.77856% |
| BnBS-99 | ZS11AA | 121,100,484 | 46,467,204 | 14.8927× | 3,567／1,118,607 | 99.68112% |
| BnBS-100 | ZS11AA | 57,155,142 | 22,181,487 | 7.0361× | 1,964／503,512 | 99.60994% |

核 calmeth 错误痕迹检查使用 `basic_string::_M_construct null not valid`，恢复脚本使用同一暂存 BAM 和本地替代二进制重算。BnBS-100 首次恢复日志只有退出状态，具体原因未记录。失败时的不完整甲基化表保存在各样本的恢复目录。

### ChIP 截止时状态和计数异常

已发布的样本为 BnCS-420、421、434、435、414、415。原始 QC 的四个 INPUT `mapped / clean` 为 104.7936%、116.2028%、109.5891%、110.1468%。脚本从 flagstat 第一条 mapped 行取分子，统计范围含非 primary 记录，分母是 fastp 的 clean read ends。这组比例需要按一致的 primary read-end 口径重新核对。峰目录在最后一次检查时没有正式峰产物。

## 主要输出文件

- `T/ATAC_QC.tsv` 和 `T/samples/` 四个样本产物；`B/results/BS_QC_summary.tsv`、`B/results/samples/` 的四份核甲基化、MAPQ20 BAM 及 `lambda/summary.tsv`；`C/samples/` 的六份 ChIP 阶段 QC。

## 下一步计划

1. 核对 ChIP 后续样本、MACS2 峰和 FRiP，并对 INPUT 的 mapped 计数改用一致分母复核。

---

生成/补记：2026-12-10 20:26（北京时间）。状态截至 2026-12-10 20:26（北京时间）。时间来自调度记录或文件时间，按正文所注明的证据解读。
来源：各调度状态及运行日志、`T/ATAC_QC.tsv`、`B/results/BS_QC_summary.tsv`、`C/samples/` 的样本级 QC。

## 晚间补记（20:26 后至 23:59，北京时间）

**实验目的**：检查原 ChIP-seq 作业终止后输出目录锁的占用情况，避免多个任务同时写入同一目录。复用已有的 MAPQ30 BAM，恢复 ZS11 和 ZS11AA 样本的并行处理，为后续峰识别与富集质量评价准备覆盖度轨道。

**最关键结果**：第二次续跑 43454055 成功取得目录锁并启动 4 个并行工作进程。BnCS-428 从已完成的 MAPQ30 BAM 恢复。当晚新增 4 个样本的 BigWig 轨道，整批任务截至当日结束仍在运行。前文 20:26 的状态保留为阶段记录。

### 运行编号与操作经过

| 任务 | Job ID | 开始时间 | 当日状态 | 结束时间 | 节点 | 验证依据 |
| --- | --- | --- | --- | --- | --- | --- |
| 检查旧节点目录锁 | 43453997 | 20:26:31 | 成功 | 20:26:32 | agent-ARM-03 | lock_check_43453997.out，锁 inode 为 6755426819958048 |
| 检查旧节点文件描述符 | 43454030 | 20:27:20 | 成功 | 20:27:21 | agent-ARM-03 | fds_43454030.out |
| 检查续跑节点文件描述符 | 43454031 | 20:27:20 | 成功 | 20:27:21 | agent-ARM-41 | fds_43454031.out |
| 首次并行续跑 | 43453926 | 20:23:37 | FAILED，用户终止，退出码 10003 | 20:28:03 | agent-ARM-41 | chip_parallel_43453926.out 仅见等待锁信息 |
| 再次并行续跑 | 43454055 | 20:28:08 | 当晚运行中 | 跨日 | agent-ARM-41 | chip_parallel_43454055.out 先记录等待锁，随后取得锁并启动 4 个进程 |

### 脚本、版本和参数

运行时脚本与上述日志目录为 D=/share/home/cpliu25/ZS11_BRBAA/002zhikong/CHIP/.chip_run.2CyJK8TF 。复核时对应目录为 /share/home/cpliu25/ZS11_BRBAA/001zhikong/CHIP/.chip_run.2CyJK8TF 。

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| D/diagnose_old_lock.sh | 未记录 | 核查目录锁 |
| D/inspect_lock_fds.sh | 未记录 | 排查两节点打开的文件描述符 |
| D/submit_chip_parallel_retry.sh | 未记录 | 申请 24 CPU、192 GB 内存，内存上限 196608 MB |
| D/ZS11_ChIP_pipeline.parallel.sh | 未记录 | 由 /bin/bash 调用，复用已完成的中间文件并并行处理样本 |

软件版本参见前文环境信息。诊断及重提脚本没有单独记录 Bash 版本，未推定版本变化。

### 主要输出与阶段性判断

以下时间为样本目录中文件的最后修改时间，精确到秒。运行时样本根目录为 /share/home/cpliu25/ZS11_BRBAA/002zhikong/CHIP/samples/ 。

| 时间 | 相对路径 | 结果 |
| --- | --- | --- |
| 20:52:58 | BnCS-428/BnCS-428.bw | 从已有 BAM 恢复后生成覆盖度轨道 |
| 22:27:28 | BnCS-409/BnCS-409.bw | ZS11 覆盖度轨道 |
| 22:31:13 | BnCS-408/BnCS-408.bw | ZS11 覆盖度轨道 |
| 23:32:44 | BnCS-422/BnCS-422.bw | ZS11AA 覆盖度轨道 |

23:42:00 和 23:42:02 分别出现 BnCS-416、BnCS-417 的 flagstat.txt 文件。BnCS-429 的去重复 MAPQ30 BAM 于 23:48:11 写出，23:48:43 出现索引，23:49:08 有 bamCoverage 日志更新。仅据这些文件不能判定全部样本质控通过，也不能计算整批 FRiP。

下一步核对 24 个样本的 BAM、索引、覆盖度轨道和质控表是否齐全，复核 INPUT 比对率分母，再汇总峰识别和 FRiP 结果。

补记依据为 djob 调度记录、上述任务输出及样本文件时间。统计截止于 2026-12-10 当日结束。
