# 实验日志 2026-11-06

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-06（周五） |
| 项目 | ChIP 新旧流程比较与 shared-A 区间原始计数；RNA BAM 索引及区域排除审计 |
| 今日目的 | 定位 K92 新旧 mapstats 差异，生成 12 组共享 A 区间 raw-count 矩阵，并为 15 个 RNA BAM 建索引 |
| 运行目录 | R1=`/share/home/cpliu25/001.work`；R2=`/share/home/cpliu25/GPT`；RNA=`R1` 的 `RNA_*.Brassica.exclA.bam` |
| 运行概况 | 截至 12:04：shared 重计数作业 `40887710` 成功；15 个 RNA BAI 全部生成；K92 旧 mapstats 的重复 ID 回填错误已定位 |

## 今日操作

### ChIP 新旧流程比较

1. **10:03–10:07** 对比 `R1/Ding/CHIP` 与 `R1/Ding/CHIP_doc`：当时分别约 335 MB/140 GB，含 159/218 个文件；20 个 broadPeak、20 个 gappedPeak、10 个 narrowPeak、10 个 summit 和 3 个 merged BED 逐字节一致。
2. **10:10–10:12** 对比两版 K92-TE 的 5 个 80,075 行 mapstats。染色体、坐标、peak ID 和前 5 列一致，差异只在最后两个样本 count 列。
3. **10:12** 对实际 BAM 抽查后确认 `CHIP_doc` 新值正确；旧 `CHIP/K92_TE_split/mapstats` 对同一原 peak 的多个片段错误回填了某一重复片段计数，例如 `K92_peak_248` 三个片段被错误写成相同的 `483/333`。
4. **10:12** 统计旧版受影响行：AzAz 977（1.22%，分母 80,075）、C2C2 2,631（3.29%）、AzC2 3,593（4.49%）、AzAzC2C2 3,600（4.50%）、ZS11 3,664（4.58%）。

### Shared-A 原始计数

1. **10:40–10:44** 读取各修饰的 shared-A BED 和样本配置，记录 AC 组拷贝数及后续归一化乘数；当前任务只做原始整数 count，不应用剂量乘数。
2. **10:44–10:45** 提交作业 `40887710`，使用 8 个 worker、512 行/chunk，对 K43/K273/K92 的 4 个含 A 组分别做双重复 multicov。
3. **10:45–10:50** 12 个 group 计数任务完成，共调用 984 次 `bedtools multicov`；生成 12 个 pairwise raw-count 矩阵。
4. **10:50** 作业成功，`all_group_counting_tasks_passed=true`、`all_12_matrices_passed=true`，所有输入 BAM/索引大小和 mtime 未改变。

### RNA BAM 索引与排除审计

1. **11:18–11:20** 确认 15 个 `RNA_BnRS-507–521.Brassica.exclA.bam` 均为坐标排序且原先没有 BAI；使用 samtools 建立 15/15 索引，全部通过 quickcheck，并在 A01 区域读取测试成功。
2. **11:21–11:23** 统计 BnRS-515 区域排除 BAM：58,471,064 reads、29,235,532 fragments；featureCounts 分配 26,712,732 fragments，分配率 91.37%。
3. **11:30–11:33** 核对区域排除代码：先取任一端与 `004.bed/step08_A_only.exclude.bed` 重叠的 read name，再用 `samtools view -N ^exclude_names` 删除该名字的全部 records，因此是整对 fragment 删除。

### 实验日志补记

1. **12:01–12:04** 核对 11-03 之后的会话、作业和产物，更新 11-03 日志的 Git 提交记录，新增 11-04、11-05、11-06 日志。
2. **12:04** 4 篇日志均通过文件名、固定章节、基本信息、表格、路径、软件版本和页脚检查。

## 代码版本（逐脚本）

相关目录不是 Git 工作树；脚本为未提交状态。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `R1/ChIP_shared_recount_20261106_104424/scripts/run_shared_multicov_server.py` | 未提交 | shared-A 分块 multicov、矩阵合并和完整性验证；2026-11-06 |
| `R1/ChIP_shared_recount_20261106_104424/scripts/actual_multicov_commands.sh` | 未提交 | 984 条实际 multicov 命令留档；2026-11-06 |
| `R1/exclude_final_bams.sh` | 未提交/历史文件 | 区域排除核心逻辑；本日只审计，未修改 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| Shared-A ChIP 原始计数 | 40887710 | 2026-11-06 10:44 前 | 成功 | 2026-11-06 10:50 | agent-ARM-15 | `R1/ChIP_shared_recount_20261106_104424/logs/batch.stdout.log` |
| RNA BAI 建立 | 本地逐样本 | 2026-11-06 11:18–11:20 | 成功 | 2026-11-06 11:20 | 登录节点 | 15/15 `.bai`；15/15 quickcheck；A01 读取测试 |
| RNA 区域排除审计 | 本地只读 | 2026-11-06 11:30–11:33 | 完成 | 2026-11-06 11:33 | 登录节点 | `R1/exclude_final_bams.sh`、`R1/rna_exclA_40748908.out` |
| 11-03 至 11-06 日志补记 | 本地文档操作 | 2026-11-06 12:01 | 成功 | 2026-11-06 12:04 | 登录节点 | 4/4 模板检查通过 |

## 环境信息

- Shared 重计数：bedtools 2.31.1、samtools 1.24、Python 3.14.7；dsub 版本未记录。
- RNA 索引与审计：samtools 1.24。
- Shared 作业申请 8 CPU、32 GB，运行约 343 秒，峰值内存 109 MB。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| Shared-A 区间 | K43 / K273 / K92 | 27,045 / 16,372 / 82,249 个区间 |
| Shared-A 分组 | 范围 | 每种修饰的 ZS11、AzAz、AzC2、AzAzC2C2 四组，每组 2 个重复 |
| 计数 | 方法 | 每 chunk 512 行，`bedtools multicov`，8 workers |
| 剂量 | 当前状态 | raw count multiplier 固定为 1；AC×2 仅记录给后续 normalized signal/DESeq2，未修改整数 count |
| RNA 索引 | 命令 | `samtools index -@ 4 RNA_BnRS-xxx.Brassica.exclA.bam` |
| 区域排除 | 规则 | 任一端命中 BED 即按 read name 删除整对 reads |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---:|---|
| Shared K43 | 区间 | 27,045 | `R1/ChIP_shared_recount_20261106_104424/counts/K43/` |
| Shared K273 | 区间 | 16,372 | `R1/ChIP_shared_recount_20261106_104424/counts/K273/` |
| Shared K92 | 区间 | 82,249 | `R1/ChIP_shared_recount_20261106_104424/counts/K92/` |
| Shared 计数任务 | 成功 / 总数 | 12 / 12 | `counting_summary.tsv` |
| Shared 矩阵 | 成功 / 总数 | 12 / 12 | `matrix_summary.tsv` |
| Shared 调用 | multicov 次数 | 984 | `run_status.json` |
| RNA 索引 | BAI / quickcheck | 15 / 15 | `RNA_*.bam.bai`；samtools quickcheck |
| BnRS-515 | reads / fragments | 58,471,064 / 29,235,532 | `RNA_BnRS-515.Brassica.exclA.bam` |
| BnRS-515 | featureCounts 分配片段 / 率 | 26,712,732 / 91.37%（分母 29,235,532） | featureCounts 输出 |
| 11-03 至 11-06 日志 | 模板检查 | 4/4 通过 | `ROOT/2026-11-03_experiment_log.md` 至 `ROOT/2026-11-06_experiment_log.md` |

- 解释：K43/K273 新旧 peak 与 mapstats 一致；K92-TE 的旧差异来自同一原 peak 被切分后多个片段共享重复 ID，旧版按 ID 回填导致计数复制。
- 异常：旧 `R1/Ding/CHIP/K92_TE_split/K92.TE_split.raw_counts.tsv` 继承了错误计数，不应直接用于 TE 片段级分析；应使用按坐标重算结果。
- 异常：Shared-A 只输出原始 count，尚未执行 RRPM、size factor 或 DESeq2；不能把 `complete_raw_counts_only_waiting_approval_for_DESeq2` 写成差异分析完成。
- 异常：10:03 比较时 `R1/Ding/CHIP_doc` 仍存在；补记时该目录已不存在，保留的证据为 `R2/001_Ding_doc/logs/` 和本次比较会话记录。

## 主要输出文件

- `R1/ChIP_shared_recount_20261106_104424/counts/`：12 份 shared-A 分组原始 mapstats。
- `R1/ChIP_shared_recount_20261106_104424/matrices/`：12 个 pairwise 4 样本 raw-count 矩阵。
- `R1/ChIP_shared_recount_20261106_104424/counting_summary.tsv`：12 个计数任务、区间数、总计数和 SHA-256。
- `R1/ChIP_shared_recount_20261106_104424/matrix_summary.tsv`：12 个 pairwise 矩阵及 SHA-256。
- `R1/ChIP_shared_recount_20261106_104424/run_status.json`：执行资源、完成状态、BAM 不变性和软件版本。
- `R1/RNA_BnRS-507…521.Brassica.exclA.bam.bai`：15 个 RNA BAM 索引。
- `ROOT/2026-11-03_experiment_log.md`：更新本轮 Git 提交记录。
- `ROOT/2026-11-04_experiment_log.md`：无实验操作日日志。
- `ROOT/2026-11-05_experiment_log.md`：CHIP_doc、K92-TE 和服务器权限日志。
- `ROOT/2026-11-06_experiment_log.md`：本日 ChIP shared-A、RNA BAI 和日志补记。

## 下一步计划

1. 对 shared-A raw counts 和注明的 AC 拷贝数乘数做归一化设计，再运行 DESeq2；完成标准是 12 个比较的完整统计表。
2. 用按坐标重算的 K92-TE mapstats 替换旧错误版本，并保留差异审计表。
3. 对 15 个 RNA BAI 做最终 quickcheck 并记录索引版本。

---

生成/补记：2026-11-06 12:04；状态截至：2026-11-06 12:04。
来源：`R1/ChIP_shared_recount_20261106_104424/`、`R1/Ding/CHIP*`、RNA BAM/BAI、featureCounts 输出、Codex 会话记录。

## 2026-11-06 午后补记

### 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-06（周五） |
| 项目 | RNA BAM 重建及 A 区域逐比对排除（午后补记） |
| 今日目的 | 完成 15 个 RNA 样本的重比对及统计，启动 75 个 BAM 的逐比对排除。 |
| 运行目录 | `M=/share/home/cpliu25/001.work/rebuild_metadata_20261106_220104`；`Q=/share/home/cpliu25/002.analy-zhikong/RNA`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | RNA 主作业与统计完成，75 个 BAM 的排除作业跨夜运行。 |

### 今日操作

1. **15:16–15:17** 两次 RNA 重比对尝试分别因命令退出码 126 失败、被终止。
2. **20:14** 15 个 RNA 样本重比对完成。
3. **21:01** RNA 统计作业结束。
4. **22:01–22:09** 逐比对排除通过方法小测试和 75 个输入预检后开始执行，准备按组汇总。

### 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `Q/rna_bam_only.sh` | 不适用（非 Git） | 重建 RNA 比对、物种 BAM 及索引 |
| `Q/rna_bam/statistics_20261106_210012/collect_rna_stats.py` | 不适用（非 Git） | RNA 样本统计 |
| `Q/rna_bam/statistics_20261106_210012/submit.sh` | 不适用（非 Git） | 统计提交入口 |
| `M/submit.sh` | 不适用（非 Git） | 排除提交入口 |
| `M/rebuild_read_exclusion.py` | 不适用（非 Git） | 逐比对排除，现存版本文件日期为 11-07 |
| `M/submit_ordered_summary.sh` | 不适用（非 Git） | 按组汇总提交入口 |

### 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA 重比对尝试 | 40891729／40891730 | 未记录 | 失败／已终止 | 15:16／15:17 | agent-ARM-18 | `Q/rna_bam/rna_bam_reanalysis_40891729.out`、`Q/rna_bam/rna_bam_reanalysis_40891730.out` |
| RNA 重比对 | 40891904 | 未记录 | 成功 | 20:14 | agent-ARM-30 | `Q/rna_bam_reanalysis_40891904.out` |
| RNA 统计 | 40894396 | 未记录 | 成功 | 21:01 | agent-ARM-27 | `Q/rna_bam/statistics_20261106_210012/job_40894396.out` |
| 逐比对排除 | 40894440 | 未记录，22:01 已启动 | 运行中（当日） | 未完成 | agent-ARM-43 | `M/job_40894440.out` |

### 环境信息

- samtools 1.24、bedtools 2.31.1（`M/method.json`）。HISAT2 2.2.3 与 Python 3.11.16 是脚本所指 `E` 环境在补记时的版本。Bash、dsub 的运行时版本未记录。

### 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA 重比对 | 参考与过滤 | `G/001hebing/ZS11.ZH11.fasta`；HISAT2 双端比对，物种 BAM 保留 MAPQ ≥30 且带正确配对标记的记录，保留重复；16 CPU、96 GB |
| 逐比对排除 | BED 与规则 | `M/step08_A_only.exclude.bed`，137,121 个 0-based 半开区间；按实际比对块判断重叠，保留另一端未重叠的记录 |

### 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA 重比对 | 完成样本数／提交样本数 | 15／15 | `Q/rna_bam_reanalysis_40891904.out` |
| 逐比对排除 | 预检通过输入 BAM | 75 | `M/job_40894440.out` |

- 逐比对排除与午间日志所审计的历史整对删除采用不同的计数单位。两次早期 RNA 作业的状态分别保留在各自调度日志中。

### 主要输出文件

- `Q/rna_bam_reanalysis/bam/`，RNA BAM 与索引。
- `Q/rna_bam/statistics_20261106_210012/rna_stats.json`，RNA 统计。
- `M/manifest.tsv`、`M/method.json`，75 个输入与方法。

### 下一步计划

1. 等跨夜作业完成后核对各组汇总与计数口径。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-06 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`Q/rna_bam_reanalysis_40891904.out`、`M/method.json`、`M/job_40894440.out`。
后续补记（2026-11-07）：2026-11-07 的完成及重新统计见同日实验日志。
