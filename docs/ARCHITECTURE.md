# System Architecture

## Agent Pipeline

The LUX system runs as a four-agent pipeline with a shared data layer.

```
+-------------------+     +-------------------+     +-------------------+
|   apy_scanner     |     |    Sentinel        |     | Protocol Radar    |
|   (data engine)   |     |   (risk agent)     |     |  (discovery agent)|
|                   |     |                    |     |                   |
| - DefiLlama API   |     | - gap-based risk   |     | - 7000+ protocols |
| - Kamino API      |---->| - per-category     |     | - risk score 1-10 |
| - Loopscale API   |     |   thresholds       |     | - airdrop score   |
| - Carrot API      |     | - velocity alerts  |     | - ROI estimation  |
| - Raydium (prices)|     | - dynamic intervals|     | - points programs |
| - Dune Analytics  |     |                    |     |                   |
+-------------------+     +-------------------+     +-------------------+
         |                          |                          |
         v                          v                          v
+----------------------------------------------------------------------+
|                         lux_data.json                                 |
|  positions[] + vault{} + yield_history{} + radar{} + content{}       |
+----------------------------------------------------------------------+
         |                          |                          |
         v                          v                          v
+-------------------+    +-------------------+    +-------------------+
|  LUX Dashboard    |    |  LUX Chat Agent   |    | Thread Assistant  |
|  (LUX_AI.html)    |    | (lux_chat_api.py) |    | (content agent)   |
|                   |    |                   |    |                   |
| - 7 tabs          |    | - Claude backend  |    | - Grok>Claude>Grok|
| - position cards  |    | - Grok frontend   |    | - 5 modes         |
| - yield charts    |    | - 7 real tools    |    | - media selector  |
| - radar filters   |    | - persistent      |    | - X/LinkedIn/YT   |
| - ROI calculator  |    |   memory          |    | - live chat edit  |
| - Content tab     |    |                   |    |                   |
+-------------------+    +-------------------+    +-------------------+
                                  |                         |
                                  v                         v
                         +--------------------------------------+
                         |           Telegram Bot               |
                         | - daily reports  - content drafts    |
                         | - risk alerts    - news scan results |
                         | - on-demand query                    |
                         +--------------------------------------+
```

## Data Flow

### Daily Scan (08:00 UTC)

1. `apy_scanner.py` fetches fresh data:
   - DefiLlama pools (13K+) and protocols (7K+) with caching
   - Live positions from Kamino, Loopscale, Carrot on-chain APIs
   - Token prices from Raydium
   - Portfolio from Ledger.html

2. `protocol_radar.py` runs the full scan:
   - Filters protocols for Solana + core DeFi categories
   - Computes risk pre-entry score (5 parameters, 0-10)
   - Computes airdrop likelihood score (8 signals, 0-10)
   - Estimates ROI using TVL-dilution model (3 scenarios)

3. `export_to_dashboard.py` merges everything into `lux_data.json`

4. `thread_assistant.py` runs morning news scan (reactive_news mode)

5. Telegram report sent with chart + AI analysis (Claude)

### Continuous Monitoring

`sentinel.py` runs as a persistent loop:
- Polls positions at dynamic intervals (15s to 30min based on risk)
- Classifies each position by asset category
- Computes gap = liq_ltv - current_ltv
- Sends Telegram alerts with escalation:
  - WARNING: once
  - DANGER: every 5 min
  - CRITICAL: every 1 min with sound

### On-Demand (Thread Assistant)

`thread_assistant.py` generates content via Grok→Claude→Grok sandwich:
- `post <topic>` — reads file/topic, generates X thread + LinkedIn + YouTube script
- `portfolio` — reads yield_history.json, generates monthly performance report
- `reply <comment>` — analyzes comment intent, generates 2 reply strategies
- `recap <session>` — generates building-in-public recap
- Output saved to `thread_output.json` + `lux_data.json["content"]`
- Drafts visible in dashboard Content tab with live LUX chat editing

### On-Demand (LUX Chat)

`lux_chat_api.py` serves HTTP on port 8081:
- User sends message via dashboard or Telegram
- Claude (backend) analyzes with real tools (positions, prices, risk, memory)
- Claude produces a structured briefing
- Grok (frontend) receives briefing + personality + memory
- Grok generates the final conversational response
- Memory persisted for future context

## File Map

```
~/agents/
  apy_scanner.py          3,042 LOC  Core data engine
  sentinel.py               642 LOC  Risk monitoring agent
  protocol_radar.py          580 LOC  Discovery + scoring agent
  lux_chat_api.py            709 LOC  Dual-LLM chat agent
  thread_assistant.py        920 LOC  Content pipeline (Grok>Claude>Grok)
  export_to_dashboard.py     366 LOC  Data bridge
  yield_tracker.py           597 LOC  Yield history tracking
  kamino_integration.py      270 LOC  Kamino Multiply API
  LUX_AI.html              3,120 LOC  Dashboard frontend (7 tabs)
  config.json                        User configuration
  lux_data.json                      Shared data layer
  lux_memory.json                    Persistent agent memory
  lux_personality.md                 LUX personality profile
  sentinel_state.json                Monitoring state
  media_registry.json                Visual asset tags (8 assets)
  thread_output.json                 Latest content package
  cache_protocols.json               DefiLlama protocol cache
  run_daily.sh                       Cron launcher
```

## External Dependencies

| Service | Usage | Auth |
|---|---|---|
| DefiLlama | Protocols, pools, TVL, metadata | None (free) |
| Kamino Finance API | Obligations, metrics, PnL | None |
| Loopscale API | Vault positions, health | None |
| Carrot API | Boost positions, balances | None |
| Raydium | Token prices | None |
| Dune Analytics | On-chain positions (deprecated — replaced by direct protocol APIs) | API key |
| Anthropic (Claude) | Backend analysis + chat | API key |
| xAI (Grok) | Frontend + X sentiment | API key |
| Telegram Bot API | Alerts + reports | Bot token |
