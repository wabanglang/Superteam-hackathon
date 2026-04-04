# Failure Analysis — Ranger Basis Guard Vault V4

## Failure Boundary

The strategy can fail as an income strategy if positive carry disappears for long periods, if liquidity stays weak enough to make orderly hedging uneconomic, or if venue or oracle integrity degrades. Those states do not justify stretching for yield.

## Recovery Behavior

In adverse regimes, the system should contract toward reserve-oriented posture, maintain withdrawability, and wait for the economics to improve. The design goal is graceful degradation rather than forced heroics.

## Stress Simulation Summary

- **Scenario 1: Volatility spike.** Hedge remains intact; exposure is cut; drawdown stays controlled.
- **Scenario 2: Funding collapse.** Continuation threshold fails; position is closed early; opportunity is abandoned.
- **Scenario 3: Liquidity shock.** New entries are blocked; active positions are reduced gradually.
- **Scenario 4: Oracle inconsistency.** Kill switch triggers; capital returns to safe state.

## Permanent Lesson

A strategy deserves capital only if it tells the truth about how it can stop working.
