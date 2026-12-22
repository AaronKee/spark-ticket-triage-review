# HER Hack-Astron #10 - 客服工单分拣复核台


一句话：一台 2017 年的 8GB 轻薄本，不联网、不调任何云端 API，用 SparkACEHarness 跑 Spark-X2.6-1.7B，把 24 条混着假紧急、VIP 冻结、重复扣款的中文客服工单，做成一张带「必须人工复核」清单的 Excel——不只给分类，还告诉值班组长哪 21 条必须人看、为什么。

- 赛道：Local support desk（主）· Run locally on your own hardware（兼）
- 官方赛题：https://github.com/XHToken/spark-ace-harness/issues/7
- 模型：XHToken/Spark-X2.6-1.7B-GGUF Q4_K_M（1.65 GB）
- Harness：XHToken/spark-ace-harness commit 9f77f678277b483671c6e49aefe53f853eefc379，runtime-v1 win32-x64，Vulkan
- 提交说明：HF 新号被限流无法开 Discussion；运营符芳菊于 2026-12-22 在企微确认接受「公开 GitHub 仓库 + issue #7 登记」方案。HF 限流解除后补发 Discussion 并更新链接。

## 实测结果（对照手工答案键，24 条合成工单）

| 指标 | 结果 |
|---|---|
| 类别一致 | 18 / 24 |
| 紧急度一致 | 16 / 24 |
| 是否转人工一致 | 18 / 24 |
| 三项全对 | 11 / 24 |
| 进入人工复核清单 | 21 / 24 |
| 负向演练（改错 T-1002 一格） | 检出 2 条分歧 |

- 标准 harness 路径：24 条约 42 分钟（prefill 15-25 tok/s、decode 4.7-6.3 tok/s）。
- 快通道 A/B（直连 llama-server，关闭思考，temp=0）：242 秒，三项全对 9/24；倾向从「爱升级」翻为「爱省事」。快通道只作对照，交付仍以 v1 复核清单为准。
- 未做物理拔网线测试；推理全程本机、无任何云端 API 调用。

## 目录

- walkthrough.md — 完整图文教程（24 条工单、答案键、模型原始输出、指标与局限）
- data/workbook_sheet1.csv ~ sheet3.csv — 交付工作簿三页「总表」「必须人工复核」「口径与说明」的可读 CSV
- data/tickets.csv、data/answer_key.csv — 合成工单与手工答案键
- src/build_workbook.py — 由模型输出与答案键确定性生成三页工作簿
- results/batches.json — 模型 24 行原始输出
- demo/ — 实机截图、工作簿渲染视图与负向演练记录（图片亦见教程内 imgbb 链接）

## 贡献者与 AI 披露

- 人类：柯倩（Qian Ke）—— 选题、24 条工单与答案键设计、验收标准；LinkedIn https://www.linkedin.com/in/qian-ke-a81936402/ ；Hugging Face https://huggingface.co/Aaronkee
- AI 辅助：WorkBuddy 智能体完成本机环境部署、提示词、5 批调用、解析比对与工作簿脚本、教程初稿；人工负责设定验收标准与最终确认。AI 辅助在教程正文逐项说明。

所有工单与数据均为合成样例，不含任何真实客户信息；本仓库不含任何密钥、Cookie 或本机临时令牌。
## 当前仓库文件说明

- `review_data.csv` — 24 条工单逐行复核总表（模型判定、手工答案键、一致/分歧、复核结论与复核原因；UTF-8，可直接逐行核对）。
- `README.md` — 本页。
- 实机截图、工作簿渲染图与完整指标见 [issue #7 登记评论](https://github.com/XHToken/spark-ace-harness/issues/7#issuecomment-7945600321) 中的 imgbb 图链；图文教程与复现脚本将陆续补齐到本仓库。
