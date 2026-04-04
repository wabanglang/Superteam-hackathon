# Production Runbook — Ranger Basis Guard Vault V4

## Daily Operating Model

Review funding, basis, liquidity, concentration, and margin at defined intervals. Confirm that active positions still clear continuation thresholds. Verify that the idle USDC buffer remains above policy.

## Rebalance Process

Reallocations are event-driven. When carry decays or reserve needs rise, reduce Sleeve A and restore Sleeve B or Sleeve C. When conditions improve and all admission gates pass, redeploy capital carefully into Sleeve A. Avoid churn.

## Emergency Procedures

If oracle checks fail, if the margin buffer approaches policy breach, or if liquidity deteriorates rapidly, trigger the emergency playbook. Freeze new risk, reduce active positions according to priority, move capital to buffer and reserve sleeves, and preserve withdrawability.

## Manager Responsibilities

Enforce policy, approve parameter updates, review monitoring alerts, sign off on major rebalances, maintain audit logs, and ensure that proofs and disclosures remain accurate.
