---
title: 复盘接口架构
created: 2026-04-27
updated: 2026-04-27
sources: "[[live-review-spec]]"
tags: [API, 接口, 架构, 直播, 复盘]
---

# 复盘接口架构

[[live-review-system]] 的后端接口体系，共 41 个接口，按功能分为 4 个层级。

## 接口分层

### 1. 复盘管理层（13 个接口）

前缀：`/data-review-web/review/management/`

| 序号 | 路径 | 用途 | 方法 |
|------|------|------|------|
| 1 | `getReviewSummaryReport` | 核心指标卡片（GMV+利润双视角） | GET |
| 2 | `getGmvData` | GMV 视角完整指标表（含环比/同比） | GET |
| 3 | `getProfitData` | 利润视角完整指标表（含成本构成） | GET |
| 4 | `getRoomReviewTrendData` | 前10场复盘趋势折线图 | GET |
| 5 | `getHourDataAnalyzeList` | 小时分析数据 + Explain 峰值定位 | GET |
| 6 | `getUserPortraitData` | 用户画像（看播+成交双维度） | GET |
| 7 | `getDouyinTransformationAnalyzeData` | 抖音转化分析 | GET |
| 8 | `getKuaishouTransformationAnalyzeData` | 快手转化分析 | GET |
| 9 | `getRoomFlowAnalyzeList` | 多场次流量对比 | GET |
| 10 | `getRoomTransformationRateList` | 直播转化率对比 | GET |
| 11 | `getLotteryAnalyzeList` | 福袋效果分析 | GET |
| 12 | `getGoodsAnalyzeList` | 货品分类/类目/商品分析 | GET |
| 13 | `violation/list` | 违规记录列表 | GET |

**写操作接口**：

| 路径 | 用途 |
|------|------|
| `violation/save` | 违规归因保存 |
| `violation/export` | 违规数据导出 |
| `violation/dropDownBox` | 违规归因下拉选项 |
| `teamwork/getTeamworkSummaryList` | 团队合作事项列表 |
| `teamwork/saveTeamworkSummary` | 团队合作事项保存 |
| `tableSummary/getTableSummaryList` | 模块笔记列表 |
| `tableSummary/saveTableSummary` | 模块笔记保存 |

### 2. 实时看板层（7 个接口）

前缀：`/data-review-web/api/zhibo/live/check/`

| 序号 | 路径 | 用途 |
|------|------|------|
| 27 | `index/data` | 整场复盘整体看板（50+指标） |
| 28 | `hour/data` | 小时报趋势 |
| 29 | `flow/conversion/data` | 流量转化数据（四来源） |
| 30 | `flow/conversion/pie/chart/data` | 流量饼图 |
| 31 | `user/portrait/data` | 分钟级用户画像 |
| 32 | `high/transformation/data` | 高转化品 |
| 33 | `high/sale/low/commission/data` | 高销低佣品 |
| 41 | `list/index` | 整场复盘列表页 |

### 3. 商品数据层（4 个接口）

前缀：`/data-review-web/api/zhibo/room/data/`

| 序号 | 路径 | 用途 |
|------|------|------|
| 21 | `liveInfoData` | 直播间基础信息（含信用分） |
| 23 | `goodData` | 商品复盘数据列表 |
| 24 | `goodData/queryBuild` | 商品查询条件构建 |
| 25 | `sum/goodData` | 商品数据汇总 |
| 26 | `export` | 商品数据导出 |

### 4. 直播回放层（6 个接口）

前缀：`/data-review-web/live/playback/`

| 序号 | 路径 | 用途 |
|------|------|------|
| 34 | `videosAndLives` | 回放视频与直播流列表 |
| 35 | `liveTrend` | 分钟级趋势数据（互动+成交+流量） |
| 36 | `comments` | 评论数据流 |
| 37 | `reviewNote/list` | 回放复盘笔记列表 |
| 38 | `reviewNote/save` | 回放复盘笔记保存 |
| 39 | `violations` | 回放违规记录 |
| 40 | `goods/detail` | 回放商品详情 |

## 接口命名规范

```
/data-review-web/{module}/{resource}/{action}

module:
  - review/management  → 复盘管理（事后分析）
  - api/zhibo          → 实时数据（直播中/整场）
  - live/playback      → 直播回放（分钟级）

action:
  - get{Entity}Data    → 查询数据
  - get{Entity}List    → 查询列表
  - save{Entity}       → 保存/提交
  - export             → 数据导出
```

## 平台差异化

部分接口区分抖音和快手：

| 功能 | 抖音 | 快手 |
|------|------|------|
| 转化分析 | `getDouyinTransformationAnalyzeData` | `getKuaishouTransformationAnalyzeData` |
| 曝光指标 | `dyRoomExposureNum` | `ksItemClickUv` |
| 互动指标 | `interactiveRate`（互动率） | `commentsOnRate`（评论率） |
| 粉丝团 | `newFansGroupNum`（加团） | — |

## Connections

- 所属系统：[[live-review-system]]
- 指标定义：[[live-streaming-metrics]]
