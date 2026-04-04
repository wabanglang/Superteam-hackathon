# Ranger Basis Guard Vault — V4 Deploy Guide

**Main file:** `ranger-basis-guard-vault.html`  
**Type:** Single-file SPA · zero external dependencies  
**Runtime:** Vanilla HTML/CSS/JS · cross-browser normalized  

## Quick deploy

Drag `ranger-basis-guard-vault.html` onto [netlify.com/drop](https://netlify.com/drop)

## AI Builder (optional)

To enable live AI architecture generation:
1. Set `ANTHROPIC_API_KEY` in Netlify → Site Settings → Environment Variables
2. Deploy `netlify/edge-functions/generate.js` (see Wa! Language package for edge function)
3. Add to `netlify.toml`: `[[edge_functions]] path="/api/generate" function="generate"`

Without the API key, the builder uses a full deterministic demo fallback for all 7 vault types.

## Source documents included

| File | Purpose |
|------|---------|
| `Strategy_Deep_Spec.md` | Three-sleeve architecture, capital flow, signal logic |
| `Execution_Mechanics.md` | State machine, pseudo-code, admission gates |
| `Risk_Framework.md` | Policy parameters, controls, trust boundary |
| `Failure_Analysis.md` | Four failure modes, stress scenarios, permanent lesson |
| `Proof_and_Verification.md` | Five-step verification path, proof methodology |
| `Proof_Schema.json` | Position lifecycle schema template |
| `Production_Runbook.md` | Daily ops, rebalance process, emergency procedures |
| `Demo_Script.txt` | Timestamped 3-minute presentation script |
| `Seeding_Case.md` | Allocator pitch — why capital should be allocated |
| `ENDERS_Audit.txt` | V4 audit summary — gaps patched |
| `Assumptions_and_Compliance.md` | Compliance notes, unconfirmed assumptions |

## Cross-browser compatibility

Normalized for: Chrome · Firefox · Safari · Edge · iOS Safari · Android Chrome  
- System-native fonts (no Google Fonts dependency)
- `-webkit-backdrop-filter` + solid fallback
- Full `-webkit-appearance:none` on all form elements
- Ticker: 120s rotation
- Print-safe CSS with A4 layout
- Reduced-motion support
- WCAG AA focus indicators
