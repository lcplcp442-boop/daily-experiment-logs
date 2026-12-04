# 实验日志 2026-12-04

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-12-04（周五） |
| 项目 | 五材料 RNA 每拷贝 RRPM BigWig |
| 今日目的 | 把五种材料的 RNA 材料均值 RRPM 转成每拷贝轨道，使 RNA 可与已有 BW2 中的 ChIP 每拷贝轨道按统一单位查看，并校验输入输出。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`L=/share/home/cpliu25/001.work/BW/logs/RNA_per_copy_BW2_De6pfk`；`E=/share/home/cpliu25/miniconda3/envs/analy1` |
| 运行概况 | 1 项作业或操作，编号与核验状态见下表。 |
| 最关键结果 | 五条 RNA 每拷贝轨道均正式发布。AzC2 除以 1 并核对 SHA-256；其余四条逐区间核对共 31,060,383 条记录。 |

## 今日操作

1. **10:51:54** 提交作业 43348101，读取 `W/BW/Merged/RRPM/` 中五个 RNA 均值 BigWig，分别按材料拷贝数转换。
2. **10:52:31** 完成校验并发布到 `W/BW2/`。所有输入文件经 inode、字节数和 mtime 复核，写入前检查目的文件不存在。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `W/BW/logs/RNA_per_copy_BW2_De6pfk/generate.py` | 未记录 | 区间信号转换、核验、原子发布单文件并对批次失败作回退 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| RNA 每拷贝轨道 | 43348101 | 10:51:54 | 成功，退出码 0 | 10:52:31 | agent-ARM-35 | `W/BW/logs/RNA_per_copy_BW2_De6pfk/job.out` |

## 环境信息

- 代码使用 Python 和 pyBigWig；`E` 补记快照为 Python 3.11.16、pyBigWig 0.3.22。未找到计算节点独立版本输出，dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| 资源 | 调度 | 4 CPU、8,192 MB；4 个 worker |
| 信号与分区 | 输入、除数和检查 | 原材料 RNA RRPM 均值；AzC2 除以 1，AzAz、C2C2、AzAzC2C2、ZS11 除以 2。按 500,000 bp 窗口读取区间，缩放轨道核对染色体、每个区间起止及其值，相对误差阈值 1e−7 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| AzAz | 除数／已验证区间数 | 2／4,673,941 | `L/verified.json` |
| AzC2 | 除数／校验办法 | 1／源和输出 SHA-256 一致 | `L/verified.json` |
| AzAzC2C2 | 除数／已验证区间数 | 2／9,437,759 | `L/verified.json` |
| C2C2 | 除数／已验证区间数 | 2／5,899,066 | `L/verified.json` |
| ZS11 | 除数／已验证区间数 | 2／11,049,617 | `L/verified.json` |

### 发布与校验位置

输出命名 `W/BW2/<material>.RNA.per_copy_RRPM.mean.bw`，源文件命名 `W/BW/Merged/RRPM/<material>.RNA.RRPM.mean.bw`。五条都校验成功后才从运行目录建立最终硬链接；脚本在发布异常时仅撤回本批已创建的链接。AzC2 的 SHA-256 为 `19ba7afefb46f62c78d84ee9231a0b29cf613988111230205e9c1452873e204e`。

## 主要输出文件

- `W/BW2/` 下 AzAz、AzC2、AzAzC2C2、C2C2 和 ZS11 五条 RNA 轨道，`L/verified.json`、`L/submission.txt` 和 `L/job.out`。

## 下一步计划

1. 后续联用 RNA 与 ChIP 轨道时，可通过 `L/verified.json` 核对 RNA 材料名和每拷贝除数。

---

生成/补记：2026-12-04 21:44（北京时间）；状态截至：2026-12-04 21:44（北京时间）。调度未留存精确时刻时，时间取作业回执、日志或产物文件时间。
来源：`L/generate.py`、`L/submission.txt`、`L/job.out`、`L/verified.json` 和 `W/BW2/`。
