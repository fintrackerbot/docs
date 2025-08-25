# ⚡ Snipe Settings (Simulation)

Plan your position sizing at launch using built-in simulations. This tool estimates buy size and outcomes under different targets and constraints.

---

## What It Does

Based on on-chain data and market inputs, the bot estimates:

- Pool size (ETH) and LP percentage
- Max buy or max wallet limits (when detectable)
- ETH price (via CoinGecko)
- Target market cap scenarios

The output helps you reason about feasible entry sizes and outcomes. It does not execute trades.

---

## How to Use

1. Send a contract address.
2. Tap "Snipe Settings ⚡️".
3. Choose one of the options:

- 📊 Full Simulation: Uses detected maxBuy/maxWallet, LP %, pool size, and ETH price
- 🎯 Snipe to Target: Pick a target market cap (e.g., 50k, 100k, 250k) and get a tailored simulation
- Manual Simulation (guided): The bot will prompt for pool size, LP %, maxBuy %, and an optional target

---

## Inputs Used

- ETH price: CoinGecko Simple API
- Token supply and LP %: Read from contract metadata (when available)
- Max buy / max wallet: Read from contract functions (when available)

If a max buy percentage cannot be derived automatically, the tool will suggest using Manual Simulation.

---

## Output Overview

The simulation returns a formatted estimate with:

- Suggested maximum buy size based on constraints
- Estimated tokens received and effective entry conditions
- Optional pathway to a chosen market cap target

Use these numbers as rough guides for planning. Real execution depends on slippage, gas, liquidity depth, and competition.

---

## Important

- This is a calculator/simulator only. It does not execute transactions.
- Contract-imposed limits and market conditions change quickly.
- Always verify parameters and do your own research.
