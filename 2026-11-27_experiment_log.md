# 实验日志 2026-11-27

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-27（周五） |
| 项目 | 三种 ChIP 修饰的每拷贝 RRPM 材料均值轨道 |
| 今日目的 | 将既有材料均值 RRPM 转换为每亚基因组拷贝信号，为 IGV 或后续覆盖比较提供同一尺度的轨道。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`B=/share/home/cpliu25/001.work/BW`；`F=/share/home/cpliu25/001.worktu`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 三种修饰的 12 条轨道和 3 份校验清单齐全，另完成 3 套 A 亚基因组每拷贝信号剖面。 |
| 最关键结果 | 12 条每拷贝 RRPM bigWig 校验完成。三种修饰的 A 亚基因组剖面于 17:25 全部完成，分别使用 27,134、16,425 和 27,312 个峰区间。 |

## 今日操作

1. **17:06–17:09** 按材料拷贝数由 `B/Merged/RRPM/` 的平均轨道生成 H3K4me3、H3K27me3、H3K9me2 的每拷贝轨道。核对分修饰清单和 `W/BW2/` 正式输出，此处时间来自文件。
2. **17:14–17:25** 先启动三种修饰的剖面，后用 NumPy 均值封装重跑，三套矩阵和图全部完成。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| 生成脚本路径未记录 | 未记录 | 三份 manifest 的 input_bigwig 和 output_bigwig 列给出逐文件绝对路径 |
| `F/chip_profile_per_copy/run_profile.sh` | 不适用（非 Git） | 每拷贝 signal profile 的输入、矩阵和绘图入口 |
| `F/chip_profile_per_copy/compute_matrix_mean.py` | 不适用（非 Git） | 以向量化均值调用 deepTools |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| 三种修饰的每拷贝 bigWig | 未记录 | 未记录 | 输出与验证清单已齐 | 17:09（最后清单时间） | 未记录 | `W/BW2/K43_per_copy_manifest.tsv`、`W/BW2/K273_per_copy_manifest.tsv`、`W/BW2/K92_per_copy_manifest.tsv` |
| A 亚基因组每拷贝剖面 | 本地脚本，作业号未记录 | 首次 17:14:49；重跑 17:21:32 | 重跑成功 | 17:25:45 | 未记录 | `F/chip_profile_per_copy/run.log`、`F/chip_profile_per_copy/COMPLETE` |

## 环境信息

- bigWig 每拷贝转换工具及版本未记录。剖面日志记录 deepTools computeMatrix 3.5.5，Python 与 NumPy 的环境快照见下方复现细节。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 转换 | 范围及除数 | 每种修饰 4 个材料：AzAz、AzAzC2C2、ZS11 除以 2，AzC2 除以 1。输入为已生成的材料均值 RRPM bigWig。 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| 正式输出 | 修饰数 × 材料数 | 3 × 4，合计 12 条 | `W/BW2/` 三份 manifest |
| 校验 | 逐区间校验／SHA-256 一致 | 9 条除以 2 的轨道通过坐标和值校验；3 条除以 1 的轨道与输入字节一致 | 同上 |

- 证据为已发布文件和逐轨道清单，未定位到该批次独立作业日志或脚本。

### 12 条每拷贝 bigWig 的逐文件校验

- 源文件命名为 `B/Merged/RRPM/<材料>.<修饰>.RRPM.mean.bw`，输出为 `W/BW2/<材料>.<修饰>.per_copy_RRPM.mean.bw`。原材料均值信号按材料的拷贝数除以 1 或 2。下表直接来自三份 manifest，除数为 1 的轨道按 SHA-256 核对；除数为 2 的轨道逐区间核对坐标和值。
- 此阶段的独立运行脚本和工具版本仍未定位。下一个剖面步骤的脚本与版本已单独核实。

| 修饰 | 材料 | 除数 | 核验方式 | 核对区间数 |
|---|---|---|---|---|
| H3K27me3 | AzAz | 2 | 逐区间坐标和值一致 | 8,456,471 |
| H3K27me3 | AzC2 | 1 | 输入输出 SHA-256 一致 | NA |
| H3K27me3 | AzAzC2C2 | 2 | 逐区间坐标和值一致 | 15,941,905 |
| H3K27me3 | ZS11 | 2 | 逐区间坐标和值一致 | 17,938,675 |
| H3K4me3 | AzAz | 2 | 逐区间坐标和值一致 | 6,489,180 |
| H3K4me3 | AzC2 | 1 | 输入输出 SHA-256 一致 | NA |
| H3K4me3 | AzAzC2C2 | 2 | 逐区间坐标和值一致 | 11,690,782 |
| H3K4me3 | ZS11 | 2 | 逐区间坐标和值一致 | 12,513,661 |
| H3K9me2 | AzAz | 2 | 逐区间坐标和值一致 | 6,471,302 |
| H3K9me2 | AzC2 | 1 | 输入输出 SHA-256 一致 | NA |
| H3K9me2 | AzAzC2C2 | 2 | 逐区间坐标和值一致 | 16,060,365 |
| H3K9me2 | ZS11 | 2 | 逐区间坐标和值一致 | 24,643,965 |

### 当天下午的每拷贝 ChIP 剖面与重跑

- **17:14:49** 三种修饰的首次 computeMatrix 均启动。初次日志仅记录启动，留档在 `F/chip_profile_per_copy/initial_attempt/`，未记录退出码或明确终止原因。
- **17:21:32** 三种修饰重跑，调用 `F/chip_profile_per_copy/run_profile.sh` 和 `F/chip_profile_per_copy/compute_matrix_mean.py`。该 Python 封装使用 NumPy 前缀和计算有限数据的均值，对非有限数据或非 mean 模式回退到原 deepTools 实现。脚本内置与原实现对照的自检，有限值测试容差为 rtol 1e−9、atol 1e−10；未找到独立自检执行日志。
- 输入是 BW2 每种修饰四个材料的每拷贝 RRPM 轨道，逐轨道路径见 `F/chip_profile_per_copy/tracks.tsv`。复用 11 月 25 日的 A 亚基因组 BED，`--binSize 50 --missingDataAsZero --sortRegions keep`，单修饰计算参数为 1 个 computeMatrix worker。K43 27,134 个区间，峰中心 ±2 kb；K273 16,425 个和 K92QIE 27,312 个区间，峰体缩放到 2 kb、两侧各 5 kb。用 `plotProfile --averageType mean` 对区间求均值。
- **17:24:17** H3K4me3 和 H3K27me3 完成，**17:25:45** H3K9me2 完成，三者都有 `*.matrix.gz`、`*.matrix_regions.bed` 和剖面 PDF、PNG、TSV。三组完成标志见 `F/chip_profile_per_copy/COMPLETE` 与 `run.log`。运行日志记录 deepTools computeMatrix 3.5.5；`E` 的补记快照为 Python 3.11.16、NumPy 1.26.4，历史进程所用解释器补丁版未直接记录。

## 主要输出文件

- `W/BW2/` 的 12 个 `*.per_copy_RRPM.mean.bw` 和 3 份 `*_per_copy_manifest.tsv`。
- `F/chip_profile_per_copy/` 的 3 套矩阵、剖面数据、PDF、PNG，以及 `tracks.tsv`、`parameters.tsv`、`run.log` 和 `COMPLETE`。

## 下一步计划

1. 使用清单中的材料和修饰对应关系定位每拷贝轨道。

---

生成/补记：2026-11-27 17:54（北京时间）；状态截至：2026-11-27 17:50（北京时间）。作业时刻以调度记录或文件时间为据，提交文件时间为近似值。
来源：`W/BW2/` 三份每拷贝校验清单、`B/Merged/RRPM/` 的输入路径及 `F/chip_profile_per_copy/` 的运行日志、清单和完成标志。
