# Strategy Deep Spec — Ranger Basis Guard Vault V4

## System Architecture

The vault uses three sleeves. Sleeve A is the Drift carry sleeve, which executes hedged borrow/lend plus perp funding or basis trades when carry, liquidity, and margin conditions are favorable. Sleeve B is the reserve lending sleeve, which holds lower-complexity yield positions intended to stabilize the portfolio and provide liquid capital for rebalancing. Sleeve C is the idle USDC buffer, which exists specifically for margin top-ups, controlled deleveraging, and withdrawal readiness.

## Capital Flow

Deposited USDC enters the vault treasury. The allocation controller assigns capital across the three sleeves according to policy. When a qualified carry opportunity appears, the strategy engine requests capital from the treasury, routes funds through the Drift adapter, opens the hedged position, and starts real-time monitoring. If conditions weaken, the system reduces or exits Sleeve A and rotates assets into Sleeve B or Sleeve C. Withdrawals are met first from Sleeve C, then from Sleeve B, then from a controlled unwind of Sleeve A.

## Signal Logic

A trade qualifies only if expected annualized net carry exceeds the entry threshold after fees and slippage, market depth is sufficient for entry and exit, post-trade margin remains above policy, and a stress test shows expected drawdown within the portfolio risk budget.

## Entry, Reduce, and Exit Logic

Enter when all gates pass. Reduce when carry compresses, volatility rises materially, or margin cushion declines. Exit when carry falls below the minimum hold threshold, liquidity deteriorates below policy, an oracle integrity check fails, or a kill-switch condition is triggered.

## Live Trade Walkthrough

Example: a positive annualized funding spread appears on SOL-PERP. The engine allocates 10 percent of portfolio capital, constructs a hedged position with spot or borrow exposure offset by a perp short, and targets net delta near zero. The position is admitted only if the margin buffer exceeds policy and the stressed drawdown stays acceptable. During the trade, the system monitors funding decay, liquidity, volatility, and margin. If funding falls below the continuation threshold or market integrity deteriorates, the position is unwound and capital returns to the buffer or reserve sleeve.

## Memory Hook

Bounded carry, not generic yield.
