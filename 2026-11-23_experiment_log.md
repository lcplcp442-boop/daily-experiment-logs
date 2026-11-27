# 实验日志 2026-11-23

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-23（周一） |
| 项目 | Ding2 差异重拟合与重分类；无 spike-in CPM 及生物学重复均值轨道 |
| 今日目的 | 量化 independent filtering 对 per-copy 结果的影响，保留统一 Up/Down/Other 分类，并准备材料级 RRPM、CPM 和原始覆盖轨道。 |
| 运行目录 | `B=/share/home/cpliu25/001.work/BW`；`D=/share/home/cpliu25/001.work/Ding2`；`O=/share/home/cpliu25/001.work/Dingold`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`R=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | 两轮分类、40 个模型重拟合、45 条 CPM 校验及 60 条均值轨道完成。均值轨道首次作业终止，重提成功。 |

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

## 主要输出文件

- `D/1/`、`D/2/classification_summary.tsv`、`D/Ding2VSDing1/independent_filtering_comparison.tsv`。
- `B/Nospike/CPM/`、`B/Merged/RRPM/`、`B/Merged/CPM/`、`B/Merged/None/`。

## 下一步计划

1. 使用相同原始计数建立无 spike-in 的差异分析对照。

---

生成/补记：2026-11-27 17:10（北京时间）；状态截至：2026-11-23 23:59（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：分类规则、独立过滤比较表和轨道 SUCCESS.json，路径见上表。
