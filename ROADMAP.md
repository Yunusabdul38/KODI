# Roadmap

Kodi is moving from a prototype to a product, and from a two-person project to an open-source one. This page says what we plan to build over the next nine months, in what order, and how to help.

The big piece of work is a second payment rail: USDC on Stellar, held by a Soroban smart contract. The design is in [docs/stellar-escrow.md](docs/stellar-escrow.md). Lightning keeps working throughout.

## Where we are today

- Live on the Bitcoin test network (Mutinynet, free test coins): https://kodi-six.vercel.app
- Code: https://github.com/Yunusabdul38/KODI
- Public escrow ledger: https://kodi-six.vercel.app/ledger

What works now:

- Landlords register with an ID and phone number, and Kodi's arbiter verifies them before their homes are listed.
- Every home has a public code and a live status (available, deposit held, let), so a tenant can check a home before paying anyone.
- Tenants pay the rent and agent fee into escrow over Lightning. The home locks the moment they pay, and the database refuses a second deposit for the same home.
- The landlord marks the keys handed over, the tenant confirms, and the landlord and agent are each paid their share automatically, with a Lightning proof for every payment.
- No keys by move-in day: the tenant asks for a refund, the landlord has 48 hours to object, and an objection goes to the arbiter.
- Rent Vault: a tenant saves for next year's rent weekly or monthly, family abroad can top up from a link, and Kodi pays the landlord on the due date. One vault per home, confirmed by the landlord, with a PIN on the tenant's private page.
- The escrow ledger is public and checked against the wallet every day.
- Runs on Vercel with a Neon Postgres database and its own Alby Hub node. 56 ledger checks and 62 browser checks run on every change, and `npm run wallet` sets up a local test wallet.

What isn't done:

- The Lightning escrow is held by Kodi. Making custody trustless is the main goal of this roadmap.
- Kodi hasn't taken real money yet. Lightning stays on the test network until the licensing question in month 7 is answered.
- Landlords are checked by ID and phone, not against land-registry records.
- No naira bank payouts, no photo uploads for listings, and no evidence uploads in disputes.
- Emails are only sent when an email provider is configured.

## The plan

Dates assume we start in January 2027. If a month slips, the later months move with it. We won't skip the audit or the testnet beta to hold a date.

| When | Milestone |
|---|---|
| End of February | Escrow contract working on a local network, with tests |
| End of April | Full deposit, refund, dispute and Rent Vault flows on Stellar testnet |
| May | Public testnet beta |
| End of June | Contract code frozen, audit booked |
| July to August | Audit, fixes, mainnet rehearsal |
| September | Stellar mainnet, small capped pilot |

### Month 1, January: groundwork

Get the repository ready for people who aren't us, and agree the design before writing contract code.

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and `SECURITY.md` are in place, and the code is Apache-2.0. Turn on private vulnerability reporting on GitHub.
- CI on every pull request: type check, lint, ledger tests and the browser end-to-end suite.
- Issue templates and labels: `good first issue`, `contracts`, `web`, `indexer`, `docs`, `needs design`.
- Post the escrow design as a discussion and settle the open questions in it, at least upgrades and the arbiter.
- Write a short threat model: what an attacker could try against the contract, the registrar key, the indexer and the web app.
- Apply to the Stellar Community Fund. Funded projects can get a free audit through the Soroban Audit Bank, which is the cheapest route to month 7.

Done when a new contributor can clone the repo, run it locally and get a pull request through CI without asking us anything.

### Month 2, February: escrow contract

- `contracts/` Cargo workspace with `kodi-escrow`.
- Every function in the design: `open`, `confirm_keys`, `ask_refund`, `object`, `finish_refund`, `decide`, `pause`.
- One-deposit-per-home lock in the contract.
- Unit tests for every success and failure path, and property tests for the money rules.
- `stellar container` local network in CI, plus a deploy script for testnet.
- Generated TypeScript bindings checked into `src/lib/stellar/`.

Done when the contract passes its tests locally and in CI, and a deposit can be opened, refunded and released from a script against a local network.

### Month 3, March: the web app on testnet

- Connect a wallet with Stellar Wallets Kit (Freighter, LOBSTR, xBull).
- "Pay with USDC" next to Lightning on the deposit page. Show the naira amount, the USDC amount and the rate before the tenant signs.
- Add the USDC trustline for a tenant who doesn't have one.
- `rail` column and on-chain ids in the database, with a migration that has been dry-run against a copy of production data.
- Indexer: read contract events from Stellar RPC, update Postgres, alert when the two disagree.
- Escrow ledger page shows both rails, with explorer links for Stellar.

Done when a tenant can pay a deposit in testnet USDC from a browser wallet and the landlord gets paid after the keys are confirmed.

### Month 4, April: everything else on Stellar

- Refunds, objections and the 48-hour window in the app.
- Arbiter as a 2-of-3 Stellar multisig. Disputes decided by collecting the arbiter signatures.
- `kodi-vault` contract and factory. Rent Vault in USDC, with family top-ups from any Stellar wallet.
- Fee sponsorship through a relayer, so tenants never need XLM.
- Daily job that extends storage for open deposits and vaults before it expires.

Done when every flow that works on Lightning today also works on Stellar testnet.

### Month 5, May: public testnet beta

- Open the testnet app to outside testers, with test USDC and a short guide.
- Recruit testers in Lagos: tenants, a few landlords and agents.
- A two-week bug bash with small bounties for contributors.
- Track every bug in GitHub issues, and publish a weekly beta summary.
- Start talking to audit firms. Ask for quotes in case the Audit Bank route doesn't come through.

Done when at least 30 deposits and 10 vaults have gone through the full flow on testnet with people outside the team.

### Month 6, June: finish and freeze

- Fix what the beta found.
- Test a naira anchor end to end on testnet: buy USDC with naira, pay a deposit, landlord cashes out to naira. Candidates are Linkio, Paychant and Yellow Card. Pick one for the pilot.
- A first spike on passkey wallets, to plan the work after mainnet.
- Documentation for landlords and tenants, not just developers.
- Freeze the contract code at the end of the month. After the freeze, only audit fixes go into the contracts.

Done when the contract is tagged `v1.0.0-rc1`, the audit is booked, and an anchor flow has worked end to end on testnet.

### Month 7, July: audit

- External audit of `kodi-escrow` and `kodi-vault`.
- Web app and indexer work continue in parallel, since they don't block the audit.
- Legal: confirm with a Nigerian lawyer what licence or partner we need to hold rent in escrow and to touch naira. Not optional before mainnet.
- Line up the pilot: 10 to 20 verified landlords, ideally through one or two agents who already work with us.

### Month 8, August: fixes and rehearsal

- Fix every audit finding and get the fixes reviewed by the auditor.
- Publish the audit report in the repo.
- Mainnet rehearsal: deploy to mainnet with very low caps, and have the team run every flow with real USDC.
- Runbooks for the things that will go wrong: stuck indexer, relayer out of XLM, a disputed deposit, a lost registrar key, a contract bug that needs a pause.
- Monitoring and alerts for the indexer, the relayer balance and storage expiry.

Done when the rehearsal has been through every flow and every runbook has been tried at least once.

### Month 9, September: mainnet

- Launch on Stellar mainnet with the pilot landlords.
- Caps on each deposit and on the total held, raised only after a few weeks without incidents.
- Weekly public update on deposits, volume and incidents, including the bad weeks.

## After mainnet

Not scheduled yet, roughly in priority order:

- Passkey smart wallets, so tenants can pay without a seed phrase.
- Raise the pilot caps and open to more landlords.
- The same USDC rail for Ireti, so donors can give to hospital campaigns in USDC.
- More cities.

## How to help

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Pick an issue labelled `good first issue`, or comment on one you want to take so two people don't do the same work. Contract changes need two maintainer approvals and tests. Anything that changes how money moves starts as a written proposal in a GitHub discussion before code.

What we need most, by month:

| Months | Most useful skills |
|---|---|
| 1 to 2 | Rust and Soroban, CI |
| 3 to 4 | TypeScript and Next.js, Stellar SDK, indexers |
| 5 to 6 | Testing with real users, documentation, design |
| 7 to 9 | Security review, operations, monitoring |

## Risks we know about

- The audit slips or costs more than we can pay. We apply for the Audit Bank in month 1 and collect quotes in month 5.
- No naira anchor works well enough. Then the pilot starts with landlords who are happy to receive USDC, and we keep looking.
- Licensing takes longer than three months. Then mainnet waits. We won't launch real-money escrow without it.
- Testnet resets during the beta. Deploys and test data are scripted so we can recreate them quickly.
- Not enough contributors. Months 1 to 4 are planned so the two of us can finish them alone if we have to.
