# Security

Kodi holds other people's rent. If you find a way to move, freeze or misreport money, or to get into an account that isn't yours, please tell us privately before anyone else.

## Reporting a vulnerability

- Preferred: open a private report from the **Security** tab of this repository ("Report a vulnerability").
- Or email **[SECURITY EMAIL]** with the subject "Kodi security".

Please don't open a public issue, pull request or discussion about it.

Include what you found, the steps to reproduce it, and what an attacker could do with it. A short proof of concept helps more than a long write-up.

## What happens next

- We reply within 3 working days to say we've got it.
- We confirm or rule out the problem within 10 working days, and tell you which.
- For a confirmed issue we agree a disclosure date with you. Usually that is when the fix is live, and no later than 90 days after your report.
- We credit you in the fix and the advisory, unless you'd rather we didn't.

We don't run a paid bug bounty yet. Small rewards are planned for the public testnet beta; see [ROADMAP.md](ROADMAP.md).

## Scope

In scope:

- The web app in this repository and the live test deployment at https://kodi-six.vercel.app
- The ledger rules in `db/migrations/` and the money code in `src/lib/` (deposits, payouts, refunds, Rent Vault)
- Sign-in, sessions, PINs and private links
- The Stellar contracts, once they land in `contracts/`

Out of scope:

- Denial of service and load testing against the live site
- Social engineering of maintainers, landlords or tenants
- Bugs in third-party services (Alby Hub, Vercel, Neon, Stellar itself). Report those upstream, but tell us too if Kodi uses them in an unsafe way.
- Findings that need a compromised device or browser

## Testing safely

The live site runs on test networks only, and the coins there have no value. Use your own test accounts, don't read or change other people's data, and stop as soon as you have shown the problem. If you follow this page in good faith we won't take any action against you.

## Supported versions

Only the latest `main` branch and the live deployment get security fixes.
