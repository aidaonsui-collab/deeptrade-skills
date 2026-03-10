# Deeptrade Margin Trading

> Leveraged trading on Deeptrade/DeepBook

---

## What is Margin Trading?

Margin trading allows you to borrow funds to increase your trading position. This amplifies both gains and losses.

**Example:**
- You have $1,000
- Use 5x margin = $5,000 position
- If price moves 10% in your favor: $500 gain (50% return on your $1,000)
- If price moves 10% against you: $500 loss (-50% on your $1,000)

---

## Margin Terms

| Term | Definition |
|------|------------|
| **Leverage** | Multiplier of your collateral (e.g., 5x) |
| **Collateral** | Your funds put up for the position |
| **Margin** | Same as collateral in this context |
| **Maintenance Margin** | Minimum collateral to keep position open |
| **Liquidation** | Position auto-closed when margin too low |
| **Borrowing Interest** | Fee for borrowed funds |

---

## Leverage Tiers

| Leverage | Margin Required | Max Loss |
|----------|-----------------|----------|
| 2x | 50% | 50% |
| 3x | 33% | 33% |
| 5x | 20% | 20% |
| 10x | 10% | 10% |

---

## Margin Trading Flow

```
1. Open Position
   - Select pair (e.g., SUI/USDC)
   - Choose leverage (2x-10x)
   - Choose direction: Long or Short
   - Set entry price (optional)

2. Manage Position
   - Monitor PnL
   - Add margin to prevent liquidation
   - Set stop-loss (recommended)

3. Close Position
   - Market close (instant)
   - Limit close (at target price)
   - Partial close (reduce size)
```

---

## Key Differences: Spot vs Margin

| Feature | Spot | Margin |
|---------|------|--------|
| Leverage | None | Up to 10x |
| Borrowing | No | Yes |
| Risk | Limited to collateral | Can exceed collateral |
| Interest | None | Borrowing fee |
| Long/Short | Only long | Both directions |

---

## Margin Call & Liquidation

### Margin Call
When your position loses value:
- Equity drops below maintenance margin
- You have time to add funds or close position

### Liquidation
If you don't respond:
- Position automatically closed
- You lose all margin collateral
- Liquidation fee may apply

**Example:**
- 5x leverage, $1,000 margin = $5,000 position
- If position drops 20% = $1,000 loss
- Your $1,000 margin is gone = liquidation

---

## Risk Management

### Position Sizing Formula
```
max_position = margin / (1 / leverage)

Example: $100 margin, 5x leverage
max_position = $100 / (1/5) = $500
```

### Safe Leverage Guidelines

| Experience | Max Leverage |
|------------|-------------|
| Beginner | 2x |
| Intermediate | 3x |
| Advanced | 5x |
| Expert | 10x |

### Stop-Loss Strategy
Always set a stop-loss:
- 5x leverage: 15% stop
- 3x leverage: 25% stop
- 2x leverage: 35% stop

---

## Interest/Funding

- Borrowing incurs interest
- Interest rates vary by pair
- Interest accrues while position is open
- Check current rates before opening

---

## Comparison: Deeptrade Margin vs Aftermath Perpetuals

| Feature | Deeptrade Margin | Aftermath |
|---------|-----------------|-----------|
| Type | Spot + Margin | Perpetuals |
| Leverage | Up to 10x | Up to 10x |
| Funding | Hourly | Hourly |
| Liquidation | Partial | Full |
| Pairs | Spot pairs | Perps only |
| Use Case | Leverage spot | Leverage derivatives |
