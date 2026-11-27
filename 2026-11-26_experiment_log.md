# 实验日志 2026-11-26

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-26（周四） |
| 项目 | A 亚基因组峰变化比例、覆盖长度及跨材料轨迹 |
| 今日目的 | 并列查看差异峰数量与覆盖长度的变化，对四个材料阶段的峰存在轨迹按类别汇总。 |
| 运行目录 | `F=/share/home/cpliu25/001.worktu`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | Fig. 1c 两套统计和图、Fig. 1b 示例以及轨迹饼图均已输出。 |
| 最关键结果 | A 的 AzAzC2C2 vs ZS11 覆盖 126,843,728／431,794,145 bp。两个 Fig. 1c 表各覆盖 20 个比较×峰集组合，并输出四阶段轨迹。 |

## 今日操作

1. **11:15–11:28** 按峰数与 bp 汇总 4 个比较中 ChIP 及 ATAC 峰的变化，分别输出 Fig. 1c 主图和未切分 K92 补图。
2. **11:36–12:06** 核查 A 亚基因组峰覆盖并输出 AzAzC2C2 vs ZS11 的 Fig. 1b 示例。
3. **22:19–23:08** 输出按峰数和 bp 的四阶段轨迹汇总、亚类表与两套饼图。所列时刻来自文件时间。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `F/fig1c_A_peak_changes/generate_fig1c_A.R` | 不适用（非 Git） | 按峰数绘制 Fig. 1c |
| `F/fig1c_A_peak_changes_bp/generate_fig1c_A_bp.R` | 不适用（非 Git） | 按覆盖 bp 绘制 Fig. 1c |
| `F/fig1b_A_peak_coverage/check_fig1b_coverage_A.py` | 不适用（非 Git） | 覆盖检查 |
| `F/fig1b_A_peak_coverage/render_fig1b_A_pies.R` | 不适用（非 Git） | Fig. 1b 示例 |
| 晚间轨迹和饼图的独立脚本路径未记录 | 未记录 | 保存了表中规则、源结果目录及 PDF/PNG |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| Fig. 1c 峰数与 bp | 未记录 | 不适用 | 产物已见 | 11:28 | 未记录 | `F/fig1c_A_peak_changes/`、`F/fig1c_A_peak_changes_bp/` |
| Fig. 1b 示例 | 未记录 | 不适用 | 产物已见 | 12:06 | 未记录 | `F/fig1b_A_peak_coverage/` |
| 轨迹与饼图 | 未记录 | 不适用 | 产物已见 | 23:08 | 未记录 | `F/A_peak_coverage_trajectory_subtypes.tsv` |

## 环境信息

- R、Python 的本日运行版本未记录。补记可查环境为 `R` 的 R 4.4.3，以及 `E` 的 Python 3.11.16；脚本对应解释器未独立确认。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| Fig. 1c | 分母 | 分别为纳入的峰数与峰长度总 bp。ChIP 去除两组平均 RRPM 均小于 1 的 Low_signal 后统计，合并 Loss/Down 与 Gain/Up；ATAC 按 Other、Down、Up 分类 |
| 轨迹 | 阶段和阈值 | ZS11 → AzAz → AzC2 → AzAzC2C2。表中记录每拷贝均值 RRPM 下限 1，非基线阶段另用 ZS11 的 0.5 倍；覆盖比例分母为纳入区间总 bp |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| Fig. 1c | 每个统计表行数 | 20（16 主图、4 未切分 K92） | `F/fig1c_A_peak_changes/peak_change_statistics_A.tsv`、`F/fig1c_A_peak_changes_bp/peak_change_bp_statistics_A.tsv` |
| K273 的 A，AzAz vs ZS11 | 变化峰数比例；变化覆盖比例 | 6,039／15,740（38.3672%）；11,094,034／46,721,686 bp（23.7449%） | 同上 |
| K273 四阶段 | 持续存在覆盖及占纳入总覆盖 | 19,970,486／47,184,004 bp（42.324695%） | `F/peak_trajectory_proportions_A_ZS11_half_RRPM_bp.tsv` |

- 峰数比例和覆盖长度比例的统计分母不同，图表分别保留各自数值。

### Fig. 1c 峰数和覆盖长度的逐比较明细

- 所有比较均以 A 亚基因组为范围。主图包含 K43、K273、K92QIE 和 ATAC，补图为未切分 K92。ChIP 将 Loss/Down 与 Gain/Up 分组，排除 Low_signal 后以纳入峰数或纳入峰的区间长度总和作分母。ATAC 使用同一共识峰集的 Up/Down/Other 分类。
- 两套 TSV 逐行核对了修饰、比较和纳入峰集。下表的“变化”是两个方向合计，bp 指统计表记录的区间长度。

| 测定 | 峰集 | 比较 | 纳入峰 | 减弱峰 | 增强峰 | 变化峰% | 纳入 bp | 减弱 bp | 增强 bp | 变化 bp% |
|---|---|---|---|---|---|---|---|---|---|---|
| H3K27me3 | merged_peaks | AzAz_vs_ZS11 | 15,740 | 2,872 | 3,167 | 38.3672 | 46,721,686 | 6,402,311 | 4,691,723 | 23.7449 |
| H3K9me2 | K92QIE_split_peaks | AzAz_vs_ZS11 | 24,598 | 7,232 | 1,608 | 35.9379 | 58,853,986 | 13,088,152 | 3,031,528 | 27.3893 |
| H3K4me3 | merged_peaks | AzAz_vs_ZS11 | 26,469 | 2,576 | 1,553 | 15.5994 | 24,616,757 | 1,902,705 | 1,008,526 | 11.8262 |
| NA | ATAC_consensus_peaks | AzAz_vs_ZS11 | 50,782 | 4,374 | 3,812 | 16.1199 | 23,048,134 | 1,770,690 | 1,504,807 | 14.2115 |
| H3K27me3 | merged_peaks | AzC2_vs_AzAz | 15,331 | 6,553 | 907 | 48.6596 | 46,292,235 | 17,596,106 | 1,265,948 | 40.7456 |
| H3K9me2 | K92QIE_split_peaks | AzC2_vs_AzAz | 19,427 | 6,046 | 511 | 33.752 | 52,050,692 | 15,078,386 | 934,986 | 30.765 |
| H3K4me3 | merged_peaks | AzC2_vs_AzAz | 25,686 | 5,876 | 784 | 25.9285 | 24,178,889 | 5,124,698 | 505,816 | 23.2869 |
| NA | ATAC_consensus_peaks | AzC2_vs_AzAz | 50,782 | 4,923 | 4,769 | 19.0855 | 23,048,134 | 2,128,826 | 1,932,234 | 17.6199 |
| H3K27me3 | merged_peaks | AzAzC2C2_vs_AzC2 | 15,068 | 1,379 | 5,356 | 44.6974 | 46,019,816 | 3,372,840 | 14,888,216 | 39.6809 |
| H3K9me2 | K92QIE_split_peaks | AzAzC2C2_vs_AzC2 | 19,871 | 1,666 | 8,695 | 52.1413 | 51,593,169 | 4,570,448 | 20,617,579 | 48.8205 |
| H3K4me3 | merged_peaks | AzAzC2C2_vs_AzC2 | 25,583 | 1,577 | 5,508 | 27.6942 | 24,072,904 | 1,349,956 | 4,525,049 | 24.4051 |
| NA | ATAC_consensus_peaks | AzAzC2C2_vs_AzC2 | 50,782 | 5,160 | 2,829 | 15.732 | 23,048,134 | 2,267,584 | 1,210,274 | 15.0895 |
| H3K27me3 | merged_peaks | AzAzC2C2_vs_ZS11 | 15,725 | 3,655 | 3,048 | 42.6264 | 46,695,955 | 9,254,687 | 4,536,164 | 29.5333 |
| H3K9me2 | K92QIE_split_peaks | AzAzC2C2_vs_ZS11 | 25,205 | 7,785 | 2,907 | 42.4202 | 59,061,601 | 15,368,037 | 5,446,239 | 35.2416 |
| H3K4me3 | merged_peaks | AzAzC2C2_vs_ZS11 | 26,497 | 3,548 | 1,596 | 19.4135 | 24,594,374 | 2,914,107 | 958,489 | 15.7459 |
| NA | ATAC_consensus_peaks | AzAzC2C2_vs_ZS11 | 50,782 | 6,778 | 3,914 | 21.0547 | 23,048,134 | 2,966,919 | 1,526,114 | 19.4941 |
| H3K9me2 | merged_peaks | AzAz_vs_ZS11 | 15,079 | 5,764 | 1,275 | 46.6808 | 58,867,358 | 12,010,105 | 2,657,988 | 24.9172 |
| H3K9me2 | merged_peaks | AzC2_vs_AzAz | 10,569 | 4,223 | 451 | 44.2237 | 53,715,962 | 14,927,562 | 1,186,955 | 29.9995 |
| H3K9me2 | merged_peaks | AzAzC2C2_vs_AzC2 | 11,118 | 978 | 5,238 | 55.9093 | 53,475,707 | 4,403,018 | 17,865,690 | 41.6427 |
| H3K9me2 | merged_peaks | AzAzC2C2_vs_ZS11 | 15,685 | 6,055 | 2,118 | 52.1071 | 59,074,559 | 14,789,624 | 4,748,501 | 33.0737 |

### Fig. 1b 与四阶段轨迹

- `F/fig1b_A_peak_coverage/check_fig1b_coverage_A.py` 核对各修饰的分类计数、依据均值 RRPM 复核 Low_signal，并按基因组覆盖位置汇总多修饰的变化。AzAzC2C2 vs ZS11 在 A 亚基因组 431,794,145 bp 上覆盖 126,843,728 bp（约 29.38%）；以这些已覆盖碱基为分母，稳定 71.2033%，仅降低/丢失 20.7852%，仅增加/新获 7.7165%，方向混合 0.2951%（四舍五入）。图形采用 `F/fig1b_A_peak_coverage/render_fig1b_A_pies.R`。
- 四阶段按 ZS11 → AzAz → AzC2 → AzAzC2C2；1 和 0 表示该阶段按表中 RRPM 规则存在或缺失。例如 1111 为持续存在，1001 为基线和末阶段存在、中间两阶段缺失。以 `F/peak_trajectory_proportions_A_ZS11_half_RRPM.tsv` 和 `F/peak_trajectory_proportions_A_ZS11_half_RRPM_bp.tsv` 的类别、峰数、长度记录为准；细分模式在 `F/A_peak_coverage_trajectory_subtypes.tsv`。下表保留比例的确切分母。

| 测定 | 峰集 | 类别 | 类别峰数 | 纳入峰数 | 类别 bp | 纳入 bp | 覆盖比例% |
|---|---|---|---|---|---|---|---|
| K273 | merged_peaks | constitutive | 5,722 | 16,425 | 19,970,486 | 47,184,004 | 42.324695 |
| K273 | merged_peaks | restored | 4,457 | 16,425 | 15,894,148 | 47,184,004 | 33.685458 |
| K273 | merged_peaks | lost | 3,731 | 16,425 | 9,303,118 | 47,184,004 | 19.716678 |
| K273 | merged_peaks | de_novo | 1,815 | 16,425 | 1,528,203 | 47,184,004 | 3.238816 |
| K273 | merged_peaks | Other | 700 | 16,425 | 488,049 | 47,184,004 | 1.034353 |
| K43 | merged_peaks | constitutive | 14,082 | 27,134 | 14,211,370 | 24,895,160 | 57.084871 |
| K43 | merged_peaks | restored | 7,555 | 27,134 | 6,843,102 | 24,895,160 | 27.487680 |
| K43 | merged_peaks | lost | 3,653 | 27,134 | 2,950,715 | 24,895,160 | 11.852565 |
| K43 | merged_peaks | de_novo | 1,207 | 27,134 | 589,187 | 24,895,160 | 2.366673 |
| K43 | merged_peaks | Other | 637 | 27,134 | 300,786 | 24,895,160 | 1.208211 |
| K92 | K92QIE_split_peaks | constitutive | 8,008 | 27,312 | 24,135,483 | 60,027,080 | 40.207658 |
| K92 | K92QIE_split_peaks | restored | 7,276 | 27,312 | 18,163,035 | 60,027,080 | 30.258069 |
| K92 | K92QIE_split_peaks | lost | 8,275 | 27,312 | 15,657,094 | 60,027,080 | 26.083384 |
| K92 | K92QIE_split_peaks | de_novo | 1,646 | 27,312 | 1,105,989 | 60,027,080 | 1.842483 |
| K92 | K92QIE_split_peaks | Other | 2,107 | 27,312 | 965,479 | 60,027,080 | 1.608406 |
| K92 | merged_peaks | constitutive | 3,016 | 17,781 | 25,822,350 | 60,027,080 | 43.017835 |
| K92 | merged_peaks | restored | 4,520 | 17,781 | 17,119,274 | 60,027,080 | 28.519252 |
| K92 | merged_peaks | lost | 6,529 | 17,781 | 15,062,058 | 60,027,080 | 25.092105 |
| K92 | merged_peaks | de_novo | 1,620 | 17,781 | 1,070,877 | 60,027,080 | 1.783990 |
| K92 | merged_peaks | Other | 2,096 | 17,781 | 952,521 | 60,027,080 | 1.586819 |

## 主要输出文件

- `F/fig1b_A_peak_coverage/`、`F/fig1c_A_peak_changes/`、`F/fig1c_A_peak_changes_bp/`。
- `F/peak_trajectory_proportions_A_ZS11_half_RRPM.tsv`、`F/peak_trajectory_proportions_A_ZS11_half_RRPM_bp.tsv`、`F/A_peak_coverage_trajectory_subtypes.tsv`。
- `F/A_peak_coverage_trajectory_pies.pdf`、`F/A_peak_coverage_trajectory_subtypes.pdf` 及同名 PNG。

## 下一步计划

1. 对照轨迹类别、计数单位及具体峰集合解释材料间变化。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-26 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：两套 Fig. 1c 方法和统计表、Fig. 1b 脚本及轨迹结果表。
