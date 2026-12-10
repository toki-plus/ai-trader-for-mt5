# AI Trader for MT5 · A trading assistant architecture case study

[简体中文](./README.md)

Explore how an MT5 trading assistant brings together market data, strategy signals, risk rules, and trade review. The case study includes a multi-symbol workspace, a chart panel, and EA settings.

This repository contains the architecture and historical interface screenshots. For a downloadable MT5 tool, see [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant).

## Example workflow

Start with the multi-symbol workspace, then look at the controls for a single instrument. The EA input screenshot shows which settings traders can configure.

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

## Problem Context

Automated trading systems combine market data, strategy logic, order state, risk controls, exception handling, and review records. Allowing an LLM to issue trading instructions directly can create incomplete context, untraceable output, and ineffective risk boundaries.

This design places AI in a constrained analysis layer and uses deterministic tools, rules, and risk modules to control data access and execution.

## Design Goals

- Manage market, account, position, signal, and historical data consistently
- Convert strategy and risk constraints into executable configuration
- Provide structured and auditable context for AI-assisted analysis
- Separate research, signals, execution, and post-trade review
- Protect against disconnects, duplicate signals, and order-state exceptions

## Reference Architecture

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

## Main Modules

### MT5 and Service Integration

- **MetaTrader 5 Python client wrapper**: unifies account, market data, order, position, deal-history, and order-history operations.
- **MCP-style tool server architecture**: exposes MT5 capabilities as tool interfaces for external AI agents or automation workflows; a FastAPI service layer turns trading queries and data analysis into service endpoints.
- MCP and API boundaries for external tool calls.
- A desktop GUI launcher provides the management entry point; together with configuration, logging, licensing, and update modules, it lowers the friction of deployment and long-term maintenance.

### Strategy and Risk

- **Modular EA architecture**: strategy logic, risk logic, signal handling, UI panel, and configuration management are separated for easier maintenance and extension.
- Strategy parameters and rule configuration; position sizing supports fixed lot, percentage risk, partial take-profit, and trailing-stop patterns.
- **Maximum drawdown control** (account-, strategy-, or symbol-level) and a **daily loss limit** to prevent loss expansion during abnormal markets or execution errors.
- Trade filters by spread, slippage, trading session, and symbol status; protection against connection interruption, order failure, duplicate signals, and abnormal order states.
- Signal creation, update, expiry, and execution-state management.

### Signal Lifecycle and Chart Tools

- **Signal tracking system**: manages the full lifecycle of trading signals — generation, update, expiration, execution, and review.
- **Signal publishing module**: outputs strategy signals to external systems, leaving room for notification, dashboard, or subscription integrations.
- **Chart drawing tools**: draw key price zones, signal markers, and analysis objects directly on MT5 charts; a custom UI panel provides status display and control entries inside the terminal.

### AI-Assisted Analysis

- Assemble market, account, and strategy context: account information, positions, signals, history, and chart state are managed consistently to avoid decisions on incomplete information.
- Convert trading discipline, risk rules, execution preferences, and analysis procedures into reusable prompts and configuration modules.
- Produce research observations or candidate plans within explicit rules; preserve analysis inputs, outputs, and state transitions for review.
- Keep model output separate from final execution authority.

### Trading Research and Review

- Read MT5 historical orders and deals into structured analysis data; extensible to backtest-report parsing and optimization-result comparison.
- A trading log system records key execution states for easier debugging.
- Secondary analysis with pandas / numpy; trade history, signal context, and market state can be handed to an AI for assisted summaries and diagnostics.

## Project Status

This repository presents the problem decomposition, architecture, and interface prototype. The full implementation, service configuration, and deployment code are not public, so the repository should not be treated as a ready-to-run open-source trading system.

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

## Finance and Quantitative Projects

I share my latest MT5 tools and market research at [TokiQuantLab](https://github.com/TokiQuantLab).

- [Toki Finance Daily](https://github.com/TokiQuantLab/toki-finance-daily) — A daily market brief with financial news, economic events, and technical data.
- [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — An MT5 workspace for charting, batch orders, and position management, with a demo-account edition.

## Get in touch

If you found this case study helpful, I’d appreciate a star. You can also reach me on WeChat to talk about MT5 tools, risk controls, or reviewing trades.

My WeChat code is below. You’ll also find my email and other ways to reach me on the [TokiQuantLab profile](https://github.com/TokiQuantLab).

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab WeChat QR code, open to view full size" width="220"></a></p>
