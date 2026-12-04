---
name: payv
description: Build INFRA Pay-As-You-Verify (PayV) - paying a small fee per verification reuse via x402 v2 (USDC and USDT defaults on Base & Solana, USDG on Robinhood Chain, plus live multi-token conversion for any CoinGecko-verified Base ERC-20 via 0x Swap API v2 or Solana SPL token via Jupiter ExactOut). Covers user-paid, sponsored, and strict payer modes with wallet linking, AllowanceHolder-safe Base conversion, idempotent retries, and testnet setup. Use when the user mentions INFRA PayV, Pay-As-You-Verify, paying per verification, x402 with INFRA, USDC/USDT verification fees, Base/Solana token conversion, or a 402 from /payv/verification.
---

# INFRA Pay-As-You-Verify (PayV)

PayV replaces a monthly plan with a fee per verification reuse, paid in stablecoins
on Base, Robinhood Chain or Solana through the open x402 protocol. Becoming verified is always free for
the person; PayV only charges when an app reuses that verification. **Payment
is never consent**: the person must have approved the app with INFRA Connect
first.

Full docs: https://docs.infraidentity.com/payv/ (all docs as one file:
https://docs.infraidentity.com/llms-full.txt). If anything here disagrees
with the live docs, the docs win; tell the user about the difference.

## Facts you must get right

| What | Value |
|---|---|
| Endpoint | `POST https://api.infraidentity.com/api/v1/payv/verification` (quote and pay are the same endpoint) |
| Auth | **HTTP Basic** `client_id:client_secret`. Server only. |
| Body | `{ "infra_user_id": "<user_id from Connect>", "scopes": [...], "payer_address"?: "0x…", "payment_request_id"?: "…" }` |
| Scopes | `profile:basic`, `kyc:status` (Connect's names) |
| Billing model | The app must be switched to PayV: developer portal → app → Settings → Billing model → Pay-As-You-Verify. An app is on a plan **or** PayV, never both. |
| Fee, token, network | Whatever the quote says (`amount_display`, `asset_symbol`, `accepts[0]`). **Never hard-code them.** |
| Protocol | **x402 version 2** only. The quote's PaymentRequired is in the `PAYMENT-REQUIRED` header (base64) and the body; you pay with a version 2 PaymentPayload, base64, in the `PAYMENT-SIGNATURE` header. Version 1 (`X-PAYMENT`) gets `400 X402_VERSION_UNSUPPORTED`. |
| Networks | `accepts` has one option per network; pay any one (`accepts[0]` is the default). Each option has a `chain` object: `id`, `chain_id`, `name`, `network`, `family` (`evm` or `solana`), `testnet`, `token`, `decimals`, `explorer`, `test_tokens` (display only, not signed; INFRA strips it if echoed). Live: `eip155:8453` Base USDC, `eip155:4663` Robinhood Chain USDG, `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` Solana USDC. Test (sandbox users only): `eip155:84532` Base Sepolia USDC, `eip155:46630` Robinhood Chain Testnet mUSDG, `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` Solana Devnet USDC. |
| Quote lifetime | 10 minutes (`accepts[0].maxTimeoutSeconds`) |
| Payment | x402 `exact` scheme: an EIP-3009 `TransferWithAuthorization` on the USDC contract in `accepts[0].asset`, for `accepts[0].amount`, to `payTo`. Wrapped as `{ x402Version: 2, resource, accepted: accepts[0], payload: { signature, authorization }, extensions }` (echo the quote's `resource` and `extensions`), base64, in `PAYMENT-SIGNATURE`. The payer needs USDC only, no ETH (the facilitator pays gas). |
| Extensions | Echo `extensions` from the quote unchanged. It carries INFRA's Base builder code (`builder-code`), which credits the payment to INFRA on Base. Costs nothing, signs nothing extra. |
| Token signing domain | `accepts[0].extra` = `{ name, version }` (USDC: `"USD Coin"` on Base, `"USDC"` on Base Sepolia, version `"2"`), `chainId` from the network (`eip155:8453` → 8453), `verifyingContract: accepts[0].asset`. Take it from the quote; fall back to those values only if `extra` is missing. |
| Idempotency | Send `Idempotency-Key` (any unique string) **with the quote request**. One key per purchase. |

The flow:

1. **Consent:** redeem the person's Connect code (`infra:connect` skill). On a
   PayV app Connect returns `user_id` but no data.
2. **Quote:** POST without payment → `402` with `payment_request_id`,
   `accepts[0]`, `resource` and `extensions`. INFRA checks consent, verification and your policy first, so
   a 402 means "pay and you'll get the data".
3. **Sign:** the payer's wallet signs exactly `accepts[0]`.
4. **Pay:** POST again with `payment_request_id` and `PAYMENT-SIGNATURE` →
   `200` with the data and `tx_hash` (and `PAYMENT-RESPONSE`, base64).

```json
{
  "success": true,
  "data": {
    "payment_request_id": "9b2f…", "status": "consumed", "tx_hash": "0x…", "replayed": false,
    "profile": { "first_name": "Ada", "last_name": "Okafor", "email": "ada@example.com", "country": "NG", "username": "ada", "profile_url": "https://infraidentity.com/@ada" },
    "kyc": { "kyc_level": "level_2", "status": "verified", "verified_at": "2026-10-01T09:12:00Z", "provider": "persona" }
  }
}
```

`GET /api/v1/payv/payment-requests/:id` (Basic auth) gives a payment's
status, `expires_at`, `tx_hash` and `failure_reason`.

## Paying with USDT or any Base token (CoinGecko + 0x Swap API v2)

**Default tokens on Base are `USDC` (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) and `USDT` (`0xfde4C96c8593536E31F229EA8f37b2ADa2699bb2`).** Payers who hold Base `USDT`, native `ETH`, `WETH`, `cbBTC`, `cbETH`, `EURC`, `AERO`, or any CoinGecko-verified liquid Base ERC-20 convert live into exact Base USDC before signing the gasless EIP-3009 x402 transfer:

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /api/v1/payv/base/tokens` | Public | Live CoinGecko-priced Base token & pool liquidity board (`default_tokens: ["USDC", "USDT"]`; supports `?network=mainnet\|sepolia` and `?tokens=0x…`). |
| `POST /api/v1/payv/base/tokens` | Basic | Scans a connected Base `wallet_address` (ETH + ERC-20s) and scores every held token via CoinGecko (`direct`, `accepted`, `long_tail`, `blocked`). |
| `POST /api/v1/payv/base/convert-quote` | Basic | Fetches a 0x Swap API v2 AllowanceHolder quote auto-calibrated so `minBuyAmount >= required USDC`, guarded fail-closed by CoinGecko liquidity (`>= $50k`), 24h volume (`>= $10k`), spread (`<= 2.5%`), and price impact (`<= 2%`). |

**Critical Base ERC-20 safety rule:** Base `USDT` and most ERC-20 tokens do not implement EIP-3009, so they convert via 0x Swap API v2 first. When `approval_required: true`, **approve ONLY `approval_tx` / `issues.allowance.spender` (0x AllowanceHolder) — NEVER `transaction.to` (0x Settler).** Native `ETH` (`0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE`) requires no approval.

Full Base & Solana token catalog: https://docs.infraidentity.com/supported-tokens/

## Paying with USDT or any Solana token (CoinGecko + Jupiter ExactOut)

**Default tokens on Solana are `USDC` (`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`) and `USDT` (`Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB`).** Payers on Solana who hold `USDT`, `SOL`, or other SPL / Token-2022 tokens instead of `USDC` can convert live into exact USDC before signing the gasless PayAI x402 transaction:

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /api/v1/payv/solana/tokens` | Public | Live CoinGecko-priced Solana token & pool liquidity board (supports `?network=mainnet|devnet` and `?mints=...`). |
| `POST /api/v1/payv/solana/tokens` | Basic | Scans a connected Solana `wallet_address` (SOL + SPL + Token-2022) and scores every held token via CoinGecko (`direct`, `accepted`, `long_tail`, `blocked`). |
| `POST /api/v1/payv/solana/convert-quote` | Basic | Fetches a Jupiter `ExactOut` quote for exact PAYV USDC, guarded fail-closed by CoinGecko liquidity (`>= $50k`), 24h volume (`>= $10k`), spread (`<= 2.5%`), and price impact (`<= 2%`). |
| `POST /api/v1/payv/solana/swap-tx` | Basic | Builds an unsigned base64 Solana `VersionedTransaction` (`swap_transaction`) into Solana Mainnet USDC for the payer's wallet to sign before x402 checkout. |

Handle `422 TOKEN_RISK_BLOCKED`, `422 SPREAD_TOO_HIGH`, `422 PRICE_IMPACT_TOO_HIGH`, and `502 SWAP_ROUTE_UNAVAILABLE` by letting the payer pick USDC, SOL, or another verified liquid Solana token.

## Before writing code

1. Confirm the app is on PayV billing and has Connect working (or build it).
2. Ask **who pays**, if the user hasn't said:
   - **The person**, from their own wallet in the app (dApps, exchanges).
   - **The app (sponsored)**, from a wallet the app's server controls. The
     person never sees a payment.
   - **The person, enforced** (strict payer mode): only a wallet the person
     has linked to their INFRA account may pay.
3. Find the stack: server language, and on the client the wallet library in
   use (viem, wagmi, ethers, a wallet SDK). Read
   [references/signing.md](references/signing.md) for the signing code.

## Steps

1. **Config:** `INFRA_CLIENT_ID`, `INFRA_CLIENT_SECRET` (server env, in
   `.env.example` empty). Sponsored mode also needs the sponsor wallet's
   private key in a server secret store, never in the repo.
2. **Quote (server):** POST with `infra_user_id`, `scopes`, a new
   `Idempotency-Key`, and `payer_address` whenever you know the paying
   wallet (recommended in every mode: the quote is then bound to it). Expect
   `402` with `error.code = PAYMENT_REQUIRED`. Store `payment_request_id`,
   `accepts[0]`, `resource`, `extensions`, the key and the payer against the
   purchase.
3. **Show the price** from `amount_display` + `asset_symbol` when the person
   pays. Don't round or convert it into a different promise.
4. **Sign** exactly `accepts[0]`: `to = payTo`, `value = amount`,
   `validAfter` a little in the past, `validBefore = now +
   maxTimeoutSeconds`, a random 32-byte `nonce`, `from` = the payer.
   - Person pays: the browser wallet signs typed data
     (`eth_signTypedData_v4`) and sends `{ authorization, signature }` to
     your server.
   - Sponsored: your server signs with the sponsor key.
5. **Pay (server):** build `PAYMENT-SIGNATURE` = base64 of
   `{ x402Version: 2, resource, accepted: accepts[0], payload: { signature, authorization }, extensions }`
   (`resource` and `extensions` exactly as quoted) and POST with the same
   `infra_user_id`, `scopes` and `payment_request_id`.
   Before sending a browser-signed payment, check its `to`, `value` and
   `from` match the stored quote.
6. **Use the data** from the 200, keyed by `infra_user_id`. Keep `tx_hash`
   as the receipt.
7. **Retries:** after a timeout on the pay call, POST the same pay request
   again; if it already settled you get the cached result with
   `replayed: true` and nothing is charged twice. This only works when the
   quote carried an `Idempotency-Key`; without one the repeat gets `409
   PAYMENT_ALREADY_CONSUMED` (check `GET /payv/payment-requests/:id` for the
   `tx_hash`, the data can't be fetched again). If you lost the quote and
   must re-quote the same purchase, reuse its `Idempotency-Key`. A
   **different** purchase always gets a new key.

## Strict payer mode and wallet linking

Turned on by `payer_must_be_user: true` in the app's verification policy.
Quotes then say `payer_requirement: "linked_wallet"`, `payer_address` is
required, and INFRA checks the wallet **before** pricing:

1. Quote with `payer_address`. Linked → normal 402. Not linked → `409
   PAYER_NOT_LINKED` with a `payment_request_id` and no price: don't ask the
   person to sign anything yet.
2. `POST /payv/wallet-links` `{ payment_request_id, address }` → `{ challenge_id, message, chain_id, expires_at }`.
   You never send a user id; INFRA takes the person from the payment request.
3. The wallet signs `message` with `personal_sign` (plain text, not a payment).
4. `POST /payv/wallet-links/:challenge_id/signature` `{ payment_request_id, signature }` → `awaiting_user`.
   The answer has `approval_url`: open it in a new tab (`window.open` from the person's click; if blocked,
   show an "Approve in INFRA" link). It's INFRA Accounts' one-tap Approve/Deny page, which closes itself
   afterwards. Never skip it: the wallet signature only proves control of the wallet, the approval proves the
   INFRA account holder agrees. Only open URLs that start with `https://accounts.infraidentity.com/approve/`.
5. Poll `GET /payv/wallet-links/:challenge_id?payment_request_id=…` every few
   seconds until `linked` (or `denied` / `expired`; stop and explain).
6. New quote (new `Idempotency-Key`, same `payer_address`), sign, pay.

A wallet belongs to one INFRA account. All wallet-link calls use Basic auth
from your server.

## Errors to handle by code

| Code | Status | What to do |
|---|---|---|
| `PAYMENT_REQUIRED` | 402 | The normal quote. Sign and pay. |
| `CONSENT_REQUIRED` | 403 | No Connect approval for these scopes. Ask for a Connect code. |
| `VERIFICATION_REQUIRED` | 403 | Not verified yet; nothing is quoted. Send them to `kyc_url` (verifying is free). |
| `VERIFICATION_POLICY_NOT_SATISFIED` | 403 | Doesn't meet your policy; see `policy_failures`. No payment requested. |
| `PAYV_NOT_ENABLED_FOR_APP` | 400 | App is on a plan. Switch the billing model in the portal. |
| `INVALID_SCOPES` / `INVALID_USER_ID` / `INVALID_PAYER_ADDRESS` | 400 | Bug in the request. `infra_user_id` must be the id Connect gave your app. |
| `PAYMENT_REQUEST_EXPIRED` | 410 | Quote older than 10 minutes. Get a new quote (and signature). |
| `PAYMENT_ALREADY_CONSUMED` | 409 | That quote was used. New purchase → new quote. |
| `WRONG_CHAIN` / `WRONG_ASSET` / `WRONG_RECIPIENT` / `INSUFFICIENT_AMOUNT` | 402 | The signature doesn't match the quote. Fix the signing code; get a new quote. |
| `PAYMENT_VERIFICATION_FAILED` | 402 | The facilitator refused it (often: no USDC on that network). Nothing charged. |
| `PAYER_ADDRESS_REQUIRED` | 400 | Strict mode: send `payer_address`. |
| `PAYER_NOT_LINKED` | 409 / 402 | Strict mode: link the wallet (above), then re-quote. Nothing charged. |
| `PAYER_MISMATCH` | 402 | Signed by a different wallet than the quote's `payer_address`. Nothing charged. |
| `ENVIRONMENT_MISMATCH` | 403 | Test credentials with a real person, or live with a sandbox user. |
| `PAYV_LIVE_DISABLED` | 403 | Live payments aren't open yet. Build and test with test credentials. |
| `PAYV_DISABLED` | 503 | PayV is off on the platform. |

Consent is checked again on the paid call: if the person revoked in between,
it's refused before anything is charged.

## Testing

Test credentials + a test user (developer portal → app → Test), verified
with test ID number `22222222222`. Payments settle on the test networks. Test USDC for Base Sepolia or Solana Devnet:
https://faucet.circle.com. Test mUSDG on Robinhood Chain Testnet: anyone can mint it with
`mint(to, amount)` on `0x8be9442b64c227a3b24e10a28e9a196bac9cd718` (6 decimals), from a wallet with
a little testnet ETH (https://faucet.testnet.chain.robinhood.com). The paying wallet needs no gas.
Steps and code: https://docs.infraidentity.com/payv#test-tokens.
Unit-test against a stubbed INFRA (`infra:testing`): quote → pay → data,
expired quote, `PAYER_MISMATCH`, a timeout on the pay call followed by a
replay, and strict-mode linking.

## Never

- Call PayV, or keep the client secret or a sponsor private key, in browser
  or mobile code.
- Hard-code the fee, asset, recipient or network; sign anything other than
  the quote.
- Treat payment as consent, or skip Connect.
- Ask the person to sign before a 402 quote exists for their wallet.
- Reuse an `Idempotency-Key` for a different purchase, or a Connect code.
- Log signatures, private keys, codes or the person's details.

## Done when

- [ ] Connect first; quote and pay on the server with Basic auth.
- [ ] Price shown from the quote; nothing hard-coded.
- [ ] Signature matches `accepts[0]`, with the domain from `accepts[0].extra`.
- [ ] One `Idempotency-Key` per purchase, sent with the quote; pay-call retries are safe.
- [ ] Strict mode (if used) links the wallet before pricing.
- [ ] Every error above handled with a plain message.
- [ ] Tested on a test network (Base Sepolia, Robinhood Chain Testnet or Solana Devnet) with test credentials.
