# 直播复盘页面指标-字段-接口汇总

> 来源：用户直接提供
> 录入日期：2026-04-27

## 页面地址

https://yun.ywwl.com/liveReview?liveId=869475040450936832

## 页面Tab结构

- Tab 1: 复盘管理
  - 核心数据概览（含6个子Tab：数据诊断、小时分析、用户画像、转化分析、流量分析、货品分析）
  - 违规分析
  - 团队合作
- Tab 2: 整场复盘
- Tab 3: 商品复盘
- Tab 4: 直播回放（分钟级复盘）

---

## 一、复盘管理 - 核心数据概览

### 1.1 数据诊断（TopModule）

#### ① 核心指标卡片

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 整场表现（不合格/合格/良好/优秀） | performanceSummary | `/data-review-web/review/management/getReviewSummaryReport` |
| 付款GMV | payAmt | 同上 |
| 付款GMV环比 | payAmtLinkRelative | 同上 |
| 付款GMV目标完成率 | payAmtCompletionRate | 同上 |
| 付款GMV完成率较近7场环比 | payAmtCompletionRateSeven | 同上 |
| 总利润 | profit | 同上 |
| 总利润环比 | profitLinkRelative | 同上 |
| 利润完成率 | profitCompletionRate | 同上 |
| GMV超过场次比例 | gmvRate | 同上 |
| 利润完成率较前7场环比 | profitCompletionRateSeven | 同上 |
| 总收入 | totalIncome | 同上 |
| 总收入环比 | totalIncomeLinkRelative | 同上 |
| 总成本 | totalCost | 同上 |
| 总成本环比 | totalCostLinkRelative | 同上 |
| GMV建议 | gmvSuggestions | 同上 |
| 利润建议 | profitSuggestions | 同上 |
| 数据最后更新时间 | dataLastUpdateTime | 同上 |

#### ② 数据诊断公式区（GMV视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 付款GMV | payAmt | 同上 |
| 付款GMV环比 | payAmtLinkRelative | 同上 |
| 总UV | totalUv | 同上 |
| 总UV环比 | totalUvLinkRelative | 同上 |
| 客单价 | unitPrice | 同上 |
| 客单价环比 | unitPriceLinkRelative | 同上 |
| 观看成交转化率 | watchToPayRate | 同上 |
| 观看成交转化率环比 | watchToPayRateLinkRelative | 同上 |

#### ③ 数据诊断公式区（利润视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 利润 | profit | 同上 |
| 利润环比 | profitLinkRelative | 同上 |
| 总毛利 | totalDealMargin | 同上 |
| 毛利环比 | totalDealMarginRelative | 同上 |
| 总消耗 | totalCost | 同上 |
| 消耗环比 | totalCostLinkRelative | 同上 |
| 环比下降指标数 | linkRelativeDownQuotaNum | 同上 |
| 同比下降指标数 | yoyDownQuotaNum | 同上 |

#### ④ 核心指标卡片（GMV视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 目标完成率 | payAmtCompletionRate | 同上 |
| GMV目标 | payAmtEstimate | `/data-review-web/review/management/getGmvData` |
| 退款率 | rfdRate | 同上 |
| GPM | gpm | 同上 |
| 新品率 | newGoodsRate | 同上 |
| 环比指标下降个数 | linkRelativeDownQuotaNum | 同上 |
| 同比指标下降个数 | yoyDownQuotaNum | 同上 |

#### ⑤ 核心指标卡片（利润视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 利润目标 | profitEstimate | `/data-review-web/review/management/getProfitData` |
| 实际利润 | profit | 同上 |
| 利润完成率 | profitCompletionRate | 同上 |
| 投放占比 | deliveryProportion | 同上 |
| 利润率 | profitRate | 同上 |

#### ⑥ 核心指标表格（GMV视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 直播时长 | livedTime | `/data-review-web/review/management/getGmvData` |
| 直播时长环比 | livedTimeLinkRelative | 同上 |
| 直播时长同比 | livedTimeYoy | 同上 |
| 付款GMV | payAmt | 同上 |
| 付款GMV环比 | payAmtLinkRelative | 同上 |
| 付款GMV同比 | payAmtYoy | 同上 |
| 成交GMV | dealAmt | 同上 |
| 成交GMV环比 | dealAmtLinkRelative | 同上 |
| 成交GMV同比 | dealAmtYoy | 同上 |
| 退款率 | rfdRate | 同上 |
| 退款率环比 | rfdRateLinkRelative | 同上 |
| 退款率同比 | rfdRateYoy | 同上 |
| 总观看人数 | totalWatchNum | 同上 |
| 总观看人数环比 | totalWatchNumLinkRelative | 同上 |
| 总观看人数同比 | totalWatchNumYoy | 同上 |
| 人均观看时长 | avgViewTime | 同上 |
| 人均观看时长环比 | avgViewTimeLinkRelative | 同上 |
| 人均观看时长同比 | avgViewTimeYoy | 同上 |
| GPM | gpm | 同上 |
| GPM环比 | gpmLinkRelative | 同上 |
| GPM同比 | gpmYoy | 同上 |
| 客单价 | unitPrice | 同上 |
| 客单价环比 | unitPriceLinkRelative | 同上 |
| 客单价同比 | unitPriceYoy | 同上 |
| 付款商品量 | payGoodsNum | 同上 |
| 付款商品量环比 | payGoodsNumLinkRelative | 同上 |
| 付款商品量同比 | payGoodsNumYoy | 同上 |
| 最高在线人数 | maxOnlineNum | 同上 |
| 最高在线人数环比 | maxOnlineNumLinkRelative | 同上 |
| 最高在线人数同比 | maxOnlineNumYoy | 同上 |
| 平均在线人数 | avgOnlineNum | 同上 |
| 平均在线人数环比 | avgOnlineNumLinkRelative | 同上 |
| 平均在线人数同比 | avgOnlineNumYoy | 同上 |
| 互动率（抖音） | interactiveRate | 同上 |
| 互动率环比 | interactiveRateLinkRelative | 同上 |
| 互动率同比 | interactiveRateYoy | 同上 |
| 评论次数（抖音） | commentsNum | 同上 |
| 评论次数环比 | commentsNumLinkRelative | 同上 |
| 评论次数同比 | commentsNumYoy | 同上 |
| 首购率（抖音） | firstBuyRate | 同上 |
| 首购率环比 | firstBuyRateLinkRelative | 同上 |
| 首购率同比 | firstBuyRateYoy | 同上 |
| 新加团人数（抖音） | newFansGroupNum | 同上 |
| 新加团人数环比 | newFansGroupNumLinkRelative | 同上 |
| 新加团人数同比 | newFansGroupNumYoy | 同上 |
| 加团率（抖音） | newFansGroupRate | 同上 |
| 加团率环比 | newFansGroupRateLinkRelative | 同上 |
| 加团率同比 | newFansGroupRateYoy | 同上 |
| 新增粉丝数 | newFansNum | 同上 |
| 新增粉丝数环比 | newFansNumLinkRelative | 同上 |
| 新增粉丝数同比 | newFansNumYoy | 同上 |
| 转粉率 | turnFansRate | 同上 |
| 转粉率环比 | turnFansRateLinkRelative | 同上 |
| 转粉率同比 | turnFansRateYoy | 同上 |
| 单UV产出 | payAmtPerUv | 同上 |
| 单UV产出环比 | payAmtPerUvLinkRelative | 同上 |
| 单UV产出同比 | payAmtPerUvYoy | 同上 |
| 单UV成本 | costPerUv | 同上 |
| 单UV成本环比 | costPerUvLinkRelative | 同上 |
| 单UV成本同比 | costPerUvYoy | 同上 |
| 单小时产出 | payAmtPerHour | 同上 |
| 单小时产出环比 | payAmtPerHourLinkRelative | 同上 |
| 单小时产出同比 | payAmtPerHourYoy | 同上 |
| 观看成交转化率 | watchToDealRate | 同上 |
| 观看成交转化率环比 | watchToDealRateLinkRelative | 同上 |
| 观看成交转化率同比 | watchToDealRateYoy | 同上 |
| 点击成交转化率 | goodsClickToDealRate | 同上 |
| 点击成交转化率环比 | goodsClickToDealRateLinkRelative | 同上 |
| 点击成交转化率同比 | goodsClickToDealRateYoy | 同上 |

#### ⑦ 核心指标表格（利润视角）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 总毛利 | totalDealMargin | `/data-review-web/review/management/getProfitData` |
| 总毛利比例 | totalDealMarginRatio | 同上 |
| 总成本 | totalCost | 同上 |
| 总成本比例 | totalCostRatio | 同上 |
| 毛利率 | dealMarginRate | 同上 |
| 毛利率比例 | dealMarginRateRatio | 同上 |
| ROI | roi | 同上 |
| ROI比例 | roiRatio | 同上 |
| 投放占比 | deliveryProportion | 同上 |
| 投放占比比例 | deliveryProportionRatio | 同上 |
| 利润率 | profitRate | 同上 |
| 利润率占比 | profitRateRatio | 同上 |
| 商品佣金比例 | goodsCommissionRate | 同上 |
| 商品佣金比例占比 | goodsCommissionRateRatio | 同上 |
| 商品佣金 | goodsCommission | 同上 |
| 商品佣金占比 | goodsCommissionRatio | 同上 |
| 小店毛利 | storeMargin | 同上 |
| 小店毛利占比 | storeMarginRatio | 同上 |
| 坑位费 | pitFee | 同上 |
| 坑位费占比 | pitFeeRatio | 同上 |
| 投放消耗 | deliveryCost | 同上 |
| 投放消耗占比 | deliveryCostRatio | 同上 |
| 货补成本 | cargoCost | 同上 |
| 货补成本占比 | cargoCostRatio | 同上 |
| 红包成本 | hongbaoCost | 同上 |
| 红包成本占比 | hongbaoCostRatio | 同上 |
| 福袋成本 | fudaiCost | 同上 |
| 福袋成本占比 | fudaiCostRatio | 同上 |
| 其他成本 | otherCost | 同上 |
| 其他成本占比 | otherCostRatio | 同上 |

#### ⑧ 复盘数据趋势图（前10场）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 直播日期 | liveDate | `/data-review-web/review/management/getRoomReviewTrendData` |
| 直播标题 | liveTitle | 同上 |
| 直播时长 | livedTime | 同上 |
| 付款GMV | payAmt | 同上 |
| 利润 | profit | 同上 |
| UV价值 | uValue | 同上 |
| 人均观看时长 | avgViewTime | 同上 |
| 累计观看人数 | totalWatchNum | 同上 |
| 平均观看人数 | avgWatchNum | 同上 |
| 客单价 | unitPrice | 同上 |
| GPM | gpm | 同上 |
| 互动率 | interactiveRate | 同上 |
| 转粉率 | turnFansRate | 同上 |
| 新加团率 | newFansGroupRate | 同上 |
| 单小时产出 | payAmtPerHour | 同上 |
| 商品佣金 | goodsCommission | 同上 |
| 坑位费 | pitFee | 同上 |
| 投放消耗 | deliveryAmount | 同上 |
| 观看成交转化率 | watchToDealRate | 同上 |
| 点击成交转化率 | goodsClickToDealRate | 同上 |
| *(以上每个指标均有对应的Max/Min字段用于归一化)* | | |

### 1.2 小时分析（HoursAnalysisModule）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 付款GMV | payGmv | `/data-review-web/review/management/getHourDataAnalyzeList` |
| 毛利额 | dealMargin | 同上 |
| GPM | gpkm | 同上 |
| 平均在线人数 | avgUserNum | 同上 |
| 毛利率 | dealMarginRate | 同上 |
| 千人分钟出单量 | payOrderRate | 同上 |
| 观看-成交转化率 | watchToPayRate | 同上 |
| 点击-成交转化率 | goodsClickDealRate | 同上 |

小时分析核心数据（Explain区）：

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| UV最高时间段 | maxUvHourTime | 同上 |
| 付款GMV最高时间段 | maxPayAmtHourTime | 同上 |
| 笔单价最高时间段 | maxUnitPriceHourTime | 同上 |
| 毛利率最高时间段 | maxDealMarginRateHourTime | 同上 |
| 各场付款GMV | payGmvList[].total | 同上 |
| 投放消耗最高时段 | maxDeliveryCostHourTime | 同上 |
| 投放GMV最好时段 | maxDeliveryGmvHourTime | 同上 |
| 投放ROI最好时段 | maxDeliveryRoiHourTime | 同上 |
| 各场投放消耗 | deliveryCostList[].total | 同上 |
| 单UV产出最高时段 | maxPayAmtPerUvHourTime | 同上 |
| 出单率最高时段 | maxPayOrderRateHourTime | 同上 |
| 观看成交转化最高时段 | maxWatchToDealRateHourTime | 同上 |
| 转粉率最高时段 | maxTurnFansRateHourTime | 同上 |
| 人均观看时长最高时段 | maxAvgViewTimeHourTime | 同上 |
| 评论率最高时段（非抖音） | maxCommentsOnRateHourTime | 同上 |

### 1.3 用户画像（UserPortraitModule）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 看播粉丝占比最高 | watchFansMaxFansRate | `/data-review-web/review/management/getUserPortraitData` |
| 看播粉丝占比环比 | watchFansMaxFansRateLinkRelative | 同上 |
| 看播性别占比最高 | watchFansMaxGenderRate | 同上 |
| 看播性别占比环比 | watchFansMaxGenderRateLinkRelative | 同上 |
| 看播年龄占比最高 | watchFansMaxAgeRate | 同上 |
| 看播年龄占比环比 | watchFansMaxAgeRateLinkRelative | 同上 |
| 看播画像环比下降指标数 | watchFansLinkRelativeQuotaDownNum | 同上 |
| 看播画像较前3场下降指标数 | watchFansYoyQuotaDownNum | 同上 |
| 成交粉丝占比最高 | payFansMaxFansRate | 同上 |
| 成交粉丝占比环比 | payFansMaxFansRateLinkRelative | 同上 |
| 成交性别占比最高 | payFansMaxGenderRate | 同上 |
| 成交性别占比环比 | payFansMaxGenderRateLinkRelative | 同上 |
| 成交年龄占比最高 | payFansMaxAgeRate | 同上 |
| 成交年龄占比环比 | payFansMaxAgeRateLinkRelative | 同上 |
| 成交用户环比下降指标数 | payFansLinkRelativeQuotaDownNum | 同上 |
| 成交用户较前3场下降指标数 | payFansYoyQuotaDownNum | 同上 |

### 1.4 转化分析（TransformationModule）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 观看/进入成交转化率 | dealTransformationRate | `/data-review-web/review/management/getDouyinTransformationAnalyzeData`（抖音）或 `/data-review-web/review/management/getKuaishouTransformationAnalyzeData`（快手） |
| 成交转化率环比 | dealTransformationRateLinkRelative | 同上 |
| 环比下降转化指标数 | linkRelativeDownTransQuotaNum | 同上 |
| 环比下降转化指标占比 | linkRelativeDownTransQuotaRate | 同上 |
| 流量指标总数 | - | 同上 |
| 较前3场下降流量指标数 | yoyDownFlowQuotaNum | 同上 |
| 自然流量占比 | natureFlowRate | 同上 |
| 自然流量占比环比 | natureFlowRateLinkRelative | 同上 |
| 付费流量占比 | payFlowRate | 同上 |
| 付费流量占比环比 | payFlowRateLinkRelative | 同上 |
| 投放GMV占比 | deliveryGmvRate | 同上 |
| 自然流量UV | natureFlowUv | 同上 |
| 自然流量转化率 | natureFlowConversionRate | 同上 |
| 付费流量UV | payFlowUv | 同上 |
| 付费流量转化率 | payFlowConversionRate | 同上 |
| 短视频引流UV | shortVideoFlowUv | 同上 |
| 短视频引流转化率 | shortVideoFlowConversionRate | 同上 |
| 其他流量UV | otherFlowUv | 同上 |
| 其他流量转化率 | otherFlowConversionRate | 同上 |
| 转粉率 | turnFansRate | 同上 |
| 互动率 | interactiveRate | 同上 |
| 人均观看时长 | avgViewTime | 同上 |
| 评论率 | commentsOnRate | 同上 |
| 新加团率 | newFansGroupRate | 同上 |
| GPM | gpm | 同上 |
| UV价值 | uValue | 同上 |
| 观看成交转化率 | watchToDealRate | 同上 |

### 1.5 流量分析（TrafficModule）

#### 流量对比子Tab

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 主播 | anchorNick | `/data-review-web/review/management/getRoomFlowAnalyzeList` |
| 主题 | liveTitle | 同上 |
| 开播时间 | liveBeginTime | 同上 |
| 直播时长 | livedTime | 同上 |
| 总UV | totalUv | 同上 |
| 总PV | totalPv | 同上 |
| 单小时PV | pvPerHour | 同上 |
| PV/UV | pvPerUv | 同上 |
| 最高在线人数 | maxOnlineNum | 同上 |
| 平均在线人数 | avgOnlineNum | 同上 |
| 人均在线时长 | avgViewTime | 同上 |
| 转粉率 | turnFansRate | 同上 |
| 互动率（抖音） | interActiveRate | 同上 |

#### 直播转化子Tab

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 总UV | totalUv | `/data-review-web/review/management/getRoomTransformationRateList` |
| 付款订单数 | payOrderNum | 同上 |
| 单小时GMV | payAmtPerHour | 同上 |
| UV价值 | uValue | 同上 |
| GPM | gpm | 同上 |
| 客单价 | unitPrice | 同上 |
| 商品点击率 | goodsClickRate | 同上 |
| 点击成交转化率 | goodsClickDealRate | 同上 |
| 订单数/UV | orderNumPerUv | 同上 |

#### 福袋子Tab

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 福袋内容 | lotteryPrizeName | `/data-review-web/review/management/getLotteryAnalyzeList` |
| 生效开始时间 | lotteryStartTime | 同上 |
| 生效结束时间 | lotteryRealDrawTime | 同上 |
| 平均在线人数 | avgOnlineUserCnt | 同上 |
| 参与人数 | participantCnt | 同上 |

### 1.6 货品分析（GoodsModule）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 分类 | goodsType | `/data-review-web/review/management/getGoodsAnalyzeList` |
| 类目 | goodsCategory | 同上 |
| SKU数量 | skuCnt | 同上 |
| 平均客单价 | avgUnitPrice | 同上 |
| 付款订单数 | payOrderNum | 同上 |
| 付款金额 | payAmt | 同上 |
| 成交订单数 | dealOrderNum | 同上 |
| 有效GMV | dealAmt | 同上 |
| 商品佣金 | goodsCommission | 同上 |
| 佣金比例 | goodsCommissionRate | 同上 |
| 坑位费 | pitFee | 同上 |
| 总毛利率 | totalDealMarginRate | 同上 |
| 退款率 | rfdRate | 同上 |
| SKU数量占比 | skuRate | 同上 |
| GMV占比 | gmvRate | 同上 |
| 利润占比 | profitRate | 同上 |
| 价格区间 | priceSection | 同上 |
| 商品 | goodsName | 同上 |
| 售价 | goodsPrice | 同上 |
| GMV排序 | index | 同上 |
| 利润排序 | index | 同上 |
| 转化排序 | index | 同上 |
| 商品曝光量 | goodsExposureNum | 同上 |
| 成交转化率 | goodsDealRate | 同上 |

---

## 二、复盘管理 - 违规分析

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 违规单ID | violationRecordId | `/data-review-web/review/management/violation/list` |
| 违规时间 | violationDecideTime | 同上 |
| 违规视频 | violationVideoUrl | 同上 |
| 封面图 | coverImg | 同上 |
| 违规类型 | violationType | 同上 |
| 违规原因 | violationReasonAnalysis | 同上 |
| 违规点 | proofPoint | 同上 |
| 归因类型 | violationResponsibleType | 同上 |
| 归因说明 | violationResponsibleDescription | 同上 |
| 归因类型ID | violationResponsibleTypeId | 同上 |
| 违规词 | proofWord | 同上 |
| 处罚结果 | penalizeResult | 同上 |
| 申诉状态 | appealStatus | 同上 |
| 申诉内容 | appealContent | 同上 |
| 考试状态 | examStatus | 同上 |
| 主播信用分 | creditScore | `/data-review-web/api/zhibo/room/data/liveInfoData` |

相关操作接口：
- 违规归因下拉选项：`/data-review-web/review/management/violation/dropDownBox`
- 违规归因保存：`/data-review-web/review/management/violation/save`
- 违规数据导出：`/data-review-web/review/management/violation/export`

---

## 三、复盘管理 - 团队合作

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 主事项 | masterMatterName | `/data-review-web/review/management/teamwork/getTeamworkSummaryList` |
| 分事项 | subMatterName | 同上 |
| 复盘总结 | summaryContent | 同上 |
| 行ID | rowId | 同上 |
| 子事项数量 | subMatterCount | 同上 |
| 默认类型标识 | defaultType | 同上 |

相关操作接口：
- 事项保存：`/data-review-web/review/management/teamwork/saveTeamworkSummary`
- 事项删除：`/ywwl-dianhu-oper/review/management/teamwork/deleteTeamworkSummary`

---

## 四、整场复盘

### 4.1 整体看板（DataCard）

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 目标付款GMV | estimatePayGmv | `/data-review-web/api/zhibo/live/check/index/data` |
| 计划投放金额 | planDeliveryAmount | 同上 |
| 计划货补金额 | planCargoAmount | 同上 |
| 目标毛利额 | targetGrossMargin | 同上 |
| 上架商品量 | onshelfGoodsCnt | 同上 |
| 定品商品量 | certainGoodsCnt | 同上 |
| 观看人数 | viewerNumTotal | 同上 |
| 平均在线人数 | avgUserNum | 同上 |
| 最高在线人数 | maxUserNum | 同上 |
| 人均观看时长 | avgViewTime | 同上 |
| 转粉率 | turnFansRate | 同上 |
| 涨粉量 | incrFansCnt | 同上 |
| 小时均场观 | hoursAvgViewerNum | 同上 |
| 直播时长 | liveDrtn | 同上 |
| 付款GMV | payGmv | 同上 |
| 有效GMV | dealGmv | 同上 |
| 退款率 | rfdRate | 同上 |
| 付款商品量 | payGoodsNum | 同上 |
| 成交商品量 | dealGoodsNum | 同上 |
| 小时GMV产出 | hoursPayGmv | 同上 |
| 笔单价 | unitPrice | 同上 |
| 毛利目标完成率 | grossMarginCompletionRate | 同上 |
| 总毛利 | grossMarginTotal | 同上 |
| 商品毛利 | goodsGrossMargin | 同上 |
| 货差 | supplyGmv | 同上 |
| 货差占比 | orderSupplyGmvRate | 同上 |
| 坑位费 | pitFee | 同上 |
| 坑位占比 | orderPitFeeRate | 同上 |
| 佣金 | commission | 同上 |
| 佣金占比 | orderCommissionRate | 同上 |
| GMV目标完成率 | gmvCompletionRate | 同上 |
| 总毛利率 | totalGrossMarginRate | 同上 |
| 商品毛利率 | goodsGrossMarginRate | 同上 |
| 投放消耗 | deliveryAmount | 同上 |
| 投放占比 | orderDeliveryAmountRate | 同上 |
| 货补 | cargoAmount | 同上 |
| 货补比例 | orderCargoAmountRate | 同上 |
| 其他成本 | otherCost | 同上 |
| 其他比例 | orderOtherCostRate | 同上 |
| 付款单用户价值 | payOrderUserValue | 同上 |
| 成交单用户价值 | dealOrderUserValue | 同上 |
| 千人分钟GMV | gpkm | 同上 |
| 销售转换率 | salesConversionRate | 同上 |
| 千人分钟出单量 | payOrderRate | 同上 |
| 投放GMV | deliveryGmv | 同上 |
| 投放ROI | deliveryRoi | 同上 |
| 当前在线人数 | onlineUserNum | 同上 |
| 毛利额 | dealMargin | 同上 |
| 毛利率 | dealMarginRate | 同上 |
| 千人分钟毛利 | ppkm | 同上 |

### 4.2 小时报

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 付款GMV | payGmv | `/data-review-web/api/zhibo/live/check/hour/data` |
| 毛利额 | dealMargin | 同上 |
| GPM | gpkm | 同上 |
| 平均在线人数 | avgUserNum | 同上 |
| 毛利率 | dealMarginRate | 同上 |
| 千人分钟出单量 | payOrderRate | 同上 |
| 观看-成交转化率 | watchToPayRate | 同上 |
| 点击-成交转化率 | goodsClickDealRate | 同上 |

小时报导出：`/data-review-web/api/zhibo/live/check/hour/data/export`

### 4.3 流量转化

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 自然流量 | natureFlowUv | `/data-review-web/api/zhibo/live/check/flow/conversion/data` |
| 付费流量 | paidFlowUv | 同上 |
| 短视频引流 | videoFlowUv | 同上 |
| 其他流量 | otherFlowUv | 同上 |
| 总UV | totalUv | 同上 |
| 自然流量转化率 | natureFlowConversionRate | 同上 |
| 付费流量转化率 | paidFlowConversionRate | 同上 |
| 短视频引流转化率 | videoFlowConversionRate | 同上 |
| 其他流量转化率 | otherFlowConversionRate | 同上 |
| 总转化率 | totalConversionRate | 同上 |

相关接口：
- 流量饼图：`/data-review-web/api/zhibo/live/check/flow/conversion/pie/chart/data`
- 流量转化导出：`/data-review-web/api/zhibo/live/check/flow/conversion/data/export`

### 4.4 用户画像

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 性别分布占比 | genderRate | `/data-review-web/api/zhibo/live/check/user/portrait/data` |
| 年龄分布占比 | ageRate | 同上 |
| 粉丝占比 | fansRate | 同上 |
| 分钟级女性占比 | value（按minuteId） | 同上 |

### 4.5 高转化品

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 商品信息（图片+名称+价格） | goodsImg, goodsName, goodsPrice | `/data-review-web/api/zhibo/live/check/high/transformation/data` |
| 类目 | cate1Name | 同上 |
| 千人分钟GMV | gpkm | 同上 |
| 千人分钟毛利 | ppkm | 同上 |

高转化品导出：`/data-review-web/api/zhibo/live/check/high/transformation/data/export`

### 4.6 高销低佣品

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 商品信息 | goodsImg, goodsName, goodsPrice | `/data-review-web/api/zhibo/live/check/high/sale/low/commission/data` |
| 类目 | cate1Name | 同上 |
| 有效GMV | dealGmv | 同上 |
| 毛利额 | dealMargin | 同上 |
| 毛利率 | dealMarginRate | 同上 |
| 目标影响占比 | proportionOfTargetInfluence | 同上 |

高销低佣品导出：`/data-review-web/api/zhibo/live/check/high/sale/low/commission/data/export`

---

## 五、商品复盘

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 商品信息 | goodsImg, goodsName | `/data-review-web/api/zhibo/room/data/goodData` |
| 上架时间 | liveBeginTime | 同上 |
| 讲解次数 | explainCount | 同上 |
| 累计讲解时长 | explainDuration | 同上 |
| 曝光次数 | exposureCount | 同上 |
| 曝光人数 | exposureUserCount | 同上 |
| 点击次数 | clickCount | 同上 |
| 点击人数 | clickUserCount | 同上 |
| 点击率 | clickRate | 同上 |
| 成交件数 | dealNum | 同上 |
| 成交人数 | dealUserCount | 同上 |
| 成交金额 | dealAmt | 同上 |
| 退款件数 | rfdNum | 同上 |
| 退款率 | rfdRate | 同上 |
| 付款订单数 | payOrderNum | 同上 |
| 付款金额 | payAmt | 同上 |
| 客单价 | unitPrice | 同上 |
| GPM | gpm | 同上 |
| 转化率 | conversionRate | 同上 |
| 商品佣金 | goodsCommission | 同上 |
| 佣金比例 | goodsCommissionRate | 同上 |
| 坑位费 | pitFee | 同上 |
| 总毛利率 | totalDealMarginRate | 同上 |
| 商品毛利率 | dealMarginRate | 同上 |
| 毛利额 | dealMargin | 同上 |
| ROI | roi | 同上 |

相关接口：
- 构建查询条件：`/data-review-web/api/zhibo/room/data/goodData/queryBuild`
- 商品数据汇总：`/data-review-web/api/zhibo/room/data/sum/goodData`
- 商品数据导出：`/data-review-web/api/zhibo/room/data/export`

---

## 六、直播回放（分钟级复盘）

### 6.1 回放视频与直播列表

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 视频列表 | videoData.list | `/data-review-web/live/playback/videosAndLives` |
| 直播流列表 | roomsData.roomIds | 同上 |
| 时间线 | roomsData.timeLine | 同上 |
| 总分钟数 | roomsData.totalMinutes | 同上 |
| 最早时间 | roomsData.minTime | 同上 |
| 最晚时间 | roomsData.maxTime | 同上 |

### 6.2 综合指标趋势图

#### 互动指标

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 在线人数 | rtOnlineNum | `/data-review-web/live/playback/liveTrend` |
| 涨粉量 | newFansNum | 同上 |
| 转粉率 | turnFansRate | 同上 |
| UV价值 | payOrderUserValue | 同上 |
| 曝光人数（抖音） | dyRoomExposureNum | 同上 |
| 互动率（抖音） | interactionRate | 同上 |
| 商品点击人数（快手） | ksItemClickUv | 同上 |

#### 成交指标

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 销售额 | payAmt | `/data-review-web/live/playback/liveTrend` |
| 销量 | payGoodsNum | 同上 |
| 退款率 | rfdRate | 同上 |
| 笔单价 | unitPrice | 同上 |
| 观看-成交转化率 | watchPayRate | 同上 |
| 点击-成交转化率 | goodsClickDealRate | 同上 |
| GPM | gpm | 同上 |

#### 流量指标

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 自然流量 | freeFlowValue | `/data-review-web/live/playback/liveTrend` |
| 付费流量 | paidFlowValue | 同上 |

### 6.3 关注事件

| 事件类型 | 字段value | 请求接口URL |
|--------|---------|----------|
| 福袋 | lotteryDot | `/data-review-web/live/playback/liveTrend` |
| 商品讲解 | explainDot | 同上 |
| 商品上架 | goodsOnSaleDot | 同上 |
| 场记 | logDot | 同上 |
| 里程碑 | milestoneDot | 同上 |
| 违规提醒 | violationDot | 同上 |

### 6.4 评论

| 展示指标 | 字段code | 请求接口URL |
|--------|---------|----------|
| 评论内容 | content | `/data-review-web/live/playback/comments` |
| 评论时间 | commentTime | 同上 |
| 评论用户 | userName | 同上 |

---

## 附：所有涉及的接口URL汇总

| 序号 | 接口URL | 用途 |
|------|--------|------|
| 1 | `/data-review-web/review/management/getReviewSummaryReport` | 核心指标卡片（复盘管理-数据诊断） |
| 2 | `/data-review-web/review/management/getGmvData` | GMV核心指标表格 |
| 3 | `/data-review-web/review/management/getProfitData` | 利润核心指标表格 |
| 4 | `/data-review-web/review/management/getRoomReviewTrendData` | 复盘趋势折线图 |
| 5 | `/data-review-web/review/management/getHourDataAnalyzeList` | 小时分析数据 |
| 6 | `/data-review-web/review/management/getUserPortraitData` | 用户画像数据 |
| 7 | `/data-review-web/review/management/getDouyinTransformationAnalyzeData` | 抖音转化分析数据 |
| 8 | `/data-review-web/review/management/getKuaishouTransformationAnalyzeData` | 快手转化分析数据 |
| 9 | `/data-review-web/review/management/getRoomFlowAnalyzeList` | 流量对比数据 |
| 10 | `/data-review-web/review/management/getRoomTransformationRateList` | 直播转化数据 |
| 11 | `/data-review-web/review/management/getLotteryAnalyzeList` | 福袋分析数据 |
| 12 | `/data-review-web/review/management/getGoodsAnalyzeList` | 货品分析数据 |
| 13 | `/data-review-web/review/management/violation/list` | 违规分析列表 |
| 14 | `/data-review-web/review/management/violation/save` | 违规分析保存 |
| 15 | `/data-review-web/review/management/violation/export` | 违规数据导出 |
| 16 | `/data-review-web/review/management/violation/dropDownBox` | 违规归因下拉选项 |
| 17 | `/data-review-web/review/management/teamwork/getTeamworkSummaryList` | 团队合作事项列表 |
| 18 | `/data-review-web/review/management/teamwork/saveTeamworkSummary` | 团队合作事项保存 |
| 19 | `/data-review-web/review/management/tableSummary/getTableSummaryList` | 模块笔记列表 |
| 20 | `/data-review-web/review/management/tableSummary/saveTableSummary` | 模块笔记保存 |
| 21 | `/data-review-web/api/zhibo/room/data/liveInfoData` | 直播间基础信息 |
| 22 | `/data-review-web/api/zhibo/room/data/list` | 直播间列表 |
| 23 | `/data-review-web/api/zhibo/room/data/goodData` | 商品复盘数据列表 |
| 24 | `/data-review-web/api/zhibo/room/data/goodData/queryBuild` | 商品查询条件构建 |
| 25 | `/data-review-web/api/zhibo/room/data/sum/goodData` | 商品数据汇总 |
| 26 | `/data-review-web/api/zhibo/room/data/export` | 商品数据导出 |
| 27 | `/data-review-web/api/zhibo/live/check/index/data` | 整场复盘整体看板 |
| 28 | `/data-review-web/api/zhibo/live/check/hour/data` | 整场复盘小时报 |
| 29 | `/data-review-web/api/zhibo/live/check/flow/conversion/data` | 流量转化数据 |
| 30 | `/data-review-web/api/zhibo/live/check/flow/conversion/pie/chart/data` | 流量饼图数据 |
| 31 | `/data-review-web/api/zhibo/live/check/user/portrait/data` | 用户画像分钟数据 |
| 32 | `/data-review-web/api/zhibo/live/check/high/transformation/data` | 高转化品数据 |
| 33 | `/data-review-web/api/zhibo/live/check/high/sale/low/commission/data` | 高销低佣品数据 |
| 34 | `/data-review-web/live/playback/videosAndLives` | 回放视频与直播流列表 |
| 35 | `/data-review-web/live/playback/liveTrend` | 回放分钟级趋势数据 |
| 36 | `/data-review-web/live/playback/comments` | 回放评论数据 |
| 37 | `/data-review-web/live/playback/reviewNote/list` | 回放复盘笔记列表 |
| 38 | `/data-review-web/live/playback/reviewNote/save` | 回放复盘笔记保存 |
| 39 | `/data-review-web/live/playback/violations` | 回放违规记录 |
| 40 | `/data-review-web/live/playback/goods/detail` | 回放商品详情 |
| 41 | `/data-review-web/api/zhibo/live/check/list/index` | 整场复盘列表页 |
