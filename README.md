# Autonomous Algorithmic Trading Infrastructure

**Notice:** *This repository serves as a public architectural overview of my proprietary algorithmic trading system. Due to the presence of live financial capital, API keys, and proprietary Alpha models, the core execution code (`live_trader.py`) remains strictly private. This document details the infrastructure, risk-management state machine, and cloud deployment architecture.*

---

## 🚀 System Overview
This project is a fully autonomous, high-frequency intraday trading bot deployed on **AWS EC2** using **Docker**. It connects to live market data streams, executes trades based on quantitative signals, and manages real-time PnL accounting with institutional-grade risk management constraints.

### Core Capabilities
- **High-Probability Execution:** Enforces a strict `0.75` confidence threshold and `0.40%` profit floor to eliminate high-friction, net-negative trades.
- **Precision Financial Accounting:** Real-time net PnL calculations factoring in exact brokerage charges, transaction taxes, and slippage.
- **Autonomous Recovery:** Persistent state management in an AWS database ensures the bot recovers seamlessly from unexpected downtime or AWS instance reboots.

---

## 🏗️ Architecture & Deployment

```mermaid
graph TD
    subgraph AWS Cloud Environment
        A[EC2 Instance - Docker Container] -->|Live Execution Engine| B(live_trader.py)
        B -->|Read/Write State| C[(AWS RDS Database)]
        C -->|Logs Trades & PnL| D[Performance Analytics Engine]
    end

    subgraph Market Connectivity
        E[Financial Broker API] -->|Websockets - Live Ticks| B
        B -->|REST/FIX - Order Routing| E
    end

    subgraph Risk Management Subsystem
        F[Circuit Breaker Module] -.->|Monitors Drawdown| B
        G[Time-based Square-off] -.->|Triggers at 3:15 PM| B
        H[Market Calendar API] -.->|Checks Holidays| B
    end
```

---

## 🛡️ Institutional-Grade Risk Management

The system's longevity is protected by a multi-layered, stateful risk management engine:

1. **Persistent Circuit Breakers:** 
   If the portfolio hits a predefined maximum drawdown threshold, the bot triggers a "Shadow Portfolio" circuit breaker, halting live capital deployment and switching to paper-trading to verify market stabilization before resuming.
2. **End-of-Day (EOD) Square-Off:** 
   An automated CRON-based state machine forcibly liquidates all open intraday positions exactly at **3:15 PM**. This strict mechanism entirely eliminates overnight gap risk.
3. **Cooldown Optimization:** 
   Incorporates dynamically adjusted cooldown periods post-trade to prevent rapid overtrading and noise-chasing during high-volatility spikes.
4. **Calendar Awareness:** 
   Automated daily checks against market holiday APIs to prevent authentication failures and execution loops on non-trading days.

---

## 💻 Tech Stack
- **Language:** Python 3.10+
- **Infrastructure:** AWS EC2, AWS RDS, Docker
- **Data & APIs:** Financial Broker WebSockets, REST APIs
- **Design Patterns:** State Machines, Event-Driven Architecture, Retry/Backoff algorithms

---

*This architecture demonstrates my capability to build highly resilient, fault-tolerant production systems where system failure results in immediate financial loss.*
