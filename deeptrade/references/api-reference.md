# Deeptrade API Reference

> Spot trading on Sui via Deeptrade/DeepBook

---

## Trading Flow

```
1. Get market info -> Check orderbook
2. Place order (limit/market)
3. Monitor order status
4. Cancel if needed
5. Claim filled orders
```

---

## Common Trading Pairs

- SUI/USDC
- CETUS/USDC
- DEEP/USDC
- Aftermath (AFT)/USDC

---

## Order Types

### Limit Order
- Set your price
- Wait for fill
- Maker fee (lower)

### Market Order
- Instant fill at best price
- Taker fee (higher)

---

## Fee Structure

| Tier | DEEP Holdings | Fee Discount |
|------|---------------|--------------|
| Basic | 0 | 0% |
| Bronze | 1,000 DEEP | 10% |
| Silver | 10,000 DEEP | 25% |
| Gold | 100,000 DEEP | 50% |

---

## Risk Considerations

- **Slippage**: Large orders move price
- **Partial Fills**: Limit orders may fill partially
- **Smart Contract Risk**: Built on DeepBook
- **Impermanent Loss**: If providing liquidity

---

## Orderbook Reading

```
Bids (Buy orders)    Asks (Sell orders)
Price | Size         Size | Price
---------------------------
100   | 500          200  | 100
99    | 1000         201  | 500
98    | 2000         202  | 1000
```

Best bid: 100
Best ask: 100
Spread: 0
```

---

## WebSocket (if available)

```
wss://ws.deeptrade.io/v1/ws
```

Subscribe to:
- `orderbook:{pair}`
- `trades:{pair}`
- `orders:{address}`
