# Deeptrade Risk & Safety

> Guidelines for trading on Deeptrade/DeepBook

---

## Key Risks

### Smart Contract Risk
- Built on DeepBook (Sui native)
- Audited but not immune to bugs
- No protocol has ever been 100% safe

### Margin/Leverage Risk (IMPORTANT)
- Leverage amplifies both gains AND losses
- You can lose more than your collateral
- Liquidation can happen fast
- Always use stop-losses

### Impermanent Loss (Liquidity)
- If you provide liquidity
- Price divergence = loss
- Only provide if you understand IL

### Slippage
- Large orders move market
- Use limit orders for control
- Check orderbook depth first

### Counterparty Risk
- Orders are on-chain
- No central authority
- You rely on blockchain finality

---

## Best Practices

### Order Sizing
- Never put >10% of account in one order
- Split large orders into chunks
- Leave buffer for gas fees

### Slippage Protection
```javascript
{
  slippage: 0.5, // 0.5% max slippage
  expiration: 300 // 5 minutes
}
```

### Monitoring
- Check order status regularly
- Set up alerts for fills
- Monitor gas costs

---

## Emergency Procedures

### Stuck Orders
1. Check order status via API
2. Cancel if pending
3. Re-submit if needed

### Failed Transactions
1. Check gas settings
2. Verify network congestion
3. Retry with higher gas

### Margin Liquidation Emergency
1. Add collateral immediately if margin low
2. Close partial position to reduce exposure
3. Set stop-loss to prevent further losses
4. Monitor funding/interest costs

---

## Margin-Specific Guardrails

### Before Opening a Margin Position
- [ ] Set stop-loss (recommended 15-25% depending on leverage)
- [ ] Calculate max possible loss
- [ ] Ensure you have extra funds to add if needed
- [ ] Check borrowing interest rates

### While Holding
- [ ] Monitor position health
- [ ] Track funding payments
- [ ] Watch for liquidation warnings
- [ ] Don't ignore margin calls

### Position Sizing Rules
- Never risk more than 2% of portfolio on one trade
- At 5x leverage, that's 10% price movement tolerance
- At 10x leverage, that's 5% price movement tolerance

---

## Comparison: Deeptrade vs Aftermath

| Aspect | Deeptrade | Aftermath |
|--------|-----------|-----------|
| Product | Spot | Perpetuals |
| Leverage | None | Up to 10x |
| Risk | Smart contract | Smart contract + Liquidations |
| Complexity | Lower | Higher |
| Suitable For | Beginners | Advanced traders |
