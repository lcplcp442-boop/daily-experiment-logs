# 实验日志 2026-11-16

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-16（周一） |
| 项目 | K92 TE 子峰、ChIP per-copy 定量与差异分析；ZS11RS3 基因名单归档 |
| 今日目的 | 完成 K92 子峰重计数、ChIP 每拷贝归一化与 A/C 各 12 个比较，同时归档四类已验证的 RS3 基因。 |
| 运行目录 | `D=/share/home/cpliu25/001.work/Ding`；`G=/share/home/cpliu25/003.gene/ZS11_last`；`RE=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | K92 计数、RRPM、24 个 ChIP DESeq2 比较均成功，四类名单及复现包已留档。 |

## 今日操作

### ChIP per-copy

1. **16:15–16:33** 对现有 306,771 个 K92 TE 子峰计数，并与未拆峰的原矩阵核对。
2. **17:41–18:10** 生成并验证 6 份样本 RRPM 和 6 份材料均值。
3. **22:25／22:41** A、C 各 12 个差异比较完成。

### 四类 RS3 基因

1. **22:03–22:05** 对照原名单顺序、既有核验输入及参考 SHA-256，重建四份结果名单和复现包；时刻来自文件记录。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `D/ChIP_diff_peak/raw_read_counts/K92_TE_split_count_run/count_k92_te_split.py` | 不适用（非 Git） | TE 子峰重计数 |
| `D/RRPM/run/calculate_rrpm.py` | 不适用（非 Git） | 样本 RRPM 与 per-copy RRPM |
| `D/RRPM/run_group_average/calculate_group_averages.py` | 不适用（非 Git） | 按材料求均值 |
| `D/DESeq2/A_per_copy/run/run_prepared_scripts.py` | 不适用（非 Git） | A 比较入口 |
| `D/DESeq2/C_per_copy/run/run_prepared_scripts.py` | 不适用（非 Git） | C 比较入口 |
| `D/DESeq2/A_per_copy/scripts/parameter_manifest.tsv` | 不适用（非 Git） | A 逐比较 R 脚本绝对路径列 R_script |
| `D/DESeq2/C_per_copy/scripts/parameter_manifest.tsv` | 不适用（非 Git） | C 逐比较 R 脚本绝对路径列 R_script |
| `G/003coregene/process/ZS11RS3_mapping_process.tar.gz` 内 `ZS11RS3_reproduce/sequence_verification/run_sequence_review.sh`、`run_extended_review.sh`、`verify_with_synteny.py`、`run_independent_blast.sh` | 不适用（非 Git） | 历史序列核验的包内脚本，见同目录 README |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| K92 TE 计数 | 41701759 | 未记录 | 成功 | 16:33 | agent-ARM-35 | `D/ChIP_diff_peak/raw_read_counts/K92_TE_split_count_run/logs/dsub.out` |
| RRPM／材料均值 | 41733904／41749619 | 未记录 | 成功 | 17:41／18:10 | agent-ARM-39／agent-ARM-19 | `D/RRPM/run/dsub.out`、`D/RRPM/run_group_average/dsub.out` |
| A／C per-copy DESeq2 | 41904691／41908539 | 未记录 | 成功 | 22:25／22:41 | agent-ARM-20／agent-ARM-17 | `D/DESeq2/A_per_copy/run/dsub.out`、`D/DESeq2/C_per_copy/run/dsub.out` |
| RS3 名单归档 | 未记录 | 不适用 | 完成 | 22:05（文件时间） | 未记录 | `G/003coregene/process/README.md` |

## 环境信息

- K92 作业 provenance 记录 bedtools 2.31.1。DESeq2 启动器指定 `RE/bin/Rscript`，补记快照 R 4.4.3、DESeq2 1.46.0。历史 RS3 序列核验的 README 记录 minimap2 2.31，历史 BLASTn、Python 运行时及 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| ChIP per-copy | 模型与阈值 | 整数 raw count，design 为 ~ group，spike-in 与拷贝数决定 size factor，关闭 independent filtering；padj <0.05、绝对 log2FC ≥1、组均值 RRPM ≥1 用于存在判定 |
| 四类 RS3 基因 | 参考版本 | 来源 HZAU ZS11 v0，目标 ZS11RS3；沿用原分类与顺序，按参考 SHA-256 确认复用 |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| ChIP per-copy | K92 子峰／未切分且各样本计数匹配 | 306,771／41,836 | `D/ChIP_diff_peak/raw_read_counts/K92_TE_split_count_run/provenance.json` |
| ChIP per-copy | A／C 成功比较数 | 12／12 | `D/DESeq2/{A,C}_per_copy/run/dsub.out`（花括号表示两个目录） |
| 四类 RS3 基因 | core／softcore／dispensable／private | 26,157／20,016／35,367／11,465，共 93,005 个确认 ID | `G/003coregene/process/README.md` |

- 历史基因序列比对的原始 PAF 和作业日志未随归档保留。基因名单本日证据为参考校验值、逐行复核及复现包。R 脚本文件时间晚于部分当日作业完成时间，表中的路径指当前留档版本。

## 主要输出文件

- `D/ChIP_diff_peak/raw_read_counts/K92_TE_split_raw_read_counts.tsv`、`D/RRPM/`、`D/DESeq2/A_per_copy/results/`、`D/DESeq2/C_per_copy/results/`。
- `G/003coregene/results/` 和 `G/003coregene/process/ZS11RS3_mapping_process.tar.gz`。

## 下一步计划

1. 保留 TE 子峰版本及 per-copy 输出，供后续与 QIE 拆分版本复核。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-16 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`D/ChIP_diff_peak/raw_read_counts/K92_TE_split_count_run/provenance.json`、`D/RRPM/validation.json`、DESeq2 调度输出、`G/003coregene/process/README.md`。
