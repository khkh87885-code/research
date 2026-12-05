# Cross-dataset evaluation of fixed thresholds and equal review budgets for breast ultrasound segmentation quality control

作者：兰昊泽（Haoze Lan，第一作者兼通讯作者）、Ziyuan Zhu（第二作者）；两位作者均署名重庆医科大学人工智能医学学院。第一作者 ORCID：[0009-0008-5089-5902](https://orcid.org/0009-0008-5089-5902)。研究比较两种基于 Segment Anything Model（SAM）的复核评分，并考察在 BUS-BRA 开发集锁定的阈值在内部留出集和 BrEaST 外部队列上的表现。

| 队列 | 纳入患者 | 初始分割 Dice < 0.70 |
| --- | ---: | ---: |
| BUS-BRA 开发 | 213 | 24 |
| BUS-BRA 内部留出 | 851 | 93 |
| BrEaST 外部测试 | 252 | 16 |

每位纳入患者固定使用一张图及对应参考掩膜。正式验证共 1,103 例。40 例预实验来自开发集。评分和复核均在回顾性模拟中进行。

## 当前投稿文件

2026 年 12 月 5 日更新的 IMA Research Article 投稿包。主稿 Methods 包含完整 AI 使用披露。

[主稿 Word](submission/IMA_Submission/IMA_Manuscript.docx) · [主稿 PDF](submission/IMA_Submission/IMA_Manuscript.pdf) · [投稿信](submission/IMA_Submission/IMA_Cover_Letter.pdf) · [补充材料 PDF](submission/IMA_Submission/IMA_Supplementary_Material.pdf) · [补充数据 ZIP](submission/IMA_Submission/IMA_Supplementary_Data.zip) · [全部文件与上传说明](submission/IMA_Submission/README.md)

[原始研究归档](https://github.com/khkh87885-code/research/tree/592566b4c5f39e261c676eb034139a974e9cdfd5) · [扩展证据归档](https://github.com/khkh87885-code/research/tree/6a7da8181db6ba3db0bb9fa8bef628f284791b2e)

## 六例真实预测轮廓：已完成

[两页A4轮廓图](experiments/six_case_replay_v1/reports/six_case_contours_A4.pdf) · [中文核验报告](experiments/six_case_replay_v1/reports/six_case_replay_report_zh.pdf) · [逐例对照与复现](experiments/six_case_replay_v1/README.md) · [完整结果包](experiments/BMT_six_case_replay_v1.zip)

2026-11-06已取得与原SAM ViT-B检查点SHA-256完全一致的375,042,383字节权重，并实际完成六例CPU重放，保存6个NPZ内的30张预测掩膜。12个A/B复核决定与6个低质量标签全部匹配；初始参考Dice最大绝对差0.0000961064。总墙钟59.419秒，峰值RSS约3.15GiB。真实预测轮廓与独立核验均已交付，原研究评分和H1–H3保持不变；本轮CPU数组按新运行标注，不能声称为原CUDA数组的逐像素恢复。

## 云端补充验证：2026-11-06

[中文执行报告 PDF](experiments/cloud_validation_v1/reports/BMT_cloud_validation_report_zh.pdf) · [Word](experiments/cloud_validation_v1/reports/BMT_cloud_validation_report_zh.docx) · [方案、代码与完整结果](experiments/cloud_validation_v1/README.md) · [完整包 ZIP](experiments/BMT_cloud_validation_v1.zip)

已在2核CPU配额、8GiB内存的当前主机执行完整8预算扫描、3路线各10,000次患者bootstrap，以及5,000次诊断构成分解。原预设H1–H3与评分保持不变；本轮为事后探索性分析。方法比较随规则和预算变化；全开发/测试重采样下原方向严格反转出现30.94%，这是经验频率，不是总体概率或p值。诊断分解为描述性分账。未运行新模型推理、未新增独立患者。详细条件、输入哈希和固定源提交复现方法见目录README。

## 文件索引

| 内容 | 位置 |
| --- | --- |
| 研究问题、假设、统计计划 | [冻结时的实验方案](planning/formal_experiment_protocol.md) · [阈值锁定记录](planning/formal_validation_threshold_lock.json) · [论文结构](planning/manuscript_plan.md) |
| 原始公开影像、掩膜、标注和数据来源 | [数据说明与使用条款](data/README.md) · [BUS-BRA](data/raw/BUS-BRA) · [BrEaST](data/raw/BrEaST) · [原始病例清单](data/manifests) |
| 原始试验记录、逐例评分和统计结果 | [单例检查](experiments/results) · [40 例预实验](experiments/pilot_40) · [213 例开发](experiments/development_213) · [1,103 例验证](experiments/formal_validation) · [主要统计](experiments/formal_validation_statistics.json) · [补充统计](experiments/supplementary_validation_statistics.json) |
| 两条复现路线及复跑记录 | [可运行复现包](reproducibility/README.md) · [复现核对结果](reproducibility/verification.json) · [留档复跑记录](experiments/replication) |
| 英文论文和图表 | [当前 IMA 投稿包](submission/IMA_Submission/README.md) · [研究图件与审查记录](figures) |

## 复现

从仓库根目录进入复现包，使用 Python 3.12.14 及其标准库重新计算归档评分。

~~~sh
cd reproducibility
python -B reproduce.py analyze --output replay_records
~~~

[复现说明](reproducibility/README.md)同时记录了从官方压缩包和 SAM 权重重新运行推理的方法、环境及输入校验。此前的图像复跑在 1,316 例上完成，归档核对记录列出逐例一致性。单次运行耗时单独记录。

[数据目录](data/README.md)保存了原包内的原始文件及精确下载版本。图像评分入口按原包字节计算校验值，需使用来源提供的完整压缩包。experiments/ 和 figures/source/ 中的历史脚本保留了运行时路径和依赖设置，便于核查原流程。独立复现入口在 reproducibility/。
