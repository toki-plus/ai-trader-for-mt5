# AI Trader for MT5

[简体中文](./README.md) · [English](./README_en.md)

嵌入 **MetaTrader 5 图表**的 AI 交易助手。把当前品种的行情、指标解读、图表标注、账户查询和交易操作放进同一个面板，并保留可以复盘的对话记录。

> 这是 toki-plus 的早期 MT5 工程案例。公开仓库提供架构说明和界面演示，完整 EA 源码、配套服务和运行配置未在此发布。

**导航** · [适用场景](#项目背景与适用人群) · [功能](#功能一览) · [工作流程](#工作流程) · [截图](#软件截图) · [常见问题](#常见问题) · [联系](#联系作者)

## 项目背景与适用人群

一次盘面分析往往要同时看多个周期、解释指标、标出关键价位，再回到交易终端核对仓位和挂单。信息散在图表、账户窗口和外部聊天工具里，事后也难把当时的分析依据和后续操作对起来。项目以当前品种图表为工作区，把这些动作接回 MT5，并让模型通过配套工具读取结构化数据。

| 适用人群 | 可以解决的具体问题 |
| --- | --- |
| 使用 MT5 的主动交易者 | 在当前图表查看价格、点差、指标和账户状态，保留当次分析与绘图 |
| 做复盘和策略研究的人 | 快速调用常用分析，导出当次对话，结合历史订单和成交回看决策过程 |
| 开发 EA 或研究交易工具集成的工程师 | 参考 MQL5 面板、Python 服务、MCP 工具、模型请求与交易事件如何分工 |

## 项目亮点与定位

- **分析结果留在原图表。** 支撑阻力、趋势线和斐波那契等结果可转换成 MT5 图表对象，和当前品种及其价格走势一起查看。
- **模型能取所需数据。** 面板将图表上下文交给模型，配套 MCP 服务提供行情、账户与历史数据查询，减少手工搬运数值。
- **执行入口有具体前置条件。** 交易快捷按钮要求会话内确认风险提示，挂单入场还检查已有的有效计划。分析失败和连接状态有明确反馈。
- **复盘有文件输出。** 对话可以直接保存为 TXT 和 Markdown，便于归档、标注和交流。

| 工作方式 | 主要用途 |
| --- | --- |
| [MT5 原生图表和指标](https://www.metatrader5.com/en/terminal/help/charts_analysis/indicators) | 直接读取指标值、查看走势和配置图表 |
| 通用 AI 对话 | 解释用户提供的信息，讨论分析思路或整理笔记 |
| **AI Trader for MT5** | 在同一张 MT5 图表获取分析说明和可视标注，按需调用交易终端工具，并导出复盘记录 |

## 功能一览

| 模块 | 能做什么 | 使用条件与结果 |
| --- | --- | --- |
| 图表内行情面板 | 显示当前品种的 Bid、Ask 和点差，同时展示余额、净值、盈亏等账户概要 | EA 挂载后随行情更新 |
| AI 多轮对话 | 发起自由提问或快捷分析，结合上下文继续追问 | 配置模型服务，回答显示在面板，可清空或导出对话 |
| 指标与周期分析 | 读取 K 线与 EMA、MACD、RSI、ATR、布林带、随机指标和 ADX 等数据，部分分析会读取多个周期 | 所需品种、周期和指标数据须可用 |
| 图表标注与形态 | 支撑阻力、趋势线、斐波那契、孕线、Pin Bar、吞没，另有日内和趋势分析入口 | 手动触发，成功时可见图表对象与文字说明，面板可清除绘图 |
| 账户与订单查询 | 查看账户、当前持仓、挂单、历史订单与成交，查询品种信息和 K 线 | 通过 MCP 服务读取 MT5 数据 |
| 交易与仓位工具 | 买卖、推保护、平仓、清理挂单。配套服务还有订单修改和按风险估算手数能力 | 取决于会话确认、有效输入及终端和服务权限 |
| 导出与通知 | 对话导出到终端文件目录，发行分支提供手动邮件推送 | 导出需存在对话。邮件还需配置收件地址 |
| 内部测试功能 | 按本机时刻表触发自动流程，发布通过校验的特定入场信号，并跟踪执行和结束状态 | 默认关闭定时执行，须手动启用并满足行情和状态条件。信号状态回传提供补发 |

## 工作流程

已有可运行版本及配套服务时，可按以下顺序上手。

1. **准备图表。** 在 MT5 中打开目标品种和周期，挂载 AI 交易助手 EA。
2. **连接模型。** 配置服务地址、模型名称和凭据，在 MT5 的 WebRequest 设置中允许所需的服务地址。
3. **连接终端工具。** 按需启动 MCP 服务，在 EA 中设置服务地址。面板显示连接状态，可手动重连。
4. **发起分析。** 可以从“指标分析”开始，再选择支撑阻力或趋势线，也可输入类似“总结当前图表的指标分歧，并标出主要价格区域”的研究问题。
5. **核对与留档。** 在图表对照绘图和文字说明。完成后使用导出按钮，保存为 `MQL5/Files/ChatExport_<时间戳>.txt` 与同名 `.md`。

## 技术架构

```text
MT5 图表 · MQL5 EA
├─ K 线、指标与图表对象
├─ 面板、对话上下文与导出
├─ 模型服务 → 分析文本与绘图指令
└─ MCP / FastAPI → Python MetaTrader 5 接口
   └─ 行情、账户、持仓、订单、历史成交
```

模型请求、工具调用和图表绘制分别处理。模型返回被截断、工具调用异常或缺少必需参数时，对应环节会拦截或显示失败。对部分瞬时连接错误、限流和网关错误，模型客户端会有限重试。已登记信号的状态回传失败会由定时检查补发。

## 软件截图

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_mt5_workspace.png" alt="MT5 多品种工作区" width="800"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_ai_trading_panel.png" alt="AI 交易助手图表面板" width="420"/>
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_ea_inputs.png" alt="EA 输入参数配置" width="420"/>
</p>

## 公开状态

这个仓库是旧版 AI Trader for MT5 的独立技术案例，保留项目界面、架构和历史工作流程。此仓库目前没有可下载安装的 EA、完整源码或配套服务。

## 常见问题

- **在哪里开始体验？** 公开仓库用于了解设计和操作方式。运行依赖实际 EA、可用的模型服务，以及按用途配置的 MCP 服务。
- **为什么连接失败或没有绘图？** 先区分模型服务和 MCP 服务的连接状态。分析请求失败、历史数据不足或模型未返回有效绘图指令时，查看面板提示后再试。
- **发行版有定时自动交易吗？** 发行分支的相应按钮是手动邮件推送。定时执行和入场信号发布属于内部测试分支。
- **分析能直接作为交易依据吗？** 模型输出可能失准或过时。项目用于软件工程与量化研究，相关分析不构成投资建议，涉及执行的流程应首先在受控模拟环境验证。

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

## 许可证

本公开案例的原创文档和截图采用 [MIT 许可证](./LICENSE)。授权范围见 [NOTICE.md](./NOTICE.md)。

## 联系作者

- 邮箱 · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎扫描下方二维码联系我。

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab 作者微信二维码，点击查看原图" width="220"></a></p>
