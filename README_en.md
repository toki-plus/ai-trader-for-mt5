# AI-Trader-For-MT5: AI Trading Assistant and EA Engineering Framework for MetaTrader 5

[简体中文](./README.md) | [English](./README_en.md)

[![GitHub stars](https://img.shields.io/github/stars/toki-plus/ai-trader-for-mt5?style=social)](https://github.com/toki-plus/ai-trader-for-mt5/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/toki-plus/ai-trader-for-mt5?style=social)](https://github.com/toki-plus/ai-trader-for-mt5/network/members)

**`AI-Trader-For-MT5` is a trading system engineering framework built around MetaTrader 5, MQL5, Python, and large language models. It is designed to help traders and trading teams turn strategy rules, risk discipline, signal tracking, trade review, and AI-assisted analysis into a runnable, testable, and maintainable trading toolchain.**

Do you already have a trading idea but struggle to turn it into a stable EA?  
Have you used or commissioned EAs before, only to find that they lack risk control, logs, monitoring, parameter management, or long-term maintenance?  
This project is built for that kind of practical need: it does not promise magic profits; it focuses on engineering trading logic into reliable software systems.

> Source code is not publicly released. This repository is used to showcase project capabilities, technical direction, and custom development services.

<p align="center">
  <a href="https://jackedu.shop/index.html" target="_blank">
    <img src="./images/cover_mt5_workspace.png" alt="AI-Trader-For-MT5 runtime demo" width="800"/>
  </a>
  <br>
  <em>AI-Trader-For-MT5 running inside a multi-symbol MetaTrader 5 workspace.</em>
</p>

---

## 🔗 Online Resources

-   **[Official Website](https://jackedu.shop/index.html)**: Product entry for JuXian AI Golden Eye, covering the AI trading system, real-time signals, position sizing, and one-click order workflow.
-   **[Setup Tutorial](https://jackedu.shop/tutorial.html)**: Step-by-step guide for package setup, MT5 algo-trading permissions, launcher activation, MCP service connection, and EA parameter configuration.
-   **[Live Trading Plans](https://jackedu.shop/plans.html)**: Authorized users can view AI-generated real-time and historical trading plans, signal status, and performance-style statistics.

> Trading plans and AI analysis outputs are provided for research and educational reference only. They do not constitute investment advice. Automated trading involves risk, and all trading decisions remain your own responsibility.

---

## ✨ Core Capabilities

This project is built around real MT5 automation requirements, covering strategy implementation, risk execution, signal tracking, and AI-assisted analysis.

### 🧠 AI Trading Assistant Framework

-   **LLM-assisted analysis**: Organizes market context, positions, historical signals, and strategy rules into structured context for AI-assisted analysis and review.
-   **Trading context management**: Unifies account information, positions, signals, history, and chart state to avoid incomplete or inconsistent analysis.
-   **Prompt and rule system**: Converts trading discipline, risk rules, execution preferences, and analysis procedures into reusable prompts and configuration modules.
-   **Transparent logs**: Records AI analysis, signal generation, state changes, and execution results for review and debugging.

### ⚙️ MT5 EA Engineering

-   **Modular EA architecture**: Separates strategy logic, risk logic, signal handling, UI panel, and configuration management for easier maintenance and extension.
-   **Signal tracking system**: Manages the full lifecycle of trading signals, including generation, update, expiration, execution, and review.
-   **Signal publishing module**: Outputs strategy signals to external systems, making it easier to connect notifications, dashboards, or subscription systems.
-   **Chart drawing tools**: Draws key price zones, signal markers, and analysis objects directly on MT5 charts.
-   **Custom UI panel**: Provides a more intuitive status display and control entry inside the MT5 terminal.

### 🌉 Python and MT5 Bridge

-   **MetaTrader 5 Python client wrapper**: Encapsulates account, market data, order, position, deal history, and order history operations.
-   **MCP-style tool server architecture**: Exposes MT5 capabilities as tool interfaces that can be used by external AI agents or automation workflows.
-   **FastAPI service layer**: Turns trading queries, data analysis, and external calls into service endpoints.
-   **GUI launcher**: Provides a desktop management entry to reduce deployment and usage friction.
-   **Logging, licensing, and update modules**: Provides infrastructure for commercial delivery, private deployment, and long-term maintenance.

### 🛡️ Risk and Execution Modules

-   **Maximum drawdown control**: Supports account-level, strategy-level, or symbol-level risk limits.
-   **Daily loss limit**: Prevents continuous loss expansion during abnormal market conditions or execution errors.
-   **Position sizing**: Supports fixed lot, percentage risk, partial take-profit, trailing stop, and breakeven logic.
-   **Trade filters**: Filters trades by spread, slippage, trading session, symbol status, and other execution conditions.
-   **Exception protection**: Handles connection interruption, order failure, duplicate signals, abnormal order states, and similar issues.

### 📊 Trading Research and Review Tools

-   **Historical trade analysis**: Reads MT5 historical orders and deals, then converts them into structured analysis data.
-   **Backtest report analysis**: Can be extended to parse backtest results, compare optimization results, and evaluate strategy performance.
-   **Trading log system**: Records key strategy execution states to make debugging easier.
-   **Python data analysis bridge**: Supports secondary analysis with pandas and numpy.
-   **AI-assisted trade review**: Uses trade history, signal context, and market state for AI-assisted summaries and diagnostics.

---

## 🧩 Custom Development Services

This project is not only a technical experiment. It is also a practical delivery framework for MT4 / MT5 trading system development.

### 1. EA Development

For clients who already have clear trading rules and want to automate them.

Available development directions include:

-   Indicator-based EA
-   Breakout EA
-   Grid EA
-   Martingale / anti-martingale EA
-   Multi-symbol EA
-   Multi-timeframe EA
-   Trend-following EA
-   Signal alert EA
-   Semi-automatic trading tool
-   Risk-control EA

### 2. Strategy Engineering

For clients who have a trading idea but have not yet fully clarified the rules.

Available support includes:

-   Entry rule clarification
-   Exit rule clarification
-   Stop-loss and take-profit rule design
-   Position sizing rule design
-   Risk limit specification
-   Strategy execution flow breakdown
-   Backtest logic organization
-   Parameter structure design

The goal is to turn manual trading experience into machine-executable, testable, and maintainable rules.

### 3. Trading Tool Development

In addition to complete EAs, I can also develop trading assistant tools:

-   MT5 historical data export tool
-   Trading journal analyzer
-   Backtest report parser
-   Optimization result analyzer
-   Telegram / email / webhook signal notification
-   Multi-account monitoring tool
-   VPS runtime monitoring tool
-   Strategy licensing system
-   Python + MT5 data bridge

### 4. Private Deployment and Long-Term Maintenance

For clients who need stable operation and future iterations.

Available services include:

-   VPS environment deployment
-   MT4 / MT5 installation and configuration
-   EA installation and debugging
-   Broker environment adaptation
-   Runtime log troubleshooting
-   Version updates
-   Exception monitoring
-   Monthly maintenance

---

## 📸 Screenshots

<p align="center">
  <img src="./images/cover_mt5_workspace.png" alt="MT5 multi-symbol workspace" width="800"/>
  <br>
  <em>MT5 multi-symbol workspace: AI trading assistants attached to multiple symbols, with chart annotations, pending orders, account information, and terminal state monitored in one place.</em>
</p>

<p align="center">
  <img src="./images/cover_ai_trading_panel.png" alt="AI trading assistant panel" width="450"/>
  <br>
  <em>AI trading assistant panel: displays live bid/ask price, spread, AI dialogue logs, quick commands, balance, equity, floating P/L, and position information directly inside MT5 charts.</em>
</p>

<p align="center">
  <img src="./images/cover_ea_inputs.png" alt="EA input parameters" width="800"/>
  <br>
  <em>EA input parameters: supports LLM API settings, MCP service configuration, trading parameters, email notification, UI panel settings, and indicator parameters such as EMA, MACD, RSI, ATR, Bollinger Bands, KDJ, and ADX.</em>
</p>

---

## 💼 Pricing Reference

Final pricing depends on strategy complexity, source code requirements, deployment scope, and maintenance needs.

| Service Type                                                 |          Starting Price |
| :----------------------------------------------------------- | ----------------------: |
| Simple indicator / script                                    |                 ¥1,000+ |
| Simple EA                                                    |                 ¥3,000+ |
| Standard EA                                                  |                 ¥8,000+ |
| Complex EA / multi-symbol / multi-timeframe / advanced risk control |                ¥20,000+ |
| Trading research tool                                        |                ¥10,000+ |
| Private deployment                                           |                ¥20,000+ |
| Monthly maintenance                                          | ¥1,000 - ¥8,000 / month |

Exclusive development, strict NDA, source-code delivery, long-term maintenance, or team-level system development will be quoted separately.

---

## 📝 Before Requesting Custom Development

If you need a custom EA or trading tool, please prepare the following information if possible:

1.  Trading platform: MT4 or MT5
2.  Trading symbol(s)
3.  Timeframe(s)
4.  Entry rules
5.  Exit rules
6.  Stop-loss and take-profit rules
7.  Position sizing rules
8.  Maximum risk limits
9.  Whether source code is required
10. Whether deployment and ongoing maintenance are required

If your strategy rules are not yet clear, strategy engineering can be done first before development begins.

---

## ⚠️ Important Disclaimer

This project only provides software development, technical implementation, and trading research tool services. It does not constitute investment advice.

I do not provide:

-   Profit guarantees
-   Investment advice
-   Fund management
-   Managed trading
-   Guaranteed-profitable strategies
-   Responsibility for trading losses
-   Unauthorized copying or resale of client strategies

Automated trading involves high risk and may lead to significant financial losses.  
All trading decisions and trading risks are the sole responsibility of the user.

---

## 🔐 Intellectual Property Policy

Client-provided private strategy logic belongs to the client.

I may reuse general-purpose engineering components, such as:

-   Logging modules
-   Risk-control templates
-   Order-management utilities
-   Notification modules
-   UI components
-   Deployment tools
-   Backtesting and analysis workflows

I do not reuse, publish, or resell a client’s private strategy logic without explicit authorization.

---

<p align="center">
  <strong>For custom development or technical inquiries, please connect via:</strong>
</p>

<table align="center">
  <tr>
    <td align="center">
      <img src="./images/wechat.png" alt="WeChat QR code" width="200"/>
      <br />
      <sub><b>Personal WeChat</b></sub>
      <br />
      <sub>WeChat ID: toki-plus</sub>
      <br />
      <sub>(Please include your purpose when adding me)</sub>
    </td>
    <td align="center">
      <img src="./images/gzh.png" alt="Official account QR code" width="200"/>
      <br />
      <sub><b>Public Account</b></sub>
      <br />
      <sub>Technical notes and project updates</sub>
    </td>
  </tr>
</table>

<p align="center">
  GitHub: <a href="https://github.com/toki-plus">https://github.com/toki-plus</a>
</p>

## 📂 My Other Open-Source Projects

-   **[Netease Downloader](https://github.com/toki-plus/netease-downloader)**: An elegant, feature-rich desktop application for downloading high-quality and lossless music from Netease Cloud Music, with support for playlists, albums, QR login, and automatic metadata tagging.
-   **[AI-Trader-For-MT4](https://github.com/toki-plus/ai-trader-for-mt4)**: An LLM-driven autonomous MT4 trading robot framework that turns large language models into AI trading agents capable of sensing, reasoning, and acting on MetaTrader 4.
-   **[Auto USPS Tracker](https://github.com/toki-plus/auto-usps-tracker)**: A batch USPS logistics tracker designed for cross-border e-commerce sellers, supporting batch tracking and Excel report generation.
-   **[AI Mixed Cut](https://github.com/toki-plus/ai-mixed-cut)**: An AI content re-creation and mixed-cut tool that deconstructs existing videos into creative assets and automatically generates new short-form videos.
-   **[AI Video Workflow](https://github.com/toki-plus/ai-video-workflow)**: A fully automated AI-native video generation workflow integrating text-to-image, image-to-video, and text-to-music models for one-click AIGC short video creation.
-   **[AI Highlight Clip](https://github.com/toki-plus/ai-highlight-clip)**: An AI-powered intelligent clipping tool that automatically analyzes long videos and extracts highlight clips for short-form content distribution.
-   **[AI TTV Workflow](https://github.com/toki-plus/ai-ttv-workflow)**: An AI-powered text-to-video workflow that turns scripts into short videos with voiceover, subtitles, and cover images.
-   **[AB Video Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator)**: A video deduplication and fingerprint-reconstruction tool that changes video data characteristics through high-frame-rate frame sampling and blending.
-   **[Video Mover](https://github.com/toki-plus/video-mover)**: An automated content creation pipeline for video monitoring, downloading, multi-dimensional processing, AI title generation, and multi-platform publishing.


## 🤝 Collaboration Workflow

If you need MT4 / MT5 EA development, trading tools, or private deployment, please prepare your strategy rules and delivery goals first. A typical collaboration process looks like this:

-   Clarify the requirement scope, including platform, symbols, timeframes, risk rules, source-code needs, and deployment requirements.
-   Quote based on complexity, with delivery scope, revision limits, and maintenance options defined upfront.
-   After development, complete local testing, Demo account validation, and deployment handoff.

---

If this project interests you in MT4 / MT5 automation development, feel free to contact me to discuss your requirements.



