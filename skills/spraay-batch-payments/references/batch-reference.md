# Batch payments reference

## Endpoint

```
POST https://gateway.spraay.app/api/v1/batch/execute
```

Price: $0.02 USDC per call via x402 on Base.

## Request body

```json
{
  "token": "USDC",
  "recipients": [
    { "address": "0xAlice", "amount": "100.00" },
    { "address": "0xBob", "amount": "50.00" },
    { "address": "0xCarol", "amount": "25.00" }
  ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| token | string | no | Token symbol ("USDC", "ETH", "DAI"). Defaults to native |
| recipients | array | yes | Array of `{ address, amount }` objects |
| recipients[].address | string | yes | Recipient wallet address |
| recipients[].amount | string | yes | Human-readable amount (e.g., "100.00") |

## Response

Returns unsigned transaction data for the user's wallet to sign and broadcast.

```json
{
  "success": true,
  "transaction": {
    "to": "0x1646452F98E36A3c9Cfc3eDD8868221E207B5eEC",
    "data": "0x...",
    "value": "0",
    "chainId": 8453
  },
  "summary": {
    "totalAmount": "175.00",
    "recipientCount": 3,
    "protocolFee": "0.525",
    "feePercent": "0.3%"
  }
}
```

## EVM contract addresses

| Chain | ID | Contract |
|---|---|---|
| Base | 8453 | `0x1646452F98E36A3c9Cfc3eDD8868221E207B5eEC` |
| Ethereum | 1 | `0x15E7aEDa45094DD2E9E746FcA1C726cAd7aE58b3` |
| Arbitrum | 42161 | `0x5be43aA67804aD84fcb890d0AE5F257fb1674302` |
| Polygon | 137 | `0x6d2453ab7416c99aeDCA47CF552695be5789D7ff` |
| BNB Chain | 56 | `0x3093a2951FB77b3beDfB8BA20De645F7413432C1` |
| Avalanche | 43114 | `0x6A41Fb5F5CfE632f9446b548980dA6cE2d75afcC` |
| Unichain | 130 | `0x08fA5D1c16CD6E2a16FC0E4839f262429959E073` |
| Plasma | 6524490 | `0x08fA5D1c16CD6E2a16FC0E4839f262429959E073` |
| BOB | 60808 | `0xEc8599026AE70898391a71c96AA82d4840C2e973` |

All contracts use OpenZeppelin ReentrancyGuard and Pausable. Verified on respective block explorers.

## Chain-specific behavior

### Solana
- Addresses are base58-encoded public keys
- Token field uses SPL mint address for non-SOL tokens
- Returns serialized transaction bytes for signing with Phantom or Solflare

### Stellar
- Addresses are Stellar public keys (G...)
- Uses native multi-operation transactions
- Up to 99 recipients per transaction
- Token format: `{assetCode}:{issuerAddress}` for issued assets

### Bitcoin
- Supports P2PKH, P2SH, Bech32, and Bech32m addresses
- Returns a PSBT (Partially Signed Bitcoin Transaction)
- Fee estimation via Mempool.space

### XRP Ledger
- Addresses are classic XRP addresses (r...)
- Uses sequential Payment transactions via xrpl.js
- Token format: `{currency}.{issuer}` for issued currencies

### Bittensor
- Addresses are SS58-encoded
- Uses `utility.batchAll` for atomic multi-transfers
- 1% protocol fee on TAO batch payouts

### Stacks
- Contract: `ST7431QK2YMPP3SQYJXZ3GTB6MJVGF07N2EV9R1F.spraay-batch`
- Deployed via Clarinet on Testnet4

## x402 payment flow

The gateway uses the HTTP 402 payment protocol. No API keys needed — payment is authentication.

1. Agent calls the batch endpoint
2. Gateway returns `402 Payment Required` with price ($0.02 USDC on Base)
3. Agent signs an ERC-3009 `transferWithAuthorization` for the micro-payment
4. Agent re-sends the request with the `X-PAYMENT` header
5. Gateway verifies, executes, and returns the batch transaction data

With `x402-client` or `x402-axios`, steps 2-4 happen automatically.

## Error codes

| Status | Meaning |
|---|---|
| 200 | Success — transaction data returned |
| 400 | Invalid request (missing recipients, bad addresses) |
| 402 | Payment required — x402 payment missing or invalid |
| 429 | Rate limit exceeded |
| 500 | Gateway error |
