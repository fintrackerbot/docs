# 🎯 Clog Behavior Analysis

Advanced analysis of smart contract trading mechanics, anti-whale limits, and automated swap-back behavior.

---

## What It Analyzes

When you click the "Clog Behavior" button, the bot dynamically scans the contract ABI and inspects common view functions to extract:

- Max/limits
  - Max transaction amount (maxTx)
  - Max buy amount (maxBuy)
  - Max sell amount (maxSell)
  - Max wallet size (maxWallet)
- Auto-swap (swap-back)
  - Whether swap-back is enabled
  - Swap threshold/amount values
- Taxes/fees
  - Total buy tax/fees
  - Total sell tax/fees
- Liquidity pool balance indicator
  - Contract’s token balance in the primary LP pair

These checks use multiple common function names (e.g., limitsInEffect, maxTransactionAmount, maxWallet, swapEnabled, swapTokensAtAmount, buyTotalFees, sellTotalFees, etc.) to maximize compatibility across different token implementations.

---

## How to Use

1. Send a contract address.
2. Tap "Clog Behavior 🎯".
3. The bot fetches the contract data and returns a formatted analysis with risk highlights and a completeness percentage.

---

## Output Overview

You’ll see a structured report including:

- Transaction limits: maxTx / maxBuy / maxSell / maxWallet
- Tax structure: buy and sell totals with simple risk color-coding
- Auto-swap: enabled/disabled and threshold values
- LP balance: contract balance in the main pair (potential clog if > 0)
- Completeness: % of parameters successfully discovered
- Overall risk level: Low / Moderate / High / Extreme (based on detected factors)

Example indicators:

```
📊 Transaction Limits
*Limits Status:* ⚠️ Active (restricts trading)
*Max Transaction:* 📏 1,000,000 $TOKEN
*Max Buy Amount:* 💰 500,000 $TOKEN
*Max Sell Amount:* 💸 500,000 $TOKEN
*Max Wallet:* 👛 2,000,000 $TOKEN

💰 Tax Structure
*Buy Tax:* 🟡 5%
*Sell Tax:* 🟡 5%

🔄 Auto-Swap Mechanism
*Auto-Swap:* ⚡ Active
*Swap Threshold:* 🎯 250,000 $TOKEN

🏊 Liquidity Pool Balance
*Contract's LP Balance:* 0 $TOKEN
*Clog Status:* 🟢 No significant clog detected

⚠️ Risk Assessment
*Risk Level:* 🟡 MODERATE (Score: 2/10)
```

---

## What It Means

- Active limits (especially strict maxWallet/maxTx) can hinder normal trading.
- High buy/sell taxes increase trading costs and may indicate higher risk.
- Auto-swap enabled with a reasonable threshold is common for tax tokens.
- Non-zero contract token balance in the LP may indicate potential clog behavior.

---

## Notes & Limitations

- Results depend on the contract exposing standard view functions.
- Some tokens use non-standard names; discovery tries common variations but may miss custom implementations.
- Unverified contracts provide limited data.

Use this feature alongside AI Analysis and Trading Data for a complete picture. DYOR.
