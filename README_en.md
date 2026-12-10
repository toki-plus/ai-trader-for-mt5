# AI Trader for MT5

[简体中文](./README.md) · [English](./README_en.md)

An **AI trading assistant inside MetaTrader 5 charts**. Review market data, interpret indicators, annotate prices, query account state, and access trading tools from the chart panel. Export the conversation for later review.

> This is an early MT5 engineering case study from toki-plus. The public repository documents the architecture and interface. The full EA source, companion service, and runtime configuration are private.

**Contents** · [Who it is for](#background-and-audience) · [Features](#features) · [Workflow](#workflow) · [Screenshots](#screenshots) · [FAQ](#faq) · [Contact](#contact)

## Background and Audience

A single chart review can involve reading several timeframes, interpreting indicators, marking prices, and checking open positions and pending orders. The evidence can end up scattered across charts, terminal windows, and chat notes. This project uses the active MT5 chart as the workspace and gives the model structured access to terminal data through a companion service.

| Audience | What it helps with |
| --- | --- |
| Active MT5 users | Review prices, spreads, indicators, and account state on the chart, with analysis and annotations close at hand |
| Strategy researchers and reviewers | Run common analyses, export the conversation, and revisit the decision alongside order and deal history |
| EA and integration developers | Study how an MQL5 panel, Python service, MCP tools, model requests, and trade events fit together |

## Highlights and Positioning

- **Analysis stays on the chart.** Support and resistance, trend lines, and Fibonacci levels can become native MT5 objects on the active symbol.
- **The model can request data.** The chart supplies context and MCP tools expose market, account, and historical data, reducing manual copying.
- **Trading actions have explicit prerequisites.** Quick execution actions require a session-level risk acknowledgement. Pending-order entry also checks for a validated plan.
- **Review has a tangible output.** Save the conversation as TXT and Markdown for archiving and annotation.

| Workflow | Best suited to |
| --- | --- |
| [Native MT5 chart and indicators](https://www.metatrader5.com/en/terminal/help/charts_analysis/indicators) | Reading indicator values, inspecting price action, and configuring chart views |
| General-purpose AI chat | Interpreting information supplied by the user, discussing reasoning, or organizing notes |
| **AI Trader for MT5** | Adding explanations and annotations to an MT5 chart, requesting terminal data, and exporting the review in one workflow |

## Features

| Area | What it covers | Inputs and results |
| --- | --- | --- |
| Chart-side market panel | Bid, ask, spread, balance, equity, and profit or loss | Updates with market activity after the EA is attached |
| Multi-turn AI chat | Free-form questions and quick analysis commands with conversation context | Requires a model connection. Answers appear in the panel and can be cleared or exported |
| Indicator and timeframe analysis | Candles and indicators including EMA, MACD, RSI, ATR, Bollinger Bands, Stochastic, and ADX. Some analyses read multiple timeframes | Requires sufficient data for the symbol and timeframes |
| Drawing and candle patterns | Support and resistance, trend lines, Fibonacci, inside bars, pin bars, and engulfing patterns, plus intraday and trend analysis | User-triggered, with chart objects and explanations when successful. Drawings can be cleared |
| Account and order queries | Account information, positions, pending orders, historical orders and deals, symbol details, and candles | Reads data through the companion MCP service |
| Trading and sizing tools | Buy and sell actions, moving stops toward breakeven, closing positions, and clearing pending orders. The service also exposes order modification and risk-based lot estimation | Subject to session acknowledgement, valid inputs, and terminal and service permissions |
| Export and notification | Local chat export and manual email delivery in the release branch | Export requires a conversation. Email also requires a configured recipient |
| Internal testing | Scheduled flows, publishing validated entry signals, and tracking execution and final state | Scheduled execution starts disabled. It must be enabled explicitly and meet market and state conditions. Failed signal updates can be retried |

## Workflow

If you already have a runnable build and the companion service, follow this sequence.

1. **Prepare the chart.** Open the desired symbol and timeframe in MT5 and attach the AI Trading Assistant EA.
2. **Connect a model.** Enter the service address, model name, and credentials. Allow the required service addresses in MT5 WebRequest settings.
3. **Connect terminal tools.** Start the companion MCP service as needed and configure its address in the EA. The panel shows connection status and provides a reconnect button.
4. **Run an analysis.** Start with an indicator review, support and resistance, or a trend line. A sample research prompt is “Summarize where the indicators disagree and mark the main price zones on this chart.”
5. **Review and save.** Inspect the annotations alongside the explanation. Export writes `MQL5/Files/ChatExport_<timestamp>.txt` and a matching `.md` file.

## Architecture

```text
MT5 chart · MQL5 EA
├─ Candles, indicators, and chart objects
├─ Panel, conversation context, and export
├─ Model service → explanations and drawing instructions
└─ MCP / FastAPI → Python MetaTrader 5 interface
   └─ Market, account, positions, orders, and history
```

Model requests, tool calls, and chart drawing are handled separately. Truncated model responses, invalid tool calls, and missing arguments can stop the affected step. The client retries certain transient errors, rate limits, and gateway failures. A periodic check can resend failed status updates for registered signals.

## Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_mt5_workspace.png" alt="MT5 multi-symbol workspace" width="800"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_ai_trading_panel.png" alt="AI trading assistant chart panel" width="420"/>
  <img src="https://raw.githubusercontent.com/toki-plus/ai-trader-for-mt5/main/images/cover_ea_inputs.png" alt="EA input parameters" width="420"/>
</p>

## Public Availability

This repository is a standalone case study for the earlier AI Trader for MT5 project. It documents the interface, architecture, and original workflow. No EA download, complete source code, or companion service is available from this repository.

## FAQ

- **How do I try it?** The public repository explains the design and interaction flow. Running it requires the EA, a working model service, and the companion MCP service where applicable.
- **Why did it fail to connect or draw?** Check the model and MCP connection states separately. The panel reports failed requests, insufficient data, or missing drawing instructions when those conditions are detected.
- **Is scheduled trading in the release build?** The release branch uses the corresponding button for manual email delivery. Scheduled execution and entry-signal publishing are internal test features.
- **Can I trade on the model output alone?** Model results may be inaccurate or outdated. This is a software engineering and quantitative research project. The analysis is not investment advice. Execution flows should be evaluated in a controlled demo environment first.

## ⚠️ Risk Notice and Disclaimer

This project is for software-engineering and quantitative-research purposes only. It is not investment advice, and it does not offer profit guarantees, managed trading, or fund custody.

- LLM output can be incorrect, outdated, or inconsistent.
- Backtests and historical results do not predict future performance.
- Automated trading involves high risk and requires extensive validation in demo and controlled environments.
- Users remain responsible for all trading decisions and outcomes. The author accepts no liability for any direct or indirect loss arising from the use of this repository's content.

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

## License

The original documentation and screenshots in this public case study are available under the [MIT License](./LICENSE). See [NOTICE.md](./NOTICE.md) for the scope.

## Contact

- Email · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)

Scan the WeChat QR code below if you’d like to learn more, share feedback, or discuss a collaboration.

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab WeChat contact QR code, select to view full size" width="220"></a></p>
