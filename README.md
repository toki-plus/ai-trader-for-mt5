# AI Trader for MT5

[English](./README_en.md)

AI Trader for MT5 是一个嵌入 MetaTrader 5 图表的 AI 交易助手原型。你可以在图表旁提问、查看指标分析、绘制支撑阻力或趋势线，也可以导出对话留作复盘。连接配套的 MetaTrader MCP 服务后，面板还可以查询账户与持仓。

[看截图](#界面与操作演示) · [按界面了解功能](#从图表提问到交易复盘) · [查看公开状态](#公开状态) · [联系作者](#联系作者)

## 项目背景

在图表、账户资料和 AI 对话之间来回切换时，尤其是同时观察多个品种，很容易搞不清分析来自哪张图、依据的是哪组数据。这个项目把对话和图表工具放进 MT5，把需要读取账户或向终端发出操作的部分交给独立服务。这样可以分别查看 AI 给出的判断、程序允许的操作以及终端确认的结果。

## 适用人群

- 想了解 AI 助手怎样在 MT5 图表旁分析行情和画线的交易者。
- 正在设计 MT5 面板，希望参考终端、模型和账户工具如何分工的开发者。
- 想实际体验当前 MT5 工具的读者，可以下载 [TokiQuantLab EA 模拟账户体验版](https://github.com/TokiQuantLab/toki-mt5-trading-assistant)。

## 实际使用示例

看一个品种时，可以先在当前图表请求指标分析，再用支撑阻力或趋势线功能把结果标在图表上。如果需要判断当时已经有多少持仓，再通过配套服务读取账户信息。复盘时把图表上的标注和导出的对话放在一起看，就能区分当时的判断和券商实际确认的动作。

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

## 从图表提问到交易复盘

### 图表面板与模型接入

参考实现作为 EA 加载在选定的品种图表上。使用前要在 EA 参数中填写所用模型的接入配置，并在 MT5 中允许对应地址的 WebRequest。行情问题既可以直接输入，也可以从面板选择指标分析、支撑阻力或趋势线。文字结果进入对话区，绘图类分析会在图上留下标注。

### 账户、持仓与交易工具

配套的 MetaTrader MCP 服务有单独的桌面窗口。EA 连接上服务后，面板可以调用账户、持仓和交易工具。连接失败会在面板显示，可检查服务状态后手动重连。

交易按钮要求在本次 EA 会话内先确认风险提示。提交挂单入场还要已有通过校验的交易计划。复盘时，可把计划、调用结果和终端订单记录分开核对。

### 对话导出与版本差异

导出会在终端的 `MQL5/Files` 下保存带时间戳的 `.txt` 和 `.md`。模型接口遇到部分短暂故障时会自动重试，MCP 的连接错误则会在面板提示。

源码副本有两种编译分支。发行分支在对应按钮位置提供邮件推送，需要配置收件地址并已有对话记录。内部测试分支使用该位置控制定时交易，默认关闭。信号发布也是内部测试功能，只对通过校验的特定入场分析尝试发送。

## 实现结构

| 部分 | 职责 |
| --- | --- |
| MT5 图表与 EA | 提供对话面板、图表标注、参数输入和操作回执。 |
| 模型客户端 | 发送问题和行情上下文，返回分析结果并处理部分临时错误。 |
| MetaTrader MCP 服务 | 提供账户、持仓与终端操作工具。 |
| 交易计划与日志 | 在执行前核对必要条件，并留下可供复盘的记录。 |

## 公开状态

这里展示旧项目的界面和实现流程。说明已对照历史源码副本，界面截图与每个编译分支的对应关系以当时的构建为准。当前可下载安装的工具由 [TokiQuantLab EA 项目](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) 提供。

如需评估类似交易工具，请先在模拟账户验证信号、风险限制和执行反馈。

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

## 金融与量化项目

如果你还想了解我做的 MT5 交易工具和市场研究，可以查看我在 [TokiQuantLab](https://github.com/TokiQuantLab) 发布的项目。

- [Toki Finance Daily · 财经日报](https://github.com/TokiQuantLab/toki-finance-daily) — 财经新闻、经济日历与市场数据，整理成日报长图和研究网页。
- [TokiQuantLab EA · MT5 交易助手](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — 在 MT5 图表上绘图、分批挂单和管理仓位，提供模拟账户体验版。

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎扫描下方二维码联系我。

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab 专用微信二维码，点击查看原图" width="220"></a></p>

[其他联系方式](https://github.com/TokiQuantLab)
