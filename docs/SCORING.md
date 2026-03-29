# Scoring Systems

## Sentinel — Gap-Based Risk Classification

### Why gap, not absolute LTV

A position at 88% LTV can be safe or dangerous depending on the protocol:

```
Aave V3 eMode stablecoin:  liq = 97.5%  →  gap = 9.5%  →  SAFE
Kamino K-Lend:              liq = 95.0%  →  gap = 6.1%  →  WARNING
Compound V3:                liq = 90.0%  →  gap = 2.0%  →  CRITICAL
```

Same LTV. Three different risk levels. The gap is what matters.

### Health Factor Translation

Kamino returns LTV and Liquidation LTV directly. Loopscale and Carrot report the percentage price drop to liquidation — not the LTV gap.

Wrong (additive): `liq_ltv = ltv + health` (gives 88.8% for Carrot instead of 86.3%)

Correct (division): `liq_ltv = ltv / (1 - health / 100)`

Verified on 6 live positions against protocol UIs.

### Thresholds by Category

| | SAFE | WARNING | DANGER | CRITICAL |
|---|---|---|---|---|
| **Stablecoin Loop** | >10% gap | 5-10% | 2.5-5% | <2.5% |
| **Correlated** | >12% gap | 7-12% | 3-7% | <3% |
| **Decorrelated** | >20% gap | 12-20% | 7-12% | <7% |

Decorrelated assets get wider thresholds because history shows they can crash 50%+ in 24 hours (Black Thursday: ETH -50%).

### Dynamic Monitoring Intervals

| Level | Stablecoin | Correlated | Decorrelated |
|---|---|---|---|
| SAFE | 30 min | 15 min | 10 min |
| WARNING | 10 min | 5 min | 3 min |
| DANGER | 2 min | 1 min | 30 sec |
| CRITICAL | 30 sec | 15 sec | 5 sec |

---

## Protocol Radar — Risk Pre-Entry Score

Five parameters, each 0-2 points. Max score: 10.

### Parameters

**Audit (0-2)**
- 0: No audit (audits field == "0" and no audit_links)
- 1: Audit present but unknown firm
- 2: Audit by known firm (Trail of Bits, OtterSec, Halborn, Zellic, Sec3, Certora, Neodyme, Ackee, Kudelski, Slowmist, Quantstamp, OpenZeppelin, Sherlock, Spearbit, Cyfrin)

**TVL Trend (0-2)**
- 0: TVL dropping >20% in 7 days
- 1: Stable (-20% to +5%)
- 2: Growing >5% in 7 days

**Age (0-2)**
- 0: Less than 30 days old
- 1: 30-90 days
- 2: More than 90 days

**Team Visibility (0-2)**
- 0: Anonymous (no Twitter, no GitHub)
- 1: Partially visible (Twitter OR GitHub)
- 2: Fully visible (Twitter AND GitHub AND open source)

**Transparency (0-2)**
- 0: Closed source, no oracle info
- 1: Open source OR known oracle
- 2: Open source AND known oracle (Pyth, Chainlink, Switchboard)

### Risk Levels

| Score | Level | Action |
|---|---|---|
| 8-10 | GREEN LIGHT | Safe to enter |
| 5-7 | CAUTION | Enter with awareness |
| 0-4 | AVOID | Do not enter |

---

## Protocol Radar — Airdrop Likelihood Score

Eight signals, max 9.5 raw points, normalized to 10.

### Signals

| Signal | Points | Logic | Historical Presence |
|---|---|---|---|
| Tokenless | +3.0 | gecko_id == null AND not in KNOWN_TOKEN_SLUGS blacklist | 4/4 airdrops |
| TVL in range | +1.5 | $50M < TVL < $5B | 4/4 |
| Age 6-24 months | +1.5 | Calculated from listedAt timestamp | 4/4 |
| Points program | +1.5 | Slug matches ACTIVE_POINTS_SLUGS curated list | 3/4 |
| Open source | +0.5 | openSource field == true | 4/4 |
| Audited | +0.5 | audits != "0" or audit_links present | 3/4 |
| Core DeFi category | +0.5 | Lending, DEX, Yield, Liquid Staking, CDP, etc. | 4/4 |
| TVL growth | +0.5 | change_7d > 20% | Variable |

### Airdrop Levels

| Score | Level |
|---|---|
| >= 7.0 | VERY HIGH |
| 5.0-6.9 | HIGH |
| 3.0-4.9 | MEDIUM |
| < 3.0 | LOW |

### Token Detection

`gecko_id == null` is the strongest single signal — every protocol that did a major airdrop had no token listed. But DefiLlama often has gecko_id=null for sub-products of protocols that already launched tokens (e.g., "Jito Liquid Staking" has no gecko_id but JTO exists).

Solution: `KNOWN_TOKEN_SLUGS` blacklist overrides gecko_id for known cases:
```
jito, jupiter, raydium, orca, marinade, drift, pyth, tensor,
parcl, kamino, marginfi, bonk, sanctum, meteora, solend,
hubble, tulip, port, mango, binance-staked
```

### Points Program Detection

Instead of scanning X/Twitter for every protocol (expensive), a curated list tracks active programs:
```
loopscale, exponent, lulo, fragmetric, pluto, symmetry,
flash-trade, arcana, nx-finance, synatra, vectis, perena,
rate-x, save
```

Updated manually as programs open or close.

### Calibration Database

| Airdrop | Date | TVL Pre | FDV Launch | FDV/TVL | Supply % | Wallets | Avg/wallet |
|---|---|---|---|---|---|---|---|
| HyperLiquid | Nov 2024 | $1.6B | ~$9B | 5.6x | 31% | 94K | $28,500 |
| Jupiter | Jan 2024 | $500M | ~$10B | 20x | 10% | 955K | $1,050 |
| Jito | Dec 2023 | $402M | ~$2B | 5.0x | 10% | 10K | $4,500 |
| Kamino | Apr 2024 | $1.5B | ~$500M | 0.33x | 7.5% | N/A | $500 |
