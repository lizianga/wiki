# Wiki Log

Append-only chronological record of wiki operations.

## [2026-04-27] ingest | AgenticRAG 扫地机器人数据集（6 文档）

- **Source**: 用户提供 `E:/AgenticRAG/data` 目录
- **Raw**: `raw/agentic-rag-robot-vacuum/`（6 文件：1 PDF + 5 TXT，含 PDF 转换文本）
- **Pages created**:
  - Sources（6）：`robot-vacuum-100q-pdf`、`robot-vacuum-100q-v2`、`sweep-mop-combo-100q`、`troubleshooting-200`、`maintenance-200`、`buying-guide-200`
  - Concepts（10）：`robot-vacuum`、`sweep-mop-combo`、`navigation-tech`、`obstacle-avoidance`、`suction-power`、`mopping-system`、`auto-empty-station`、`auto-wash-dock`、`consumables-maintenance`、`sensors`、`error-codes`
  - Topics（5）：`buying-guide`、`troubleshooting-playbook`、`maintenance-schedule`、`pet-household-optimization`、`large-home-strategy`
- **Pages updated**: `index.md` — 添加 6 来源、10 概念、5 主题
- **Notes**: 大型 RAG 数据集 ingest，6 份源文档共 ~700 条 Q&A/结构化条目，涵盖**概念-使用-排错-维护-选购-场景**全栈。提取了导航技术对比、参数门槛、耗材周期、报警速查、异响诊断、宠物/大户型场景化策略等核心结构化知识。PDF 通过 pdftotext 提取。

## [2026-04-27] ingest | 直播复盘页面指标-字段-接口汇总

- **Source**: 用户直接提供的业务规格文档
- **Raw**: `raw/live-review-spec.md`
- **Pages created**:
  - `wiki/sources/live-review-spec.md` — 来源摘要
  - `wiki/entities/live-review-system.md` — 直播复盘系统实体页
  - `wiki/concepts/live-streaming-metrics.md` — 直播核心指标体系概念页
  - `wiki/topics/live-review-api.md` — 接口架构主题页
- **Pages updated**:
  - `index.md` — 添加1来源、1实体、1概念、1主题
- **Notes**: 大型业务文档 ingest，提取了4个维度（GMV/利润/流量/转化）的完整指标体系、41个接口的分层架构、抖音/快手平台差异。建立了大量交叉引用。

## [2026-04-27] ingest | 机器学习简介 - 菜鸟教程

- **Source**: https://www.runoob.com/ml/ml-intro.html
- **Raw**: `raw/ml-intro-runoob.md`
- **Pages created**:
  - `wiki/sources/ml-intro-runoob.md` — 来源摘要
  - `wiki/concepts/machine-learning.md` — 机器学习概念页
- **Pages updated**:
  - `index.md` — 添加来源及概念条目
- **Notes**: 系统性ML入门内容，提取了工作流程、三大类型（监督/无监督/强化学习）及核心概念。文中建立的wikilink（监督学习、无监督学习、强化学习、深度学习、损失函数、梯度下降等）待后续来源展开为独立概念页。

## [2026-04-27] ingest | 文章 - 搜狗百科词条

- **Source**: https://baike.sogou.com/v136404.htm
- **Raw**: `raw/wen-zhang-sogou-baike.md`
- **Pages created**:
  - `wiki/sources/wen-zhang-sogou-baike.md` — 来源摘要
  - `wiki/entities/wen-zhang.md` — 人物实体页
- **Pages updated**:
  - `index.md` — 添加来源及实体条目
- **Notes**: 首篇文章录入，涉及演员文章完整的职业生涯、获奖记录和个人生活。文中提及马伊琍、姚笛、中央戏剧学院等实体待后续来源补充。
