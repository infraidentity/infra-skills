# INFRA integration rules

This project uses INFRA (infraidentity.com) for identity. Follow these rules
when writing code that talks to INFRA. Full docs:
https://docs.infraidentity.com/llms-full.txt

## Sign in with INFRA

- OAuth 2.0 authorization code + PKCE (`S256`). Authorize:
  `https://oauth.infraidentity.com/oauth2/auth`. Token:
  `https://oauth.infraidentity.com/oauth2/token`. API:
  `https://api.infraidentity.com/api/v1`.
- Token endpoint client auth is **HTTP Basic** (`client_id:client_secret`).
  A secret in the form body is refused.
- Always send and check `state`. Exchange the code on the server only.
- `GET /users/me` gives `{ userId, scope }`. That id is this app's own id for
  the person (other apps get a different one). Key accounts on it; never on
  email, and never merge existing accounts by email.
- Ask for the fewest scopes: `profile:read`, `kyc:read`, `claims:read`,
  `documents:metadata`, `wallets:read`, `phone:read`.
- Add `offline_access` to get a refresh token (30 days, rotates; store the
  new one each time). If refresh fails, or there is none, sign the person
  in again. `openid` adds an `id_token`.

## Webhooks and deletion

- Verify `X-Webhook-Signature` (webhooks) and `X-Deletion-Signature`
  (deletion callbacks): lowercase hex HMAC-SHA256 of the **raw body bytes**
  with the webhook secret, constant-time compare, before parsing.
- Process each `event_id` / `deletion_request_id` once. Reply 2xx within 10 s.
- `consent_revoked`: stop using the person's data and end their sessions.
- Deletion callback: delete the data, then answer
  `{"acknowledged": true}`. Unknown user → still acknowledge (INFRA doesn't
  retry 4xx).

## INFRA Connect and PayV

- Redeem Connect codes on the server. Verify `signed_result` (ES256, `typ`
  `infra-connect+jwt`, issuer `https://api.infraidentity.com`, audience = the
  client id) against `https://api.infraidentity.com/.well-known/jwks.json`,
  and use the signed copy of the data.
- On a Pay-As-You-Verify app, Connect returns no data: it comes from the
  paid PayV call.
- PayV uses x402 version 2: sign exactly what INFRA's 402 quote says
  (`accepts[0]`: amount, asset, network `eip155:…` or `solana:…`, `payTo`, and the token
  domain in `extra`); never hard-code the fee. Send the version 2 payment
  (echoing `resource` and `extensions`) base64 in `PAYMENT-SIGNATURE`. Send one
  `Idempotency-Key` per purchase **with the quote**; retrying the pay call
  then replays safely.
- PayV defaults to **USDC and USDT** on both Base and Solana (plus USDG on
  Robinhood Chain) and supports converting any CoinGecko-verified Base ERC-20
  (`/payv/base/convert-quote`, 0x Swap API v2) or Solana SPL token
  (`/payv/solana/convert-quote` + `/payv/solana/swap-tx`, Jupiter ExactOut)
  into exact USDC before x402 settlement. For Base ERC-20 swaps (including Base
  USDT), **approve ONLY `approval_tx` / `issues.allowance.spender` (0x
  AllowanceHolder), never `transaction.to` (Settler)**. Full catalog:
  https://docs.infraidentity.com/supported-tokens/.

## Agentic Verification API (AI agents & marketplaces)

- Authenticate every `/api/v1/agents/*` call (except public `GET /agents/info`)
  with a scoped **Agent API key** (`Authorization: Bearer infra_agt_…` or
  `X-Agent-Api-Key: infra_agt_…`) created in the Developer Portal under **AI
  Agents** (`https://developers.infraidentity.com/agents`). Ask only for the
  scopes needed (`agent:verify`, `agent:claims:kyc`, `agent:claims:age`,
  `agent:claims:aml`, `agent:claims:residency`, `agent:claims:contact`,
  `agent:credential:verify`).
- `POST /api/v1/agents/verify` uses x402 v2: **$0.25** for base identity/claims/predicate checks, **$0.25 standalone** for AML/watchlist (`watchlist_clear`, requiring only `agent:claims:aml`), or **$0.50** when combined (always sign the exact `amount` in `402` `accepts[]` / `fee_breakdown`; same quote → optional USDT/Base/Solana conversion via `/agents/convert/quote` → `PAYMENT-SIGNATURE` flow, with `Idempotency-Key`). It returns strictly booleans, `kyc_level`, boolean location predicates (`country_in`, `country_not_in`, `state_in`, `postal_prefix_in`), and a 5-minute ES256 `attestation_jwt` — zero PII.
- Privacy is opt-in per wallet in INFRA Accounts; unlinked and opted-out
  wallets return identical `verified_human: false` responses (anti-enumeration).
- Verify `attestation_jwt` (`typ` `infra-agent-attestation+jwt`, `alg` `ES256`,
  `iss` `https://api.infraidentity.com`) offline against
  `https://api.infraidentity.com/.well-known/jwks.json`, or call
  `POST /api/v1/agents/verify-credential`. Full guide:
  https://docs.infraidentity.com/agents/.
- For MCP clients or OKX.AI A2MCP integrations, use INFRA's official MCP server
  (`@infraidentity/mcp` on `stdio` or hosted `https://mcp.infraidentity.com/mcp`
  with Streamable-HTTP + x402 v2 / `PAYMENT-SIG` pass-through). Stateless x402
  retries may omit `payment_request_id` when `PAYMENT-SIGNATURE` or
  `PAYMENT-SIG` is sent.

## Claims and gating

- Verify the claims `credential` (SD-JWT, `typ` `dc+sd-jwt`): ES256 via the
  JWKS by `kid`, `iss`, `aud` = your client id, `environment` = your mode,
  and every disclosure's SHA-256 digest in `_sd`.
- Proofs (beta): when you only need a yes/no answer (age_over_18,
  age_over_21, kyc_verified, unique_human, phone_verified, address_verified,
  watchlist_clear, resident_country, resident_state, postal_region), use
  `/zk/challenges` → `/zk/proofs` → `/zk/verify` on the backend. Each fact
  needs its own permission `proof:<fact>` (not `claims:read`). Check with HTTP Basic and **your own**
  challenge; a proof (~350 KB) is bound to your client id and that challenge.
- Gate on the highest **verified** KYC record; a missing claim means "not
  verified", never "false". Enforce on the server, explain in the UI, and
  update on `kyc_*`, `claim_*`, `consent_revoked` and `user_deleted`.

## Testing

- Test credentials only see sandbox users (else `403
  ENVIRONMENT_MISMATCH`). Test ID number `22222222222` verifies; PayV test
  payments use Base Sepolia. Unit tests use a fake INFRA, never the real API.

## Never

- Client secrets, webhook secrets, or Agent API keys (`infra_agt_…`) in
  browser/mobile code, public env vars (`NEXT_PUBLIC_`, `VITE_`, …) or the repo.
- Approve `transaction.to` (0x Settler) for Base ERC-20 swaps — approve only
  `issues.allowance.spender` (AllowanceHolder).
- Log tokens, codes, secrets or people's details.
- Act on a webhook before its signature checks out.
