# Uniswap Clone Script: Reference Guide

A Uniswap clone script is ready-made software for launching an automated market maker (AMM) DEX that works like Uniswap: users swap tokens against liquidity pools instead of an order book, and anyone can add liquidity and earn fees. This repo is a plain reference for teams planning one: how the AMM maths works, which design to copy, what the licences allow, and what to check before launch.

Maintained by Coinsclone. For a scoped build of an AMM DEX inspired by Uniswap, see the [Coinsclone Uniswap clone script](https://www.coinsclone.com/uniswap-clone-script/?utm_source=github&utm_medium=parasite&utm_campaign=coinsclone-dec26&utm_content=day04-b).

> Coinsclone is not affiliated with Uniswap. "Uniswap" is used only to describe the type of exchange. A clone script copies features, never Uniswap's brand, code, logo or users. This repository contains documentation only. It does not contain the commercial script's code.

## Table of contents

1. [What a Uniswap clone script is](#what-a-uniswap-clone-script-is)
2. [How the constant product formula works](#how-the-constant-product-formula-works)
3. [Which AMM design to copy](#which-amm-design-to-copy)
4. [Licensing: what you can and cannot reuse](#licensing-what-you-can-and-cannot-reuse)
5. [Architecture](#architecture)
6. [Feature checklist](#feature-checklist)
7. [Revenue models](#revenue-models)
8. [Timelines and cost ranges](#timelines-and-cost-ranges)
9. [Pre-launch security checklist](#pre-launch-security-checklist)
10. [Licence for this document](#licence-for-this-document)

## What a Uniswap clone script is

It is a set of smart contracts, a web front end and an indexing layer that together run a non-custodial DEX. Users keep their own keys. Trades settle on-chain against pools of two tokens.

"Clone" means the feature set is modelled on Uniswap: swaps, liquidity pools, LP fees and routing across pools. The brand, the UI design and the user base are yours to build. The contracts are either written fresh, or forked from open code where its licence allows it (see the licensing section).

## How the constant product formula works

The classic AMM pool holds two tokens, X and Y. It keeps their product constant:

```text
x * y = k
```

A swap adds tokens on one side and removes them from the other, so that `k` does not fall. The fee is taken from the input first.

Worked example (illustration, not live prices):

```text
Pool: 100 ETH and 300,000 USDC        k = 30,000,000
Trader sells 1 ETH, pool fee 0.30%
Input after fee:      1 * 0.997    = 0.997 ETH
New ETH balance:      100 + 0.997  = 100.997 ETH
New USDC balance:     30,000,000 / 100.997 = 297,038.53 USDC
USDC out to trader:   300,000 - 297,038.53 = 2,961.47 USDC
Spot price before:    3,000 USDC per ETH
Effective price:      2,961.47 USDC per ETH  (about 1.28% below spot)
```

That 1.28% gap is the 0.30% fee plus price impact. Price impact shrinks as pools get deeper. This is why a new DEX lives or dies on its liquidity plan, not its contracts.

## Which AMM design to copy

Uniswap has shipped four major designs. Most clone projects pick the model that fits their liquidity, not the newest one.

| Design | How liquidity works | Fees | Best fit for a new DEX |
|---|---|---|---|
| V2 style | Constant product, liquidity spread across all prices | Single fee per pool (0.30% in Uniswap V2) | New chains, long-tail tokens, simple launch |
| V3 style | Concentrated liquidity in price ranges, positions as NFTs | Fee tiers per pool (0.01%, 0.05%, 0.30%, 1%) | Stable pairs and major pairs that need capital efficiency |
| V4 style | Singleton contract for all pools, plus "hooks" that run custom code around swaps and liquidity changes | Custom and dynamic fees through hooks | Teams that want custom pool logic and can fund deep audits |

Uniswap V4 went live on Ethereum and other chains on 31 January 2025. Hooks add power, but every hook is new code to audit.

Decision rule: if you cannot attract professional market makers in your first 90 days, start with the V2 style. Concentrated liquidity punishes passive LPs whose ranges go out of price.

## Licensing: what you can and cannot reuse

| Code | Licence status (December 2026) | What it means for a clone |
|---|---|---|
| Uniswap V2 core | GPL | Can be forked; derivative code must stay GPL |
| Uniswap V3 core | Business Source License has expired; now GPL | Can be forked under GPL terms |
| Uniswap V4 core | Business Source License 1.1 until 15 June 2027, unless governance moves the date earlier | Commercial or production use is restricted without an Additional Use Grant from Uniswap governance |

Check the LICENSE file of the exact repository and commit you plan to use. Get legal advice before shipping forked code. A clean-room build avoids the question entirely.

## Architecture

```mermaid
flowchart LR
    U[User wallet] --> FE[Web and mobile front end]
    FE --> R[Router contract]
    R --> P1[Pool A/B]
    R --> P2[Pool B/C]
    F[Factory contract] --> P1
    F --> P2
    P1 --> IDX[Indexer / subgraph]
    P2 --> IDX
    IDX --> FE
    G[Governance and timelock] --> F
```

* **Factory** creates pools and stores fee settings.
* **Pools** hold reserves and run the pricing formula.
* **Router** finds the path (for example A to B to C) and enforces slippage limits.
* **Indexer** turns on-chain events into charts, volumes and position data for the front end.
* **Governance and timelock** control fee changes with a public delay.

## Feature checklist

| Area | Must have at launch | Add later |
|---|---|---|
| Swaps | Exact-in and exact-out swaps, multi-hop routing, slippage setting, deadline | Limit orders, aggregator routing |
| Liquidity | Add, remove, collect fees, impermanent loss display | Concentrated ranges, position health alerts |
| Safety | Token import warnings, honeypot flags, decoded contract calls | Private transaction routing against sandwich attacks |
| Incentives | None required on day one | Liquidity mining, vote-escrow, gauge voting |
| Data | Pool and token pages, volume and TVL charts | Public API for aggregators |

The Coinsclone Uniswap clone script page lists most of these: exact-input and exact-output swaps, multi-hop routing, constant-product pools, concentrated liquidity ranges, per-pool fee tiers, impermanent loss reporting, liquidity mining, vote-escrow lockups, honeypot warnings and MEV mitigation options including private routing.

## Revenue models

| Model | How it earns | Watch out for |
|---|---|---|
| Swap fee share | A slice of each LP fee goes to the treasury | Too high a share pushes LPs to other DEXs |
| Fee tier spread | Higher tiers for volatile pairs | Traders route around expensive pools |
| Launch and listing fees | Projects pay for featured pools or launches | Must not look like paid endorsement |
| Emission control | Treasury steers liquidity mining | Inflation if emissions outrun fees |
| Partner routing | Aggregators route volume through your pools | Needs deep pools and a stable API |
| White label licensing | License the stack to other teams | Support load grows with each licensee |

## Timelines and cost ranges

Timelines Coinsclone publishes for this product:

| Scope | Timeline |
|---|---|
| White label AMM DEX | 4 to 6 weeks |
| Standard AMM DEX | 8 to 12 weeks |
| Concentrated liquidity DEX | 3 to 5 months |
| Multi-chain DEX with DAO | 5 to 8 months |

Audit cycles, extra chains, concentrated liquidity testing and governance all extend these. Coinsclone lists Ethereum, BNB Chain, Base, Arbitrum, Optimism, Polygon, Avalanche, Solana, Sui, zkSync and Linea as target chains, and treats non-EVM chains as separate builds, not recompiles.

Market cost ranges from published 2026 agency cost guides: $10k to $50k for a white label DEX, and $40k to $250k+ for a custom DEX. Coinsclone does not publish a fixed price; it quotes after scoping.

## Pre-launch security checklist

- [ ] Invariant tests prove `k` never falls after a swap, for every fee tier
- [ ] Fuzz tests cover rounding at tiny and huge amounts
- [ ] Reentrancy review on every external call
- [ ] Independent third-party audit, with all critical and high findings fixed and re-checked
- [ ] Admin keys behind a multisig and a timelock
- [ ] Slippage and deadline checks enforced in the router, not only the UI
- [ ] Token import warnings for fee-on-transfer and honeypot tokens
- [ ] Private routing option for users who want sandwich protection
- [ ] Monitoring, alerts and an incident runbook before mainnet
- [ ] Verified contracts on the block explorer

Coinsclone has built crypto products since 2018 and delivered 350+ platforms for 200+ clients across 20 industries. For feature scope, chains and timelines for your own AMM DEX, read about the [Uniswap clone script from Coinsclone](https://www.coinsclone.com/uniswap-clone-script/?utm_source=github&utm_medium=parasite&utm_campaign=coinsclone-dec26&utm_content=day04-b).

## Licence for this document

This README is published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Uniswap is a trademark of its owner and is named here only for description. Coinsclone is not affiliated with Uniswap.
