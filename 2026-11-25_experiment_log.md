# 实验日志 2026-11-25

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-25（周三） |
| 项目 | A 亚基因组火山图与差异集合重叠；ChIP 峰信号剖面；ATAC 差异开放区间 |
| 今日目的 | 比较两种归一化下的差异结果，生成峰周围 RRPM 剖面，并从 ATAC 原始片段构建共识峰和差异分析。 |
| 运行目录 | `D=/share/home/cpliu25/001.work/Ding2`；`F=/share/home/cpliu25/001.worktu`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 火山图、重叠汇总和三种 ChIP 剖面已输出；8 个 ATAC 比较成功。 |

## 今日操作

### 绘图与汇总

1. **20:29–21:19** 输出 A 亚基因组 RNA 与 ChIP 火山图及 Up/Down 集合交并集，随后制作 RNA 标签版与 ChIP 重叠图。所列时刻来自文件时间。
2. **22:04–22:25** 按三种修饰提取 A01–A10 信号并完成剖面。

### ATAC

1. **23:04–23:31** 处理 10 个样本，调用峰、合并共识区间、计数并完成 A/C 各 4 个 DESeq2 比较。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `F/2/R_volcano_pure_style/generate_volcano_a.R` | 不适用（非 Git） | 火山图 |
| `F/2/R_venn_overlap/generate_venn_a.R` | 不适用（非 Git） | RNA 重叠 |
| `F/2/R_venn_overlap/area_proportional_leaders/redesign_venn_a_leaders.R` | 不适用（非 Git） | RNA 重叠图修订 |
| `F/2/R_venn_overlap/ChIP_A/generate_chip_venn_a.R` | 不适用（非 Git） | ChIP 重叠 |
| `F/chip_profile/run_profile.sh` | 不适用（非 Git） | computeMatrix 与 plotProfile |
| `D/ATAC/scripts/run_atac.py` | 不适用（非 Git） | ATAC 峰、共识区间、定量及调度入口 |
| `D/ATAC/scripts/standard_deseq2.R` | 不适用（非 Git） | ATAC 差异模型 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 火山与重叠图 | 未记录 | 不适用 | 产物已见 | 21:19（相关脚本/汇总时间） | 未记录 | `F/2/R_volcano_pure_style/`、`F/2/R_venn_overlap/` |
| ChIP 剖面 | 本地脚本 | 未记录 | 成功 | 22:25 | 未记录 | `F/chip_profile/COMPLETE`、`F/chip_profile/run.log` |
| ATAC 共识峰与差异 | 43062280 | 23:04（提交文件） | 成功 | 23:31 | agent-ARM-10 | `D/ATAC/run/dsub.out` |

## 环境信息

- 剖面日志记录 deepTools computeMatrix 3.5.5；ATAC method.json 记录 MACS2 2.2.9.1。补记环境快照 `E` 为 samtools 1.24、bedtools 2.31.1、Python 3.11.16；`R` 为 R 4.4.3、DESeq2 1.46.0、ggplot2 4.0.3。绘图具体运行环境及 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 火山及重叠 | 对照 | Ding2/1 与 Nospikein/2，按方向比较各版本既有差异标签 |
| ChIP 剖面 | 轨道和窗口 | 材料均值 RRPM；50 bp bin，缺失为 0。K92/K273 两侧 5 kb、峰体缩放到 2 kb；K43 峰中心 ±2 kb |
| ATAC | 输入、峰和模型 | 配对片段 MAPQ≥30；MACS2 BEDPE、q=0.01；重叠或首尾相接的样本峰取并集，片段重叠至少 1 bp 计数；默认 median-ratio，padj <0.05，绝对 log2FC ≥1 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA AzAz vs ZS11 | 两种归一化共享上调基因数／两者上调并集 | 1,769／3,433 | `F/2/R_venn_overlap/A_RNA_overlap_summary.tsv` |
| ChIP 剖面 | K92／K273／K43 A 区间数 | 27,312／16,425／27,134 | `F/chip_profile/parameters.tsv` |
| ATAC | A／C 共识峰及成功比较数 | 50,782／72,188；8/8 | `D/ATAC/classification_summary.tsv` |
| ATAC AzAzC2C2 vs ZS11 | A／C 差异区间数 | 10,692／19,739 | 同一分类汇总 |

- 图表复用 Ding2/1 与 Nospikein/2 各自的差异筛选标签，交集按实际入选集合计算。

## 主要输出文件

- `F/2/R_volcano_pure_style/`、`F/2/R_venn_overlap/` 和 `F/chip_profile/`。
- `D/ATAC/classification_summary.tsv`、`D/ATAC/A/`、`D/ATAC/C/`。

## 下一步计划

1. 按峰数与覆盖碱基数分别汇总 A 亚基因组变化。

---

生成/补记：2026-11-27 17:10（北京时间）；状态截至：2026-11-25 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：作图汇总、`F/chip_profile/parameters.tsv`、`D/ATAC/method.json` 和 ATAC 调度日志。
