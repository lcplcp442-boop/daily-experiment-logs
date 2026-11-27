# 实验日志 2026-11-26

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-26（周四） |
| 项目 | A 亚基因组峰变化比例、覆盖长度及跨材料轨迹 |
| 今日目的 | 并列查看差异峰数量与覆盖长度的变化，对四个材料阶段的峰存在轨迹按类别汇总。 |
| 运行目录 | `F=/share/home/cpliu25/001.worktu`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | Fig. 1c 两套统计和图、Fig. 1b 示例以及轨迹饼图均已输出。 |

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

## 主要输出文件

- `F/fig1b_A_peak_coverage/`、`F/fig1c_A_peak_changes/`、`F/fig1c_A_peak_changes_bp/`。
- `F/peak_trajectory_proportions_A_ZS11_half_RRPM.tsv`、`F/peak_trajectory_proportions_A_ZS11_half_RRPM_bp.tsv`、`F/A_peak_coverage_trajectory_subtypes.tsv`。
- `F/A_peak_coverage_trajectory_pies.pdf`、`F/A_peak_coverage_trajectory_subtypes.pdf` 及同名 PNG。

## 下一步计划

1. 对照轨迹类别、计数单位及具体峰集合解释材料间变化。

---

生成/补记：2026-11-27 17:10（北京时间）；状态截至：2026-11-26 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：两套 Fig. 1c 方法和统计表、Fig. 1b 脚本及轨迹结果表。
