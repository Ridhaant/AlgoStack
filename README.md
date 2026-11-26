<p align="center">
  <img src="docs/assets/algostack-3d-hero.svg" alt="AlgoStack Multi-Market Algorithmic Trading Engine 3D Isometric Hero" width="100%" />
</p>

<h1 align="center">AlgoStack — Multi-Market Algorithmic Execution, GPU Sweep &amp; ZeroMQ IPC Terminal</h1>

<p align="center">
  <strong>Production-engineered algorithmic trading &amp; quantitative parameter-sweeping suite spanning NSE Equities, MCX Commodities, and Binance Spot Crypto — built across 75 Python modules (62,987 LOC), ZeroMQ PUB/SUB buses, CuPy/Numba parallel sweep kernels, deterministic risk guardrails, and a 30-route Plotly Dash terminal.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-62%2C987%20LOC%20(75%20Modules)-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="62,987 Python LOC across 75 modules" />
  <img src="https://img.shields.io/badge/Compute-CuPy%20CUDA%20%7C%20Numba%20JIT-76b900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CuPy CUDA and Numba JIT" />
  <img src="https://img.shields.io/badge/IPC-ZeroMQ%20PUB%2FSUB%20%2B%20JSON-dc2626?style=for-the-badge&logo=zeromq&logoColor=white" alt="ZeroMQ PUB/SUB IPC" />
  <img src="https://img.shields.io/badge/Terminal-30--Route%20Plotly%20Dash-0284c7?style=for-the-badge&logo=plotly&logoColor=white" alt="30-Route Plotly Dash UI" />
  <img src="https://img.shields.io/badge/Deploy-Docker%20Compose%20%7C%20Render-0f766e?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose and Render" />
</p>

---

## Live Plotly Dash Terminal Screenshots

> Rendered directly from [`unified_dash_v3.py`](unified_dash_v3.py) (`v10.7`) inside headless Chromium (`DISABLE_PUBLIC_TUNNEL=1`):

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/01_trading_terminal.png" alt="AlgoStack Equity Trading Terminal (/)" width="100%" /><br/>
      <sub><strong>NSE Equity Desk (<code>/</code>)</strong> — 1–5s feed staleness indicator, S1/S2/S3 scanner heartbeats, open positions &amp; day P&amp;L cards</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/02_commodity_mcx.png" alt="AlgoStack MCX Commodity Desk (/comm)" width="100%" /><br/>
      <sub><strong>MCX Commodity Desk (<code>/comm</code>)</strong> — Gold, Silver, Crude, NatGas &amp; Copper live session monitor (09:00–23:30 IST)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/03_crypto_desk.png" alt="AlgoStack Crypto Binance Desk (/crypto)" width="100%" /><br/>
      <sub><strong>Binance 24/7 Crypto Desk (<code>/crypto</code>)</strong> — BTC, ETH, BNB, SOL &amp; ADA startup anchor tracker and 2h X-multiplier window</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/06_ai_assistant.png" alt="AlgoStack AI Assistant View (/ai)" width="100%" /><br/>
      <sub><strong>Embedded AI Assistant (<code>/ai</code>)</strong> — Interactive strategy explainer for X-multiplier math, scanners, retreat exits &amp; performance metrics</sub>
    </td>
  </tr>
</table>

---

## 3D Isometric Process & IPC Topology

<p align="center">
  <img src="docs/assets/process-topology-3d.svg" alt="AlgoStack Supervised Process Watchdog and ZeroMQ Topology" width="100%" />
</p>

### Engineering Highlights

| Subsystem | Source Module | What It Actually Implements |
| :--- | :--- | :--- |
| **Auto-Healing Process Watchdog** | [`autohealer.py`](autohealer.py) | `ManagedProcess` + `Watchdog` supervising equity, MCX commodity, crypto engines, 9 parallel scanners, news intelligence & Dash UI with restart-loop guards, session boundary awareness (`_is_trading_day`), CPU affinity pinning (`process_affinity.py`), and captive-portal keepalive (`wifi_keepalive.py`). |
| **Topic-Routed ZeroMQ Price Bus** | [`ipc_bus.py`](ipc_bus.py) | `PricePublisher` / `PriceSubscriber` on `tcp://127.0.0.1:28081` (`"equity"` / `"prices"` — 38 NSE symbols) and `tcp://127.0.0.1:28082` (`"crypto"` — 5 coins), tuned with `SNDHWM=2`, `LINGER=0`, `SNDTIMEO=5ms`, optional Redis mirroring (`IPC_BACKEND=redis\|hybrid`), and atomic `levels/live_prices.json` fallback. |
| **Exact-Grid Vectorised Sweep Kernel** | [`sweep_core.py`](sweep_core.py) &amp; [`gpu_sweep.py`](gpu_sweep.py) | 28-digit `Decimal` grid generation (`gen_x_values`) paired with `FastSweepState` &amp; `ParallelSweepRunner` across CuPy CUDA / Numba `@njit` / NumPy backends for S1/S2/S3 intraday X-parameter exploration. |
| **Deterministic Risk Controller** | [`risk_controls.py`](risk_controls.py) | `TradeRiskController` &amp; `OrderRateLimiter` enforcing `MAX_DAILY_DRAWDOWN_INR = 7,500`, `MAX_TRADES_PER_SYMBOL_PER_DAY = 12`, `CONSECUTIVE_LOSS_COOLDOWN_AFTER = 3` (`20 min` symbol lockout), and per-symbol notional exposure caps. |
| **Multi-Asset Best-X Execution** | [`best_x_trader.py`](best_x_trader.py) &amp; siblings | Live `BestXTrader` execution runners for Equities, Commodities (`best_x_trader_commodity.py`), and Crypto (`best_x_trader_crypto.py`) reading dynamic optimal `X` anchors with premarket adjustments and intraday EOD square-off. |
| **Enterprise Security &amp; Audit** | [`enterprise_auth.py`](enterprise_auth.py) | Optional session &amp; TOTP 2FA authentication layer (`ALGOSTACK_AUTH_ENABLED=1`) backed by SQLite user store (`init_db`, `bootstrap_admin`) and structured JSONL audit logging (`audit_event`). |
| **30-Route Unified Web Terminal** | [`unified_dash_v3.py`](unified_dash_v3.py) | `6,567`-line Plotly Dash v3 interface (`NAV_EQ` 8 + `NAV_CM` 8 + `NAV_CR` 8 + `NAV_UT` 6 routes) covering live order desks, history, performance analytics, S1–S3 scanners, optimizer heatmaps, SL insights (`/slinsights`), news intel (`/intel`), security (`/security`), system diagnostics (`/sys`), and AI help (`/ai`). |

---

## Strategy Mathematics — Intraday X-Multiplier &amp; Retreat Engine

<p align="center">
  <img src="docs/assets/algostack-execution-matrix-3d.svg" alt="AlgoStack 3D Isometric Multi-Market Execution, 65/45/25 Retreat and Risk Gate Matrix" width="100%" />
</p>

Defined directly in [`sweep_core.py`](sweep_core.py#L7-L29), each symbol's intraday level ladder is parameterized around its anchor (`prev_close`, `09:35` open re-anchor for NSE, or 2-hour startup anchor for Crypto):

```text
Entry & Target Ladder:
  buy_above  = anchor + X                   sell_below = anchor - X
  step       = X  (0.6 * X special mode)    qty        = int(100_000 // price)
  T1 .. T5   = buy_above  + k * step        ST1 .. ST5 = sell_below - k * step   (k = 1..5)
  buy_sl     = buy_above  - X               sell_sl    = sell_below + X

65 / 45 / 25 Peak Retreat Protection:
  peak_reached guard -> 65% profit warn -> 45% trail arm -> 25% pullback EXIT
  After T/ST/SL or Retreat exit: dynamically re-anchor levels around exit price L
  Round-trip brokerage model: INR 20 flat per round-trip (INR 10 entry + INR 10 exit)
```

### Skills Applied &amp; Engineering Learnings

| Skill Domain | Implemented Patterns &amp; Modules | Key Engineering &amp; Interview Takeaways |
| :--- | :--- | :--- |
| **Multi-Process Supervision** | `ManagedProcess`, `Watchdog`, `_render_supervisor_loop`, CPU affinity (`process_affinity.py`), captive-portal keepalive (`wifi_keepalive.py`) | Isolating market engines, 9 parameter scanners, and the web UI into independent OS processes lets unstable external feeds restart behind rate-limited backoff guards without crashing execution state (`autohealer.py`). |
| **IPC &amp; Backpressure Control** | ZeroMQ `PUB/SUB` (`tcp://127.0.0.1:28081` &amp; `28082`) with `SNDHWM=2`, `LINGER=0`, Redis mirror &amp; atomic `live_prices.json` (`ipc_bus.py`) | Dual-lane IPC decouples sub-millisecond in-memory fan-out from blocking disk I/O while ensuring any standalone UI worker still boots safely from atomic snapshots. |
| **GPU &amp; Vectorised Computing** | `FastSweepState`, `ParallelSweepRunner` (`gpu_sweep.py`), 28-digit `Decimal` grids (`gen_x_values` in `sweep_core.py`) | Switching per-symbol sweeps into batch CuPy CUDA / Numba JIT arrays removes GIL serialization while exact `Decimal` stepping eliminates cumulative float64 grid drift. |
| **Risk Management &amp; Auth** | `TradeRiskController` (`MAX_DAILY_DRAWDOWN_INR = 7,500`, `12` trades/symbol cap, `20m` loss cooldown in `risk_controls.py`), TOTP 2FA + audit logs (`enterprise_auth.py`) | Hard-coding deterministic pre-trade caps, rate limiters, and optional RBAC/2FA separates strategy research simulation lanes (`S1..S3`, `BestX`) from guarded live order logic. |
| **Full-Stack Observability UI** | `30`-route Plotly Dash terminal (`unified_dash_v3.py`, `6,567` LOC) + AI Q&amp;A assistant (`/ai`) + Docker Compose Postgres/Redis profile | Partitioning Equity (`/`), Commodity (`/comm`), Crypto (`/crypto`), SL Insights (`/slinsights`), and System Health (`/sys`) views clearly surfaces data staleness and scanner lags in real time. |

> **Architecture Note:** When launched standalone via `python unified_dash_v3.py`, Engine KPI panels show waiting/stale states until live feed workers (`Algofinal.py`, `commodity_engine.py`, `crypto_engine.py`) are started alongside `autohealer.py`.

---

## Companion Extracted Open-Source Libraries

Four standalone components extracted out of **AlgoStack** have been packaged into dedicated, independently unit-tested repositories:

| Subsystem | Extracted Repository | Key Capabilities |
| :--- | :--- | :--- |
| **CUDA / Numba Sweep Kernel** | [**Ridhaant/VectorSweep**](https://github.com/Ridhaant/VectorSweep) | 3-tier CuPy / Numba `@njit` / NumPy engine (`12.48M` evals in `505.46 ms`, `24.69M evals/s` sustained) |
| **ZeroMQ + Atomic JSON Bus** | [**Ridhaant/Nexus-Price-Bus**](https://github.com/Ridhaant/Nexus-Price-Bus) | `109,241 msg/s` ZMQ PUB/SUB fan-out (`2,000/2,000` ticks delivered in `18.31 ms`) + `os.replace()` snapshot atomicity |
| **RSS &amp; VADER Market Sentiment** | [**Ridhaant/SentiTrade**](https://github.com/Ridhaant/SentiTrade) | Indian financial RSS ingestion, 11-sector tagging, SHA-256 FIFO dedup, VADER lexicon scoring &amp; Dash dashboard |
| **Crypto Auth &amp; Security Vault** | [**Ridhaant/SentinelVault**](https://github.com/Ridhaant/SentinelVault) | AES-256-GCM AEAD, PBKDF2 / SHA-256 / BIP39 key derivation, RFC 6238 TOTP, Shamir secret sharing &amp; hash-chained audit logs |

---

## Verified Program Structure

Across the repository root (`41` `.py` files, `34,177` LOC) and the packaged [`AlgoStack/`](AlgoStack/) bundle (`34` `.py` files, `28,810` LOC), AlgoStack totals **`75` Python modules (`62,987` LOC)** plus container and cloud deployment specifications:

```text
AlgoStack/
├── README.md                          # Architecture documentation & live screenshots
├── requirements.txt                   # Core data, Dash/Plotly, ZMQ, Numba, auth & sentiment deps
├── docker-compose.yml                 # Container stack (app + optional --profile full Postgres/Redis)
├── autohealer.py                      # Multi-process supervisor & health watchdog
├── ipc_bus.py                         # ZeroMQ PUB/SUB multi-topic price bus + JSON fallback
├── sweep_core.py                      # Exact Decimal grid generator & vectorised sweep core
├── sweep_core_deterministic_harness.py# Deterministic verification harness for sweep logic
├── gpu_sweep.py                       # CuPy CUDA / Numba JIT FastSweepState & ParallelSweepRunner
├── Algofinal.py                       # Primary NSE equity pricing & execution engine
├── commodity_engine.py                # MCX commodities feed & execution engine
├── crypto_engine.py                   # Binance spot WebSocket feed & 24/7 execution engine
├── best_x_trader.py                   # Live Best-X equity execution runner (+ commodity/crypto variants)
├── scanner1.py / scanner2.py / scanner3.py            # Parallel equity X-parameter scanners
├── commodity_scanner1.py .. commodity_scanner3.py     # MCX commodity X-parameter scanners
├── crypto_scanner1.py .. crypto_scanner3.py           # 24/7 crypto X-parameter scanners
├── risk_controls.py                   # Drawdown halts, cooldowns & rate-limited order gates
├── enterprise_auth.py                 # Optional SQLite + TOTP 2FA auth & JSONL audit events
├── unified_dash_v3.py                 # 30-route dark-mode Plotly Dash monitoring & AI terminal (6,567 LOC)
├── news_dashboard.py / sentiment_analyzer.py          # Market RSS intelligence & VADER scoring
├── market_calendar.py / process_affinity.py / health_check.py / secrets_audit.py
├── docs/
│   ├── assets/
│   │   ├── algostack-3d-hero.svg      # Animated 3D isometric platform hero banner
│   │   ├── process-topology-3d.svg    # Animated 3D supervisor + ZeroMQ bus architecture diagram
│   │   └── algostack-execution-matrix-3d.svg # Animated 3D retreat ladder & risk guardrail matrix
│   └── screenshots/
│       ├── 01_trading_terminal.png    # Captured live Equity desk (/)
│       ├── 02_commodity_mcx.png       # Captured live MCX Commodity desk (/comm)
│       ├── 03_crypto_desk.png         # Captured live Binance Crypto desk (/crypto)
│       └── 06_ai_assistant.png        # Captured live AI Assistant desk (/ai)
└── AlgoStack/                         # Deployable container package (34 Python modules, 28,810 LOC)
    ├── Dockerfile                     # Container build definition
    ├── render.yaml                    # Render web service blueprint
    ├── DEPLOY_ALWAYS_ON.md / INSTALL.md / TRADING_LOGIC.md / ENTERPRISE_AUTH.md
    └── ...                            # Synchronized core engine, scanners & unified_dash_v3.py
```

---

## Quick Start

### 1. Local Supervised Launch

```bash
git clone https://github.com/Ridhaant/AlgoStack.git
cd AlgoStack
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Launch only the Dash monitoring UI on port 8055
python unified_dash_v3.py

# Or launch the full self-healing supervised runtime (engines + scanners + UI)
python autohealer.py
```

### 2. Container Stack (Optional Postgres + Redis Profile)

```bash
# Core app with SQLite + ZeroMQ / JSON IPC
docker compose up -d algostack

# Full distributed platform profile (PostgreSQL 16 + Redis 7 + AlgoStack)
docker compose --profile full up -d
```

---

## License

MIT License — Built by [Ridhaant Ajoy Thackur](https://github.com/Ridhaant)
