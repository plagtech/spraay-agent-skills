# 💧 Spraay Agent Skills

Multi-chain batch crypto payments for AI agents. Send tokens to 200+ recipients in a single transaction across 15 chains.

Compatible with Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI, and 18+ other agents via the [Vercel Skills CLI](https://github.com/vercel-labs/skills).

## Install

```bash
npx skills add plagtech/spraay-agent-skills
```

## What it does

Spraay is batch payment infrastructure. One transaction, many recipients, 15 chains.

- **Payroll** — pay your team in USDC, ETH, or any token
- **Airdrops** — distribute tokens to your community
- **Bounties** — reward contributors with variable amounts
- **DAO payouts** — treasury distributions in one tx
- **CSV imports** — upload a spreadsheet, spray tokens

### Supported chains

Base · Ethereum · Arbitrum · Polygon · BNB Chain · Avalanche · Unichain · Plasma · BOB · Solana · Stellar · Bitcoin · XRP Ledger · Stacks · Bittensor

### Key numbers

| | |
|---|---|
| Recipients per tx | 200+ |
| Gas savings | ~80% vs individual sends |
| Protocol fee | 0.3% of batch amount |
| Chains | 15 |

## How it works

1. Agent sends a list of recipients and amounts to the Spraay gateway
2. Gateway returns an unsigned batch transaction bundling all transfers
3. User signs the transaction in their wallet
4. All recipients receive funds in a single on-chain transaction

Gateway API access costs $0.02 USDC per call, paid automatically via [x402](https://x402.org) on Base. No API keys, no accounts.

## Links

| | |
|---|---|
| App | [spraay.app](https://spraay.app) |
| Docs | [docs.spraay.app](https://docs.spraay.app) |
| Gateway | [gateway.spraay.app](https://gateway.spraay.app) |
| MCP server | [@plagtech/spraay-x402-mcp](https://smithery.ai/server/@plagtech/spraay-x402-mcp) |
| GitHub | [github.com/plagtech](https://github.com/plagtech) |
| Twitter | [@Spraay_app](https://twitter.com/Spraay_app) |

## License

MIT
