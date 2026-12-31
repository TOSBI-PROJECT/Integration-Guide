# TOSBI PerpDEX Testnet Integration Guide

## 1. Introduction

Draft for Stellar Testnet.

Traders can buy capped protection against a price drop on a LONG position or a price rise on a SHORT position. The trader pays the premium and fee at purchase. The Protection Vault reserves the maximum payout and transfers any amount due in Testnet tUSDC at settlement.

Offer protection for open positions in the trading UI. Traders continue to trade on the PerpDEX. TOSBI reads the position, calculates the premium and settles the protection using oracle and position data. Protection does not prevent liquidation or guarantee recovery of trading losses.

PerpDEX partners can begin technical integration and compatibility testing on Stellar Testnet using the current TOSBI implementation. Use the TOSBI testnet PerpDEX (Section 7), or a local deployment of `mock-perpdex`, to test the protection flow, and verify the partner Position Interface in an isolated environment. See Sections 6 and 7 for the conditions for enabling purchases on partner positions outside controlled tests.

## 2. Integration Architecture

```mermaid
flowchart TB
  subgraph OFF["Off-chain"]
    UI["PerpDEX Trading UI"]
    A["Trader Wallet"]
    subgraph W["TOSBI Worker"]
      API["HTTP API"]
      P["Pricer"]
      K["Keeper"]
    end
    RPC["Stellar RPC"]
    UI <-->|"Review and sign transaction"| A
    UI <-->|"Quote, signed transaction and status"| API
    API <-->|"Request pricing / signed quote"| P
    API <-->|"Read, simulate and submit"| RPC
    K <-->|"Read and submit settlement"| RPC
  end
  subgraph ON["On-chain: Stellar Testnet"]
    D["PerpDEX Position Interface (Native or Adapter)"]
    V["Protection Vault"]
    O["Reflector Oracle"]
    T["tUSDC Token"]
    V -->|"get_position"| D
    V -->|"Read settlement prices"| O
    V -->|"Premium, fee and payout transfers"| T
  end
  RPC -->|"Read position"| D
  RPC -->|"Read / invoke"| V
```

**Worker API.** TOSBI runs the HTTP API, Pricer and Keeper within the off-chain Worker. The API supplies the Pricer with position and vault data read through Stellar RPC. The Pricer signs the protection terms. The trading UI checks the unsigned transaction and obtains trader authorization from the wallet before submitting the signed transaction through the API. Keep private signing keys out of API requests.

**Two Workers.** The Pricer API and Keeper run in `tosbi-api`. The demo Worker `tosbi-demo` serves the demo page, `POST /api/tx` and `POST /api/faucet`, and forwards every other API call to `tosbi-api`. The demo Worker holds no Pricer or Keeper key.

**Position Interface.** The PerpDEX is responsible for the on-chain position records and any adapter. The Protection Vault verifies that the PerpDEX contract is allowlisted at purchase. At settlement, it reads the position from the PerpDEX contract recorded in the protection to find out whether it was closed or liquidated. The vault verifies signed terms, controls reserves and transfers tUSDC for premiums, fees and payouts through the token contract.

**Settlement.** The Keeper reads protection records and, before expiry, position data through Stellar RPC to decide whether to submit a settlement transaction. The Protection Vault calculates the payout. Anyone can submit an eligible settlement transaction; the Keeper has no exclusive settlement authority.

Both teams must agree on the position source and verify that the Worker points to a contract on the vault's allowlist. The Worker uses one configured `PERPDEX_ID`. A position ID alone cannot select another venue.

## 3. Integration Requirements

Before connecting the trading UI, both teams must agree on an isolated Testnet environment and complete the checks below. These requirements apply to any compatible PerpDEX.

| Owner | Ready when |
| --- | --- |
| PerpDEX | Choose Native if the trading contract can expose the interface in Section 4 directly. Otherwise supply a partner-owned adapter that reads authoritative state, keeps a stable ID mapping and exposes terminal data. Include its mapping logic in review. |
| PerpDEX | Provide a technical contact, contract ID, asset mapping and reproducible LONG and SHORT fixtures. Confirm how to close and liquidate them in a test environment. |
| TOSBI | Confirm the Section 7 connection details, configure the Worker for that source, verify allowlisting in the isolated environment and check the asset, price feed, Pricer key and duration buckets. |
| Both teams | Identify who supplies protection capital. Check that the vault has room for the intended payout under its available balance, reservations, pending withdrawals and risk limits. Confirm who monitors Keeper failures. |
| Trading UI | Use a funded Stellar Testnet account with XLM for fees and reserves, a wallet that signs transaction XDR for that network, and a trustline to the confirmed tUSDC issuer. Connect the position owner's account. It needs enough tUSDC for premium and fee. |

To buy protection through the Worker, the position owner must be a Stellar account (G-address) that can authorize the purchase. This flow does not support contract-based accounts.

Fund a new Testnet account with XLM first. Create, sign and submit a trustline transaction for the agreed tUSDC asset. Once it succeeds, request tUSDC from the faucet if available and eligible. Check `wallet.balance` through `GET /api/state?addr=<G-account>` before requesting protection. See [Supporting API actions](#supporting-api-actions) in Section 5 for the trustline and faucet requests.

Test connectivity from the actual UI origin. The Worker returns JSON without explicit CORS headers. Use a same-origin route or a reviewed server relay if direct browser requests fail.

## 4. Position Interface

Both Native and Adapter integrations must expose the same read-only Soroban interface. The caller supplies `position_id`, and Soroban supplies `Env`.

```rust
fn get_position(env: Env, position_id: u64) -> Position;
```

Both the Worker and vault must be able to read without a trader signature. Use a stable `u64` ID unique within the contract. Send it over HTTP as a decimal string of 1 to 19 digits. Do not reuse an ID when a trader reopens a position.

| Position field | Soroban type | Meaning |
| --- | --- | --- |
| `owner` | Address | Trader account that authorizes the purchase |
| `asset` | Symbol | Exact enabled symbol, including case |
| `direction` | Direction (u32) | Long = 0, Short = 1 |
| `size` | i128 | Remaining open quantity in asset units |
| `entry_price` | i128 | Trade entry price |
| `mark_price` | i128 | Current positive mark while open |
| `status` | PositionStatus (u32) | Open = 0, Closed = 1, Liquidated = 2 |
| `open_ts` | u64 | Opening time |
| `close_price` | `Option<i128>` | Execution price at close or liquidation |
| `close_ts` | `Option<u64>` | Time of close or liquidation |

Use exact field names and numeric enum values. Times are Unix seconds. Scale quantities and tUSDC prices per asset unit by 10,000,000. For example, 1.25 XLM at 0.12 tUSDC gives `size = 12500000` and `mark_price = 1200000`. Use integer arithmetic.

- On open, set a positive size and both close fields to `None`. For an Open position, `mark_price` must reflect the current valid mark price.
- On partial reduction, keep Open and report the smaller positive remaining size. Preserve the original owner, asset, direction and opening time. A reduction does not end the protection (Section 5).
- On close or liquidation, write the terminal status and both `Some` values atomically. Keep the record readable through settlement.
- Fail for unknown IDs. A failed read gives `PositionUnavailable` at purchase and `NotClosed` in `settle_early`. After expiry, `settle` then uses the expiry price.

At purchase, the vault checks that the position is Open, that the owner, asset and direction match the quote, that `size >= qty` and that ledger time is at least `open_ts + min_position_age`. The absolute difference between the current mark and `p_start`, multiplied by 10,000, must not exceed `p_start * mark_tol_bps`. Here `p_start` is the partner mark at quote time. The vault does not independently validate the starting mark against Reflector.

## 5. Protection Integration

Use JSON objects for POST requests. Preserve decimal strings for large integers and lowercase hex for bytes. Apply the Section 4 scale to raw token amounts, quantities and prices. Keep IDs and Unix times unscaled. The API schemas below apply to the reviewed revision. Responses may contain additional fields. The supporting actions at the end of this section are optional for Testnet setup and manual settlement.

### Select an open position

Call `GET /api/state?addr=<G-account>`. Match `network`, `vault`, `perpdex` and `asset` (code, issuer, contract) to the agreed environment. If `paused` is true, disable purchases. Check `config.params`, pool `state`, `exposure` and `wallet` (balance, reserved). Stop on a mismatch.

**State response**

| Field | JSON type | Use |
| --- | --- | --- |
| `vault`, `perpdex`, `network` | string | Contract IDs and network passphrase |
| `asset` | object | `code`, `issuer`, `contract` (strings) |
| `paused` | boolean | Purchase pause status |
| `nextId` | decimal string | Next ID; not a purchase receipt |
| `state` | object | `capital`, `reserved`, `locked` (raw amount strings); `unlock_at` (Unix seconds string) |
| `wallet` | object or null | `balance` (raw amount string or null), `reserved` (raw amount string); null when `addr` is omitted |
| `exposure` | object | XLM, BTC and ETH keys, each containing `long` and `short` raw amount strings |
| `config` | object | `admin`, `owner`, `operator`, `token`, `treasury`, `oracle` (address strings), `pricer` (32-byte public key in hex), `params` (object) |

For the partner-facing parameters in Section 7, `a_min`, `a_max` and `wallet_cap_max` are raw amount strings; `min_position_age`, `activation_delay` and `stale_max` are seconds strings. Fields ending in `_bps` are numbers. A null wallet balance may indicate a missing trustline or an unavailable balance read.

Call `GET /api/position?id=<decimal>`. Check the fields against Section 4 and verify that the owner matches the connected account. Use the partner's trading actions to manage positions. The demo Worker's `/api/tx` actions `open` and `close` call `open_position` and `close_position` of the TOSBI testnet PerpDEX, so partners use their own trading actions.

The position response uses the field names and meanings in Section 4: `owner` and `asset` are strings; `direction` and `status` are numeric enums; `size`, `entry_price`, `mark_price` and `open_ts` are decimal strings; `close_price` and `close_ts` are decimal strings or null. An unknown ID returns HTTP 200 with a `rejected` object named `NotFound`.

### Request and display a quote

Send `POST /api/quote`. This example assumes a matching open position and a supported 24-hour duration.

```json
{
  "positionId": "1",
  "amount": "500",
  "duration": 86400,
  "rangeBps": 2500
}
```

- `amount` is tUSDC notional in human units. Use 1-9 whole digits and optionally 1-7 fractional digits. The amount must be greater than zero, no more than 50,000 and no greater than the remaining size multiplied by the mark price. Vault limits can be tighter. The Worker also refuses a quote when the reserved exposure on the asset would exceed half of the estimated market depth.
- `duration` is an integer in seconds. Select an asset bucket from `GET /api/vol-tables`. Check vault limits separately.
- `rangeBps` is an integer from 500 to 5000. At 2500 the example caps payout at 125 tUSDC.

All four request fields are required: `positionId` and `amount` are strings; `duration` and `rangeBps` are integers.

**Quote response**

| Field | JSON type | Use |
| --- | --- | --- |
| `quote` | object | Signed terms described below |
| `breakdown` | object | Pricing diagnostics; not the source of payable amounts |
| `signature` | string | 128 hexadecimal characters |
| `tx` | string | Unsigned base64 transaction XDR after successful preparation |
| `rejected` | object | Replaces `tx` when transaction simulation or authorization checks fail; `name` (string), `needs` (address string array) |

Input or upstream errors may instead return an `error` response without a quote. Check for rejection and the presence of `tx` before asking the wallet to sign.

**Signed terms (`quote`)**

| Fields | JSON type | Meaning |
| --- | --- | --- |
| `vault`, `perpdex`, `trader`, `asset` | string | Contract IDs, position owner and asset symbol |
| `position_id` | decimal string | PerpDEX position ID (`u64`) |
| `direction` | string | `long` or `short`, unlike the numeric position enum |
| `amount`, `qty` | decimal string | Protected notional and asset quantity |
| `p_start`, `p_end` | decimal string | Start and boundary prices |
| `max_payout`, `premium`, `fee` | decimal string | Raw token amounts; the trader pays premium plus fee |
| `duration`, `quoted_at`, `expires_at` | decimal string | Duration in seconds and Unix timestamps |
| `nonce` | decimal string | Single-use unsigned 64-bit value |
| `vol_bps` | number | Quoted volatility in basis points |

The diagnostic `breakdown` contains numeric `fair`, `premium`, `fee`, `mU`, `mC`, `sigma`, `utilization` and `concentration` fields (non-finite values serialize as null). Its monetary values are in USDC units rather than scaled integers. Display payable amounts from `quote`, not `breakdown`.

**Duration reference: `GET /api/vol-tables`**

No query parameters are required. The response is a JSON object keyed by asset symbol. Each asset has a `buckets` object keyed by duration in seconds (decimal strings). Each bucket contains numeric `down` and `up` volatility values. The response may include metadata. The route returns stored KV data, or the bundled tables if the KV key is absent. The Pricer validates its input tables separately and may fall back to the bundled tables. A listed duration does not guarantee an available quote.

Before requesting a signature, match `quote.vault`, `perpdex`, `position_id`, `trader`, `asset` and `direction` (`long` or `short`) against the agreed deployment, selected position and connected account. Check that the raw `amount` equals the requested human amount scaled by 10,000,000 and that `duration` equals the requested duration in seconds. Using integer arithmetic and the requested `rangeBps`, verify:

- `qty = floor(amount * 10000000 / p_start)`.
- LONG: `p_end = floor(p_start * (10000 - rangeBps) / 10000)`; SHORT: `p_end = floor(p_start * (10000 + rangeBps) / 10000)`.
- `max_payout = floor(amount * rangeBps / 10000)`.

These calculations use raw integers from the quote. Require a positive `p_start` and reject mismatches. Display `amount`, `qty`, `p_start`, `p_end`, `duration`, `premium`, `fee` and `max_payout` from the signed terms. Show a countdown to `expires_at`, 30 seconds after `quoted_at`. Discard expired offers and check expiry again before submission. Never modify the signed terms.

### Sign and submit

Decode the envelope for the agreed network. Check the owner as source, fee, authorization entries and single vault invocation `buy_protection(quote, sig)` against the displayed terms and signature. Reject unexpected operations or transfers. The Pricer signs the quote. The wallet signs the transaction. If the trader cancels, stop.

Before submission, save the transaction hash, network, vault, PerpDEX, position ID and trader. Use this information to reconcile an interrupted purchase. Submit the signed envelope via `POST /api/submit` with `{"xdr":"<signed base64 transaction>"}`. The Worker relays only one operation per transaction, to the configured vault, PerpDEX or tUSDC contract, or the tUSDC trustline. It rejects fee-bump transactions and XDR longer than 20,000 characters. The Worker polls up to 20 times for PENDING or DUPLICATE. The receipt has the following fields:

| Field | JSON type | Meaning |
| --- | --- | --- |
| `hash` | string | Transaction hash |
| `status` | string | RPC status |
| `ledger`, `createdAt` | number, optional | Ledger sequence and Unix close time |
| `result` | decoded value, optional | Decimal string for a successful purchase ID or settlement payout; may be absent for other actions |

`SUCCESS` confirms execution; `FAILED` reports ledger execution failure. `ERROR` and `TRY_AGAIN_LATER` may be returned by submission, and `NOT_FOUND` by polling. Treat uncertain outcomes as unconfirmed until reconciled.

For a purchase, require `SUCCESS` and confirm that the vault record matches the signed terms and trader. Store the returned `result` as the decimal u64 protection ID alongside network, vault, PerpDEX, position ID, trader and purchase hash. Never infer it from `nextId`. Handle failures as described below.

### Handle failures

HTTP success alone does not confirm a purchase. Handle validation and pricing errors, simulation rejections and execution receipts separately. HTTP errors can also occur during preparation or submission.

| Stage | Response | UI action |
| --- | --- | --- |
| Pricing and validation | HTTP 400 with `error` | Check inputs, account funding, open status, duration, notional and liquidity limits. Correct the request before retrying. |
| Pricing and validation | HTTP 503 with `error` | Position, vault, price or risk data may be unavailable, the volatility table may be older than 24 hours, or the liquidity or volatility check may not have run. Retry later. |
| Any POST request | HTTP 429 with `error` | The Worker allows 60 POST requests per minute per IP. Wait and retry. |
| Transaction simulation | HTTP 200 with `rejected.name` and `rejected.needs` | Do not sign. For AuthRequired check the source and additional signer addresses. Purchase simulation rejections omit the optional diagnostic `detail`. |
| Transaction simulation | PositionTooNew, MarkMoved, QuoteExpired | Wait for minimum age or refresh the mark and request fresh terms. |
| Transaction simulation | AlreadyCovered, NonceUsed | Reconcile the previous purchase first. One active protection per PerpDEX and position ID. |
| Transaction simulation | PositionUnavailable, PositionNotOpen or owner, asset, direction or size mismatch | Reload the position and check the mapping. |
| Transaction simulation | InsufficientCapital, WalletCapExceeded, UtilizationCap, ConcentrationCap, AmountOutOfRange | Explain which limit blocked the purchase. Correct the requested cover or wait for capacity as appropriate. |
| Transaction simulation | Paused, AssetDisabled, PerpdexNotAllowed | Disable purchase and confirm configuration with TOSBI. |
| Transaction execution | `status: SUCCESS` | Verify the returned purchase ID and vault record as described above. |
| Transaction execution | `status: FAILED` | Inspect the failed transaction through RPC. The receipt does not include a decoded contract error name. |
| Transaction execution | `status: ERROR`, `TRY_AGAIN_LATER`, `NOT_FOUND` or an uncertain outcome | Do not mark the purchase successful. Reconcile by transaction hash before retrying as described above. |
| Any stage | HTTP 500, unknown rejection or network error | Preserve diagnostics. Reconcile any submitted transaction before retrying. |

For example, an already closed position can produce HTTP 400 during pricing, `PositionNotOpen` during purchase simulation, or a failed execution receipt if the position changes after simulation. A failed position read during pricing can produce HTTP 503; the vault maps a failed position read during purchase to `PositionUnavailable`. Direct read endpoints can also return a `rejected` object. See the receipt and response schemas above; do not assume every error carries a contract error name.

### Track and settle

Read `GET /api/protection?id=<decimal>` with 1-19 digits. The vault returns a protection record or null. Treat a missing record as unconfirmed.

Save the position-to-protection mapping so it survives a page reload. Include the network, vault, PerpDEX and trader. Keep previous protection IDs if a trader buys protection again for the same position after settlement. On return, reload the stored protection IDs through `/api/protection` and verify the record identity and status before displaying cover or enabling another purchase. Reconcile pending purchase hashes through RPC if the ID was not recorded. The current Worker has no endpoint to list all protections by trader or position. A missing local mapping does not prove that the position is unprotected. Agree on a recovery process with TOSBI for missing history. Partners can choose their own storage. A new indexer is not required.

| Fields | JSON type | Meaning |
| --- | --- | --- |
| `id` | decimal string | Protection ID |
| `trader`, `perpdex`, `asset` | string | Owner, position source and asset |
| `position_id` | decimal string | PerpDEX position ID |
| `direction` | number | Long = 0, Short = 1 |
| `qty`, `p_start`, `p_end` | decimal string | Raw quantity and prices |
| `max_payout`, `premium`, `fee`, `payout` | decimal string | Raw token amounts |
| `t_mint`, `t_active`, `t_expire`, `window` | decimal string | Unix times and settlement window in seconds |
| `status` | number | Active = 0, Settled = 1 |
| `settle_price` | decimal string | Raw settlement price |

`settle_price` and `payout` are zero before settlement. A successful purchase creates a protection with Active (0) status. Display `max_payout` and `t_expire`. The activation timestamp is `t_active = t_mint + activation_delay`; expiry is `t_expire = t_mint + duration`. Active includes the activation delay and can persist after expiry while settlement is pending.

The Keeper runs every minute to check for eligible protections. A funded caller can also prepare and submit a manual settlement using the supporting API actions below. On successful settlement, `result` is the raw payout, not a new protection ID.

- **Close before expiry.** A protection follows the close path when its PerpDEX is still allowlisted, the position is Closed or Liquidated with the same owner, asset and direction, and `t_mint <= close_ts <= now` and `close_ts < t_expire`. The vault uses the oracle average over the protection's window ending at `close_ts`, even when the call arrives after expiry. If `close_ts < t_active`, the protection ends with zero payout. The vault does not use `close_price`.
- **Early settlement.** `settle_early` settles a protection on the close path before expiry. It returns NotClosed for an open or unreadable position and Paused while the vault is paused. The Keeper calls it for positions that are Closed or Liquidated.
- **Expiry.** At or after expiry, `settle` uses the close path above if it applies. Otherwise it uses the oracle average over the window ending at `t_expire`. A failed position read does not block expiry settlement.
- **Partial reduction.** Reducing a position, even below `qty`, does not end or shrink the protection. The full `qty` stays covered until the position is closed or the protection expires.
- **Missing oracle data.** With no valid average, retry on OracleStale. From `end + stale_max`, where `end` is the close time or expiry, the vault uses the nearest oracle record around `end` and marks the settlement degraded. From 24 hours after `end` it can use the latest price if no record remains.
- **Failed payout transfer.** If the token refuses the transfer, the protection is still Settled and the vault records the amount as owed (`PayoutOwed` event). The trader collects it with `claim(trader)`; `owed(trader)` reads the balance. The Worker has no API action for `claim`.

When the protection status is Settled (1), display `settle_price` and `payout`. The adverse gap is start minus settlement for LONG and settlement minus start for SHORT. A nonpositive gap pays zero. Otherwise payout in raw units is `min(max_payout, floor(qty * gap / 10000000))`. The vault clears the full reservation, deducts only the payout from capital and transfers positive payouts to the trader. A repeat call fails with AlreadySettled.

`GET /api/settled-events` requires no query parameters and returns an array of objects: `protection_id` (decimal string), `early` and `degraded` (booleans), `txHash` (string). Match rows by `protection_id`. Link the settlement transaction and retain the evidence locally. The list comes from the settlement log stored by the Worker.

### Supporting API actions

These actions are not required in every trading UI. Use them for Testnet preparation or manual settlement when needed.

| Request | Purpose |
| --- | --- |
| `POST /api/tx` (demo Worker) with `action: "trust"`, `source: "<G-account>"` | Prepare a tUSDC trustline transaction |
| `POST /api/tx` with `action: "settle"` or `"settle_early"`, `source: "<G-account>"`, `id: "<decimal>"` | Prepare an unsigned settlement transaction; use `settle_early` for an eligible early settlement |
| `POST /api/faucet` (demo Worker) with `addr: "<G-account>"` | Request 5,000 tUSDC; requires an existing trustline and a balance below 5,000 tUSDC; once per address per 24 hours |

`/api/tx` returns `tx` (unsigned base64 XDR) or `rejected`; sign and submit the transaction using the same flow above. The faucet returns a payment receipt; confirm `status` before assuming the balance has changed. The recipient does not sign the faucet payment. Confirm availability of the faucet in the agreed Testnet environment.

## 6. Integration Testing

The table lists the expected results for the current implementation. It does not record completed tests. Use a controlled environment with isolated fixtures and a mock oracle to test specific prices, timestamps, missing records and outliers. On Public Testnet, use the agreed deployment, isolated test accounts and positions, and actual oracle data to verify the integration, wallet signing, settlement and payout. Do not require partners to induce market price movements or oracle failures on Public Testnet. Run controlled cases first. Partners with a suitable test environment do not need to deploy a separate mock oracle.

| Case | Expected result | Test environment |
| --- | --- | --- |
| Read known and unknown IDs | Compare every Section 4 field with the source trade. Check updated marks, reduced size and atomic close and liquidation records. An unknown ID fails. | Both |
| Buy separately for LONG and SHORT | Use eligible positions and available capacity. Verify lower LONG and higher SHORT boundaries, request-to-quote checks, signed terms, premium plus fee debit, Minted event, Active record and reservation increase by the cap. Reload the UI and recover the same protection ID and status. | Both; wallet signing on Public Testnet |
| Settle each direction | Test a price decrease for LONG and a price increase for SHORT. Check Section 5 arithmetic against the settlement price, trader credit and reserve release. Repeat with favorable, flat and beyond-cap prices for zero, zero and capped payouts. | Both; controlled prices in fixtures only |
| Invalid input or state | A non-digit `positionId` on `/api/quote`, excess precision and excess notional give 400. A position below the minimum age fails simulation with PositionTooNew. A changed owner or insufficient size after quoting must prevent purchase. Reject mismatched quote terms before signing and reconcile an interrupted submission before retrying. | Both; controlled fixtures for changes between quote and purchase |
| Authorization and limits | Reject unsigned purchases, expired quotes, duplicate cover and excess wallet or pool exposure. Verify no new record or tUSDC debit. | Both, with isolated accounts and capacity |
| Timing and recovery | Expect NotExpired before expiry and NotClosed for early settlement of an unchanged open position. Test stale retries and degraded fallback. A second settlement cannot pay twice. | Both; stale and degraded scenarios in controlled fixtures |
| Close or liquidate | Close before `t_active`: Settled (1) with zero payout. Close at or after `t_active` and before expiry: settlement at the oracle average ending at `close_ts`, whether processed before or after expiry. Verify that `close_price` has no effect, and check the Keeper transaction and `early` flag. | Both; controlled prices and exact timing in fixtures |
| Reduce after activation | `settle_early` returns NotClosed while the position is Open, including when `size < qty`. The protection settles at expiry on the full `qty`. | Both |

### Integration acceptance

**Phase 1: Technical integration and preliminary E2E testing.** Connect the Position Interface, Worker API, trading UI and wallet. Verify the intended Testnet environment before running transactions. Run preliminary end-to-end tests with isolated test accounts and positions using the current implementation. This phase does not require completion of the entire SOW3 scope.

**Phase 2: Final acceptance.** TOSBI must verify the settlement safeguards below, including the partial reduction behavior in Section 5, passing regression and full CI evidence, and the deployed WASM hash matching the tested build. The test matrix above describes baseline behavior. Before final E2E, both teams must update the affected expected results to match the reviewed settlement rules in the tested revision and rerun the relevant cases, including the new safeguards. Test results from the baseline do not establish that the updated implementation passes. Run final partner E2E tests against the verified deployment. Keep purchases on partner positions outside controlled tests disabled until these acceptance checks pass.

Required settlement safeguards and their state in the source at commit `89a1d5d`:

| Safeguard | State |
| --- | --- |
| A pre-expiry close follows the close path even if processed after expiry; a failed position read leaves expiry settlement available | Implemented |
| Close pricing uses an average ending at the close time; the close must fall within the protection's life with unchanged owner, asset and direction and an allowlisted source | Implemented; the vault ignores `close_price`. After `stale_max` without a valid average it falls back to a single oracle record, marked degraded |
| The starting mark falls within `mark_tol_bps` of a timestamp-validated Reflector record | **Not implemented.** The vault compares the quoted start price only with the PerpDEX mark |

Measure settlement time from expiry, with a target of five minutes. Oracle delays and the Keeper processing limits in Section 7 can extend the wait. For each run, record the network, contract IDs, build, ledger, position and protection IDs, transaction hashes, events and before/after balances. Accept a scenario only when ledger evidence matches the expected state and amount.

## 7. Testnet Configuration & References

Reference values of the testnet deployment on 31 December 2026. Confirm the intended environment before signing. The vault runs wasm `12dc8bbb30fe9d5ebc349cd35ba9ac1b95cc805f09dc97af6891545b0ad9b4ec`.

| Setting | Reference value |
| --- | --- |
| Demo and Worker base | [https://tosbi-demo.tosbi-protection.workers.dev](https://tosbi-demo.tosbi-protection.workers.dev) |
| Pricer API | `https://tosbi-api.tosbi-protection.workers.dev` |
| RPC | `https://soroban-testnet.stellar.org` |
| Network passphrase | `Test SDF Network ; September 2015` |
| Vault | `CALMXPG35NPERCSU3CAXJXKFC7MRRIRE6DJTKNJFC4ULS3S2QYKCDWGE` |
| PerpDEX ([source](https://github.com/TOSBI-PROJECT/PerpDEX)) | `CDURJB5PFFLXFB6ZKEMJHV2RQLZIKB2LGBGO645QDREJBB63UKQL7HSC` |
| Reflector Oracle | `CCYOZJCOPG34LLQQ7N24YXBM7LL62R7ONMZ3G6WZAAYPB5OYKOMJRN63` |
| Test token | `tUSDC:GDOVFRRYEBASHQ5CU6WL37NJXV7TE2LREGQLN7RMEIIA2R3K7DUAZJNB` |
| Token contract | `CAQ22CN647LQH7HV334WLJBCEJO43C5UJJ3ZBK3UY5WC3EJ3K33Y5F7W` |

`/api/vol-tables` returns duration buckets per asset. The reference durations are 900, 3600, 14400, 43200, 86400, 259200 and 604800 seconds. Confirm vault asset eligibility separately.

| Demo parameter observed on 31 December 2026 | Value |
| --- | --- |
| Quote amount `a_min` / `a_max` | 20 / 50,000 tUSDC |
| `wallet_cap_bps` / `wallet_cap_max` | 200 bps / 25,000 tUSDC |
| `util_cap_bps`, `side_cap_bps`, `asset_cap_bps` | 10,000 bps each |
| `min_position_age` / `activation_delay` | 60 / 300 seconds |
| `mark_tol_bps` | 50 bps |
| `stale_max` | 7200 seconds |

Read the current `config.params` and `/api/vol-tables` before testing. The settlement window spans 300-1800 seconds in the reference source.

Each scheduled Keeper run registers up to 10 new protections, makes up to 5 settlement attempts with at most 3 successes, and checks up to 5 open protections for a closed position. Settlement may take longer when many protections become eligible at the same time.

Before preliminary E2E transactions, obtain the partner Worker URL and Position Interface contract ID. Compare Section 5 state with direct vault reads, verify the deployed WASM hash against the reviewed baseline build and confirm Keeper activity for settlement tests. Before final acceptance E2E, verify that the deployed WASM matches the tested build with the required settlement safeguards. Follow the enablement conditions in Section 6.

Source references at the reviewed revision (repository access may be required) include the [Position Interface](https://github.com/TOSBI-PROJECT/tosbi/blob/89a1d5d/contracts/protection/src/position.rs), [mock contract](https://github.com/TOSBI-PROJECT/tosbi/blob/89a1d5d/contracts/mock-perpdex/src/lib.rs), [vault](https://github.com/TOSBI-PROJECT/tosbi/blob/89a1d5d/contracts/protection/src/lib.rs), [Worker routes](https://github.com/TOSBI-PROJECT/tosbi/blob/89a1d5d/pricer/src/worker.ts) and [E2E scenarios](https://github.com/TOSBI-PROJECT/tosbi/blob/89a1d5d/pricer/scripts/e2e.ts).
