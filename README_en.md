# AI Trader for MT5

[简体中文](./README.md)

AI Trader for MT5 is a prototype AI assistant embedded in a MetaTrader 5 chart. Ask questions beside the chart, request indicator analysis, draw support, resistance, or trend lines, and export conversations for review. With the companion MetaTrader MCP service running, the panel can also retrieve account and position information.

[Screenshots](#screenshots-and-demo) · [Walkthrough](#from-chart-questions-to-trade-review) · [Availability](#availability) · [Contact](#contact)

## Background

Switching between charts, account records, and an AI chat makes it easy to lose track of which instrument and market context informed an answer. This prototype puts the conversation and drawing tools in MT5 and uses a separate service for account data and terminal actions. It gives you distinct places to review the analysis, the action the software permitted, and the terminal’s result.

## Who it is for

- Traders exploring how an AI assistant can analyze and annotate charts inside MT5.
- Developers designing an MT5 panel who want to see how the terminal, the model, and account tools can work together.
- Readers looking for a tool to try can download the [TokiQuantLab EA demo edition](https://github.com/TokiQuantLab/toki-mt5-trading-assistant).

## Example workflow

While reviewing an instrument, request indicator analysis on the current chart, then use the support, resistance, or trend-line tools to mark the result. Check existing exposure through the companion service when it matters to the analysis. Later, compare the chart annotations and exported conversation with the terminal records to see what the system proposed and what actually happened.

## Screenshots and demo

<p align="center">
  <img src="./images/cover_mt5_workspace.png" alt="MT5 multi-symbol workspace" width="800"/>
  <br>
  <em>MT5 multi-symbol workspace: several symbols run the AI trading assistant side by side, with chart markers, pending-order state, account information, and the terminal monitored in one view.</em>
</p>
<p align="center">
  <img src="./images/cover_ai_trading_panel.png" alt="AI trading assistant panel" width="450"/>
  <br>
  <em>AI trading assistant panel: live bid/ask, spread, AI conversation log, quick commands, balance, equity, P&amp;L, and position details inside the MT5 chart.</em>
</p>
<p align="center">
  <img src="./images/cover_ea_inputs.png" alt="EA input parameters" width="800"/>
  <br>
  <em>EA input parameters: LLM API, MCP service, trading parameters, notification email, UI panel, and indicator settings for EMA / MACD / RSI / ATR / Bollinger Bands / KDJ / ADX.</em>
</p>

## From chart questions to trade review

### Chart panel and model connection

The reference implementation loads as an EA on the chosen symbol chart. Configure the model connection in the EA inputs and allow the relevant addresses in MT5’s WebRequest settings. Enter questions in the chat or use the shortcuts for indicators, support and resistance, and trend lines. Text appears in the conversation and drawing analyses can add chart annotations.

### Accounts, positions, and terminal actions

The companion MetaTrader MCP service has a separate desktop window. After the EA connects, the panel can use the account, position, and trading tools. A connection failure appears in the panel, where you can reconnect after checking the service.

Trading buttons require acknowledgement of the risk notice in the current EA session. A pending entry also requires a validated trade plan. Review the plan, tool response, and terminal order record as separate steps.

### Conversation export and build differences

Export writes timestamped `.txt` and `.md` files under the terminal’s `MQL5/Files` folder. The model client retries some temporary failures. The panel shows MCP connection errors.

The historical source has two build branches. The release branch uses the relevant panel button to send email when a recipient and conversation are available. The internal test branch uses that button for scheduled trading, which starts disabled. Signal publication is also an internal test feature, attempted only for certain validated entry analyses.

## Architecture

| Part | Responsibility |
| --- | --- |
| MT5 chart and EA | Provide the conversation, chart annotations, configuration, and action responses. |
| Model client | Send questions and market context, return analysis, and retry some temporary errors. |
| MetaTrader MCP service | Provide account, position, and terminal action tools. |
| Trade plans and logs | Check prerequisites before execution and record what happened for review. |

## Availability

This repository presents the earlier application and its workflow. The description was checked against a historical source copy. Screenshots may reflect different builds. The current downloadable tool is available in the [TokiQuantLab EA repository](https://github.com/TokiQuantLab/toki-mt5-trading-assistant).

Evaluate comparable trading tools on a demo account first, where you can inspect their signals, risk checks, and execution feedback.

## 📂 More Projects

- [video-mover](https://github.com/toki-plus/video-mover) — Automated multi-platform content distribution pipeline: media processing, metadata generation, scheduling, platform adapters
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — Long-video smart triage: Whisper transcription + LLM scoring + human review
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — Desktop text-to-video workflow with human-in-the-loop checkpoints
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — Multi-model AIGC video pipeline orchestrating image, video and music services
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — Video re-creation workflow via structured asset library and script reassembly
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 controlled-execution framework: constrained tools, risk rules, state management
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — Batch shipment tracking and Excel reporting for cross-border e-commerce
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — Experimental video re-creation tool based on high-frame-rate blending
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — Netease Cloud Music desktop downloader: QR login, queue, ID3 tagging

## Finance and Quantitative Projects

I share my latest MT5 tools and market research at [TokiQuantLab](https://github.com/TokiQuantLab).

- [Toki Finance Daily](https://github.com/TokiQuantLab/toki-finance-daily) — A daily market brief with financial news, economic events, and technical data.
- [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — An MT5 workspace for charting, batch orders, and position management, with a demo-account edition.

## Contact

If you’re interested in this project, consider giving it a star. Your support encourages me to keep improving it.

Scan the WeChat QR code below if you’d like to learn more, share feedback, or discuss a collaboration.

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab WeChat QR code, open to view full size" width="220"></a></p>

[More contact options](https://github.com/TokiQuantLab)
