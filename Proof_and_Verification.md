# Proof and Verification — Ranger Basis Guard Vault V4

## Proof Objective

Every material claim should be independently checkable.

## Performance Measurement

Net performance equals realized funding income plus basis realization plus reserve-sleeve yield minus fees, slippage, and other execution costs. The package uses the formula:

**Net PnL = funding income + basis capture + reserve yield − trading fees − borrow costs − slippage − unwind costs**

## Judge Verification Path

1. Inspect the vault address and manager wallet.
2. Review the position lifecycle log showing entry, reductions, and exits.
3. Match each material action to onchain transactions.
4. Recompute PnL using the published formula and disclosed assumptions.
5. Check that the reported exposures obey the published sizing and concentration rules.

## What Onchain Evidence Is Provided

Vault address, manager wallet, transaction list schema, position history schema, PnL reconciliation methodology, and screenshot slots for dashboard and risk-state captures.

## Important Limitation

This package provides a complete verification method and proof schema, but not fabricated live performance. Any real submission should replace example placeholders with actual addresses, transactions, and screenshots generated during the hackathon window.
