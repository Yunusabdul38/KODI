# Contributing to Kodi

Thanks for wanting to help. Kodi is rent escrow for Lagos, and the code moves real people's rent once it leaves the test network, so we're careful about how changes come in. This page explains how.

By taking part you agree to follow the [code of conduct](CODE_OF_CONDUCT.md). Security problems go through [SECURITY.md](SECURITY.md), never a public issue.

## Before you start

- Read the [roadmap](ROADMAP.md) to see what we're working on now. The Stellar design is in [docs/stellar-escrow.md](docs/stellar-escrow.md).
- Look for issues labelled `good first issue` or `help wanted`.
- Comment on an issue before you start, so two people don't build the same thing. If nobody has replied in a few days, go ahead.
- For something new, open an issue first and describe the problem you want to solve. A short conversation saves you a rejected pull request.

## Run it locally

You need Node 22 or later. Docker is only needed for the real test wallet.

```bash
npm install
npm run dev            # http://localhost:3100, with a simulated wallet
npm run wallet         # optional: a real wallet on Mutinynet, about 3 minutes
```

No accounts or keys are needed for the simulated wallet. The README has a full tour of every role.

## Checks to run before a pull request

```bash
npx tsc --noEmit       # types
npm run lint
npm run test:ledger    # money rules against a throwaway database
npm run test:e2e       # the whole flow in a real browser, about 2 minutes
```

All four must pass. If you changed how money moves, add a ledger test that fails without your change.

## Pull requests

- Keep each pull request to one change. Small ones get reviewed faster.
- Say what changed and why, and how you tested it. Add a screenshot for anything visible.
- New database changes go in a new file in `db/migrations/`. Never edit a migration that has already been released.
- Write user-facing text in plain English. Amounts are shown in naira.
- Don't commit `.env` files, wallet connection strings or keys.

## Changes that move money

Anything that changes who gets paid, when, or how much (escrow, payouts, refunds, Rent Vault, the Stellar contracts):

1. Starts as a written proposal in a GitHub discussion, before code.
2. Needs tests for the success path and every refusal.
3. Needs approval from two maintainers before it's merged.

## Commit messages

Write a short summary line in the imperative ("Refuse a second vault for the same home"), then a blank line and any detail. Reference the issue if there is one.

## Licence

Kodi is licensed under [Apache-2.0](LICENSE). By opening a pull request you agree your contribution is licensed the same way.
