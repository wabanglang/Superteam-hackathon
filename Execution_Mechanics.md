# Execution Mechanics — Ranger Basis Guard Vault V4

## State Machine

- **IDLE:** no active carry trade; monitor signals.
- **ENTRY_CANDIDATE:** a carry opportunity appears and is scored.
- **ADMITTED:** all risk gates pass and a trade can be opened.
- **ACTIVE:** position is live and monitored.
- **REDUCE:** position remains valid but risk or economics deteriorate enough to shrink size.
- **EXIT:** position is closed because continuation rules fail or a hard risk event occurs.
- **SAFE_STATE:** no active risk position; capital is parked in USDC and reserve sleeves.

## Pseudo-Code

```
if expected_net_carry <= entry_threshold: reject
if liquidity_score < min_liquidity: reject
if projected_margin_buffer < min_margin_buffer: reject
if stressed_drawdown > max_drawdown_budget: reject
open_hedged_position()

while position_active:
    update_funding()
    update_basis()
    update_margin()
    update_liquidity()
    if oracle_failure or margin_policy_breach:
        trigger_kill_switch()
        break
    if net_carry < exit_threshold or liquidity_score < continuation_min:
        close_position()
        break
    if volatility_above_throttle:
        reduce_position()
```

## Mechanical Truth

The strategy is not "always on." Its edge exists only when economics and safety are both present. The default action under uncertainty is to do less, not more.
