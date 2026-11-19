# 实验日志 2026-11-17

## 基本信息

| 字段 | 内容 |
|---|---|
| 日期 | 2026-11-17（周二） |
| 项目 | ZS11RS3 GTF 转换、RNA 配对片段定量与 RRPM 系数 |
| 今日目的 | 将 ZS11RS3 注释转换为 GTF，生成 15 个 RNA 样本的基因原始计数，留存每样本 RRPM 缩放系数。 |
| 运行目录 | `D=/share/home/cpliu25/001.work/Ding`；`G=/share/home/cpliu25/003.gene/ZS11_last` |
| 运行概况 | GTF 和 featureCounts 均验证成功；本日可核验的 RNA RRPM 产物为系数表。 |

## 今日操作

1. **15:31–15:35** 将 ZS11RS3 GFF3 转为 GTF，并核对基因和参考 contig。
2. **15:46–15:56** 按合并 GTF 对 15 个 RNA BAM 做反向链配对片段计数。
3. **15:59–16:02** 整理原始矩阵及样本 RRPM 系数，时间来自文件记录。

## 代码版本（逐脚本）

已定位的分析目录未发现 Git 工作树。脚本表中清单文件用于定位逐比较脚本。

| 脚本文件 | Commit | 改动说明 / 提交日期 |
|---|---|---|
| `D/RNA/annotation/run_gffread/run.sh` | 不适用（非 Git） | GFF3 转 GTF |
| `D/RNA/annotation/run_gffread/verify_gtf.py` | 不适用（非 Git） | GTF 校验 |
| `D/RNA/counts/run_featureCounts/run_featurecounts.py` | 不适用（非 Git） | featureCounts 入口与结果验证 |

## 运行编号 / 状态

| 样品/任务 | Job ID / 本地标识 | 提交时间 | 状态 | 完成时间 | 节点 | 验证依据 |
|---|---|---|---|---|---|---|
| GFF3→GTF | 42270439 | 未记录 | 成功 | 15:35 | agent-ARM-30 | `D/RNA/annotation/run_gffread/dsub.out` |
| RNA featureCounts | 42273269 | 未记录 | 成功 | 15:56 | fat-agent-ARM-02 | `D/RNA/counts/run_featureCounts/fat_arm.out` |

## 环境信息

- gffread 0.12.7（`D/RNA/annotation/gtf_validation.json`）；featureCounts 2.1.1（`D/RNA/counts/totalmRNA.txt` 表头）。Bash、Python、dsub 的运行时版本未记录。

## 主要参数 / 改动

| 任务 | 项目 | 内容 |
|---|---|---|
| GTF | 参考 | `G/ZS11RS3_annotation.gff3` 与 `G/001hebing/ZS11.ZH11.fasta.fai` |
| RNA | 计数 | `-t exon -g gene_id -p --countReadPairs -B -C -T 28 -s 2`，样本及 BAM 见 `D/RNA/counts/sample_manifest.tsv` |

## 初步结果 / 异常

| 样品/对象 | 指标（单位/分母） | 数值 | 证据 |
|---|---|---|---|
| RNA | 基因 × 样本 | 141,333 × 15 | `D/RNA/counts/featureCounts_validation.json` |
| RNA 样本 | 已分配比例范围，以各样本 featureCounts 汇报的总输入片段为分母 | 90.3%–94.3% | `D/RNA/counts/totalmRNA.featureCounts.log` |

- 这次实际命令参数见输出表头。11 月 10 日批次另有 MAPQ 和 primary 参数，比较两个批次时应分别使用各自的配置。

## 主要输出文件

- `D/RNA/annotation/ZS11RS3_annotation.gtf`、`D/RNA/counts/RNA_raw_counts.txt`、`D/RNA/counts/totalmRNA.txt.summary`。
- `D/RNA/RRPM/sample_factors.tsv`，RNA 缩放系数。

## 下一步计划

1. 使用 RNA 样本系数生成与 ChIP 归一化尺度相符的 10 bp 轨道。

---

生成/补记：2026-11-19 11:10（北京时间）；状态截至：2026-11-17 23:59（北京时间）。各操作与状态按当日可核验的日志回填。未保存调度结束字段时，表中的时间取最后成功记录或调度输出文件时间，精确提交时刻以状态表为准。
来源：`D/RNA/annotation/gtf_validation.json`、`D/RNA/counts/featureCounts_validation.json`、`D/RNA/RRPM/sample_factors.tsv`。
