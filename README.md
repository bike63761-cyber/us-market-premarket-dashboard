# US Market Premarket Dashboard

美股盘前作战台：面向科技、半导体与存储交易的盘前环境判断系统。

## MVP 目标

第一版优先解决“今天是什么市场环境、科技强不强、半导体强不强、有哪些宏观风险”四个问题，而不是做另一个普通行情软件。

## 核心监控

- 指数/ETF：QQQ、SPY、DIA
- 波动率：VIX；后续增加 VXN
- 利率：美国 2Y、10Y 国债收益率及盘前变化（bp）
- 美元：DXY
- 半导体：SMH、SOXX
- AI/存储观察：NVDA、MU、SNDK、WDC、STX
- 宏观事件：CPI、PPI、PCE、NFP、ADP、Initial Claims、ISM、Retail Sales、Michigan Consumer Sentiment、Fed speeches

## 判断维度

### Market Regime

- Risk-On：风险资产整体偏强，VIX 回落，利率环境不构成明显压制。
- Neutral：指数、利率、波动率缺乏一致方向。
- Risk-Off：风险资产偏弱，VIX 上升，并可能伴随收益率或美元压力。

### Tech Strength

比较 QQQ 相对 SPY/DIA 的表现，判断 Strong / Neutral / Weak。

### Semiconductor Strength

比较 SMH/SOXX 相对 QQQ 的表现，并参考 NVDA、MU、SNDK 等内部广度，判断 Very Strong / Strong / Neutral / Weak / Very Weak。

## 页面第一屏

顶部直接展示：Market Regime、Tech、Semiconductors、Macro Risk、更新时间。

第二层展示：QQQ、SPY、DIA、VIX、2Y、10Y、DXY、SMH。

第三层展示半导体/存储 Watchlist，以及每个标的的盘前涨跌、盘前高低点、成交量、相对 QQQ 强弱。

底部展示当天宏观日历，并对高风险事件突出显示。

## MVP 技术方案

Next.js + TypeScript。第一阶段使用 mock provider，把 UI、数据模型和规则引擎完整跑通；行情 provider 使用接口抽象，后续再接 Polygon/Finnhub/其他实时数据源，避免把业务规则绑定到单一供应商。

## 关键原则

颜色约定：绿色 = 上涨/正值，红色 = 下跌/负值。

系统必须同时保存“当前值”和“盘前路径变化”。例如 QQQ 从盘前 +0.9% 回落至 +0.2%，不能只显示 +0.2%，应识别 Premarket Fade。

任何市场状态都必须可解释：前端展示触发该判断的核心因素，避免黑箱评分。

## 第一阶段开发任务

1. 初始化 Next.js + TypeScript 项目。
2. 建立统一 MarketSnapshot / AssetQuote / MacroEvent 数据模型。
3. 实现 mock data provider。
4. 实现 Market Regime / Tech Strength / Semiconductor Strength 规则引擎。
5. 完成响应式 dashboard 第一屏。
6. 加入宏观日历组件与事件风险等级。
7. 加入 Watchlist 和相对强弱计算。
8. 添加基础测试，覆盖关键 regime 判断。
9. 提供 `.env.example`，为后续实时行情 API 预留配置。

## 后续阶段

接入实时数据后增加 VXN、盘前成交量异常、Premarket Fade、收益率急升、VIX spike、板块 divergence、关键价位和盘前自动摘要。最终目标是开盘前几秒内回答：市场是 Risk-On 还是 Risk-Off、科技是否领先、半导体是否领先、存储是否具备相对强度，以及今天最需要防范的宏观事件。
