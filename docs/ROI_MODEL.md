# Airdrop ROI Model — TVL Dilution

## Problema
Il modello precedente usava una formula piatta:
```
ROI = deposit × multiplier × (airdrop_score / 10)
```
$1K in un protocollo da $50M TVL dava lo stesso risultato di $1K in uno da $5B.
Nella realta depositare oggi in un protocollo maturo con miliardi di TVL non e la stessa cosa che essere early quando il TVL era basso.

## Insight
La tua fetta dell'airdrop e proporzionale alla tua quota del TVL totale. Se depositi $1K in un pool da $86M, possiedi lo 0.0012% del pool. Se il pool e $5B, possiedi lo 0.00002% — 60 volte meno.

## Formula

```
tuo_ritorno = (deposit / TVL) × FDV_stimata × alloc% × confidence
```

Dove:
- `deposit / TVL` = la tua fetta del pool (dilution ratio)
- `FDV_stimata` = TVL × FDV/TVL ratio (quanto varra il token al lancio)
- `alloc%` = percentuale del supply distribuita via airdrop
- `confidence` = airdrop_score / 10 (0-1, quanto e probabile l'airdrop)

## Calibrazione storica

Quattro airdrop reali usati per calibrare i parametri:

| Protocollo   | Data       | TVL pre-airdrop | FDV lancio | FDV/TVL | Supply allocato | Per $1K depositato |
|-------------|------------|-----------------|------------|---------|-----------------|-------------------|
| Jito        | Dec 2023   | $402M           | ~$2B       | 5.0x    | 10%             | ~$497             |
| Jupiter     | Jan 2024   | $500M           | ~$10B      | 20x     | 10%             | ~$2,000           |
| Kamino      | Apr 2024   | $1.5B           | ~$500M     | 0.33x   | 7.5%            | ~$25              |
| HyperLiquid | Nov 2024   | $1.6B           | ~$9B       | 5.6x    | 31%             | ~$1,750           |

Range osservato:
- FDV/TVL: da 0.33x (Kamino, token debole) a 20x (Jupiter, hype massimo)
- Allocazione: da 7.5% (Kamino) a 31% (HyperLiquid)
- ROI per $1K: da $25 (Kamino) a $2,000 (Jupiter)

## Tre scenari

| Scenario     | FDV/TVL | Alloc % | Riferimento                        |
|-------------|---------|---------|-------------------------------------|
| Conservative | 0.5x    | 5%      | Token debole, allocazione minima (Kamino-tier) |
| Moderate     | 3.0x    | 10%     | Lancio solido, allocazione standard (Jito-tier) |
| Optimistic   | 8.0x    | 20%     | Breakout launch, allocazione generosa (HyperLiquid-tier) |

## Esempio concreto

Deposito $1,000 in Loopscale (TVL $86M, airdrop score 8.9):

```
share     = 1000 / 86,000,000 = 0.00001163 (lo 0.0012% del pool)
score_mult = 8.9 / 10 = 0.89

Conservative: 0.00001163 × (86M × 0.5) × 0.05 × 0.89 = $22
Moderate:     0.00001163 × (86M × 3.0) × 0.10 × 0.89 = $267
Optimistic:   0.00001163 × (86M × 8.0) × 0.20 × 0.89 = $1,424
```

Stesso deposito in un protocollo ipotetico da $5B TVL (score 7.0):

```
share      = 1000 / 5,000,000,000 = 0.0000002
score_mult = 0.7

Conservative: 0.0000002 × (5B × 0.5) × 0.05 × 0.7 = $17
Moderate:     0.0000002 × (5B × 3.0) × 0.10 × 0.7  = $210
Optimistic:   0.0000002 × (5B × 8.0) × 0.20 × 0.7  = $1,120
```

Il protocollo piccolo ($86M) rende di piu nel caso moderate ($267 vs $210) nonostante il TVL sia 58 volte inferiore — perche la tua fetta e proporzionalmente molto piu grande.

## Limiti del modello

1. **FDV e imprevedibile** — il rapporto FDV/TVL varia da 0.3x a 20x. Il modello usa range conservativi ma outlier come Jupiter non sono catturabili.

2. **Non tutti i depositi sono uguali** — alcuni protocolli pesano per tempo (loyalty multiplier), per tipo di azione (trading vs deposito), o per tier (early vs late season). Il modello assume distribuzione proporzionale al TVL.

3. **Wallet count non incluso** — piu wallet competono per lo stesso pool, ma non abbiamo dati real-time sul numero di wallet attivi per protocollo.

4. **Snapshot timing sconosciuto** — il modello usa il TVL corrente, ma l'airdrop snapshot potrebbe avvenire quando il TVL e molto diverso.

## Implementazione

- Backend: `protocol_radar.py` → `estimate_roi(deposit, score, tvl)`
- Frontend: `LUX_AI.html` → `updateRadarROI(uid, deposit, score, tvl)` — stessa formula, ricalcolo live quando l'utente cambia il deposit
- Indicatore di diluizione visibile nella card: `dilution 1:86,132`
