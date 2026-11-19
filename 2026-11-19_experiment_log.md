# 实验日志 2026-11-19

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-19（周四） |
| 项目 | RNA RRPM／ATAC CPM 轨道与跨组学 bigWig 相关性 |
| 今日目的 | 生成两类 10 bp 轨道，并在 A/C 亚基因组分别构建相关性矩阵和热图。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`F=/share/home/cpliu25/001.worktu/fig1`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 15 个 RNA 与 10 个 ATAC 轨道通过校验，A/C 两张各 44 轨道矩阵完成。 |

## 今日操作

### RNA RRPM 与 ATAC CPM

1. **10:15–10:25** 提交并完成 15 个 RNA RRPM、10 个 ATAC CPM 轨道，核验样本和输出。

### 分亚基因组相关性

1. **10:49–10:51** 对 RNA、ATAC 及三种 ChIP 修饰轨道聚合 10 kb 窗口，在 A、C 分别计算 Spearman 相关，写出 PDF、PNG 和 TSV。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `W/BW/logs/RNA_RRPM_10bp.5jcykul1/generate.py` | 不适用（非 Git） | RNA 轨道生成及逐文件校验 |
| `W/BW/logs/ATAC_CPM_10bp.5dzb8st9/generate.py` | 不适用（非 Git） | ATAC 轨道生成及逐文件校验 |
| `F/.bigwig_correlation.zhtcimat/aggregate.py` | 不适用（非 Git） | 读轨道并计算精确的窗口均值 |
| `F/.bigwig_correlation.zhtcimat/plot.R` | 不适用（非 Git） | Spearman 矩阵及热图 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA RRPM bigWig | 42748763 | 未记录 | 成功 | 10:24 | agent-ARM-09 | `W/BW/logs/RNA_RRPM_10bp.5jcykul1/job.out` |
| ATAC CPM bigWig | 42748954 | 未记录 | 成功 | 10:25 | agent-ARM-34 | `W/BW/logs/ATAC_CPM_10bp.5dzb8st9/job.out` |
| 相关性与热图 | 42765012 | 未记录 | 成功 | 10:51 | agent-ARM-02 | `F/.bigwig_correlation.zhtcimat/job.out` |

## 环境信息

- 日志命令清单记录 bamCoverage/deepTools 3.5.5；`E` 补记快照为 Python 3.11.16、pyBigWig 0.3.22、NumPy 1.26.4、R 4.4.3。dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| RNA RRPM | 缩放 | 10 bp，`--normalizeUsing None`，系数为 10⁶ × RNA spike factor ÷ RNA rice Last reads，取 10 位小数 |
| ATAC CPM | 覆盖 | `--normalizeUsing CPM --extendReads --binSize 10` |
| 分亚基因组相关性 | 窗口与纳入条件 | 10 kb 完整窗口，精确均值；A 排除 C2C2、C 排除 AzAz，删除所有入选轨道均为零的窗口后算 Spearman |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA／ATAC | 通过验证／输入轨道 | 15／15；10／10 | 两批 `validation.tsv` |
| A | 有效窗口／完整窗口；相关系数范围 | 42,554／43,174；−0.4842 至 0.9890 | `F/.bigwig_correlation.zhtcimat/job.out` |
| C | 有效窗口／完整窗口；相关系数范围 | 58,459／58,580；−0.4801 至 0.9912 | 同一作业日志 |

- A、C 的同 assay 轨道相关中位数分别为 0.9472、0.9194；跨 assay 分别为 0.6391、0.4793。

## 主要输出文件

- `W/BW/`，RNA `*.Brassica.exclA.RRPM.bw` 和 ATAC `*.exclA.10bp.CPM.bw`；逐样本完整路径见两批 validation.tsv。
- `F/fig1_bigwig_correlation.pdf`、`F/fig1_bigwig_correlation.png`、`F/fig1_bigwig_correlation.tsv`。

## 下一步计划

1. 需要解释组间相关性时，使用归档的样本顺序、亚基因组过滤规则与矩阵逐项核对。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-19 11:08（北京时间）。当日证据检索截至 2026-11-19 11:08。
来源：`W/BW/logs/RNA_RRPM_10bp.5jcykul1/`、`W/BW/logs/ATAC_CPM_10bp.5dzb8st9/`、`F/.bigwig_correlation.zhtcimat/`。
