# Programmable Credit on Arc

**A prediction position becomes a USDC credit line — and that credit funds a trade on another
chain, without the user ever seeing a bridge, a gas token, or a chain.**

---

## Why Arc

This system is a credit ledger before it is anything else, and Arc is the first chain where a
credit ledger can be denominated, settled, and *operated* in the same unit.

- **USDC is the lending asset, the settlement asset, and the native gas asset.** On every other
  chain, a dollar-denominated credit ledger keeps its books in one unit and pays its costs in
  another, so every fee is an FX event and every reconciliation carries a conversion term. On
  Arc, the ledger unit and the fee unit are the same dollar. Interest, principal, origination
  and transaction costs all land in one column.
- **Sub-second finality makes the ledger reconcilable in real time.** Credit state — what is
  available, what is committed, what is deployed — can be read back from the chain within the
  same user interaction that changed it. A credit system that must wait for confirmation depth
  cannot show a user a truthful balance; on Arc it can.
- **Gateway and CCTP v2 are what let credit originated on Arc be spent elsewhere.** Circle
  Gateway gives a user's USDC anywhere a unified balance that is spendable on Arc in one
  signature — funding without a bridge UI. CCTP v2 moves natively-issued USDC out of Arc to the
  execution venue's chain with no wrapped assets and no protocol fee at standard finality. Arc
  is the hub; Circle rails are the spokes; nothing synthetic is minted anywhere.

That combination — one dollar for books, fees and settlement; instant reads; native USDC
mobility — is why this is built on Arc and would be strictly worse anywhere else.

## The user journey

1. **Fund** — USDC from any supported chain becomes buying power on Arc through Circle Gateway.
   One signature; no bridge screen.
2. **Take a position** — the user buys an outcome on a prediction market on Arc.
3. **Borrow against it** — the position itself becomes collateral. The credit engine prices it
   with resolution-aware risk controls: borrowing power tightens automatically as the market
   approaches resolution, so the credit retires itself and there is nothing left to unwind at
   settlement. The user's opinion stays open; a USDC credit line ("Trading Power") appears.
4. **Deploy the credit on another venue** — the user draws against Trading Power to fund a
   derivatives position on an external venue on another chain. The draw is spendable in about a
   second; the underlying settlement follows on Circle rails behind them.
5. **The result comes home** — the external fill is reconciled back to the credit ledger on Arc,
   which remains the single source of truth for where every authorized dollar is.

The user experience is intentionally smaller than the machinery: one balance, one draw, one
position. The chains do not appear.

![Checkpoint architecture: five stages from prediction position to external execution venue, settled over Circle rails](./assets/architecture-checkpoint.png)

## What is working today

Everything below ran live on 2026-07-18, on public test networks, with real testnet value on
every step. Four representative transactions are linked in [EVIDENCE.md](./EVIDENCE.md).

- **Credit against prediction positions, on Arc.** Bet placed, position collateralized, USDC
  borrowed against it with resolution-aware risk pricing active — all on Arc testnet, with USDC
  as both the loan asset and the gas that paid for it.
- **An on-chain credit ledger.** Trading Power is tracked on Arc through its allocation states
  from the moment credit is granted to the moment results are settled. Trading Power itself is
  an internal credit authorization — it never travels. Only drawn USDC travels, always on
  Circle rails.
- **Instant serving with asynchronous settlement.** A user's draw was spendable on the external
  venue in **1.23 seconds**, served from pre-funded float; the corresponding USDC left Arc over
  CCTP v2 and completed replenishment in **31.7 seconds** at standard finality with **zero
  protocol fee**. Both clocks are measured and shown side by side rather than hidden — the demo
  displays them as a first-class screen.

  ![Two measured clocks from the 2026-07-18 run: user liquidity 1.23 seconds, treasury settlement 31.7 seconds](./assets/dual-clock.png)
- **External execution and reconciliation.** The drawn credit funded a live perpetual-futures
  order on an external venue on another chain, and the fill was posted back to the Arc ledger,
  closing the loop.
- **Chain-abstracted funding.** The Circle Gateway funding rail (deposit on any supported chain
  → spendable on Arc) is integrated in the application and has been exercised end to end with
  real testnet USDC.

## What remains before final submission

- Surfacing the cross-chain credit flow fully in the product UI (the flow runs live today; part
  of the interface is still driven by operator tooling).
- Broadening venue and collateral coverage beyond the reference integrations.
- Hardening, documentation, and the final demo recording.

## Submission

- **Track:** DeFi
- **Video:** _link to follow_
- **Evidence:** [EVIDENCE.md](./EVIDENCE.md) · **Notice:** [NOTICE.md](./NOTICE.md)

---

*Curated public checkpoint mirror.*
