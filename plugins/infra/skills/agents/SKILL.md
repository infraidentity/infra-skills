---
name: agents
description: Build autonomous AI agent and marketplace integrations using the INFRA Agentic Verification API (/api/v1/agents/*) — verifying that an opted-in counterparty wallet belongs to a verified human and satisfies boolean claims (kyc_verified, unique_human, watchlist_clear, age_over_18, age_over_21, phone_verified, address_verified) or jurisdiction predicates (country_in, country_not_in, state_in, postal_prefix_in) for $0.25 over x402 v2 using USDC, USDT, or any CoinGecko-verified Base (0x v2) or Solana (Jupiter) token. Covers scoped Agent API keys (infra_agt_*), Developer Portal management, opt-in privacy, token conversion with AllowanceHolder safety, and offline JWKS verification of attestation_jwt. Use when the user mentions INFRA Agentic API, agent verification, ERC-8004 / OKX.AI agent checks, /api/v1/agents/verify, Agent API keys, or verifying a counterparty wallet's human/AML/age claims.
---

# INFRA Agentic Verification API

The INFRA Agentic Verification API lets autonomous AI agents, agent marketplaces (such as OKX.AI / ERC-8004), and escrow services verify that a counterparty EVM or Solana wallet belongs to a real, opted-in INFRA-verified human and satisfies compliance, AML, age, or jurisdiction rules — with **zero PII ever returned**, authenticated by scoped Agent API keys and settled per check (`$0.25`) over x402 v2.

Full docs: https://docs.infraidentity.com/agents/ and https://docs.infraidentity.com/supported-tokens/ (all docs as one file: https://docs.infraidentity.com/llms-full.txt). If anything here disagrees with the live docs, the docs win; tell the user about the difference.

## Facts you must get right

| What | Value |
|---|---|
| Base URL | `https://api.infraidentity.com/api/v1/agents` |
| Auth | Scoped **Agent API key** (`infra_agt_live_…` or `infra_agt_test_…`) created in the Developer Portal under **AI Agents** (`https://developers.infraidentity.com/agents`). Send `Authorization: Bearer infra_agt_…` (or `X-Agent-Api-Key: infra_agt_…`). Server/agent runtime only — never in browser code. |
| Discovery endpoint | `GET /api/v1/agents/info` (public, no auth) — returns live pricing (`$0.25`), supported claims, predicates, scopes, default tokens (`["USDC", "USDT"]`), and x402 networks. |
| Main check endpoint | `POST /api/v1/agents/verify` (quote and pay are the same endpoint, x402 v2). |
| Credential check endpoint | `POST /api/v1/agents/verify-credential` (requires `agent:credential:verify` scope) — validates an INFRA SD-JWT (`dc+sd-jwt`) or agent `attestation_jwt`. |
| Conversion endpoints | `POST /api/v1/agents/convert/quote` (Base via 0x Swap API v2 or Solana via Jupiter ExactOut) and `POST /api/v1/agents/convert/solana/swap-tx` (requires `agent:verify` scope). |
| Price & settlement | **Base identity/claims/predicate check: `$0.25`** (`250000` atomic units). **AML/watchlist (`watchlist_clear`): standalone `$0.25`** (`250000` atomic units) — `$0.25` when requested alone (`claims: ["watchlist_clear"]`), or **`$0.50`** (`500000`) when combined with base checks. The `402` quote includes `fee_breakdown` and settles in USDC on Base (`eip155:8453`) or Solana (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`), or USDG on Robinhood Chain (`eip155:4663`). **Always read exact amount/asset/payTo from the 402 quote — never hard-code.** |
| Default payment tokens | **`USDC` and `USDT`** on both Base and Solana (plus `USDG` on Robinhood Chain). Any CoinGecko-verified Base ERC-20 or Solana SPL token can also be converted live into exact `$0.25` USDC. |
| Opt-in privacy (anti-enumeration) | Users opt each linked wallet in at INFRA Accounts (`https://accounts.infraidentity.com/dashboard/account/wallets`). Unlinked and opted-out wallets return the exact same response (`verified_human: false`, `all_passed: false`, `kyc_level: null`) so wallets can never be enumerated. |
| Zero PII | Responses contain only booleans, `kyc_level`, and a 5-minute ES256 signed `attestation_jwt` (`typ: infra-agent-attestation+jwt`). Never returns names, emails, DOBs, IDs, or raw country/state/postal codes. |

## Agent API key scopes

Create keys with the fewest scopes needed in `https://developers.infraidentity.com/agents`. Requesting a claim or predicate outside the key's scopes returns `403 INSUFFICIENT_AGENT_SCOPE` before any payment quote is issued.

| Scope | Grants access to |
|---|---|
| `agent:verify` | Required base scope. Wallet-to-human checks (`kyc_verified`, `unique_human`) and `/agents/convert/*`. |
| `agent:claims:kyc` | `kyc_level` (`level_1` / `level_2`) and KYC verification status details. |
| `agent:claims:age` | `age_over_18`, `age_over_21`. |
| `agent:claims:aml` | `watchlist_clear` (global sanctions, PEP, watchlist, adverse-media clearance). |
| `agent:claims:residency` | `address_verified` and boolean location predicates: `country_in`, `country_not_in`, `state_in`, `postal_prefix_in`. |
| `agent:claims:contact` | `phone_verified`. |
| `agent:credential:verify` | `POST /api/v1/agents/verify-credential` for presented INFRA SD-JWTs and agent attestations. |

## Step-by-step integration flow

### Step 1: Create a scoped Agent API key

1. Open `https://developers.infraidentity.com/agents` and click **New agent key**.
2. Choose **Test** (`infra_agt_test_…`, settles on testnets with sandbox users) or **Live** (`infra_agt_live_…`, settles on mainnets with real opted-in users).
3. Select only the scopes your agent needs and copy the secret (shown once) into `INFRA_AGENT_API_KEY` in your agent's server environment (keep `.env.example` empty).

### Step 2: Request a $0.25 x402 v2 quote

Send `POST /api/v1/agents/verify` with your Agent API key and a fresh `Idempotency-Key` per check:

```js
import crypto from "node:crypto";

const idempotencyKey = crypto.randomUUID();
const checkBody = {
  wallet_address: "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
  claims: ["kyc_verified", "unique_human", "watchlist_clear", "age_over_18"],
  predicates: { country_not_in: ["KP", "IR"] },
};

const quoteRes = await fetch("https://api.infraidentity.com/api/v1/agents/verify", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.INFRA_AGENT_API_KEY}`,
    "Idempotency-Key": idempotencyKey,
    "Content-Type": "application/json",
  },
  body: JSON.stringify(checkBody),
});

if (quoteRes.status !== 402) {
  throw new Error(`Expected 402 quote, got ${quoteRes.status}: ${await quoteRes.text()}`);
}
const { data: quote } = await quoteRes.json();
// quote.payment_request_id, quote.accepts[], quote.resource, quote.extensions, quote.default_tokens
```

### Step 3: Pay in USDC directly, OR convert USDT / any Base or Solana token

- **If the agent wallet already holds USDC** on Base or Solana (or USDG on Robinhood Chain): skip straight to Step 4 and sign the matching `quote.accepts[i]` option.
- **If the agent wallet holds USDT (default alongside USDC), ETH, SOL, or any CoinGecko-verified Base ERC-20 / Solana SPL token:** call `POST /api/v1/agents/convert/quote` first.

**Base conversion (0x Swap API v2 — e.g. Base USDT `0xfde4C96c8593536E31F229EA8f37b2ADa2699bb2` or ETH):**

```js
const convRes = await fetch("https://api.infraidentity.com/api/v1/agents/convert/quote", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.INFRA_AGENT_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    chain: "base",
    sell_token: "0xfde4C96c8593536E31F229EA8f37b2ADa2699bb2", // Base USDT
    taker_address: agentEvmAddress,
    payment_request_id: quote.payment_request_id,
    slippage_bps: 100,
  }),
});
const { data: swap } = await convRes.json();

// CRITICAL SECURITY RULE: for ERC-20s (including Base USDT), approve ONLY
// swap.approval_tx (spender = 0x AllowanceHolder) — NEVER transaction.to (Settler).
// Native ETH requires no approval.
if (swap.approval_required && swap.approval_tx) {
  const approveHash = await walletClient.sendTransaction(swap.approval_tx);
  await publicClient.waitForTransactionReceipt({ hash: approveHash });
}
const swapHash = await walletClient.sendTransaction(swap.transaction);
await publicClient.waitForTransactionReceipt({ hash: swapHash });
```

**Solana conversion (Jupiter ExactOut — e.g. Solana USDT `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` or SOL):**

1. `POST /api/v1/agents/convert/quote` with `{ chain: "solana", input_mint: "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB", payment_request_id: quote.payment_request_id, slippage_bps: 100 }` → returns `jupiter_quote` (guarded by CoinGecko liquidity/volume/spread/price-impact gates).
2. `POST /api/v1/agents/convert/solana/swap-tx` with `{ user_public_key: agentSolanaAddress, jupiter_quote }` → returns unsigned base64 `swap_transaction`.
3. Sign, send, and confirm `swap_transaction` on Solana before Step 4.

### Step 4: Sign x402 v2 payment and submit `PAYMENT-SIGNATURE`

Sign the exact option chosen from `quote.accepts` (EIP-3009 `TransferWithAuthorization` on Base/Robinhood with the EIP-712 domain from `accepted.extra`, or PayAI x402 v2 SPL transfer on Solana). Base64-encode `{ x402Version: 2, resource: quote.resource, accepted, payload, extensions: quote.extensions }` into `PAYMENT-SIGNATURE` and retry `POST /api/v1/agents/verify`:

```js
const verifyRes = await fetch("https://api.infraidentity.com/api/v1/agents/verify", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.INFRA_AGENT_API_KEY}`,
    "PAYMENT-SIGNATURE": paymentSignatureBase64,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    payment_request_id: quote.payment_request_id,
    ...checkBody,
  }),
});
const { data } = await verifyRes.json();
// data.verified_human, data.kyc_level, data.claims, data.predicates,
// data.all_passed, data.tx_hash, data.attestation_jwt
```

Always gate on `data.verified_human === true && data.all_passed === true` (and inspect individual keys in `data.claims` and `data.predicates`).

### Step 5: Verify `attestation_jwt` offline (JWKS) or online

Downstream agents, marketplaces, or escrow relayers can verify `data.attestation_jwt` offline with zero API calls using INFRA's public JWKS (`https://api.infraidentity.com/.well-known/jwks.json`):

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://api.infraidentity.com/.well-known/jwks.json")
);

export async function verifyAgentAttestation(attestationJwt) {
  const { payload, protectedHeader } = await jwtVerify(attestationJwt, JWKS, {
    algorithms: ["ES256"],
    issuer: "https://api.infraidentity.com",
  });
  if (protectedHeader.typ !== "infra-agent-attestation+jwt") {
    throw new Error(`Unexpected typ: ${protectedHeader.typ}`);
  }
  return payload; // wallet_address, verified_human, kyc_level, claims, predicates, all_passed, exp
}
```

Or validate either an INFRA SD-JWT (`dc+sd-jwt`) or an agent `attestation_jwt` online via `POST /api/v1/agents/verify-credential` (requires `agent:credential:verify` scope).

## Official INFRA MCP Server (`@infraidentity/mcp`)

If the user is connecting from Claude Code, Cursor, an MCP client, or **OKX.AI A2MCP**, prefer INFRA's official MCP server over hand-writing HTTP calls:
- **Hosted Streamable-HTTP MCP:** `https://mcp.infraidentity.com/mcp` (supports `PAYMENT-SIGNATURE` and OKX `PAYMENT-SIG` x402 v2 pass-through, plus stateless retry without `payment_request_id`).
- **Local `stdio` MCP:** `npx -y @infraidentity/mcp --stdio` with `INFRA_AGENT_API_KEY` (and optional `INFRA_PAYER_PRIVATE_KEY` for local Base / Base Sepolia EIP-3009 auto-pay).
- **Tools:** `verify_wallet` (`$0.25` x402 v2), `verify_credential` (free), `check_attestation_offline` (free, zero auth), `list_supported_tokens` (free), `get_conversion_quote` (free), `get_agent_api_info` (free).

## Errors to handle by code

| Code | Status | What to do |
|---|---|---|
| `AGENT_KEY_REQUIRED` / `INVALID_AGENT_KEY` | 401 | Missing, malformed, or revoked `infra_agt_…` key. Check `Authorization: Bearer …` or rotate in Developer Portal. |
| `INSUFFICIENT_AGENT_SCOPE` | 403 | Key lacks a scope required for the requested claims/predicates/endpoint (`required_scopes` lists what's missing). Update key scopes in `/agents`. |
| `PAYMENT_REQUIRED` | 402 | Normal x402 v2 quote. Convert token if needed, sign `accepts[i]`, and retry with `PAYMENT-SIGNATURE`. |
| `PAYMENT_VERIFICATION_FAILED` | 402 | Facilitator refused payment (e.g. insufficient USDC balance or bad signature). Nothing charged. |
| `PAYMENT_ALREADY_CONSUMED` | 409 | Quote already settled without a matching idempotent replay. Start a new quote with a new `Idempotency-Key`. |
| `PAYMENT_REQUEST_EXPIRED` | 410 | Quote older than 10 minutes. Request a new quote. |
| `TOKEN_RISK_BLOCKED` / `SPREAD_TOO_HIGH` / `PRICE_IMPACT_TOO_HIGH` | 422 | Token failed live CoinGecko liquidity/volume/spread/impact guardrails. Fall back to `USDC`, `USDT`, `ETH`, or `SOL`. |
| `SWAP_ROUTE_UNAVAILABLE` | 502 | 0x v2 or Jupiter could not find a route. Retry or fall back to `USDC`/`USDT`. |

## Never

- Put `infra_agt_…` keys or agent wallet private keys in browser code, public env vars (`NEXT_PUBLIC_`, `VITE_`), or git.
- Approve `transaction.to` (0x Settler) for Base ERC-20 swaps — **approve only `approval_tx.to` / `issues.allowance.spender` (AllowanceHolder)**.
- Hard-code the `$0.25` amount, `payTo`, or EIP-712 domain — always sign what the `402` quote returns.
- Treat `verified_human: false` as proof that a wallet has no INFRA account (it may simply not have opted in).
- Skip verifying `attestation_jwt` signature, `iss`, `typ`, and `exp` when receiving an attestation from another agent.

## Done when

- [ ] Scoped Agent API key (`infra_agt_…`) stored server-side with least-privilege scopes.
- [ ] Quote request sends a unique `Idempotency-Key` per check and handles `402` + `403 INSUFFICIENT_AGENT_SCOPE`.
- [ ] Optional Base (0x v2, AllowanceHolder-only approve) / Solana (Jupiter ExactOut) conversion works for `USDT` and other tokens.
- [ ] Paid retry echoes `resource` and `extensions` in `PAYMENT-SIGNATURE` and gates on `verified_human && all_passed`.
- [ ] Downstream consumers verify `attestation_jwt` (`ES256`, `typ: infra-agent-attestation+jwt`) against `/.well-known/jwks.json`.
- [ ] Tested with a `infra_agt_test_…` key on Base Sepolia / Solana Devnet against an opted-in sandbox wallet.
