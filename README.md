# qstate for Cursor

Give your Cursor agent a post-quantum notary and a non-custodial swap desk.

This plugin connects Cursor to the qstate MCP server at `https://qstate.tensorust.com/api/mcp`. There is nothing to install or run locally and no API key.

## Tools

| Tool | What it does | Price |
| --- | --- | --- |
| `notarize_hash` | Signs a digest, your context and the notary's UTC time with ML-DSA-87 (FIPS 204) **and** SLH-DSA-SHAKE-256f (FIPS 205). A receipt is valid only if both verify. | $0.01 in USDC on Base over [x402](https://x402.org) |
| `notarize_batch` | Up to 1,000 digests under one signature over an RFC 9162 Merkle root, with an inclusion proof per digest. | $0.10 over x402 |
| `verify_receipt`, `verify_signature`, `get_public_key`, `sha256_text` | Check receipts and signatures, read the notary key, hash text. | Free |
| `swap_quote` | Best-price swap quote across 0x, KyberSwap, Velora, CoW, Jupiter, Relay, LI.FI, deBridge and THORChain, with an **unsigned** transaction for your own wallet. | Free to call; the quote includes a 0.85% integrator fee, itemised in the result |
| `swap_receipt` | Post-quantum receipt for a swap after it executes. | Free |
| `swap_policy_create`, `swap_policy_get` | Spending policies: a swap over the per-swap or daily limit gets no transaction until t-of-n approvers sign it with hybrid ML-DSA + SLH-DSA keys. | Free |
| `swap_deposit_address`, `swap_deposit_status`, `swap_cow_order`, `swap_partners`, `swap_info`, `zora_create_coin` | Deposit addresses, CoW orders, partner terms and service info. | Free |

Paid tools answer with x402 payment terms. An x402-capable MCP client pays them; you are charged only when a receipt is signed. Everything else works without a wallet.

qstate never holds funds or keys. Every swap answer is an unsigned transaction, an EIP-712 order or a deposit address for your wallet to sign. Addresses on the OFAC SDN list are refused.

## Install

Install it from [cursor.directory](https://cursor.directory), or add the server to `.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "qstate": {
      "type": "http",
      "url": "https://qstate.tensorust.com/api/mcp"
    }
  }
}
```

Then ask the agent, for example: "Quote swapping 0.01 ETH to USDC on Base for 0xYourWallet" or "Verify this qstate receipt".

## Under the hood

Receipts are signed by the open-source [qstate](https://crates.io/crates/qstate) Rust library: hybrid ML-DSA + SLH-DSA, checked against NIST ACVP vectors and fuzzed in CI. The library has not had an external audit. The service source is at [Mattbusel/qstate-notary](https://github.com/Mattbusel/qstate-notary). API reference: [qstate.tensorust.com](https://qstate.tensorust.com/).

## License

MIT. Run by Tensorust LLC.
