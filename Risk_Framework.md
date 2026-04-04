# Risk Framework — Ranger Basis Guard Vault V4

## Risk Objective

The system is designed to minimize permanent impairment and avoid disqualification-style blowups. Capital preservation dominates yield maximization.

## Illustrative Policy Parameters

- Portfolio drawdown stop: 8 percent.
- Maximum single-position gross exposure: 15 percent of portfolio capital.
- Maximum venue concentration: 40 percent.
- Target internal margin buffer: at least 2.5 times liquidation distance on admitted carry trades.

These figures are included as design parameters for the submission package and should be refined in production testing.

## Primary Controls

Position caps, venue caps, volatility throttle, liquidity filter, correlation check, internal margin floor, event-driven rebalancing, and kill switch.

## Volatility Control

When realized or implied volatility spikes beyond policy, the engine scales down Sleeve A exposure, raises minimum carry thresholds for new entries, and increases the target idle USDC buffer.

## Liquidity Control

New trades are blocked when estimated exit capacity falls below policy. Existing trades are reduced gradually when order book depth deteriorates to avoid forced exits into thin markets.

## Failure Modes and Responses

- **Funding collapse:** triggers orderly exit because the edge no longer compensates for execution and liquidation risk.
- **Liquidity shock:** blocks new entries and initiates staged reductions.
- **Oracle inconsistency:** triggers the kill switch.
- **Structural regime change:** pushes the vault into reserve-oriented posture with materially lower risk.

## Trust Boundary

The strategy can fail economically if carry remains absent for extended periods or if liquidity becomes persistently inadequate. In those conditions, the correct behavior is not to reach for yield; it is to preserve capital and wait.
