# AI Trader for MT5 · 交易助手和 EA 架构案例

[English](./README_en.md)

从多品种工作区、图表操作面板和 EA 参数入手，看看 MT5 交易助手怎样把行情、策略信号、风险规则和复盘接起来。

这里公开架构说明和历史界面。可下载体验的 MT5 工具发布在 [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant)。

## 实际使用示例

先看多个品种如何放在同一个交易工作区，再对照单品种面板，最后打开参数截图看哪些条件由交易者设置。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_mt5_workspace.png" alt="MT5 多品种运行工作区" width="800"/>
  <br>
  <em>MT5 多品种运行工作区：多个交易品种同时挂载 AI 交易助手，结合图表标记、挂单状态、账户信息和交易终端进行统一监控。</em>
</p>
<p align="center">
  <img src="./images/cover_ai_trading_panel.png" alt="AI 交易助手面板" width="450"/>
  <br>
  <em>AI 交易助手面板：在 MT5 图表内展示实时买卖价、点差、AI 对话日志、快捷指令、账户余额、净值、盈亏和仓位信息。</em>
</p>
<p align="center">
  <img src="./images/cover_ea_inputs.png" alt="EA 输入参数配置" width="800"/>
  <br>
  <em>EA 输入参数配置：支持配置 LLM API、MCP 服务、交易参数、通知邮箱、UI 面板，以及 EMA / MACD / RSI / ATR / 布林带 / KDJ / ADX 等指标参数。</em>
</p>

## 问题背景

自动化交易系统同时涉及行情数据、策略逻辑、订单状态、风险控制、异常处理和复盘记录。直接让大模型产生交易指令，容易出现上下文不完整、输出不可追踪和风险约束失效等问题。

本方案将 AI 放在受约束的分析层中，并通过确定性的工具、规则和风控模块管理数据访问与执行边界。

## 方案目标

- 统一管理行情、账户、持仓、信号和历史记录
- 将策略规则与风险约束转化为可执行配置
- 为 AI 分析提供结构化、可审计的上下文
- 将研究、信号、执行和复盘分离
- 对连接中断、重复信号和订单异常建立保护机制

## 参考架构

```text
MT5 terminal
    <-> Python integration layer
        -> Market and account tools
        -> Strategy and risk rules
        -> AI-assisted analysis
        -> Signal lifecycle
        -> Controlled execution
        -> Logs and review data
```

## 主要模块

### MT5 与服务集成

- <strong>MetaTrader 5 Python 客户端封装</strong>：对账户、行情、订单、持仓、历史成交等常用能力进行统一封装。
- <strong>MCP 工具服务架构</strong>：将 MT5 能力封装为可被外部 AI Agent 或自动化流程调用的工具接口；FastAPI 服务层把交易查询与数据分析能力服务化。
- 面向外部工具调用的 MCP / API 服务边界。
- 桌面 GUI 启动器提供管理入口，配合配置、日志、授权与更新模块，降低部署和长期维护门槛。

### 策略与风险

- <strong>模块化 EA 架构</strong>：策略逻辑、风控逻辑、信号处理、UI 面板、配置管理分模块拆分，便于维护和二次开发。
- 策略参数与规则配置；仓位支持固定手数、百分比风险、分批止盈、移动止损等常见模式。
- **最大回撤控制**（按账户、策略或单品种设置）与**每日亏损限制**，避免异常行情或错误执行中损失持续扩大。
- 交易过滤器可按点差、滑点、交易时段、品种状态等条件过滤；针对连接中断、下单失败、重复信号、订单状态异常建立保护。
- 信号生成、更新、失效与执行状态管理。

### 信号生命周期与图表工具

- <strong>信号追踪系统</strong>：对交易信号进行全生命周期管理，覆盖生成、更新、失效、执行和复盘。
- <strong>信号发布模块</strong>：将策略信号输出到外部系统，为接入通知、看板或订阅系统预留接口。
- <strong>图表绘制工具</strong>：在 MT5 图表中绘制关键价格区域、信号标记和辅助分析对象；自定义 UI 面板在终端内提供状态展示和操作入口。

### AI 辅助分析

- 组织市场、账户和策略上下文：账户信息、持仓、信号、历史记录和图表状态统一管理，避免在信息不完整时做出判断。
- 将交易纪律、风控规则、执行偏好和分析流程沉淀为可复用的提示词与配置模块。
- 根据明确规则生成研究意见或候选计划；保存分析输入、输出和状态变化以支持复盘。
- 将模型输出与最终执行权限分离。

### 交易研究与复盘

- 读取 MT5 历史订单和成交记录，生成结构化分析数据；可扩展为回测报告解析与参数优化结果对比。
- 交易日志系统记录策略执行过程中的关键状态，便于定位问题。
- 支持使用 pandas / numpy 对交易数据进行二次分析；可将交易历史、信号上下文和市场状态交给 AI 做总结与辅助诊断。

## 当前状态

本仓库用于展示问题拆解、架构设计和界面原型。完整实现、服务配置与部署代码未公开，因此不应将本仓库视为可直接运行的开源交易系统。

## ⚠️ 风险与免责声明

本项目仅用于软件工程与量化研究，不构成任何投资建议，也不提供收益承诺、代客操盘或资金托管。

- 大模型输出可能错误、过时或不稳定。
- 回测和历史表现不代表未来结果。
- 自动化交易具有高风险，必须在模拟账户和受控环境中充分验证。
- 任何实际交易决策及其结果由使用者自行承担；作者不对因使用本仓库内容而导致的任何直接或间接损失负责。

## 📂 更多项目

- [video-mover](https://github.com/toki-plus/video-mover) — 多平台内容分发自动化流水线：素材处理、文案生成、定时调度与多平台适配
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — 素材库结构化与脚本重组的视频再创作工作流
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 受控执行框架：工具约束、风控规则、状态管理与异步桥接
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — 跨境电商批量物流追踪与 Excel 报告自动化
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — 网易云音乐下载桌面应用：扫码登录、下载队列、ID3 元数据写入

## 收藏项目

如果你正在设计 MT5 工具、交易面板或风控界面，可以 Star 这份案例备查。

## 金融与量化项目

如果你还想了解我做的 MT5 交易工具和市场研究，可以查看我在 [TokiQuantLab](https://github.com/TokiQuantLab) 发布的项目。

- [Toki Finance Daily · 财经日报](https://github.com/TokiQuantLab/toki-finance-daily) — 财经新闻、经济日历与市场数据，整理成日报长图和研究网页。
- [TokiQuantLab EA · MT5 交易助手](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — 在 MT5 图表上绘图、分批挂单和管理仓位，提供模拟账户体验版。

## 联系作者

想交流 MetaTrader、交易工具或量化研究，可以扫码添加 TokiQuantLab 的微信。[查看其他联系方式](https://github.com/TokiQuantLab)

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab 专用微信二维码，点击查看原图" width="220"></a></p>
