# 实验日志 2026-11-22

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-22（周日） |
| 项目 | RNA 每拷贝 RRPM 与差异表达基因 |
| 今日目的 | 基于 15 个 RNA 样本原始整数计数计算每拷贝表达，汇总生物学重复，并在 A/C 分别筛选差异基因。 |
| 运行目录 | `O=/share/home/cpliu25/001.work/Dingold`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | RNA RRPM、材料均值及 8 个 DESeq2 比较均完成。 |
| 最关键结果 | 完成 141,333 个基因 × 15 样本的每拷贝 RRPM，8 个 RNA 比较均结束；A 的 AzAz vs ZS11 检出 4,883 个 DEG（1,769 Up、3,114 Down）。 |

## 今日操作

1. **17:23–17:25** 完成样本每拷贝 RRPM 与 5 个材料的重复算术均值。
2. **17:29–17:38** 校验原始整数输入和样本顺序，整理 R 模板并完成 A、C 各 4 个比较。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `O/1/RNA/RRPM/run_per_copy/calculate_per_copy_rrpm.py` | 不适用（非 Git） | RNA 每拷贝 RRPM |
| `O/1/RNA/RRPM/run_group_average/calculate_average.py` | 不适用（非 Git） | 每材料三个重复求均值 |
| `O/1/RNA/DESeq2/run_per_copy/run_comparisons.py` | 不适用（非 Git） | 运行 8 个 RNA DESeq2 比较 |
| `O/1/RNA/DESeq2/attachment_original_RNA.R` | 不适用（非 Git） | 留档的 RNA 分析模板 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA 每拷贝 RRPM | 43015127 | 17:23（提交文件） | 成功 | 17:23 | agent-ARM-35 | `O/1/RNA/RRPM/run_per_copy/dsub.out` |
| 材料均值 | 43015132 | 17:25（提交文件） | 成功 | 17:25 | agent-ARM-35 | `O/1/RNA/RRPM/run_group_average/dsub.out` |
| RNA DESeq2 | 43015248 | 17:37（提交文件） | 成功 | 17:38 | agent-ARM-35 | `O/1/RNA/DESeq2/run_per_copy/dsub.out` |

## 环境信息

- R 4.4.3、DESeq2 1.46.0 为 `R` 补记环境快照。原始计数使用 11 月 17 日的 featureCounts 2.1.1 产物。Python、dsub 运行版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA | 每拷贝表达 | raw count × spike factor ÷ rice Last reads × 10⁶ ÷ 亚基因组拷贝数；缺失亚基因组记 NA 并核验原始计数为零 |
| DESeq2 | 归一化 | raw integer counts；size factor 为 rice Last reads × 拷贝数 ÷ spike factor，再作几何均值中心化；每组 3 个重复 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA 样本矩阵 | 基因 × 样本；NA 单元格 | 141,333 × 15；423,999 | `O/1/RNA/RRPM/RNA_per_copy_RRPM_validation.json` |
| 材料矩阵 | 基因 × 材料；已核查单元格 | 141,333 × 5；706,665 | `O/1/RNA/RRPM/RNA_per_copy_RRPM_average_validation.json` |
| 差异表达 | A/C 受检基因；成功比较 | 67,744／73,589；8/8 | `O/1/RNA/DESeq2/input_preparation_validation.json`、作业输出 |

- 当时的运行路径使用 Ding，现存归档从 `O/1/RNA/` 定位。

### RNA 定量输入、材料重复与建模记录

- 使用 `O/1/RNA/counts/RNA_raw_counts.txt`、`O/1/RNA/counts/totalmRNA.txt` 的整数原始计数和 `O/1/RNA/RRPM/sample_factors.tsv`，输入哈希见 `O/1/RNA/RRPM/RNA_per_copy_RRPM_validation.json`。样本 RRPM 文件保留 141,333 个基因和 15 个样本，按基因所在亚基因组应用下表拷贝数。五组均值是同材料 3 个重复等权平均。
- 检查 2,119,995 个样本矩阵单元格，其中 423,999 个因材料缺少相应亚基因组而记为 NA。五组均值矩阵检查 706,665 个单元格，其中 141,333 个为 NA。

| 材料 | 三个生物学重复 | A 拷贝 | C 拷贝 |
|---|---|---|---|
| AzAz | BnRS-515 / 516 / 517 | 2 | 0 |
| C2C2 | BnRS-508 / 509 / 510 | 0 | 2 |
| AzC2 | BnRS-507 / 514 / 519 | 1 | 1 |
| AzAzC2C2 | BnRS-518 / 520 / 521 | 2 | 2 |
| ZS11 | BnRS-511 / 512 / 513 | 2 | 2 |

- RNA 差异拟合采用 `design = ~ group`、每个比较 6 个样本，拟合前保留所有输入基因，11 月 22 日原始版本使用 `independentFiltering = FALSE`。Up 同时要求 padj < 0.05、log2FC ≥ 1、处理组平均每拷贝 RRPM ≥ 1；Down 同时要求 padj < 0.05、log2FC ≤ −1、对照组平均每拷贝 RRPM ≥ 1。下表直接取当日比较目录中的 `*_DEG_status_summary.txt`，对应后续重拟合前的结果。
- 配对输入顺序和哈希见 `O/1/RNA/DESeq2/input_preparation_validation.json`。A、C 的逐比较 R 脚本、输入清单与结果分别见 `O/1/RNA/DESeq2/A_per_copy/` 和 `O/1/RNA/DESeq2/C_per_copy/` 下的 `scripts/`、`inputs/` 与 `results/`。每个结果目录保留全基因表、DEG、Up/Down 基因名单、每样本 RRPM 矩阵和汇总。

| 亚基因组 | 比较 | 受检基因 | Up | Down | DEG | Other |
|---|---|---|---|---|---|---|
| A | AzAz_vs_ZS11 | 67,744 | 1,769 | 3,114 | 4,883 | 62,861 |
| A | AzC2_vs_AzAz | 67,744 | 2,222 | 1,263 | 3,485 | 64,259 |
| A | AzAzC2C2_vs_AzC2 | 67,744 | 812 | 2,401 | 3,213 | 64,531 |
| A | AzAzC2C2_vs_ZS11 | 67,744 | 1,537 | 3,696 | 5,233 | 62,511 |
| C | C2C2_vs_ZS11 | 73,589 | 6,350 | 2,746 | 9,096 | 64,493 |
| C | AzC2_vs_C2C2 | 73,589 | 1,149 | 2,946 | 4,095 | 69,494 |
| C | AzAzC2C2_vs_AzC2 | 73,589 | 926 | 1,809 | 2,735 | 70,854 |
| C | AzAzC2C2_vs_ZS11 | 73,589 | 2,656 | 4,060 | 6,716 | 66,873 |

## 主要输出文件

- `O/1/RNA/RRPM/RNA_per_copy_RRPM.txt`、`O/1/RNA/RRPM/RNA_per_copy_RRPM.average.txt`、`O/1/RNA/DESeq2/`。

## 下一步计划

1. 以留档的比较清单开展分类复核。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-22 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：`O/1/RNA/RRPM/`、`O/1/RNA/DESeq2/`。
