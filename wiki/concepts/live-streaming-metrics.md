---
title: 直播核心指标体系
created: 2026-04-27
updated: 2026-04-27
sources: "[[live-review-spec]]"
tags: [直播, 电商, 指标, GMV, GPM, ROI, 转化率]
---

# 直播核心指标体系

直播电商领域使用的核心数据指标体系，来源于 [[live-review-system]] 复盘平台的指标定义。

## GMV 维度

| 指标 | 字段code | 含义 |
|------|----------|------|
| 付款GMV | `payAmt` / `payGmv` | 用户实际付款金额 |
| 成交GMV | `dealAmt` / `dealGmv` / `dealAmt` | 有效成交金额 |
| 退款率 | `rfdRate` | 退款占比 |
| 客单价 | `unitPrice` | 笔单价 = 付款GMV / 付款订单数 |
| GPM（千人分钟GMV） | `gpm` / `gpkm` | 每1000人观看1分钟产生的GMV |
| UV价值 | `uValue` / `payOrderUserValue` | 单UV产生的GMV |
| 单UV产出 | `payAmtPerUv` | 付款GMV / 总UV |
| 单UV成本 | `costPerUv` | 投放消耗 / 总UV |
| 单小时产出 | `payAmtPerHour` | 付款GMV / 直播时长 |

### GMV 公式分解

```
付款GMV = 总UV × 客单价 × 观看成交转化率
```

## 利润维度

| 指标 | 字段code | 含义 |
|------|----------|------|
| 总毛利 | `totalDealMargin` / `grossMarginTotal` | 成交GMV - 成本 |
| 毛利率 | `dealMarginRate` / `totalGrossMarginRate` | 毛利 / 成交GMV |
| 利润率 | `profitRate` | 净利润 / 收入 |
| ROI | `roi` / `deliveryRoi` | 投放产出比 |
| 投放占比 | `deliveryProportion` / `orderDeliveryAmountRate` | 投放消耗 / GMV |

### 利润成本构成

```
利润 = 毛利 - 投放消耗 - 货补成本 - 红包成本 - 福袋成本 - 其他成本
     = 小店毛利 - 商品佣金 - 坑位费 - 投放消耗 - ...
```

| 成本项 | 字段code |
|--------|----------|
| 商品佣金 | `goodsCommission` |
| 坑位费 | `pitFee` |
| 投放消耗 | `deliveryCost` / `deliveryAmount` |
| 货补成本 | `cargoCost` / `cargoAmount` |
| 红包成本 | `hongbaoCost` |
| 福袋成本 | `fudaiCost` |
| 其他成本 | `otherCost` |

## 流量维度

| 指标 | 字段code | 含义 |
|------|----------|------|
| 总UV | `totalUv` | 独立访客数 |
| 总PV | `totalPv` | 页面浏览量 |
| 最高在线人数 | `maxOnlineNum` / `maxUserNum` | 峰值在线 |
| 平均在线人数 | `avgOnlineNum` / `avgUserNum` | 均值在线 |
| 转粉率 | `turnFansRate` | 新增粉丝 / 观看人数 |
| 人均观看时长 | `avgViewTime` | 观看时长 / 观看人数 |

### 流量来源分类

| 来源 | 字段code | 说明 |
|------|----------|------|
| 自然流量 | `natureFlowUv` / `freeFlowValue` | 平台推荐、搜索等免费流量 |
| 付费流量 | `payFlowUv` / `paidFlowValue` | 投放广告引流 |
| 短视频引流 | `shortVideoFlowUv` / `videoFlowUv` | 关联短视频带来流量 |
| 其他流量 | `otherFlowUv` | 其他渠道 |

## 转化维度

| 指标 | 字段code | 含义 |
|------|----------|------|
| 观看成交转化率 | `watchToDealRate` / `watchToPayRate` | 成交人数 / 观看人数 |
| 点击成交转化率 | `goodsClickToDealRate` / `goodsClickDealRate` | 成交人数 / 商品点击人数 |
| 千人分钟出单量 | `payOrderRate` | 每1000人分钟产生的订单数 |
| 商品点击率 | `goodsClickRate` / `clickRate` | 点击次数 / 曝光次数 |
| 成交转化率 | `conversionRate` / `goodsDealRate` | 成交 / 点击 |

### 转化漏斗

```
曝光 → 点击 → 加购 → 付款 → 成交（确认收货）
```

## 互动维度

| 指标 | 字段code | 含义 |
|------|----------|------|
| 互动率 | `interactiveRate` / `interactionRate` | (点赞+评论+分享) / 观看 |
| 评论次数 | `commentsNum` | 评论总数 |
| 新增粉丝数 | `newFansNum` / `incrFansCnt` | 净增粉丝 |
| 新加团人数 | `newFansGroupNum` | 新加入粉丝团 |
| 加团率 | `newFansGroupRate` | 加团 / 观看 |
| 首购率 | `firstBuyRate` | 首次购买用户占比 |

## 环比/同比命名规范

系统采用统一的字段命名规范：

- **环比**（vs 上场）：`{field}LinkRelative`，如 `payAmtLinkRelative`
- **同比**（vs 前 N 场均值）：`{field}Yoy`，如 `payAmtYoy`
- **趋势归一化**：`{field}Max` / `{field}Min` 用于图表归一化

## Connections

- 应用系统：[[live-review-system]]
- 接口架构：[[live-review-api]]
- 核心指标：[[GMV]]、[[GPM]]、[[ROI]]
