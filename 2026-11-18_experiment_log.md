# 实验日志 2026-11-18

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-18（周三） |
| 项目 | K92QIE 拆分和 per-copy 差异分析；RNA、ATAC、BS、INPUT CPM 试跑 |
| 今日目的 | 核对 K92 多级拆分的覆盖与计数，并为 45 个非 ChIP 修饰样本生成 10 bp CPM 轨道。 |
| 运行目录 | `W=/share/home/cpliu25/001.work`；`D=/share/home/cpliu25/001.work/Ding`；`E=/share/home/cpliu25/miniconda3/envs/analy1`；`RE=/share/home/cpliu25/GPT/envs/rnaseq` |
| 运行概况 | K92QIE 计数、RRPM 与 8 个差异比较成功；45 个 CPM 任务中 4 个失败样本重试完成。 |

## 今日操作

### K92QIE

1. **22:25** 写出子峰 BED、父子映射及拆分摘要，时间来自文件记录。
2. **22:40–22:46** 验证区间、完成 10 样本计数、每拷贝 RRPM 和 A/C 各 4 个 DESeq2 比较。

### CPM 轨道

1. **23:13–23:54** 两次运行中止。后续主批 45 个任务有 4 个失败，重试批完成这 4 个 RNA 样本。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| 拆分入口路径未记录 | 未记录 | BED、父子映射和参数见 `D/ChIP_diff_peak/merged_peaks/K92QIE/split_summary.json` |
| `D/K92QIE_per_copy/raw_read_counts/run/count_k92qie.py` | 不适用（非 Git） | K92QIE 计数与交叉校验 |
| `D/K92QIE_per_copy/run/quantify_and_deseq2.py` | 不适用（非 Git） | K92QIE RRPM／DESeq2 |
| `D/K92QIE_per_copy/DESeq2/parameter_manifest.tsv` | 不适用（非 Git） | 8 个逐比较 R 脚本的绝对路径列 R_script |
| `W/BW/logs/coverage_cpm.u0pzfsFp/convert.py` | 不适用（非 Git） | 当前可定位的 CPM 脚本；后续各批次存日志和缓存，源码快照未核实 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| K92QIE 计数 | 42555793 | 未记录 | 成功 | 22:44（调度输出） | agent-ARM-26 | `D/K92QIE_per_copy/raw_read_counts/run/logs/dsub.out` |
| K92QIE RRPM／DESeq2 | 42555959 | 未记录 | 成功 | 22:46 | agent-ARM-32 | `D/K92QIE_per_copy/run/dsub.out` |
| CPM 两次尝试 | coverage_cpm.u0pzfsFp／coverage_cpm.DHgRVFYP | 未记录 | 已终止，退出码 143 | 23:13／23:31（文件时间） | 未记录 | 各目录 `run.log`、`exit_code` |
| CPM 主批／重试 | coverage_cpm.nN0CmOeK／coverage_cpm_retry.SpM8DIep | 未记录 | 41/45 成功；4/4 重试成功 | 23:49／23:54（校验文件时间） | 未记录 | `W/BW/logs/coverage_cpm.nN0CmOeK/validation.tsv`、`W/BW/logs/coverage_cpm_retry.SpM8DIep/validation.tsv` |

## 环境信息

- 计数 provenance 记录 bedtools 2.31.1。`RE` 补记快照为 R 4.4.3、DESeq2 1.46.0；`E` 为 deepTools 3.5.5、pyBigWig 0.3.22、Python 3.11.16。CPM 和 DESeq2 的完整运行时版本及 dsub 版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| K92QIE | 拆分 | 按 K43/K273 支持峰、ZS11RS3 基因与 TE 边界及均匀切分形成子区间，最大 5,000 bp，注释切点两侧严格 >1,000 bp |
| K92QIE | 计数和模型 | 默认 multicov；以 raw count 建模，应用 spike-in 和拷贝数 size factor；padj <0.05、绝对 log2FC ≥1、组均值 RRPM ≥1 |
| CPM | 范围 | RNA、ATAC、BS、INPUT；10 bp |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| K92QIE | 父区间／子区间 | 53,496／88,812（A 27,312、C 61,500） | `D/K92QIE_per_copy/BED_validation.json` |
| K92QIE | 拆分前后覆盖；未拆区间计数匹配 | 均为 216,307,185 bp；41,836 个区间的全部 10 个样本匹配 | `D/K92QIE_per_copy/BED_validation.json`、`D/K92QIE_per_copy/raw_read_counts/run/provenance.json` |
| K92QIE | 完成比较数 | A 4，C 4 | `D/K92QIE_per_copy/run/dsub.out` |
| CPM | 主批与重试合计完成 | 45 个样本 | 主批和重试的 validation.tsv |

- CPM 主批失败样本为 BnRS-508、509、513、515；四个重试均成功。K92QIE 为单独子峰集，比较前应对齐父子映射。

## 主要输出文件

- `D/ChIP_diff_peak/merged_peaks/K92QIE/`，子峰及映射。
- `D/K92QIE_per_copy/raw_read_counts/K92QIE_raw_read_counts.tsv`、`D/K92QIE_per_copy/RRPM/`、`D/K92QIE_per_copy/DESeq2/`。
- `W/BW/logs/coverage_cpm.nN0CmOeK/validation.tsv` 与对应重试表，列有轨道输出路径。

## 下一步计划

1. 生成 RNA RRPM 与明确延伸读段的 ATAC CPM 轨道，并用其计算分亚基因组相关性。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-18 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：K92QIE 拆分摘要、计数 provenance、调度输出、CPM 运行及校验日志。
