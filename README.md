# ratio-spread-strategy
Volatility trading strategy: sell high IV, buy low IV, gamma neutral overnight, delta scalping intraday.
# Ratio Spread Volatility Strategy

## Strategy Overview
This strategy is a relative value volatility trading strategy using ratio spreads.

The core idea is to sell relatively expensive implied volatility and buy relatively cheap implied volatility, while maintaining gamma-neutral positioning overnight and actively trading delta intraday through scalping.

The strategy focuses on volatility differences rather than market direction.

---

## Core Concept
The strategy is based on three main principles:

- Sell high implied volatility
- Buy low implied volatility
- Maintain gamma neutrality overnight
- Trade delta intraday through scalping

In summary:

Sell expensive volatility, buy cheap volatility, keep gamma neutral overnight, and scalp delta intraday.

---

## Strategy Structure
This strategy is constructed as a relative volatility position using ratio spreads and dynamic hedging.

| Position | Role |
|----------|------|
| Short high IV options | Short Vega |
| Long low IV options | Long Vega |
| Ratio spread structure | Gamma Neutral |
| Futures / Underlying | Delta Hedge |
| Intraday trading | Delta Scalping |

The strategy focuses on relative implied volatility differences rather than market direction.

Delta exposure is actively managed intraday, while gamma exposure is minimized overnight to reduce gap risk.

---

## Greek Exposure

| Greek | Exposure | Description |
|------|----------|-------------|
| Delta | Managed intraday | Directional exposure traded intraday |
| Gamma | Neutral | Overnight gap risk control |
| Vega | Relative exposure | Short expensive vol, long cheap vol |
| Theta | Positive | Time decay from short options |

The main risk comes from large directional moves and volatility expansion.

---

## PnL Structure

The strategy generates profit from three main sources:

1. Relative implied volatility spread
2. Time decay (theta)
3. Intraday delta scalping

PnL = Volatility Spread + Theta + Intraday Scalping

---

## Risk Management

| Risk | Control |
|------|---------|
| Large directional move | Gamma neutral positioning |
| Volatility expansion | Position sizing |
| Liquidity risk | Trade liquid options |
| Tail risk | Stop loss / Futures hedge |

Risk management principles:
- Strict stop-loss
- Position sizing
- Avoid large gamma exposure overnight
- Hedge directional exposure when necessary

---

## When the Strategy Works

Performs well when:
- Implied volatility differences converge
- Market moves intraday but not in one extreme direction
- Time decay works in favor of short options

Performs poorly when:
- Large directional gap occurs
- Volatility expands significantly
- Liquidity becomes poor

---

## Summary

This strategy can be summarized as:

A relative value volatility strategy using gamma-neutral ratio spreads and intraday delta scalping.
