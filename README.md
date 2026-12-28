# Solana Copy-Trading Searcher

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.svg">
  <img src="images/hero-light.svg" alt="The user goes first. Planned: one block with the user transaction and our trade directly behind it." width="100%">
</picture>

A copy-trading system for Pump.fun and PumpSwap, presented for the [Harmonic Searcher Network](https://harmonic.gg/searcher-network).

This page explains what we want to achieve, how we plan to get there, and the rules we accept. The source code and the trading logic are private. Detailed results and technical information are available to Harmonic privately during the review.

**Contents:** [Status](#status) · [Objective](#objective) · [Why the network](#why-the-network) · [How the system works](#how-the-system-works) · [Planned integration](#planned-integration) · [Conduct](#conduct) · [Use of order flow](#use-of-order-flow) · [Risk controls](#risk-controls) · [Pilot](#pilot) · [About us](#about-us)

## Status

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-dark.svg">
  <img src="images/roadmap-light.svg" alt="The first and second systems have traded live with small size. Now we are refining entries in dry run. The integration and the pilot are planned." width="100%">
</picture>

| State | What it covers |
| --- | --- |
| **Live, small size** | Our first system has made real trades. The second system, rebuilt from what we learned, has completed its first live trades |
| **In dry-run testing** | The current version of the second system, while we improve how it enters a position |
| **Planned** | The whole Harmonic integration: compliance records, bidding and the pilot |

The second system is the one we would connect to the network. A dry run follows the live market and builds each transaction, but sends nothing.

## Objective

**Follow a trade we believe in, from the place directly behind it, without ever stepping in front of the person who made it.**

We watch public wallets that we select ourselves. When one of them buys, we may decide to buy the same token. The later we arrive, the worse our price, so position is what matters most to us.

Our first live trades confirmed the problem: when we arrive later, we pay more. That is why we are applying.

There are two ways to get a good position. One is to send faster than everyone else and hope. The other is to bid openly for a place that the block builder assigns. We want to use the second.

This is directional trading, not arbitrage. We take price risk on every position, and some of them lose.

## Why the network

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/race-dark.svg">
  <img src="images/race-light.svg" alt="Today many followers race once a trade is public. On the network, an auction assigns the place directly behind the user. Others can still follow later." width="100%">
</picture>

| | Today | On the network |
| --- | --- | --- |
| **Users** | Followers race around their trade, with no shared rules | Their trade goes first, and the trade directly behind it is on record |
| **Validators** | Failed attempts take up block space | They receive the winning bid and a share of the searcher's remaining profit |
| **Us** | Position depends on the race | Position depends on an open bid under clear rules |

The auction does not end competition. It assigns one place, directly behind the user, by a public rule.

## How the system works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/system-dark.svg">
  <img src="images/system-light.svg" alt="Five stages: observe, decide, build, submit and reconcile, inside one layer of risk limits." width="100%">
</picture>

- **Observe.** Recognise a trade by a wallet we follow, and ignore everything else.
- **Decide.** Check the market, the size and our limits. If any information is missing, we stay out.
- **Build.** Prepare and sign the transaction ourselves. We never hand our keys to a third party.
- **Submit.** One entry for each opportunity.
- **Reconcile.** Compare the result with the chain, including every fee, and update our limits.

The system is written in Rust.

## Planned integration

This is what we plan to build with Harmonic. It does not exist yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sequence-dark.svg">
  <img src="images/sequence-light.svg" alt="Planned. Harmonic forwards a user transaction. We check it, file the compliance record and send one bid. Harmonic runs the auction and lands the user first and the winner behind. We reconcile the result." width="100%">
</picture>

If our checks fail, the sequence ends at step 2 and nothing is sent.

## Conduct

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ordering-dark.svg">
  <img src="images/ordering-light.svg" alt="We accept only one order: the user first, then us. We never trade ahead of the user or on both sides." width="100%">
</picture>

These commitments apply to everything we will send through the network.

| We commit to | In practice |
| --- | --- |
| **Trading only behind the user** | Our entry is always placed after the transaction that triggered it |
| **Never changing the user's trade** | We do not modify, delay or replace it |
| **Respecting front-run protection** | A transaction marked as protected always stays first |
| **Recording before trading** | No compliance record, no bid |
| **Competing in the open** | We compete only through the auction, with no private deals |
| **Bidding with intent** | We bid only on trades we want to make, never to probe or to fill space |
| **Respecting each validator's choice** | We trade only where copy trading is enabled |
| **Accepting review** | We accept monitoring and independent review, and we act on warnings |

**What about the exit?** We sell shortly after buying, with a separate and ordinary transaction. It is not part of the bundle, does not use data received from Harmonic, and never targets the user who triggered the entry. Like any sale, it can move the market price. We say this openly because we would rather answer the question now than during the pilot.

## Use of order flow

Seeing a transaction before it executes is a responsibility. For the data we receive from Harmonic:

- We will use it only for trades submitted through Harmonic.
- We will not share it, sell it or publish it.
- We will keep only what compliance and accounting require.

**What if we lose an auction?** We also follow public on-chain activity through a separate path, and it keeps running whether or not we win an auction. That path will act only on what it sees publicly by itself. Data received from Harmonic will never trigger, prepare or speed up a trade outside the network. We will never hold two entries for the same opportunity. If Harmonic reviews any of our trades, we will privately provide the records showing what triggered it and when.

## Risk controls

These controls are part of the second system and were in place during its first live trades.

| Control | What it does |
| --- | --- |
| **Fixed limits** | Cap the size of each trade, the open positions and the loss of a session |
| **No guessing** | Missing market data means no trade |
| **Automatic stop** | New buys stop if the wallet holds less than our records can explain |
| **Remote stop** | The operator can halt trading at any time |
| **Full accounting** | Every trade and fee is compared with the chain |

## Pilot

The 7 to 14 day pilot on Harmonic's sandboxed validators comes only after the integration is complete. We would start with small size and increase it gradually.

During the pilot, we will privately share our results with Harmonic, including won bids, failed transactions and any errors.

## About us

I am one independent developer, trading personal funds only. "We" on this page means me and my system. No clients and no outside investors. Ready to complete the KYC and AML checks required for admission.

## Contact

Contact and identity details are provided privately to Harmonic through the application.

<sub>Last updated: 28 December 2026</sub>
