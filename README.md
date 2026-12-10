# ₿ cryptoOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**Market & Crypto MCP Server** — 12 tools | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-12-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/crypto/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "cryptooracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/crypto/mcp/"]
    }
  }
}
```

## Tools (12)

| Tool | Description |
|------|-------------|
| `crypto_price` | Live cryptocurrency prices in USD/EUR with 24h change, volume, and market cap. S |
| `crypto_detail` | Full coin profile: price, market cap, ATH, supply, 7d/30d change, description, l |
| `crypto_market` | Top cryptocurrencies by market cap with prices, volumes, and 24h/7d changes. |
| `crypto_trending` | Trending cryptocurrencies and NFTs on CoinGecko in the last 24 hours. |
| `crypto_global` | Global crypto market overview: total market cap, BTC dominance, DeFi stats, acti |
| `crypto_defi_tvl` | Top DeFi protocols by Total Value Locked (TVL). Filter by chain. |
| `crypto_chain_tvl` | TVL ranking of all blockchain networks. Shows which chains have most DeFi value  |
| `crypto_search` | Search for any cryptocurrency, exchange, or DeFi protocol by name. |
| `crypto_exchange` | Exchange profile: trust score, volume, country, year established. |
| `crypto_nft` | NFT collection stats: floor price, market cap, volume, owners, supply. |
| `crypto_protocol_tvl` | DeFi protocol deep-dive: TVL by chain, 7d change, audits, description. |
| `health_check` | CryptoOracle status and backend connectivity. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

cryptoOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.



**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/crypto/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
