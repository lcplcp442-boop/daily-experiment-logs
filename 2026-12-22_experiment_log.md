# 实验日志 2026-12-22

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-22（周二） |
| 项目 | WGBS 甲基化差异分析与差异峰制图 |
| 今日目的 | 以共同可比的 A 染色体为范围，区分单胞嘧啶差异、滑动窗口差异和连续区域差异，筛选有多个同向位点支持的候选调控区域。同时比较染色质信号变化的峰数和覆盖长度。 |
| 运行目录 | 相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根，../001.work 指同级项目。 |
| 运行概况 | 55 条可核对的调度记录。未关联作业号的步骤按文件证据记录。 |
| 最关键结果 | AA 相对 AACC 共 6,823 个最终 DMR，其中升高 4,290 个、降低 2,533 个。组蛋白修饰与 ATAC 分类合计 182,535 个峰条目，不能视为独立基因座数。 |


## 今日操作

1. 对四份扣除 BED 后的 BAM 复核比对深度、重复率和 Lambda 转化率。BnBS-100 原 pipel 文件截断，转化率采用 repaired_pipel 的完整文件。
2. 重新调用 calmeth，检查正常退出、结束标记、非空输出及前 1000 个位点。转换为逐链原始计数，分 CG、CHG、CHH 和 All.C。
3. 按基因、TSS 上游 2 kb、顶层 TE 和基因间区汇总。100 kb 窗口步长 50 kb，甲基化率为总 mC 除以总覆盖，零覆盖记 NA。
4. 选择 A01–A10，核对各样本位点数。按背景过滤、标准化，取四样本共有统计单位。CG 合并双链，CHG、CHH 保留链。
5. 分别开展位点和 All.C 窗口检验。聚类使用合格共有窗口，PCA 剔除零方差后标准化。
6. 分升高与降低方向合并 DMC，筛选候选窗口并定界。用独立二分查找程序复核最终坐标。
7. 按峰数和碱基覆盖分别输出各修饰与开放区域分类图，分开报告检测条目和覆盖范围。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 文件修改时间 | SHA-256 前12位 |
| --- | --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/01_plot.sh` | 未记录 | 12-22 12:15:28 | 137cc5973950 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/01_qc.sh` | 未记录 | 12-22 12:11:28 | a934c11a3a38 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/02_calmeth.sh` | 未记录 | 12-22 12:10:34 | 2b2e2bc5b4f2 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/03_summary.py` | 未记录 | 12-22 12:14:57 | a59444f620e0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/04_check.py` | 未记录 | 12-22 12:21:16 | 6fcecbf091db |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/05_convert.cpp` | 未记录 | 12-22 17:29:58 | efafe28ea29d |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/05_convert.sh` | 未记录 | 12-22 17:29:59 | cd33691f207a |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/06_regions.py` | 未记录 | 12-22 17:30:43 | b4adfb7c711c |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/06_regions.sh` | 未记录 | 12-22 17:30:44 | 0384027699d7 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/07_stats.py` | 未记录 | 12-22 17:31:48 | 21624534b536 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/07_stats.sh` | 未记录 | 12-22 17:31:48 | 2d8f28490cac |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/08_summary.py` | 未记录 | 12-22 17:32:30 | 43baf59014a6 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/09_verify.sh` | 未记录 | 12-22 17:35:03 | b74bcdb845f8 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/10_Aonly.sh` | 未记录 | 12-22 21:58:53 | 62c84baa174d |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/10_install.sh` | 未记录 | 12-22 21:59:11 | a5d016431d08 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/11_compare.R` | 未记录 | 12-22 22:08:44 | 5338be771028 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/11_pre.R` | 未记录 | 12-22 22:03:12 | 103274175a43 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/11_run.sh` | 未记录 | 12-22 22:03:12 | 66282fcbff69 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/11_validate.sh` | 未记录 | 12-22 22:06:28 | 94f334b7d85d |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/12_diff.R` | 未记录 | 12-22 22:06:10 | 75c2a3a51f9f |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/13_qc.R` | 未记录 | 12-22 22:12:00 | 032cdfbedcf0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/14_finish.sh` | 未记录 | 12-22 22:53:27 | 3359d4239e52 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/14_summary.py` | 未记录 | 12-22 22:18:28 | ccfd480b40ee |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/env.sh` | 未记录 | 12-22 12:10:34 | 055774306d3b |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase2_submit.sh` | 未记录 | 12-22 17:29:59 | 44f78304e7cc |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase3_submit.sh` | 未记录 | 12-22 22:05:23 | f7eecf0071a0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase4/DMR.py` | 未记录 | 12-22 22:57:10 | cb4b58a5baeb |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase4/check.py` | 未记录 | 12-22 22:59:11 | 379d9ebe3b3e |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase4/final_dmr.sh` | 未记录 | 12-22 22:57:10 | a91a4f87a826 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase4/prepare_dmc.sh` | 未记录 | 12-22 22:57:10 | bcf95eac754a |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/phase4/run.sh` | 未记录 | 12-22 22:57:25 | 67577d1438f8 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/report.R` | 未记录 | 12-21 21:57:06 | d7804e0a73f2 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/run.sh` | 未记录 | 12-21 21:57:06 | 90b5dd31fe3d |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/06_Report/code/verify.py` | 未记录 | 12-21 21:59:39 | 19bc2264a2a4 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/07_Plots/code/check.py` | 未记录 | 12-22 10:26:53 | af4987167ad0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/07_Plots/code/main.R` | 未记录 | 12-22 10:26:53 | eac9f09ac7a5 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/07_Plots/code/native.R` | 未记录 | 12-22 10:25:11 | 4b160f7689ae |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/07_Plots/code/run.sh` | 未记录 | 12-22 10:25:11 | 31b1f7b630b2 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/07_Plots/code/submit.sh` | 未记录 | 12-22 10:25:11 | 95bf3ca99df0 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/08_Figure/Peak/code/figure.py` | 未记录 | 12-22 10:34:22 | be9e7f2ae484 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/08_Figure/bp/code/figure.py` | 未记录 | 12-22 10:35:03 | acec23410bad |

文件指纹按复核时的脚本计算，用于区分副本，不能代替运行时的 Git 提交号。

## 运行编号 / 状态

| 任务 | Job ID / 标识 | 开始 | 状态 | 结束 | 节点 | 日志 |
| --- | --- | --- | --- | --- | --- | --- |
| nativeH3K27me3 | 43722949 | 10:25:15 | SUCCEEDED | 10:25:49 | agent-ARM-11 | 002DEpeak/07_Plots/logs/nativeH3K27me3.out |
| nativeH3K4me3 | 43722946 | 10:25:15 | SUCCEEDED | 10:25:37 | agent-ARM-10 | 002DEpeak/07_Plots/logs/nativeH3K4me3.out |
| nativeH3K4me1 | 43722945 | 10:25:15 | SUCCEEDED | 10:25:38 | agent-ARM-10 | 002DEpeak/07_Plots/logs/nativeH3K4me1.out |
| nativeATAC | 43722944 | 10:25:15 | SUCCEEDED | 10:25:39 | agent-ARM-10 | 002DEpeak/07_Plots/logs/nativeATAC.out |
| nativeH3K9me2 | 43722948 | 10:25:15 | SUCCEEDED | 10:25:38 | agent-ARM-10 | 002DEpeak/07_Plots/logs/nativeH3K9me2.out |
| nativeH3K9ac | 43722947 | 10:25:15 | SUCCEEDED | 10:25:38 | agent-ARM-10 | 002DEpeak/07_Plots/logs/nativeH3K9ac.out |
| mainH3K27me3 | 43722959 | 10:25:59 | SUCCEEDED | 10:26:03 | agent-ARM-04 | 002DEpeak/07_Plots/logs/mainH3K27me3.out |
| mainH3K9me2 | 43722958 | 10:25:59 | SUCCEEDED | 10:26:02 | agent-ARM-10 | 002DEpeak/07_Plots/logs/mainH3K9me2.out |
| mainH3K9ac | 43722957 | 10:25:59 | SUCCEEDED | 10:26:03 | agent-ARM-10 | 002DEpeak/07_Plots/logs/mainH3K9ac.out |
| mainH3K4me3 | 43722956 | 10:25:59 | SUCCEEDED | 10:26:02 | agent-ARM-10 | 002DEpeak/07_Plots/logs/mainH3K4me3.out |
| mainH3K4me1 | 43722955 | 10:25:59 | SUCCEEDED | 10:26:03 | agent-ARM-10 | 002DEpeak/07_Plots/logs/mainH3K4me1.out |
| mainATAC | 43722954 | 10:25:59 | SUCCEEDED | 10:26:04 | agent-ARM-10 | 002DEpeak/07_Plots/logs/mainATAC.out |
| BnBS-100.cal | 43723228 | 12:10:38 | SUCCEEDED | 12:13:57 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-100.cal.out |
| BnBS-91.cal | 43723226 | 12:10:38 | SUCCEEDED | 12:22:53 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-91.cal.out |
| BnBS-90.cal | 43723225 | 12:10:38 | SUCCEEDED | 12:22:32 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-90.cal.out |
| BnBS-99.cal | 43723227 | 12:10:38 | SUCCEEDED | 12:15:34 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-99.cal.out |
| BnBS-90.qc | 43723229 | 12:11:31 | SUCCEEDED | 12:17:22 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-90.qc.out |
| BnBS-100.qc | 43723232 | 12:11:32 | SUCCEEDED | 12:12:35 | agent-ARM-11 | 002DE_WGBS/91_Logs/BnBS-100.qc.out |
| BnBS-91.qc | 43723230 | 12:11:32 | SUCCEEDED | 12:17:35 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-91.qc.out |
| BnBS-99.qc | 43723231 | 12:11:32 | SUCCEEDED | 12:13:29 | agent-ARM-11 | 002DE_WGBS/91_Logs/BnBS-99.qc.out |
| BnBS-100.plot | 43723236 | 12:14:11 | SUCCEEDED | 12:15:55 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-100.plot.out |
| BnBS-99.plot | 43723237 | 12:14:11 | SUCCEEDED | 12:15:53 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-99.plot.out |
| BnBS-90.plot | 43723241 | 12:15:31 | SUCCEEDED | 12:21:43 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-90.plot.out |
| BnBS-91.plot | 43723242 | 12:15:31 | SUCCEEDED | 12:22:05 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-91.plot.out |
| BnBS-100.05_convert | 43736281 | 17:30:02 | SUCCEEDED | 17:31:52 | agent-ARM-27 | 002DE_WGBS/91_Logs/BnBS-100.05_convert.out |
| BnBS-90.05_convert | 43736278 | 17:30:02 | SUCCEEDED | 17:37:58 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-90.05_convert.out |
| BnBS-91.05_convert | 43736279 | 17:30:02 | SUCCEEDED | 17:37:17 | agent-ARM-39 | 002DE_WGBS/91_Logs/BnBS-91.05_convert.out |
| BnBS-99.05_convert | 43736280 | 17:30:02 | SUCCEEDED | 17:32:09 | agent-ARM-15 | 002DE_WGBS/91_Logs/BnBS-99.05_convert.out |
| regions | 43736493 | 17:30:53 | SUCCEEDED | 17:31:10 | agent-ARM-31 | 002DE_WGBS/91_Logs/regions.out |
| BnBS-90.07_stats | 43736744 | 17:31:51 | SUCCEEDED | 17:48:12 | agent-ARM-31 | 002DE_WGBS/91_Logs/BnBS-90.07_stats.out |
| BnBS-91.07_stats | 43736745 | 17:31:51 | SUCCEEDED | 17:47:35 | agent-ARM-31 | 002DE_WGBS/91_Logs/BnBS-91.07_stats.out |
| BnBS-100.07_stats | 43736747 | 17:31:52 | SUCCEEDED | 17:34:29 | agent-ARM-07 | 002DE_WGBS/91_Logs/BnBS-100.07_stats.out |
| BnBS-99.07_stats | 43736746 | 17:31:52 | SUCCEEDED | 17:35:22 | agent-ARM-07 | 002DE_WGBS/91_Logs/BnBS-99.07_stats.out |
| BnBS-90.09_verify | 43737219 | 17:35:06 | SUCCEEDED | 17:42:49 | agent-ARM-39 | 002DE_WGBS/91_Logs/BnBS-90.09_verify.out |
| BnBS-91.09_verify | 43737220 | 17:35:06 | SUCCEEDED | 17:38:13 | agent-ARM-15 | 002DE_WGBS/91_Logs/BnBS-91.09_verify.out |
| BnBS-99.09_verify | 43737221 | 17:35:06 | SUCCEEDED | 17:35:15 | agent-ARM-15 | 002DE_WGBS/91_Logs/BnBS-99.09_verify.out |
| BnBS-100.09_verify | 43737222 | 17:35:07 | SUCCEEDED | 17:35:25 | agent-ARM-26 | 002DE_WGBS/91_Logs/BnBS-100.09_verify.out |
| BnBS-100.10_Aonly | 43743606 | 21:58:57 | SUCCEEDED | 22:00:41 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-100.10_Aonly.out |
| BnBS-90.10_Aonly | 43743602 | 21:58:57 | SUCCEEDED | 22:01:31 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-90.10_Aonly.out |
| BnBS-91.10_Aonly | 43743603 | 21:58:57 | SUCCEEDED | 22:01:28 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-91.10_Aonly.out |
| BnBS-99.10_Aonly | 43743605 | 21:58:57 | SUCCEEDED | 22:01:08 | agent-ARM-04 | 002DE_WGBS/91_Logs/BnBS-99.10_Aonly.out |
| CG.11_pre | 43743765 | 22:05:26 | SUCCEEDED | 22:08:54 | agent-ARM-11 | 002DE_WGBS/91_Logs/CG.11_pre.out |
| All.C.11_pre | 43743768 | 22:05:27 | SUCCEEDED | 22:48:32 | agent-ARM-01 | 002DE_WGBS/91_Logs/All.C.11_pre.out |
| CHH.11_pre | 43743767 | 22:05:27 | SUCCEEDED | 22:12:02 | agent-ARM-09 | 002DE_WGBS/91_Logs/CHH.11_pre.out |
| CHG.11_pre | 43743766 | 22:05:27 | SUCCEEDED | 22:07:33 | agent-ARM-39 | 002DE_WGBS/91_Logs/CHG.11_pre.out |
| test | 43743938 | 22:06:32 | SUCCEEDED | 22:08:01 | agent-ARM-15 | 002DE_WGBS/91_Logs/test.out |
| CHG.12_diff | 43744401 | 22:08:59 | SUCCEEDED | 22:14:08 | agent-ARM-09 | 002DE_WGBS/91_Logs/CHG.12_diff.out |
| CG.12_diff | 43744400 | 22:08:59 | SUCCEEDED | 22:12:14 | agent-ARM-09 | 002DE_WGBS/91_Logs/CG.12_diff.out |
| CHH.12_diff | 43745655 | 22:13:13 | SUCCEEDED | 22:26:16 | agent-ARM-09 | 002DE_WGBS/91_Logs/CHH.12_diff.out |
| All.C.12_diff | 43750424 | 22:48:58 | SUCCEEDED | 22:53:08 | agent-ARM-33 | 002DE_WGBS/91_Logs/All.C.12_diff.out |
| 13_qc | 43752132 | 22:53:19 | SUCCEEDED | 22:54:33 | agent-ARM-26 | 002DE_WGBS/91_Logs/13_qc.out |
| 14_finish | 43752134 | 22:53:31 | SUCCEEDED | 22:54:40 | agent-ARM-10 | 002DE_WGBS/91_Logs/14_finish.out |
| phase4 | 43752166 | 22:57:29 | SUCCEEDED | 22:58:17 | agent-ARM-27 | 002DE_WGBS/91_Logs/phase4.out |
| phase4_check | 43752194 | 22:58:22 | FAILED | 22:58:26 | agent-ARM-35 | 002DE_WGBS/91_Logs/phase4_check.out |
| phase4_check2 | 43752205 | 22:59:14 | SUCCEEDED | 22:59:19 | agent-ARM-35 | 002DE_WGBS/91_Logs/phase4_check2.out |

## 环境信息

WGBS v1.4，samtools/htslib 1.24，gnuplot 5.4.9，methylKit 1.32.0，intervaltree 3.1.0。calmeth 为修复版，版本指纹见 00_Config/software_versions/phase1.txt。峰分析环境见 21 日。

## 主要参数 / 改动

本轮 calmeth 使用 -Q 20 -n 0.06 -c 4 -nC 1 -R 200 -s 50000，最高覆盖默认 500，不传 -r。90/91 描述统计含 A+C，99/100 仅 A。差异分析仅 A。

位点过滤 mincov=4、lo.count=4、hi.perc=99.9，中位数标准化。calculateDiffMeth 使用 MN、F 检验及包内卡方分支，按背景对全部 P 做 BH。q<0.05，CG 绝对差值>20 个百分点，CHG、CHH>10 个百分点。

All.C 按 200 bp 窗口、50 bp 步长，q<0.05 且 AA/AACC≥2 或≤0.5，计算比值时精确零替换为 0.0001。窗口至少两个不同同向位点，以首末位点定界，端点差≤100 bp 合并，再合并重叠区，最终至少六个不同支持坐标。

## 初步结果 / 异常

A03:22711490 的 CG 差值文本为 −20，原始 RDS 为 −20.000000000000007，保留原判定。该位点未进入最终支持列表。43752205 复核通过。不同方向区域允许重叠，窗口 q 和 FC 不直接赋给 DMR。
文件 `002DE_WGBS/09_Summary/01_WGBS_QC_summary.tsv`（修改时间 12-22 12:17:39）

| sample | raw | clean | mapped | mapping_pct | nuclear | mt | cp | lambda | picard_dup_pct | before_BED | after_BED | primary | supplementary | read_depth_X | cigar_depth_X | Lambda_conversion_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BnBS-90 | 240006404 | 233817488 | 233767579 | 99.97865472 | 223310191 | 1605048 | 8604441 | 247899 | 10.0382 | 133746250 | 122235079 | 122137026 | 98053 | 17.282997 | 17.183215 | 99.65517 |
| BnBS-91 | 255169612 | 247673906 | 247642037 | 99.98713268 | 235823635 | 1502889 | 10141755 | 173758 | 10.2459 | 139163354 | 127055654 | 126900881 | 154773 | 17.957107 | 17.867593 | 99.77856 |
| BnBS-99 | 121917234 | 121100484 | 121083858 | 99.98627091 | 97167357 | 716620 | 8023691 | 47450 | 6.1338 | 46467270 | 42843227 | 42661047 | 182180 | 13.930730 | 13.778850 | 99.68112 |
| BnBS-100 | 57667934 | 57155142 | 57148256 | 99.98795209 | 45909048 | 351883 | 3604596 | 20438 | 6.1313 | 22181879 | 20458221 | 20367508 | 90713 | 6.603728 | 6.511664 | 99.60994 |


文件 `002DE_WGBS/09_Summary/03_Subgenome_summary.tsv`（修改时间 12-22 17:50:12）

| sample | region | context | sites | mC | coverage | ML_pct |
| --- | --- | --- | --- | --- | --- | --- |
| BnBS-90 | A | CG | 10763394 | 44983798 | 128788788 | 34.92834951 |
| BnBS-90 | A | CHG | 11944871 | 19068428 | 145020679 | 13.14876480 |
| BnBS-90 | A | CHH | 57363022 | 20640583 | 726926079 | 2.83943355 |
| BnBS-90 | A | All.C | 80071287 | 84692809 | 1000735546 | 8.46305593 |
| BnBS-90 | C | CG | 23237571 | 136571519 | 248337086 | 54.99441151 |
| BnBS-90 | C | CHG | 23369528 | 51929174 | 258918668 | 20.05617223 |
| BnBS-90 | C | CHH | 115493482 | 57900368 | 1336082327 | 4.33359284 |
| BnBS-90 | C | All.C | 162100581 | 246401061 | 1843338081 | 13.36711174 |
| BnBS-91 | A | CG | 10906036 | 48302382 | 136952754 | 35.26937618 |
| BnBS-91 | A | CHG | 12092672 | 20326603 | 154218800 | 13.18036647 |
| BnBS-91 | A | CHH | 57904573 | 21308457 | 768307410 | 2.77342854 |
| BnBS-91 | A | All.C | 80903281 | 89937442 | 1059478964 | 8.48883697 |
| BnBS-91 | C | CG | 23409286 | 141746219 | 257947588 | 54.95155822 |
| BnBS-91 | C | CHG | 23510935 | 53611031 | 268732755 | 19.94957072 |
| BnBS-91 | C | CHH | 116016258 | 59301480 | 1382200413 | 4.29036770 |
| BnBS-91 | C | All.C | 162936479 | 254658730 | 1908880756 | 13.34073536 |
| BnBS-99 | A | CG | 10043078 | 47791015 | 128944997 | 37.06310141 |
| BnBS-99 | A | CHG | 11009564 | 14757567 | 144380109 | 10.22132973 |
| BnBS-99 | A | CHH | 52638894 | 17900805 | 697492175 | 2.56645245 |
| BnBS-99 | A | All.C | 73691536 | 80449387 | 970817281 | 8.28676916 |
| BnBS-100 | A | CG | 7249956 | 19726560 | 55189404 | 35.74338291 |
| BnBS-100 | A | CHG | 8042280 | 6178091 | 62174474 | 9.93670007 |
| BnBS-100 | A | CHH | 39098405 | 7876372 | 304255107 | 2.58873946 |
| BnBS-100 | A | All.C | 54390641 | 33781023 | 421618985 | 8.01221582 |


文件 `002DE_WGBS/09_Summary/06_Site_filter_summary.tsv`（修改时间 12-22 22:54:40）

| sample | context | input | q999 | filtered | median | factor |
| --- | --- | --- | --- | --- | --- | --- |
| BnBS-90 | CG | 10763394 | 35 | 10749888 | 11 | 1.09090909090909 |
| BnBS-91 | CG | 10906036 | 38 | 10893715 | 12 | 1 |
| BnBS-99 | CG | 10043078 | 83 | 10032992 | 12 | 1 |
| BnBS-100 | CG | 7249956 | 44 | 7242613 | 7 | 1.71428571428571 |
| BnBS-90 | CHG | 11944871 | 35 | 11928915 | 11 | 1.09090909090909 |
| BnBS-91 | CHG | 12092672 | 38 | 12078070 | 12 | 1 |
| BnBS-99 | CHG | 11009564 | 91 | 10998269 | 12 | 1 |
| BnBS-100 | CHG | 8042280 | 49 | 8034186 | 7 | 1.71428571428571 |
| BnBS-90 | CHH | 57363022 | 36 | 57288703 | 12 | 1 |
| BnBS-91 | CHH | 57904573 | 39 | 57837338 | 12 | 1 |
| BnBS-99 | CHH | 52638894 | 83 | 52584851 | 12 | 1 |
| BnBS-100 | CHH | 39098405 | 45 | 39058243 | 7 | 1.71428571428571 |
| BnBS-90 | All.C | 80071287 | 36 | 79974991 | 12 | 1 |
| BnBS-91 | All.C | 80903281 | 39 | 80815529 | 12 | 1 |
| BnBS-99 | All.C | 73691536 | 85 | 73617468 | 12 | 1 |
| BnBS-100 | All.C | 54390641 | 45 | 54333511 | 7 | 1.71428571428571 |


文件 `002DE_WGBS/09_Summary/07_DMC_summary.tsv`（修改时间 12-22 22:54:40）

| context | tested | hyper | hypo | total | percent |
| --- | --- | --- | --- | --- | --- |
| CG | 4507554 | 135322 | 118168 | 253490 | 5.6236708423238 |
| CHG | 7136868 | 45228 | 117649 | 162877 | 2.28219157198928 |
| CHH | 35237520 | 34829 | 32137 | 66966 | 0.190041750951826 |


文件 `002DE_WGBS/09_Summary/08_Candidate_window_summary.tsv`（修改时间 12-22 22:54:38）

| context | tested | hyper | hypo | total | percent |
| --- | --- | --- | --- | --- | --- |
| All.C | 4692450 | 145567 | 144315 | 289882 | 6.17762576053021 |


文件 `002DE_WGBS/09_Summary/09_DMR_summary.tsv`（修改时间 12-22 22:59:19）

| direction | DMC_unique | candidates | windows_ge2 | merged | final_DMR | support_DMC | median_bp | min_bp | max_bp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hyper | 215379 | 145567 | 46231 | 18772 | 4290 | 51251 | 240.0 | 11 | 2064 |
| hypo | 267954 | 144315 | 29401 | 12955 | 2533 | 31600 | 228 | 16 | 2199 |


文件 `002DEpeak/06_Report/statistics/summary.tsv`（修改时间 12-21 21:59:41）

| mark | method | total | gain | loss | stable | M1 | M2 | only_M1 | only_M2 | FDR_changed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H3K4me1 | DESeq2 | 33342 | 970 | 1727 | 30645 | 2697 | 1825 | 872 | 0 | 1055 |
| H3K4me1 | edgeR | 33342 | 1054 | 1867 | 30421 | 2921 | 2079 | 842 | 0 | 1261 |
| H3K4me3 | DESeq2 | 26515 | 1593 | 1989 | 22933 | 3582 | 2689 | 893 | 0 | 1744 |
| H3K4me3 | edgeR | 26515 | 1731 | 2114 | 22670 | 3845 | 2980 | 865 | 0 | 1394 |
| H3K9ac | DESeq2 | 34355 | 2741 | 3976 | 27638 | 6717 | 3262 | 3455 | 0 | 2699 |
| H3K9ac | edgeR | 34355 | 3517 | 4720 | 26118 | 8237 | 4072 | 4165 | 0 | 3316 |
| H3K9me2 | DESeq2 | 27595 | 5563 | 9276 | 12756 | 14839 | 11353 | 3486 | 0 | 8729 |
| H3K9me2 | edgeR | 27595 | 5935 | 9726 | 11934 | 15661 | 12424 | 3237 | 0 | 12424 |
| H3K27me3 | DESeq2 | 16550 | 3531 | 2980 | 10039 | 6511 | 5104 | 1407 | 0 | 3805 |
| H3K27me3 | edgeR | 16550 | 3674 | 3156 | 9720 | 6830 | 5746 | 1084 | 0 | 5512 |
| ATAC | DESeq2 | 44178 | 2949 | 3112 | 38117 | 6061 | 2428 | 3633 | 0 | 2361 |
| ATAC | edgeR | 44178 | 4976 | 4354 | 34848 | 9330 | 3725 | 5605 | 0 | 3539 |


文件 `002DEpeak/08_Figure/Peak/results/summary.tsv`（修改时间 12-22 10:34:34）

| assay | unit | total | Stable | Loss/Down | Gain/Up | Mixed | Stable_pct | Loss/Down_pct | Gain/Up_pct | Mixed_pct | covered_bp | eligible_bp | coverage_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H3K4me1 | peaks | 33342 | 30421 | 1867 | 1054 | 0 | 91.23928 | 5.59954 | 3.16118 | 0.0 | 45937563 | 354173490 | 12.97036 |
| H3K4me3 | peaks | 26515 | 22670 | 2114 | 1731 | 0 | 85.49877 | 7.97285 | 6.52838 | 0.0 | 22580344 | 354173490 | 6.3755 |
| H3K9ac | peaks | 34355 | 26118 | 4720 | 3517 | 0 | 76.02387 | 13.7389 | 10.23723 | 0.0 | 27885228 | 354173490 | 7.87332 |
| H3K9me2 | peaks | 27595 | 11934 | 9726 | 5935 | 0 | 43.24697 | 35.24552 | 21.50752 | 0.0 | 62726031 | 354173490 | 17.71054 |
| H3K27me3 | peaks | 16550 | 9720 | 3156 | 3674 | 0 | 58.73112 | 19.06949 | 22.1994 | 0.0 | 40159851 | 354173490 | 11.33903 |
| ATAC | peaks | 44178 | 34848 | 4354 | 4976 | 0 | 78.88089 | 9.85558 | 11.26352 | 0.0 | 14781091 | 354173490 | 4.1734 |
| Histone marks | peaks | 138357 | 100863 | 21583 | 15911 | 0 | 72.90054 | 15.5995 | 11.49996 | 0.0 | 159214208 | 354173490 | 44.95373 |
| Histone marks + ATAC | peaks | 182535 | 135711 | 25937 | 20887 | 0 | 74.34793 | 14.20933 | 11.44274 | 0.0 | 169644582 | 354173490 | 47.89872 |


文件 `002DEpeak/08_Figure/bp/results/summary.tsv`（修改时间 12-22 10:35:10）

| assay | unit | total | Stable | Loss/Down | Gain/Up | Mixed | Stable_pct | Loss/Down_pct | Gain/Up_pct | Mixed_pct | covered_bp | eligible_bp | coverage_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H3K4me1 | bp | 45937563 | 43307371 | 1848479 | 781713 | 0 | 94.27442 | 4.02389 | 1.70169 | 0.0 | 45937563 | 354173490 | 12.97036 |
| H3K4me3 | bp | 22580344 | 20177696 | 1400396 | 1002252 | 0 | 89.35956 | 6.20184 | 4.4386 | 0.0 | 22580344 | 354173490 | 6.3755 |
| H3K9ac | bp | 27885228 | 22263947 | 3319465 | 2301816 | 0 | 79.84137 | 11.90403 | 8.25461 | 0.0 | 27885228 | 354173490 | 7.87332 |
| H3K9me2 | bp | 62726031 | 33832205 | 17788790 | 11105036 | 0 | 53.93647 | 28.3595 | 17.70403 | 0.0 | 62726031 | 354173490 | 17.71054 |
| H3K27me3 | bp | 40159851 | 30161615 | 5134471 | 4863765 | 0 | 75.1039 | 12.78508 | 12.11101 | 0.0 | 40159851 | 354173490 | 11.33903 |
| ATAC | bp | 14781091 | 12087456 | 1252796 | 1440839 | 0 | 81.77648 | 8.47567 | 9.74785 | 0.0 | 14781091 | 354173490 | 4.1734 |
| Histone marks | bp | 159214208 | 113007142 | 26998722 | 18215388 | 992956 | 70.97805 | 16.95748 | 11.44081 | 0.62366 | 159214208 | 354173490 | 44.95373 |
| Histone marks + ATAC | bp | 169644582 | 121062886 | 27996421 | 19443134 | 1142141 | 71.36266 | 16.50299 | 11.4611 | 0.67326 | 169644582 | 354173490 | 47.89872 |

## 主要输出文件

- `002DE_WGBS/08_Differential/AA_vs_AACC/04_Final_DMR`
- `002DE_WGBS/91_Logs/phase4_boundary.txt`
- `002DE_WGBS/09_Summary`
- `002DEpeak/08_Figure`

## 下一步计划

核对坐标体系，区分 BED 左闭右开与结果表 1-based 闭区间，准备功能区域注释。

---
补记于 2026-12-25 16:04（服务器北京时间）。依据为所列脚本、输出表及可查的调度日志。文件修改时间不代表提交时间。
