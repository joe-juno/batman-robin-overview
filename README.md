# Batman-Robin

**Batman-Robin is an automated Solana engine for flash-loan arbitrage and Kamino liquidations, built by Joe Johns (Belacuna / Juno) with a multi-agent AI team.**

## What it does

- **Flash-loan arbitrage.** Finds and prices routes across decentralised exchanges through Kamino's swap aggregator. It borrows, swaps along the route and repays the loan atomically in a single transaction.
- **Kamino liquidations.** Scans the Kamino Main Market for eligible positions. A single atomic transaction uses a flash loan to repay debt, takes and sells the collateral, and repays the loan.
- **Simulation and submission.** Simulates every candidate transaction before sending. It supports Jito bundles with dynamic tips, as well as standard Solana RPC submission.

## Architecture

Written in TypeScript and running on Node.js, using the Kamino SDKs and Solana Kit.

```mermaid
flowchart LR
    Q[Quote engine] --> S[Simulation and risk gates]
    L[Kamino liquidation scanner] --> S
    S --> X[Jito bundle or Solana RPC]
    S --> D[(SQLite activity log)]
    X --> D
```

- **Quote engine.** Finds and sizes arbitrage opportunities and checks expected returns after fees. An optional WebSocket pool feed can trigger re-quoting.
- **Liquidation scanner.** Keeps a risk-ranked watchlist of Kamino positions. An optional loop rechecks them in memory when oracle prices change.
- **Simulator.** Blocks failed simulations. Data providers have automatic failover.
- **Watchdog and reporting.** A separate watchdog stops the engine if the wallet balance drops below a set floor. An SQLite log records activity and supports daily reports, which Atticus uses to report operations to Joe.

## How it is built

Joe directs the project and approves merges and deployments. Grok Bot (Atticus) orchestrates the AI team and runs operations. A cloud coding agent writes each change as a pull request on a separate branch; the latest sprint uses Grok Build. Google Antigravity independently audits each pull request, and any issues are fixed and re-audited before Joe approves the merge. Each deployment is backed up beforehand and checked for health afterwards, with new features enabled one flag at a time.

## Safety and engineering discipline

- **Default-off features.** New features are introduced behind feature flags that default to off.
- **Controlled sending.** The engine defaults to dry-run mode and needs two separate settings changed before it can send live transactions.
- **Simulation gates.** A transaction is built only if expected returns cover repayment and fees, and it is sent only if simulation succeeds.
- **Tests.** The latest merged change, PR #29, recorded 193 passing tests across 49 suites, with type checking. The open PR #30 records 196 tests across 50 suites.
- **Secrets.** Keys and connection details are supplied through the environment and kept outside the repository. Connection URLs are removed from logs.

## Milestones, December 2026

| Date | Pull request | Purpose |
| --- | --- | --- |
| 9 Dec | #1 | Initial atomic flash-loan implementation on Kamino |
| 16 Dec | #11 | Optional flash-loan liquidations on Kamino Lend |
| 17 Dec | #13 | Liquidation scanner for the Kamino Main Market |
| 30 Dec | #22 | Optional quoting, liquidation, caching and pool feed upgrades |
| 30 Dec | #23 | Fixed transaction signing, duplicate accounts and account setup |
| 30 Dec | #24 | Extracted pool accounts from aggregator routes |
| 30 Dec | #26 | Stabilised pool feed subscriptions |
| 30 Dec | #25 | Added default-off local pool pricing with shadow logging |
| 31 Dec | #28 | Completed the pool feed WebSocket lifecycle and filtering |
| 31 Dec | #29 | Added an optional oracle-triggered liquidation loop |
| 31 Dec | #30 (open) | Optional check of simulated liquidation balances, not yet merged |

PR #27, a local pricing fix, is parked, and local pricing remains switched off.

## Roadmap

- **Live pool feed.** Bring WebSocket pool updates fully into use to trigger re-quoting.
- **Local pricing.** Validate local pool price estimates against firm quotes before using them as triggers.
- **bloXroute.** Low-latency transaction submission through bloXroute.

## Contact

**Joe Johns** | X: @Joe_Johns | LinkedIn: https://www.linkedin.com/in/joe-johns-4798892b | https://belacuna.co.uk

The Batman-Robin source code is private. This page is a high-level overview.
