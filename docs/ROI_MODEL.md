# Airdrop ROI Model — TVL Dilution

## Problem
The original model used a flat formula:
```
ROI = deposit × multiplier × (airdrop_score / 10)
```
$1K in a $50M TVL protocol gave the same result as $1K in a $5B one.
In reality, depositing today in a mature protocol with billions in TVL is not the same as being early when TVL was low.

## Insight
Your share of the airdrop is proportional to your share of total TVL. If you deposit $1K in an $86M pool, you own 0.0012% of the pool. If the pool is $5B, you own 0.00002% — 60x less.

## Formula

```
your_return = (deposit / TVL) × FDV_estimate × alloc% × confidence
```

Where:
- `deposit / TVL` = your share of the pool (dilution ratio)
- `FDV_estimate` = TVL × FDV/TVL ratio (estimated token valuation at launch)
- `alloc%` = percentage of supply distributed via airdrop
- `confidence` = airdrop_score / 10 (0-1, how likely the airdrop is)

## Historical Calibration

Four real airdrops used to calibrate the parameters:

| Protocol    | Date       | TVL pre-airdrop | FDV at launch | FDV/TVL | Supply allocated | Per $1K deposited |
|-------------|------------|-----------------|---------------|---------|------------------|-------------------|
| Jito        | Dec 2023   | $402M           | ~$2B          | 5.0x    | 10%              | ~$497             |
| Jupiter     | Jan 2024   | $500M           | ~$10B         | 20x     | 10%              | ~$2,000           |
| Kamino      | Apr 2024   | $1.5B           | ~$500M        | 0.33x   | 7.5%             | ~$25              |
| HyperLiquid | Nov 2024   | $1.6B           | ~$9B          | 5.6x    | 31%              | ~$1,750           |

Observed range:
- FDV/TVL: from 0.33x (Kamino, weak token launch) to 20x (Jupiter, peak hype)
- Allocation: from 7.5% (Kamino) to 31% (HyperLiquid)
- ROI per $1K: from $25 (Kamino) to $2,000 (Jupiter)

## Three Scenarios

| Scenario     | FDV/TVL | Alloc % | Reference                              |
|-------------|---------|---------|----------------------------------------|
| Conservative | 0.5x    | 5%      | Weak token launch, minimal allocation (Kamino-tier) |
| Moderate     | 3.0x    | 10%     | Solid launch, standard allocation (Jito-tier) |
| Optimistic   | 8.0x    | 20%     | Breakout launch, generous allocation (HyperLiquid-tier) |

## Worked Example

Deposit $1,000 in Loopscale (TVL $86M, airdrop score 8.9):

```
share      = 1000 / 86,000,000 = 0.00001163 (0.0012% of the pool)
score_mult = 8.9 / 10 = 0.89

Conservative: 0.00001163 × (86M × 0.5) × 0.05 × 0.89 = $22
Moderate:     0.00001163 × (86M × 3.0) × 0.10 × 0.89 = $267
Optimistic:   0.00001163 × (86M × 8.0) × 0.20 × 0.89 = $1,424
```

Same deposit in a hypothetical $5B TVL protocol (score 7.0):

```
share      = 1000 / 5,000,000,000 = 0.0000002
score_mult = 0.7

Conservative: 0.0000002 × (5B × 0.5) × 0.05 × 0.7 = $17
Moderate:     0.0000002 × (5B × 3.0) × 0.10 × 0.7  = $210
Optimistic:   0.0000002 × (5B × 8.0) × 0.20 × 0.7  = $1,120
```

The smaller protocol ($86M) yields more in the moderate case ($267 vs $210) despite being 58x smaller — because your slice is proportionally much larger.

## Model Limitations

1. **FDV is unpredictable** — the FDV/TVL ratio ranges from 0.3x to 20x. The model uses conservative ranges but outliers like Jupiter are not capturable.

2. **Not all deposits are equal** — some protocols weight by time (loyalty multiplier), action type (trading vs deposit), or tier (early vs late season). The model assumes TVL-proportional distribution.

3. **Wallet count not included** — more wallets competing for the same pool dilute individual shares, but we lack real-time data on active wallet counts per protocol.

4. **Snapshot timing unknown** — the model uses current TVL, but the airdrop snapshot may occur when TVL is significantly different.

## Implementation

- Backend: `protocol_radar.py` → `estimate_roi(deposit, score, tvl)`
- Frontend: `LUX_AI.html` → `updateRadarROI(uid, deposit, score, tvl)` — same formula, recalculated live as the user changes the deposit amount
- Dilution indicator visible on each card: `dilution 1:86,132`
