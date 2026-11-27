# 实验日志 2026-11-23

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-23（周一） |
| 项目 | Ding2 差异重拟合与重分类；无 spike-in CPM 及生物学重复均值轨道 |
| 今日目的 | 量化 independent filtering 对 per-copy 结果的影响，保留统一 Up/Down/Other 分类，并准备材料级 RRPM、CPM 和原始覆盖轨道。 |
| 运行目录 | `B=/share/home/cpliu25/001.work/BW`；`D=/share/home/cpliu25/001.work/Ding2`；`O=/share/home/cpliu25/001.work/Dingold`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 两轮分类、40 个模型重拟合、45 条 CPM 校验及 60 条均值轨道完成。均值轨道首次作业终止，重提成功。 |
| 最关键结果 | 40 个模型完成重拟合，14 个比较的 padj 有变化；45 条 CPM 轨道通过验证，20 个材料×测定分组共产出 60 条均值轨道。 |

## 今日操作

### 差异分析

1. **14:38–14:39** 从旧 per-copy 结果生成 32 个 ChIP、8 个 RNA 的 Up/Down/Other 分类。
2. **22:44–22:52** 运行 Ding2 的 40 个重拟合与重分类，记录 independent filtering 前后差异并校验输出。

### bigWig

1. **17:43–17:55** 补齐无 spike-in CPM 文件。
2. **20:28–21:13** 构建 20 个材料×测定组的重复均值轨道。首次作业终止后由 v2 脚本重提，完成逐 bin 验证。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `O/2/run/reclassify.py` | 不适用（非 Git） | 旧结果重分类 |
| `D/Ding2VSDing1/run/rerun.py` | 不适用（非 Git） | 逐比较开启 independent filtering 并拟合，比较表的 R_script 列列出每项脚本 |
| `D/2/run/reclassify.py` | 不适用（非 Git） | Ding2 重分类 |
| `B/logs/Nospike_CPM_completion_20261123_174330/complete.py` | 不适用（非 Git） | 补齐 CPM |
| `B/logs/Merged_average_20261123_202810/run_average.py` | 不适用（非 Git） | 均值轨道初次作业 |
| `B/logs/Merged_average_20261123_202810/run_average_v2.py` | 不适用（非 Git） | 均值轨道重提及逐 bin 校验 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 旧批重分类 | 43023749 | 14:38（提交文件） | 成功 | 14:39 | agent-ARM-10 | `O/2/run/dsub.out` |
| Ding2 重拟合与重分类 | 43035232 | 22:44（提交文件） | 成功 | 22:46（调度） | agent-ARM-35 | `D/Ding2VSDing1/run/dsub.out` |
| 补齐 CPM | 43027003 | 未记录 | 成功 | 17:55 | fat-agent-ARM-01 | `B/logs/Nospike_CPM_completion_20261123_174330/scheduler.log` |
| 均值轨道初次作业／重提 | 43029890／43029932 | 未记录 | 终止／成功 | 20:44／21:13 | fat-agent-ARM-01 | `B/logs/Merged_average_20261123_202810/scheduler.log`、`B/logs/Merged_average_20261123_202810/scheduler_v2.log` |

## 环境信息

- `R` 快照为 R 4.4.3、DESeq2 1.46.0。轨道脚本指向 `E`，快照为 deepTools 3.5.5、pyBigWig 0.3.22、NumPy 1.26.4、Python 3.11.16；v2 缓存证实 Python 3.11 系列。其余历史运行补丁版本及 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 差异分类 | 规则 | padj < 0.05 且 log2FC ≥1 为 Up，≤−1 为 Down，其余为 Other，含 padj NA；Ding2/2 不另设 RRPM 过滤 |
| 均值轨道 | 口径 | 10 bp；同组生物学重复等权平均；ChIP extendReads、RNA 不延伸；不做每拷贝校正；每种归一化版本 15 组 ChIP 与 5 组 RNA |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| Ding2 重拟合 | 比较数；有 padj 变化的比较数 | 40；14 | `D/Ding2VSDing1/independent_filtering_comparison.tsv` |
| CPM | 验证轨道数（沿用／新生成） | 45（28／17） | `B/logs/Nospike_CPM_completion_20261123_174330/SUCCESS.json` |
| 均值 bigWig | 输出数／分组数 | 60／20 | `B/logs/Merged_average_20261123_202810/SUCCESS.json` |

- Ding2 的多个子目录复用同一作业 43035232，统计时按一次提交计。旧批次和 Ding2 的两轮分类均留档。

### Ding2 比较清单、过滤变更与结果

- 输入清单 `O/2/source_manifest.tsv` 将 40 个比较映射到源结果并记录 SHA-256。重拟合脚本核验源全量结果、重定位 R 脚本和路径，并把 `independentFiltering` 从 FALSE 改为 TRUE。RNA 每组 3 个样本，ChIP 每组 2 个样本。对照检查沿用相同的原始 counts、spike-in 和每拷贝因子。逐比较 R 脚本完整定位见 `D/Ding2VSDing1/independent_filtering_comparison.tsv` 的 `R_script` 列。
- 32 个 ChIP 比较包含 K43、K273、K92 父峰和 K92QIE 切分四套区间，每套 A/C 各四个比较。结果中的 `K92_TE_split` 此处指 K92QIE 版（A 27,312、C 61,500），早期 306,771 个 TE 子峰属于另一批次。8 个 RNA 比较按 A/C 各四个执行。
- 14 个比较的 padj 有变化，其中 RNA 8 个、K92 父峰 4 个、K92QIE 2 个。下表的 Up/Down 来自 `D/2/classification_summary.tsv`，采用统计阈值、无 RRPM 阈值。11 月 25 日作图用的 Ding2/1 则保留原模型的 RRPM 筛选规则，数目应按对应批次读取。

| 亚基因组 | 测定／峰集 | 比较 | 输入特征 | Up | Down | Other | 新增 padj NA |
|---|---|---|---|---|---|---|---|
| A | K43 | AzAz_vs_ZS11 | 27,134 | 1,652 | 2,659 | 22,823 | 0 |
| A | K43 | AzC2_vs_AzAz | 27,134 | 1,012 | 6,086 | 20,036 | 0 |
| A | K43 | AzAzC2C2_vs_AzC2 | 27,134 | 5,799 | 1,816 | 19,519 | 0 |
| A | K43 | AzAzC2C2_vs_ZS11 | 27,134 | 1,702 | 3,623 | 21,809 | 0 |
| A | K273 | AzAz_vs_ZS11 | 16,425 | 3,277 | 2,938 | 10,210 | 0 |
| A | K273 | AzC2_vs_AzAz | 16,425 | 1,022 | 6,744 | 8,659 | 0 |
| A | K273 | AzAzC2C2_vs_AzC2 | 16,425 | 5,559 | 1,523 | 9,343 | 0 |
| A | K273 | AzAzC2C2_vs_ZS11 | 16,425 | 3,157 | 3,728 | 9,540 | 0 |
| A | K92_unsplit | AzAz_vs_ZS11 | 17,781 | 1,484 | 6,377 | 9,920 | 0 |
| A | K92_unsplit | AzC2_vs_AzAz | 17,781 | 815 | 5,669 | 11,297 | 964 |
| A | K92_unsplit | AzAzC2C2_vs_AzC2 | 17,781 | 6,045 | 1,451 | 10,285 | 641 |
| A | K92_unsplit | AzAzC2C2_vs_ZS11 | 17,781 | 2,280 | 6,762 | 8,739 | 0 |
| A | K92_TE_split | AzAz_vs_ZS11 | 27,312 | 1,820 | 7,848 | 17,644 | 0 |
| A | K92_TE_split | AzC2_vs_AzAz | 27,312 | 1,002 | 7,527 | 18,783 | 0 |
| A | K92_TE_split | AzAzC2C2_vs_AzC2 | 27,312 | 9,921 | 2,341 | 15,050 | 0 |
| A | K92_TE_split | AzAzC2C2_vs_ZS11 | 27,312 | 3,069 | 8,491 | 15,752 | 0 |
| A | RNA | AzAz_vs_ZS11 | 67,744 | 3,088 | 4,852 | 59,804 | 3,982 |
| A | RNA | AzC2_vs_AzAz | 67,744 | 3,424 | 1,932 | 62,388 | 3,921 |
| A | RNA | AzAzC2C2_vs_AzC2 | 67,744 | 1,189 | 3,410 | 63,145 | 4,491 |
| A | RNA | AzAzC2C2_vs_ZS11 | 67,744 | 2,640 | 5,339 | 59,765 | 3,920 |
| C | K43 | C2C2_vs_ZS11 | 34,653 | 4,504 | 4,526 | 25,623 | 0 |
| C | K43 | AzC2_vs_C2C2 | 34,653 | 1,115 | 18,316 | 15,222 | 0 |
| C | K43 | AzAzC2C2_vs_AzC2 | 34,653 | 6,757 | 1,526 | 26,370 | 0 |
| C | K43 | AzAzC2C2_vs_ZS11 | 34,653 | 3,775 | 5,752 | 25,126 | 0 |
| C | K273 | C2C2_vs_ZS11 | 24,112 | 7,069 | 4,599 | 12,444 | 0 |
| C | K273 | AzC2_vs_C2C2 | 24,112 | 1,029 | 10,753 | 12,330 | 0 |
| C | K273 | AzAzC2C2_vs_AzC2 | 24,112 | 6,967 | 1,568 | 15,577 | 0 |
| C | K273 | AzAzC2C2_vs_ZS11 | 24,112 | 6,286 | 5,695 | 12,131 | 0 |
| C | K92_unsplit | C2C2_vs_ZS11 | 35,715 | 976 | 21,194 | 13,545 | 0 |
| C | K92_unsplit | AzC2_vs_C2C2 | 35,715 | 1,411 | 5,275 | 29,029 | 647 |
| C | K92_unsplit | AzAzC2C2_vs_AzC2 | 35,715 | 7,275 | 2,768 | 25,672 | 1,970 |
| C | K92_unsplit | AzAzC2C2_vs_ZS11 | 35,715 | 1,441 | 20,030 | 14,244 | 0 |
| C | K92_TE_split | C2C2_vs_ZS11 | 61,500 | 1,265 | 33,543 | 26,692 | 0 |
| C | K92_TE_split | AzC2_vs_C2C2 | 61,500 | 2,125 | 9,068 | 50,307 | 2,304 |
| C | K92_TE_split | AzAzC2C2_vs_AzC2 | 61,500 | 15,728 | 4,268 | 41,504 | 821 |
| C | K92_TE_split | AzAzC2C2_vs_ZS11 | 61,500 | 1,904 | 30,744 | 28,852 | 0 |
| C | RNA | C2C2_vs_ZS11 | 73,589 | 8,919 | 4,807 | 59,863 | 4,914 |
| C | RNA | AzC2_vs_C2C2 | 73,589 | 2,138 | 3,957 | 67,494 | 5,572 |
| C | RNA | AzAzC2C2_vs_AzC2 | 73,589 | 1,412 | 2,916 | 69,261 | 6,241 |
| C | RNA | AzAzC2C2_vs_ZS11 | 73,589 | 4,453 | 6,428 | 62,708 | 6,488 |

### CPM 补齐及三种均值 bigWig 的复现参数

- CPM 逐样本输入与已有文件信息见 `B/logs/Nospike_CPM_completion_20261123_174330/manifest.json` 和 `existing_files.json`。按 BAM 染色体和长度校验 bigWig 头部与区间，28 条沿用、17 条新增。基础调用为 `bamCoverage -b BAM --normalizeUsing CPM --binSize 10 -p 4 -o OUT`，各测定是否延伸以实际脚本和清单为准。
- 均值 v2 从每个 BAM 提取 10 bp 原始覆盖，8 个并行任务、每个 BAM 4 线程；ChIP 延伸、RNA 保持原读段覆盖。对同一材料同一测定的各个样本逐 bin 分别缩放后等权平均。RRPM 缩放系数为 `1e6 × spike_factor / rice_last_reads`，CPM 系数为 `1e6 / BAM mapped reads`，None 为原始覆盖。ChIP 每组 2 个重复，RNA 每组 3 个重复。
- 每个版本 20 个分组，总计 60 条。每条轨道核对参考头、区间边界和结果值，v2 容差为 `abs(expected) × 2e−7 + 1e−8`。全量分组、输入和输出路径见 `B/logs/Merged_average_20261123_202810/merge_manifest.tsv`、`manifest.json` 及分组验证 JSON。首次作业退出码 10003，已确认被终止，具体原因未记载。

## 主要输出文件

- `D/1/`、`D/2/classification_summary.tsv`、`D/Ding2VSDing1/independent_filtering_comparison.tsv`。
- `B/Nospike/CPM/`、`B/Merged/RRPM/`、`B/Merged/CPM/`、`B/Merged/None/`。

## 下一步计划

1. 使用相同原始计数建立无 spike-in 的差异分析对照。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-23 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：分类规则、独立过滤比较表和轨道 SUCCESS.json，路径见上表。
