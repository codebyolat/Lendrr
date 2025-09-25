# Lendrr — Web3 Lending Protocol (Clarity)

> Lendrr is a minimal, composable open-source Web3 lending protocol scaffold implemented in **Clarity** (for the Stacks blockchain). This repo is a starter for builders who want a simple lending primitive: deposit SIP-010 tokens as collateral, borrow a stable SIP-010 token, repay, and withdraw.

---

## Contents

* `contracts/` — Clarity smart contract (`lendrr.clar`)
* `frontend/` — React + Vite frontend (Stacks.js wallet integration)
* `scripts/` — deployment & helper scripts (use `clarinet` / `stx-cli`)
* `test/` — unit tests (Clarinet tests)
* `README.md` — this file

---

## Goals & Features

* A simple, easy-to-understand lending flow implemented in Clarity.
* Deposit SIP-010 tokens as collateral.
* Borrow a SIP-010 stable token up to a collateralization ratio.
* Repay debt and withdraw collateral.
* Owner-controlled price feed (starter) — replace with a decentralized oracle in production.

---

## High-level design notes (Clarity specifics)

* This contract is written for clarity and safety, not production readiness.
* **Token standard**: SIP-010 (fungible tokens). The contract assumes both collateral and stable tokens conform to SIP-010.
* **Deposit flow**: On Stacks/Clarity, token transfers are initiated by the token contract. Typical user flow:

  1. User calls the token contract's `transfer` to send tokens to the Lendrr contract.
  2. User then calls `deposit` on the Lendrr contract to register the deposit.
* The contract stores collateral and debt amounts in on-chain maps keyed by user principal.
* An owner-managed price feed (uint representing token price in fixed-point units) is used to calculate borrowing capacity. Replace with Chainlink/Decentralized oracle when available.

## Frontend

* Use Stacks.js and Connect wallet flows. The frontend should:

  * Show collateral and debt balances (read-only calls to contract)
  * Guide users to first transfer SIP-010 tokens into the Lendrr contract (call the token contract `transfer`), then call `deposit`
  * For borrow/repay, the same two-step flows apply (transfer stable token then call `repay`, or call `borrow` then mint/transfer stable token to borrower in an integrated system)

---

## Security notes & next steps

* This is a teaching scaffold — not production-ready.
* Replace owner-managed price feed with a decentralized oracle (or Chainlink-like solution on Stacks when ready).
* Add interest accrual and an automated liquidation mechanism.
* Add checks to ensure token transfers actually occurred (use `get-balance` calls on token contracts where available in your test harness).
* Add comprehensive Clarinet tests for edge cases and failure paths.

---

## License

MIT

*Created for rapid prototyping — customize and extend Lendrr to your needs.*
