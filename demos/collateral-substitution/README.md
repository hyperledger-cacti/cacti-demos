# Cross-venue collateral substitution

This page defines the domain for the collateral substitution demo, tracked in
[hyperledger-cacti/cacti#4775](https://github.com/hyperledger-cacti/cacti/issues/4775).
The demo itself is not implemented yet.

## 1. What this demo shows

A bank has borrowed from a lender and pledged an asset as collateral. The bank now wants that asset back, so it offers a different asset in its place. This swap is called **collateral substitution**.

The lender's collateral pool is on one blockchain and the bank's account is on another. Two Hermes gateways move the assets between them using SATP.

**Use case:** the bank gets back a tokenized security and gives a tokenized deposit in its place. A pilot with real institutions would be needed to confirm that this matches practice.

**The one rule that must always hold:** the pool is never worth less than the required value.

## 2. Terms

| Term               | Meaning                                                                    |
| ------------------ | -------------------------------------------------------------------------- |
| Old collateral (X) | the asset in the pool that the bank wants back; here, a tokenized security |
| New collateral (Y) | the asset the bank offers instead; here, a tokenized deposit               |
| Pool               | the lender's collateral account                                            |
| Required value     | the minimum the pool must be worth                                         |
| Haircut            | a safety discount on an asset's price, so 5% means it counts for 95%       |
| Leg                | one SATP transfer; a substitution has two                                  |

## 3. Who is involved

| Role        | What it does                                                                          |
| ----------- | ------------------------------------------------------------------------------------- |
| Bank        | asks for the swap, sends Y, gets X back                                               |
| Lender      | owns the pool and approves the release of X                                           |
| Gateway A   | the Hermes gateway for the lender's chain                                             |
| Gateway B   | the Hermes gateway for the bank's chain                                               |
| Coordinator | a small demo service that checks the rules and starts each leg; it never holds assets |

The gateways must be trusted: their bridge accounts are allowed to mint and burn the demo tokens.

## 4. Where the assets live

|                 | Chain A (lender) | Chain B (bank)     |
| --------------- | ---------------- | ------------------ |
| Type            | EVM              | EVM                |
| Account         | the pool         | the bank's account |
| Token contracts | X and Y          | X and Y            |

Each asset needs a token contract on both chains, because SATP burns it on one chain and mints it on the other. The network setup starts from `demos/satp/case_1`, which already runs two gateways and two EVM chains.

## 5. Rules

**Value of an asset** = units x price x (100% - haircut)

| Asset | Units     | Price | Haircut | Value     |
| ----- | --------- | ----- | ------- | --------- |
| X     | 1,100     | 1,000 | 5%      | 1,045,000 |
| Y     | 1,000,000 | 1     | 0%      | 1,000,000 |

Required value: **1,000,000**. All numbers are examples, and prices stay fixed during the demo.

A swap is accepted only if:

1. Y is on the eligibility list, and
2. the pool is still worth at least the required value once X is gone.

The eligibility list is part of the demo. It is not linked to the SATP asset profile ID, which is a random value for now.

## 6. The normal swap

Before it starts, the pool on chain A holds X, pledged earlier.

1. The bank asks to swap X for Y.
2. The coordinator checks the two rules in section 5. If either fails, nothing moves.
3. **Leg 1:** the bank approves the bridge on chain B, and Y moves from the bank (B) to the pool (A).
4. **Checkpoint:** the coordinator reads the pool's Y balance on chain A. If Y is not there in full, it stops and X stays in the pool.
5. The lender approves the bridge on chain A to take X.
6. **Leg 2:** X moves from the pool (A) to the bank (B).
7. The coordinator reads the balances on both chains and saves the audit records.

```mermaid
sequenceDiagram
  participant Bank
  participant C as Coordinator
  participant B as Chain B (bank)
  participant A as Chain A (pool)
  participant Lender
  Bank->>C: swap X for Y
  C->>C: check the rules
  C->>B: start leg 1
  B->>A: Y moves to the pool
  C->>A: is Y in the pool?
  A-->>C: yes
  Lender->>A: approve release of X
  C->>A: start leg 2
  A->>B: X returns to the bank
```

| Moment      | Pool holds | Pool value | Rule holds? |
| ----------- | ---------- | ---------- | ----------- |
| Start       | X          | 1,045,000  | yes         |
| After leg 1 | X and Y    | 2,045,000  | yes         |
| After leg 2 | Y          | 1,000,000  | yes         |

## 7. Why this order

| Order                        | Problem                                                                     |
| ---------------------------- | --------------------------------------------------------------------------- |
| X first, then Y              | the pool is empty until Y arrives                                           |
| Both at the same time        | the legs are independent, so X could leave while Y fails                    |
| **Y first, then X (chosen)** | none for the lender; the bank has both assets tied up until leg 2 completes |

This order puts the risk on the bank. If leg 1 completes but leg 2 fails, Y is in the pool and X has not come back, and this can last indefinitely. Rolling back leg 2 only returns X to the pool, so the bank has to wait until leg 2 is retried or Y is sent back.

The checkpoint reads the chain, not only the gateway's `/status`. `/status` always reports the same step name, so the step does not prove where a transfer is.

## 8. How the swap uses SATP

| SATP feature     | How the demo uses it                                                                                                                                                       |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lock, burn, mint | both legs: the asset is locked and later burned on the source chain, and minted on the destination chain                                                                   |
| Adapters         | gateway A repeats the eligibility check at Stage 1 of leg 1, before Y is locked                                                                                            |
| Asset profiles   | random ID for now ([cacti#4770](https://github.com/hyperledger-cacti/cacti/issues/4770))                                                                                   |
| Evidence         | audit records from `/audit`, plus balances read from both chains. Audit proofs are still incomplete ([cacti#4761](https://github.com/hyperledger-cacti/cacti/issues/4761)) |
| Transfer status  | the demo shows the status and SATP stage of each leg as it runs, using the SATP UI once [cacti#4736](https://github.com/hyperledger-cacti/cacti/pull/4736) is merged       |
| Rollback         | assumed to be supported, see section 10                                                                                                                                    |

## 9. How we know the normal swap works

- [ ] A swap that breaks a rule is refused, and no balance changes.
- [ ] The pool value is checked after every step and never falls below 1,000,000.
- [ ] Leg 2 does not start until the checkpoint passes.
- [ ] At the end, the pool holds only Y and the bank holds X on chain B.
- [ ] Both legs appear in the audit records.
- [ ] The status and SATP stage of each leg are shown while it runs.

## 10. Assumptions

This design assumes that Hermes supports crash recovery and rollback. Both are under development ([cacti#4042](https://github.com/hyperledger-cacti/cacti/issues/4042)).
