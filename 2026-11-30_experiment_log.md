# 实验日志 2026-11-30

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-30（周一） |
| 项目 | A 亚基因组四标记 ChromHMM 初版 |
| 今日目的 | 先在 A01 验证配对片段、ChIP 输入对照和二值化阈值，再用 A01–A10 拟合并比较 4、6、8 状态，建立四材料可比较的染色质状态图。 |
| 运行目录 | `H=/share/home/cpliu25/001.worktu/chromhmm_A_4marks`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 7 项作业或操作，编号与核验状态见下表。 |
| 最关键结果 | A01 pilot 选用默认 ChIP 二值化阈值。全 A 三个模型均完成，初版报告选 8 状态，四材料共同有效轨迹覆盖 340,456,600 bp。 |

## 今日操作

1. **21:44–21:46** 在 A01 从既有 exclA BAM 核对及提取配对完整的片段。每个材料包含 4 个信号测定与 INPUT，各 2 个重复，共 40 个文库。
2. **21:46–21:51** 比较 ChIP 默认阈值和 `-f 2`，同时生成 pooled 与逐重复二值矩阵。在 A01 试跑 6 状态，记录阳性窗口和重复交集、并集及 Jaccard，选默认阈值。
3. **21:46 提交，22:15 完成** 对 A01–A10 提取并二值化。全 A 4、6、8 状态拟合与重复解码在 22:15–22:16 完成。各模型用合并后的材料矩阵训练，以同一模型解码各重复。
4. **22:17** 初版报告完成，生成四材料共同有效窗口的状态覆盖、相邻转换与轨迹。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `H/scripts/chromhmm_prep.py` | 未记录 | 读取样本/参考、完整片段提取、INPUT 合并、二值矩阵与 pilot QC |
| `H/scripts/run_chromhmm.sh` | 未记录 | pilot、全 A 二值化、训练、逐重复解码的入口 |
| `H/scripts/chromhmm_report.py` | 未记录 | 模型选择与坐标、覆盖、转换、轨迹报告 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| A01 片段提取 | 43287151 | 21:44 | 成功 | 21:46 | agent-ARM-11 | `H/logs/pilot_extract.out` |
| A01 pilot | 43287174 | 21:46 | 成功 | 21:51 | agent-ARM-11 | `H/logs/pilot.out` |
| 全 A 片段及二值化 | 43287176 | 21:46 | 成功 | 22:15 | agent-ARM-41 | `H/logs/full_prep.out` |
| 4 状态 | 43287178 | 21:47 | 成功 | 22:15 | agent-ARM-41 | `H/logs/model_4.out` |
| 6 状态 | 43287179 | 21:47 | 成功 | 22:16 | agent-ARM-28 | `H/logs/model_6.out` |
| 8 状态 | 43287180 | 21:47 | 成功 | 22:16 | agent-ARM-28 | `H/logs/model_8.out` |
| 初版报告 | 43287242 | 21:52 | 成功 | 22:17 | agent-ARM-35 | `H/logs/report.out` |

## 环境信息

- 对留档 JAR 执行 `Version` 核实 ChromHMM **1.28**，JAR 路径 `H/software/ChromHMM/ChromHMM.jar`，归档校验见 `H/software/SHA256SUMS`。
- 脚本指定 `E/bin/python` 和 `E/bin/samtools`。补记时为 Python 3.11.16、pysam 0.24.0、NumPy 1.26.4、samtools 1.24；登录节点 Java 为 Bisheng OpenJDK 1.8.0_372。历史计算节点 Java、dsub 版本未单独保存。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 输入 | 参考与范围 | `G/001hebing/ZS11.ZH11.fasta.fai`，A01–A10；注释 `G/ZS11RS3_annotation.gff3`；样本 BAM 与现存 QC 表见下文 |
| 材料 | 信号与分组 | ZS11、AA（AzAz）、AC（AzC2）、AACC（AzAzC2C2）；ATAC、H3K4me3、H3K27me3、H3K9me2；ChIP 用同材料 pooled INPUT；ATAC 用均匀背景 |
| 片段 | 计数单位 | 配对过滤后双方均在才计入，计数 BAM 保留每个完整片段的 read1，传入 ChromHMM paired 模式 |
| 模型 | 二值化与训练 | `BinarizeBam -b 200 -paired`；全 A `LearnModel -b 200 -p 8 -r 100 -s 1 -gzip -noenrich`；`MakeSegmentation -b 200 -gzip` 解码重复 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| A01 试跑 | 阈值方案及 QC 数据行 | 默认及 -f 2；32 行，为 4 材料 × 4 测定 × 2 方案 | `H/pilot_A01/qc/pilot_thresholds.tsv` |
| 初版模型 | 全 A 完成状态数 | 4、6、8；报告选 8 | `H/logs/model_4.out`、`model_6.out`、`model_8.out`、`report.out` |
| 初版 8 状态 | ZS11／AA／AC／AACC 重复 κ | 0.8669／0.8959／0.8777／0.9029 | `H/logs/report.out` |
| 四材料轨迹 | 共享有效碱基 | 340,456,600 bp | `H/logs/report.out` |

### 初版与后续状态

初版复用已有的 read 级排除 BAM，报告按共同有效坐标统计。12 月 1 日另有训练前硬掩膜运行，HMM 序列在屏蔽边界断开。初版的 κ 和后续硬掩膜 κ 分别留存，正式结果入口指向 12 月 1 日归档。

## 主要输出文件

- `H/pilot_A01/selected_threshold.txt`、`H/pilot_A01/qc/pilot_thresholds.tsv`；`H/full_A/BINARY_COMPLETE`、`H/full_A/qc/fragment_counts.tsv`；`H/metadata/` 的提交回执与 `H/logs/` 的运行日志。初版模型目录的当前留存未逐文件确认。

## 下一步计划

1. 在 200 bp 窗口层面明确排除规则，按硬掩膜分块重新训练并核对状态。

---

生成/补记：2026-12-04 21:44（北京时间）；状态截至：2026-11-30 日终（北京时间）。调度未留存精确时刻时，时间取作业回执、日志或产物文件时间。
来源：`H/logs/`、`H/metadata/`、`H/scripts/`、`H/pilot_A01/` 与 `H/full_A/qc/`。
