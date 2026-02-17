# Prop AMM Challenge

My submission for the [Prop AMM Challenge](https://ammchallenge.com/prop-amm) — a competitive challenge where you design a custom pricing function for an automated market maker (AMM) and compete against other participants on a leaderboard.

The original challenge spec is saved in [CHALLENGE.md](./CHALLENGE.md).

---

## What Is an AMM?

An AMM (Automated Market Maker) is a type of protocol used in DeFi that lets people trade tokens without a traditional order book. Instead of matching buyers and sellers, an AMM uses a mathematical formula to price trades based on the ratio of assets in a liquidity pool.

This challenge asks you to design your own pricing formula and see how well it performs against a benchmark.

---

## The Challenge

The goal is to write a pricing function that maximizes **edge** — the profit your AMM earns from trading activity.

Your AMM runs inside a simulation where:
- **Retail traders** arrive randomly and trade against your pool
- **Arbitrageurs** keep your prices in line with fair market value (and profit when they're not)
- An **order router** splits flow between your AMM and a benchmark AMM, choosing whichever offers better prices

The better your pricing, the more flow you attract from retail traders and the more edge you earn. But if your spreads are too wide, the router sends flow to the benchmark instead. There's a real tradeoff to navigate.

---

## What I Built

A custom AMM pricing function written in Rust, competing against a constant-product benchmark AMM. The strategy focuses on:

- Dynamically adjusting spreads based on market conditions
- Balancing retail flow attraction vs. protection from arbitrage
- Using the optional `afterSwap` hook to adapt strategy over time based on observed trades

---

## Built With

- **Rust** — the submission is a single `lib.rs` file
- **Solana BPF runtime** — programs run in a sandboxed Solana-compatible environment
- [prop-amm CLI](https://ammchallenge.com/prop-amm) — for local simulation, validation, and benchmarking

---

## Status

Active submission — iterating on pricing strategy and benchmarking against the normalizer.
