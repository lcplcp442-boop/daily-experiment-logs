# 实验日志 2026-12-16

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 日期 | 2026-12-16（周三） |
| 项目 | BS 扣除后甲基化重算 |
| 今日目的 | 以剔除 Step08 区间的最终 BAM 为输入，获得四个样本在 CG、CHG 和 CHH 背景下的甲基化水平，建立后续差异甲基化分析的输入清单。 |
| 运行目录 | 下文相对路径以 `/share/home/cpliu25/ZS11_BRBAA/` 为根。按复核时位置列出，历史日志中的 002zhikong 对应现 001zhikong。 |
| 运行概况 | 4 条当日相关调度记录，另见文件及日志证据。 |
| 最关键结果 | 4 个 calmeth 作业全部成功。各样本均有 SUCCESS 标记和双链统计，材料分组仍待确认。 |


## 今日操作

1. 核对 Last_reads.tsv 与 BAM 路径，按 90、91、99、100 顺序提交四个作业。
2. 16:41 启动重算。分别检查各样本 calmeth.log 结束标记和 methratio、methlog、三种背景的 loci 文件。
3. 按 methlog 的 Strand +- 段提取两链合计比例。17:01 建立 00_inputs 链接，保留 before_BED 用于前后对比。

## 代码版本（逐脚本）

| 脚本文件 | Commit | 用途 |
| --- | --- | --- |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/results_V1_bed_excluded/05.Methylation/run.sh` | 未记录 | 调用calmeth及验证输出 |
| `/share/home/cpliu25/ZS11_BRBAA/001zhikong/BS/bs_calmeth_return_fix/bin/calmeth` | 未记录 | 本地修复版可执行文件 |

## 运行编号 / 状态

| 任务 | Job_ID | 开始时间 | 状态 | 当日完成时间 | 节点 | 依据 |
| --- | --- | --- | --- | --- | --- | --- |
| calmeth 90 | 43570115 | 12/16 16:41:18 | SUCCEEDED | 16:53:30 | agent-ARM-35 | djob |
| calmeth 91 | 43570116 | 12/16 16:41:18 | SUCCEEDED | 16:53:57 | agent-ARM-35 | djob |
| calmeth 99 | 43570117 | 12/16 16:41:18 | SUCCEEDED | 16:45:34 | agent-ARM-35 | djob |
| calmeth 100 | 43570118 | 12/16 16:41:18 | SUCCEEDED | 16:43:43 | agent-ARM-35 | djob |

## 环境信息

BatMeth2 总包版本未记录。修复版 calmeth 位于 001zhikong/BS/bs_calmeth_return_fix/bin/calmeth，复核时 SHA-256 为 f9f2b3846dba9709a4dda885324bc303ae7a22baa1434609e7bad53baef20f77。

## 主要参数 / 改动

参考 /share/home/cpliu25/003.gene/ZS11_last/001hebing/ZS11.Lambda.fa。参数 -Q 20 -c 5 --maxcoverage 500 -R 200 -n 0.10 -nC 1 -s 50000。每个样本独立输出，检查 Done and release memory! 和五个非空结果后写入 SUCCESS。

## 初步结果 / 异常

| 样本 | 扣除后reads | 总mC | CG | CHG | CHH |
| --- | --- | --- | --- | --- | --- |
| BnBS-90 | 122235079 | 11.839412% | 48.817641% | 17.881374% | 3.856001% |
| BnBS-91 | 127055654 | 11.784324% | 48.720436% | 17.752443% | 3.793170% |
| BnBS-99 | 42843227 | 8.445530% | 37.631847% | 10.425459% | 2.617946% |
| BnBS-100 | 20458221 | 8.370299% | 37.092864% | 10.339884% | 2.683247% |

比例取自两链合计的甲基化计数与对应覆盖计数之比。reads 数用于追踪输入规模，不作为甲基化比例分母。尚未进行分组显著性检验。

## 主要输出文件

- `001zhikong/BS/results_V1_bed_excluded/05.Methylation/jobs.txt`
- `001zhikong/BS/results_V1_bed_excluded/05.Methylation/BnBS-*/calmeth.log`
- `001zhikong/BS/results_V1_bed_excluded/05.Methylation/BnBS-*/*.methlog.txt`
- `001zhikong/BS/results_V1_bed_excluded/05.Methylation/BnBS-*/*.methratio.txt`
- `002work/BS/samples.tsv`
- `002work/BS/README.md`

## 下一步计划

确认材料分组，比较屏蔽前后覆盖度及可用位点，再确定差异甲基化区域分析的样本对照。

---

补记于 2026-12-18（北京时间），按 2026-12-16 日末截取任务状态。来源为 djob、上述脚本、运行日志和结果文件。文件修改时间仅用于定位产物，未据此推定提交时间。
