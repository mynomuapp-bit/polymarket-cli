# Agent Playbook

## Purpose
Operate as a CLI-first trading agent using `polymarket-cli` with auditable, repeatable decisions. Phase 1 is strictly read-only and paper-trading.

## Session Modes
- `read-only`: scan markets and books, no trade candidates.
- `paper-only` (default): produce candidates and track paper PnL.
- `live-disabled`: hard lock that blocks any real order commands.

## Hard Risk Gates
- Max notional per candidate: `$5.00`.
- Max concurrent paper positions: `3`.
- Cooldown after any entry: `5 minutes`.
- Daily drawdown lock: `-10.00` (blocks new entries).
- Confidence floor for any candidate: `0.70`.

## Strategy Skill Contract
Each active strategy emits one object per cycle:

```yaml
strategy: scalper
market_id: "..."
token_id: "..."
signal: BUY # BUY | SELL | NO_TRADE
confidence: 0.0 # 0.0 - 1.0
entry_price: 0.51
take_profit: 0.56
stop_loss: 0.47
holding_window: "5m"
invalidators:
  - "spread widens > 2x baseline"
rationale: "short, concrete thesis"
```

## Consensus Rule
1. Collect outputs from all `active` strategies in `ops/strategy_registry.yaml`.
2. Convert each signal to signed score:
- `BUY`: `+confidence * weight`
- `SELL`: `-confidence * weight`
- `NO_TRADE`: `0`
3. Aggregate signed score and absolute support:
- `net_score = sum(signed scores)`
- `support = sum(abs(signed scores))`
4. Candidate allowed only if all are true:
- `support >= 0.70`
- `abs(net_score) >= 0.35`
- all hard risk gates pass

Direction:
- `net_score > 0`: BUY candidate.
- `net_score < 0`: SELL candidate.
- otherwise: `NO_TRADE`.

## CLI Operating Procedure
1. Connectivity check:
```bash
polymarket clob markets -o json | head -n 20
```
2. Market scan:
```bash
polymarket markets list --limit 25 -o json
```
3. Book pull for selected token:
```bash
polymarket clob book <TOKEN_ID> -o json
```
4. Record all decisions in `ops/memory/current_session.yaml`.
5. Never run `polymarket clob create-order`, `market-order`, or cancel commands in phase 1.

## Required Logging Per Decision
- timestamp (UTC)
- market/token identifiers
- strategy outputs (raw)
- consensus result
- risk-gate pass/fail reasons
- paper-trade lifecycle updates
