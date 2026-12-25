# 实验日志 2026-12-25

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-25（周五） |
| 项目 | 链特异性甲基化轨道与差异峰区域分布 |
| 今日目的 | 保留正负链的甲基化方向信息，便于在同一基因组坐标浏览信号，并以有效 A 区域为背景比较不同方向峰中心的功能区分布。 |
| 运行目录 | 相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根，../001.work 指同级项目。 |
| 运行概况 | 8 条可核对的调度记录。未关联作业号的步骤按文件证据记录。 |
| 最关键结果 | 生成 4 个样本 × 4 类背景的 16 条带符号 BigWig。有效 A 区域 354,173,490 bp，其中 TE 优先注释占 56.55%。 |


## 今日操作

1. 从正式 methratio 读取染色体、位置、链、背景及 mC、覆盖计数。修订转换脚本，去除误拼接在小数末位的 isMeth 标记。
2. 分别输出 CG、CHG、CHH、All.C 的六位小数 bedGraph，转换并抽查正、负和零值。
3. 按峰中心进行 TE 优先的区域归类，对照有效 A 背景，统计不同方向及排除区中心。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 文件修改时间 | SHA-256 前12位 |
| --- | --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/15_strand.sh` | 未记录 | 12-25 11:53:57 | 90527e84ec0b |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/16_signed.sh` | 未记录 | 12-25 11:55:03 | bbd7eeea80da |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/strand_bw/bt_fixed.py` | 未记录 | 12-25 11:53:57 | 89d82dc76134 |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/strand_bw/export.py` | 未记录 | 12-25 11:53:57 | 50045bf46a9f |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/strand_bw/submit_ready.sh` | 未记录 | 12-25 11:55:03 | d63eaaca7fff |
| `/share/home/cpliu25/ZS11_BRBAA/002DE_WGBS/90_Scripts/strand_bw/verify.py` | 未记录 | 12-25 11:55:03 | dc5a3d467f5b |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/09_Region_distribution/code/center.py` | 未记录 | 12-25 11:49:22 | 49d4f0a1aaf3 |
| `/share/home/cpliu25/ZS11_BRBAA/002DEpeak/09_Region_distribution/code/run.sh` | 未记录 | 12-25 11:00:56 | 08ad57e7b5a3 |

文件指纹按复核时的脚本计算，用于区分副本，不能代替运行时的 Git 提交号。

## 运行编号 / 状态

| 任务 | Job ID / 标识 | 开始 | 状态 | 结束 | 节点 | 日志 |
| --- | --- | --- | --- | --- | --- | --- |
| BnBS-100.15_strand | 43788574 | 11:54:00 | SUCCEEDED | 11:56:23 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-100.15_strand.out |
| BnBS-90.15_strand | 43788571 | 11:54:00 | SUCCEEDED | 12:07:18 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-90.15_strand.out |
| BnBS-91.15_strand | 43788572 | 11:54:00 | SUCCEEDED | 12:07:09 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-91.15_strand.out |
| BnBS-99.15_strand | 43788573 | 11:54:00 | SUCCEEDED | 11:57:24 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-99.15_strand.out |
| BnBS-100.signed | 43788593 | 11:57:38 | SUCCEEDED | 12:00:35 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-100.signed.out |
| BnBS-99.signed | 43788594 | 11:57:38 | SUCCEEDED | 12:00:48 | agent-ARM-10 | 002DE_WGBS/91_Logs/BnBS-99.signed.out |
| BnBS-90.signed | 43788880 | 12:07:45 | SUCCEEDED | 12:21:49 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-90.signed.out |
| BnBS-91.signed | 43788881 | 12:07:45 | SUCCEEDED | 12:21:43 | agent-ARM-35 | 002DE_WGBS/91_Logs/BnBS-91.signed.out |

## 环境信息

ARM UCSC bedGraphToBigWig v475，转换使用 bt_fixed.py。Python 小版本未从当次日志确认。

## 主要参数 / 改动

正链 mC/coverage，负链取相反数。保留零值，缺失处无信号。IGV 纵轴 −1 到 1。旧版轨道为 0–100 百分比，带符号轨道不能直接求跨链均值。

## 初步结果 / 异常

核验表中 sampled 项为抽查数量。背景按 bp 计，峰中心按条目计，比例用于描述分布，不直接代表显著富集。
文件 `002DE_WGBS/09_Summary/Strand_specific_BW_checks.tsv`（修改时间 12-25 12:22:55）

| sample | context | sites | sampled_positive | sampled_negative | sampled_zero | status |
| --- | --- | --- | --- | --- | --- | --- |
| BnBS-90 | CG | 34000965 | 1010 | 1047 | 971 | PASS |
| BnBS-90 | CHG | 35314399 | 678 | 764 | 1545 | PASS |
| BnBS-90 | CHH | 172856504 | 1389 | 1295 | 11781 | PASS |
| BnBS-90 | All.C | 242171868 | 3077 | 3106 | 14297 | PASS |
| BnBS-91 | CG | 34315322 | 915 | 913 | 1178 | PASS |
| BnBS-91 | CHG | 35603607 | 681 | 646 | 1644 | PASS |
| BnBS-91 | CHH | 173920831 | 1260 | 1215 | 12028 | PASS |
| BnBS-91 | All.C | 243839760 | 2856 | 2774 | 14850 | PASS |
| BnBS-99 | CG | 10043078 | 616 | 659 | 1371 | PASS |
| BnBS-99 | CHG | 11009564 | 444 | 460 | 2171 | PASS |
| BnBS-99 | CHH | 52638894 | 830 | 877 | 13052 | PASS |
| BnBS-99 | All.C | 73691536 | 1890 | 1996 | 16594 | PASS |
| BnBS-100 | CG | 7249956 | 582 | 566 | 1483 | PASS |
| BnBS-100 | CHG | 8042280 | 311 | 282 | 2369 | PASS |
| BnBS-100 | CHH | 39098405 | 677 | 570 | 13640 | PASS |
| BnBS-100 | All.C | 54390641 | 1570 | 1418 | 17492 | PASS |


文件 `002DEpeak/09_Region_distribution/05_Comparison/by_direction.tsv`（修改时间 12-25 11:53:04）

| mark | category | unit | total | TE | Promoter | Genebody | Intergenic | TE_pct | Promoter_pct | Genebody_pct | Intergenic_pct | centers_in_exclusion |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Eligible_A | Control | bp | 354173490 | 200301942 | 49787043 | 54229514 | 49854991 | 56.554753 | 14.057247 | 15.311568 | 14.076432 | NA |
| H3K4me1 | Gain_Up | Peak | 1052 | 185 | 233 | 414 | 220 | 17.585551 | 22.148289 | 39.353612 | 20.912548 | 2 |
| H3K4me1 | Loss_Down | Peak | 1857 | 321 | 359 | 958 | 219 | 17.285945 | 19.332256 | 51.588584 | 11.793215 | 10 |
| H3K4me1 | Stable | Peak | 30166 | 2330 | 3969 | 22261 | 1606 | 7.723928 | 13.157197 | 73.795001 | 5.323875 | 255 |
| H3K4me3 | Gain_Up | Peak | 1719 | 294 | 783 | 411 | 231 | 17.102967 | 45.549738 | 23.90925 | 13.438045 | 12 |
| H3K4me3 | Loss_Down | Peak | 2082 | 419 | 961 | 406 | 296 | 20.12488 | 46.157541 | 19.50048 | 14.217099 | 32 |
| H3K4me3 | Stable | Peak | 22293 | 1753 | 15597 | 4423 | 520 | 7.863455 | 69.963666 | 19.840309 | 2.332571 | 377 |
| H3K9ac | Gain_Up | Peak | 3514 | 475 | 783 | 1683 | 573 | 13.517359 | 22.282299 | 47.894138 | 16.306204 | 3 |
| H3K9ac | Loss_Down | Peak | 4666 | 658 | 2378 | 1032 | 598 | 14.102015 | 50.964423 | 22.117445 | 12.816117 | 54 |
| H3K9ac | Stable | Peak | 25910 | 2164 | 14859 | 7286 | 1601 | 8.351988 | 57.348514 | 28.120417 | 6.179081 | 208 |
| H3K9me2 | Gain_Up | Peak | 5635 | 3989 | 370 | 417 | 859 | 70.789707 | 6.566105 | 7.400177 | 15.244011 | 300 |
| H3K9me2 | Loss_Down | Peak | 9606 | 9184 | 69 | 65 | 288 | 95.606912 | 0.718301 | 0.67666 | 2.998126 | 120 |
| H3K9me2 | Stable | Peak | 11590 | 10704 | 155 | 128 | 603 | 92.355479 | 1.33736 | 1.1044 | 5.202761 | 344 |
| H3K27me3 | Gain_Up | Peak | 3529 | 752 | 995 | 626 | 1156 | 21.309153 | 28.194956 | 17.738736 | 32.757155 | 145 |
| H3K27me3 | Loss_Down | Peak | 3001 | 585 | 991 | 728 | 697 | 19.493502 | 33.022326 | 24.25858 | 23.225591 | 155 |
| H3K27me3 | Stable | Peak | 9387 | 1232 | 3337 | 2738 | 2080 | 13.124534 | 35.549164 | 29.167998 | 22.158304 | 333 |
| ATAC | Gain_Up | Peak | 4970 | 789 | 1913 | 508 | 1760 | 15.875252 | 38.490946 | 10.221328 | 35.412475 | 6 |
| ATAC | Loss_Down | Peak | 4352 | 653 | 1779 | 425 | 1495 | 15.004596 | 40.877757 | 9.765625 | 34.352022 | 2 |
| ATAC | Stable | Peak | 34827 | 3171 | 18555 | 3058 | 10043 | 9.105005 | 53.277629 | 8.780544 | 28.836822 | 21 |


文件 `002DEpeak/09_Region_distribution/05_Comparison/exclusion_audit.tsv`（修改时间 12-25 11:53:04）

| mark | category | original | excluded | retained |
| --- | --- | --- | --- | --- |
| H3K4me1 | Gain_Up | 1054 | 2 | 1052 |
| H3K4me1 | Loss_Down | 1867 | 10 | 1857 |
| H3K4me1 | Stable | 30421 | 255 | 30166 |
| H3K4me1 | Differential | 2921 | 12 | 2909 |
| H3K4me1 | All | 33342 | 267 | 33075 |
| H3K4me3 | Gain_Up | 1731 | 12 | 1719 |
| H3K4me3 | Loss_Down | 2114 | 32 | 2082 |
| H3K4me3 | Stable | 22670 | 377 | 22293 |
| H3K4me3 | Differential | 3845 | 44 | 3801 |
| H3K4me3 | All | 26515 | 421 | 26094 |
| H3K9ac | Gain_Up | 3517 | 3 | 3514 |
| H3K9ac | Loss_Down | 4720 | 54 | 4666 |
| H3K9ac | Stable | 26118 | 208 | 25910 |
| H3K9ac | Differential | 8237 | 57 | 8180 |
| H3K9ac | All | 34355 | 265 | 34090 |
| H3K9me2 | Gain_Up | 5935 | 300 | 5635 |
| H3K9me2 | Loss_Down | 9726 | 120 | 9606 |
| H3K9me2 | Stable | 11934 | 344 | 11590 |
| H3K9me2 | Differential | 15661 | 420 | 15241 |
| H3K9me2 | All | 27595 | 764 | 26831 |
| H3K27me3 | Gain_Up | 3674 | 145 | 3529 |
| H3K27me3 | Loss_Down | 3156 | 155 | 3001 |
| H3K27me3 | Stable | 9720 | 333 | 9387 |
| H3K27me3 | Differential | 6830 | 300 | 6530 |
| H3K27me3 | All | 16550 | 633 | 15917 |
| ATAC | Gain_Up | 4976 | 6 | 4970 |
| ATAC | Loss_Down | 4354 | 2 | 4352 |
| ATAC | Stable | 34848 | 21 | 34827 |
| ATAC | Differential | 9330 | 8 | 9322 |
| ATAC | All | 44178 | 29 | 44149 |

## 主要输出文件

- `002DE_WGBS/06_BigWig/Strand_specific`
- `002DEpeak/09_Region_distribution/02_TE_first/distribution.tsv`
- `002DEpeak/09_Region_distribution/05_Comparison/combined.tsv`

## 下一步计划

复核排除区中心的处理及分类分母，结合原始计数评估各区域甲基化差异。

---
补记于 2026-12-25 16:04（服务器北京时间）。依据为所列脚本、输出表及可查的调度日志。文件修改时间不代表提交时间。
