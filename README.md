# 🔮 Deeptrade Skills for AI Agents

> Complete skill package for trading on Deeptrade DEX — spot, margin, and leveraged trading on Sui blockchain.

![Deeptrade](https://img.shields.io/badge/Deeptrade-DEX-blue)
![Sui](https://img.shields.io/badge/Sui-Blockchain-purple)
![License](https://img.shields.io/badge/License-MIT-green)

---

## What is Deeptrade?

Deeptrade is a **community-driven, open-source decentralized exchange** built on Sui's DeepBook order book. It provides:

- ✅ **Spot Trading** — Trade any token pair
- ✅ **Margin Trading** — Up to 10x leverage
- ✅ **Fee Abstraction** — No DEEP token required
- ✅ **Tiered Discounts** — Save more with DEEP holdings
- ✅ **Full Control** — Orders stay in your wallet

---

## 📦 What's Included

```
deeptrade/
├── SKILL.md                    # Main skill file
└── references/
    ├── api-reference.md        # API endpoints & trading pairs
    ├── margin-trading.md       # Leverage & margin guide
    └── safety.md               # Risk management
```

---

## 🎯 Capabilities

| Capability | Description |
|------------|-------------|
| `spot-trading` | Spot/margin order placement |
| `margin-trading` | Leverage up to 10x |
| `order-management` | Place, cancel, monitor orders |
| `liquidity-provision` | Provide liquidity to pools |
| `deepbook-integration` | Native DeepBook access |

---

## 💱 Supported Trading Pairs

| Pair | Type | Notes |
|------|------|-------|
| SUI/USDC | Spot/Margin | Main pair |
| CETUS/USDC | Spot/Margin | Cetus stable |
| DEEP/USDC | Spot | Protocol token |
| AFT/USDC | Spot/Margin | Aftermath token |

*More pairs available — check API for full list*

---

## ⚡ Quick Start

### Check Market Prices
```bash
curl https://api.deeptrade.io/markets
```

### Get Orderbook
```bash
curl https://api.deeptrade.io/orderbook/SUI-USDC
```

### Place Order
```javascript
// Spot order
{
  "pair": "SUI-USDC",
  "side": "buy", // or "sell"
  "type": "limit", // or "market"
  "price": 2.50,
  "size": 100
}
```

### Open Margin Position
```javascript
// 5x leverage margin trade
{
  "pair": "SUI-USDC",
  "side": "long", // or "short"
  "leverage": 5,
  "size": 500, // $500 position with $100 margin
  "collateral": 100
}
```

---

## 📈 Margin Trading Guide

### Leverage Tiers

| Leverage | Margin Required | Max Loss |
|----------|-----------------|----------|
| 2x | 50% | 50% |
| 3x | 33% | 33% |
| 5x | 20% | 20% |
| 10x | 10% | 10% |

### Example: 5x Long

```
You have: $1,000
Leverage: 5x
Position: $5,000

If SUI goes up 10%:
  → Position gains $500
  → Your $1,000 grows to $1,500 (+50%)

If SUI goes down 10%:
  → Position loses $500
  → Your $1,000 drops to $500 (-50%)
```

---

## 🛡️ Risk Management

### Position Sizing

```
max_position = margin × leverage

Example: $100 margin at 5x
max_position = $100 × 5 = $500
```

### Stop-Loss Guide

| Leverage | Recommended Stop |
|----------|------------------|
| 2x | 30-35% |
| 3x | 25% |
| 5x | 15% |
| 10x | 8% |

### Never Risk More Than 2%

On any single trade, never risk more than 2% of your total trading capital.

---

## 💰 Fee Structure

### Trading Fees

| Tier | DEEP Holdings | Maker Fee | Taker Fee |
|------|---------------|-----------|-----------|
| Basic | 0 | 0.20% | 0.30% |
| Bronze | 1,000 DEEP | 0.18% | 0.27% |
| Silver | 10,000 DEEP | 0.15% | 0.22% |
| Gold | 100,000 DEEP | 0.10% | 0.15% |

### Borrowing Interest

- Interest rates vary by pair
- Paid while position is open
- Check API for current rates

---

## 🔄 Deeptrade vs Aftermath

| Feature | Deeptrade | Aftermath |
|---------|-----------|-----------|
| **Type** | Spot + Margin | Perpetuals |
| **Max Leverage** | 10x | 10x |
| **Products** | Spot, Margin | Perps only |
| **Fees** | DEEP token | Native |
| **Blockchain** | Sui | Sui |

**When to use Deeptrade:**
- Want spot trading with leverage
- Prefer simpler product set
- Like the DeepBook ecosystem

**When to use Aftermath:**
- Need perpetual futures
- Want more trading pairs
- Prefer more advanced features

---

## 🔗 Links

- 🌐 **Website**: [deeptrade.io](https://deeptrade.io)
- 📖 **DeepBook**: [deepbook.tech](https://deepbook.tech)
- ⛓️ **Sui**: [sui.io](https://sui.io)

---

## 🤖 For AI Agents

This skill package is designed for AI agents like OpenClaw to autonomously:

1. **Monitor markets** — Check prices, orderbooks, spreads
2. **Execute trades** — Place spot and margin orders
3. **Manage positions** — Track PnL, add margin, close
4. **Handle risk** — Set stops, size positions, monitor liquidation
5. **Report status** — Give users trading updates

### Agent Commands (Example)

```
"Check SUI/USDC orderbook"
"Open 5x long position on SUI, $500 size"
"What's my current margin position?"
"Close my ETH position at $3,200"
"Show my trading PnL for today"
```

---

## 📜 License

MIT License — Use freely in your AI agents and projects.

---

## 🙏 Acknowledgments

- [DeepBook](https://deepbook.tech) — Sui's native orderbook
- [Sui Blockchain](https://sui.io) — High-performance L1
- [OpenClaw](https://docs.openclaw.ai) — AI agent platform

---

*Trade smart. Trade safe. 🪄*
