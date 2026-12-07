# USDC escrow on Stellar

Status: draft for discussion. Comments and pull requests welcome.

Kodi takes rent deposits over Bitcoin Lightning today. This document describes a second payment rail: USDC on Stellar, held by a Soroban smart contract instead of by Kodi. The Lightning rail stays. Tenants and family members pick whichever they can pay with.

## Why a second rail

Most tenants in Lagos think about rent in naira and save in dollars when they can. USDC gives them a stable dollar balance, and Stellar has working naira on- and off-ramps through anchors. It also fixes the biggest weakness in the current design: with Lightning, Kodi holds the escrow in its own wallet, so people have to trust us not to lose or take it. With a contract, the rules for moving money are public code, and nobody at Kodi can move a deposit outside those rules.

Rent Vault benefits the most. Savings held in USDC don't lose value against the naira while a tenant saves for a year.

## What the contract guarantees

These are the properties we want anyone to be able to check by reading the contract:

1. Money paid into a deposit can only leave to the tenant, the landlord, the agent or the Kodi fee address, in the amounts fixed when the deposit was opened.
2. Kodi's operator key can open deposits and pause new ones. It cannot move money.
3. The landlord is paid only when the tenant confirms the keys, or when the arbiter decides a dispute in the landlord's favour.
4. A refund the landlord doesn't object to within 48 hours can be completed by anyone. It doesn't depend on Kodi's servers being up.
5. One home has at most one open deposit at a time.
6. Pausing stops new deposits only. Refunds, releases and dispute decisions keep working while paused.

## Contracts

Two contracts, written in Rust with `soroban-sdk`. Access control, pausing and upgrades use the OpenZeppelin Stellar Contracts library rather than our own code.

### `kodi-escrow`

One contract instance holds every deposit. Each deposit is a record in persistent storage:

```
Deposit {
  id: u64,
  unit: BytesN<32>,          // hash of the Kodi unit code
  tenant: Address,
  landlord: Address,
  agent: Option<Address>,
  rent: i128,                // USDC, 7 decimals
  agent_fee: i128,
  kodi_fee: i128,
  move_in: u64,              // ledger timestamp
  refund_asked_at: Option<u64>,
  status: Held | RefundAsked | Disputed | Released | Refunded,
}
```

Plus `ActiveDeposit(unit) -> id` for the one-deposit-per-home rule.

Functions:

| Function | Who signs | What happens |
|---|---|---|
| `open(terms)` | Kodi registrar and tenant | Checks no deposit is active for the unit, pulls `rent + agent_fee + kodi_fee` USDC from the tenant, stores the deposit. |
| `confirm_keys(id)` | tenant | Pays rent to the landlord, the agent fee to the agent, the Kodi fee to the fee address. Frees the unit. |
| `ask_refund(id)` | tenant | Allowed after `move_in`. Starts the 48-hour window. |
| `object(id)` | landlord | Allowed inside the 48-hour window. Moves the deposit to `Disputed`. |
| `finish_refund(id)` | anyone | After 48 hours with no objection, returns everything to the tenant. |
| `decide(id, outcome)` | arbiter | Only on `Disputed`. Outcome is release (as `confirm_keys`) or refund. |
| `pause` / `unpause` | operator | Blocks `open` only. |

Why `open` needs two signatures: the contract can't know whether a landlord passed Kodi's ID check or what the agreed rent is. The registrar's signature says "these terms come from a verified Kodi listing". The tenant's signature authorises the USDC transfer. Both are collected in the same transaction, so neither side can change the terms after the other signed.

The Kodi fee is paid only on release. A refunded tenant gets everything back, fee included.

### `kodi-vault`

One instance per Rent Vault, created by a small factory so each vault's balance is visible on its own.

| Function | Who signs | What happens |
|---|---|---|
| `contribute(from, amount)` | contributor | Anyone can top up, the tenant or family abroad. |
| `release()` | anyone | After the due date, pays the whole balance to the landlord. |
| `return_to_tenant()` | arbiter | For a tenancy that ended early. Only the arbiter can call it, and only to the tenant's address. |

`release` being callable by anyone matters: if Kodi disappears, the landlord still gets paid on the due date.

## Keys and who holds them

| Role | Holds | Can do | Plan for production |
|---|---|---|---|
| Registrar | Kodi backend | Co-sign `open` | Hot key on the server, rotated quarterly. Worst case if stolen: someone opens deposits with bad terms that a tenant still has to sign. |
| Operator | Kodi team | Pause new deposits | 2-of-3 Stellar multisig account. |
| Arbiter | Dispute panel | Decide disputes, return vault savings | 2-of-3 multisig: Kodi plus two outside people (for example a tenants' association and a lawyer). Stellar account thresholds are enforced by `require_auth`, so no extra contract code is needed. |
| Upgrade admin | Maintainers | Replace the contract code | Multisig plus a 7-day delay, announced publicly. See open questions. |

## Paying fees

Soroban transactions need XLM for fees, and a tenant with only USDC shouldn't have to buy XLM first. Kodi sponsors fees with fee-bump transactions through a relayer (OpenZeppelin Relayer supports this, including USDC as the fee token). The relayer pays the network fee, and the tenant signs only the payment itself.

USDC on a classic Stellar account needs a trustline. The wallet flow checks for it and adds it before the first payment.

## Wallets

- Months 3 to 5: Stellar Wallets Kit, which covers Freighter, LOBSTR, xBull and others with one integration.
- After mainnet: passkey smart wallets (Passkey Kit), so a tenant can pay with Face ID or a fingerprint and no seed phrase. Most of our users have never used a Stellar wallet, so this is the real path to wide use. It is not on the critical path to mainnet.

## Naira in and out

Rent is listed in naira. When a tenant opens a Stellar deposit, Kodi converts the naira amount to USDC at the current rate, shows both, and fixes the USDC amount in the deposit. The landlord receives USDC and can cash out through a naira anchor using the standard SEP-24 flow.

Candidate anchors to evaluate in month 6: Linkio, Paychant and Yellow Card. Before we rely on any of them, we check their live `stellar.toml`, SEP-24 support and licences, and test a full deposit and withdrawal on testnet.

## How the app fits around the contract

- The Postgres database keeps one row per deposit for both rails. A `rail` column says `lightning` or `stellar`, and Stellar rows also store the on-chain deposit id and transaction hashes.
- The one-deposit-per-home rule stays in Postgres as it is today, and covers both rails. A tenant reserves the home in the database first, then signs on chain. The contract's own lock is a second layer, not a replacement.
- For Stellar deposits the contract is the source of truth. An indexer reads contract events from Stellar RPC and updates Postgres. If they ever disagree, the contract wins and the indexer raises an alert.
- The public escrow ledger page shows both rails. For Stellar it links every movement to a block explorer, and the reserve check compares the contract's USDC balance with the sum of open deposits.

## Storage expiry

Soroban storage expires unless its lifetime is extended. Every contract call extends the deposit it touches, and a daily job extends any open deposit or vault that is getting close to expiry. Missing this would make a deposit temporarily unreadable until restored, so the job gets monitoring and an alert.

## Testing

- Rust unit tests for every function and every failure path, using `soroban-sdk` test utilities.
- Property tests for the money rules: for any sequence of calls, the contract's USDC balance equals the sum of open deposits and nothing leaves except through the allowed paths.
- A local network (`stellar container start`) in CI for end-to-end tests of the web app against real contracts.
- Testnet for the public beta. Stellar testnet is reset from time to time, so deployment is a script, and test data can be recreated with one command.

## Open questions

These need a decision before month 2 ends. Each should become a GitHub discussion.

1. Upgrades. Timelocked upgrades let us fix bugs but mean users trust the maintainers. Immutable contracts remove that trust but make every fix a migration. Current lean: upgradeable with a 7-day timelock until the first year on mainnet, then review.
2. Kodi's fee: the rate, and whether the landlord or the tenant pays it.
3. Who sits on the arbiter multisig, and how they are paid.
4. Caps for the mainnet pilot: per deposit and in total.
