---
name: deeptrade
description: "Deeptrade DEX on Sui: spot trading, margin trading, order placement, liquidity management, DeepBook integration. Use when: (1) trading spot markets on Sui, (2) margin/leverage trading, (3) managing liquidity positions, (4) checking order books, (5) integrating with DeepBook."
version: 1.1.0
capabilities:
  - spot-trading
  - margin-trading
  - leverage-trading
  - order-management
  - liquidity-provision
  - deepbook-integration
---

# Deeptrade Skill

Deeptrade is a community-driven DEX on Sui, built on DeepBook. It supports both spot and margin trading with a tiered fee discount system and on-chain governance.

## Quick Routing

1. Spot trading -> spot-trading.md
2. **Margin/Leverage trading** -> margin-trading.md
3. Liquidity pools -> liquidity.md
4. API reference -> api-reference.md

## Key Features

- **DeepBook Integration**: Built on Sui's native orderbook
- **Fee Abstraction**: No DEEP required for trading
- **Tiered Fees**: Discounts based on volume/holdings
- **No Custody**: Users retain full control of orders/assets

## Base URL

```
https://api.deeptrade.io
```

## Endpoints (Inferred)

### Markets
```
GET /markets
GET /markets/{pair}
GET /orderbook/{pair}
```

### Orders
```
POST /orders
DELETE /orders/{id}
GET /orders/{address}
```

### Account
```
GET /balance/{address}
GET /positions/{address}
```

---

## Differences from Aftermath

| Feature | Deeptrade | Aftermath |
|---------|-----------|-----------|
| Type | Spot DEX | Perpetuals |
| Fees | DEEP token | Native |
| Leverage | None | Up to 10x |
| Use Case | Spot trading | Derivatives |

---

## Integration Tips

- Works natively with DeepBook - orders can be managed directly on DeepBook if needed
- Tiered fee system rewards DEEP token holders
- No liquidity lockup - full control always retained
