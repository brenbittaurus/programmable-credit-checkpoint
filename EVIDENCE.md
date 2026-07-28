# Evidence

Four transactions, each proving one distinct fact. All from the live run of **2026-07-18**.

Headline result of that run: a user draw was spendable on the external venue in **1.23s**;
treasury settlement replenished over Circle rails in **31.7s**.

---

**1. Credit against a prediction position**
<https://testnet.arcscan.app/tx/0x2911d954c62072f80a6b50064d2592f25a37f4493ebf4767c1817dfa16608c32>
- Proves: USDC borrowed on Arc against a collateralized prediction-market position, with
  resolution-aware risk pricing active.
- Network: Arc Testnet · Date: 2026-07-18 · Status: confirmed

**2. Trading Power draw recorded on the credit ledger**
<https://testnet.arcscan.app/tx/0xac8afb78af7784915d02f21719144aad4bcdc53abe8e0aca212842b1b33ef3e8>
- Proves: the on-chain credit ledger on Arc recorded the user's draw at the moment it became
  spendable.
- Network: Arc Testnet · Date: 2026-07-18 · Status: confirmed

**3. Circle replenishment leaving Arc**
<https://testnet.arcscan.app/tx/0x945cd5f344dc52810598485d9db035746ab6e177ef264f2275e86a5035be4ef6>
- Proves: natively-issued USDC left Arc over CCTP v2 (standard finality, zero protocol fee) to
  settle the draw toward the external venue's chain.
- Network: Arc Testnet · Date: 2026-07-18 · Status: confirmed

**4. External execution reconciled to Arc**
<https://testnet.arcscan.app/tx/0x33124b832db2a260467558a1e2480446c2f808ddf7e340f1c4d583be3d50154d>
- Proves: the resulting fill on the external venue was posted back to the Arc credit ledger,
  closing the cross-chain loop.
- Network: Arc Testnet · Date: 2026-07-18 · Status: confirmed
