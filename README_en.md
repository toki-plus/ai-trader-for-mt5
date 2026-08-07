# AI Trader for MT5

An architecture case study for AI-assisted trading research and controlled execution on MetaTrader 5.

The solution explores how market data, strategy rules, risk constraints, trading state, and LLM-assisted analysis can be organized into a traceable engineering workflow. Its purpose is to improve research, review, and execution discipline, not to promise trading performance.

> This repository is a public technical case study. It contains architecture notes and interface examples, but not the complete implementation. The material is for software-engineering and quantitative-research purposes only and is not investment advice.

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

- MetaTrader 5 Python client abstraction
- MCP and API boundaries for external tool calls
- Account, market, order, position, and history interfaces
- Desktop launcher, configuration, and logging entry points

### Strategy and Risk

- Strategy parameters and rule configuration
- Position sizing, drawdown, daily-loss, and trading-session limits
- Spread, slippage, connectivity, and duplicate-signal protection
- Signal creation, update, expiry, and execution-state management

### AI-Assisted Analysis

- Assemble market, account, and strategy context
- Produce research observations or candidate plans within explicit rules
- Preserve analysis inputs, outputs, and state transitions for review
- Keep model output separate from final execution authority

## Interface Example

![MT5 workspace](./images/cover_mt5_workspace.png)

## Project Status

This repository presents the problem decomposition, architecture, and interface prototype. The full implementation, service configuration, and deployment code are not public, so the repository should not be treated as a ready-to-run open-source trading system.

## Risk Notice

- LLM output can be incorrect, outdated, or inconsistent.
- Backtests and historical results do not predict future performance.
- Automated trading requires extensive validation in demo and controlled environments.
- Users remain responsible for all trading decisions and outcomes.
