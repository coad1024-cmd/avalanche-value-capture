# E001 | Codex findings

Senders paid **1.458614206042202994 AVAX** in execution fees across 356 transactions in 65 settled Avalanche mainnet C-Chain blocks. The protocol directs the same amount to burn within this scope.

| Execution status | Transactions | Fees in AVAX |
| --- | ---: | ---: |
| Successful | 322 | 1.244612645860965315 |
| Failed | 34 | 0.214001560181237679 |
| Total | 356 | 1.458614206042202994 |

## Observations and reconciliation

- Included blocks run from height 103003092 at 12:00:00 UTC to 103003156 at 12:00:59 UTC on December 13, 2026. The preceding and following blocks were dated 11:59:59 and 12:01:00 UTC. The settled reference returned by the RPC was height 103099026. I checked contiguous heights, parent hashes, timestamps, and the identity of all 356 receipts. The block and boundary identifiers are in [codex.json](codex.json).
- The receipts covered 205 distinct on-chain sending addresses, 66 type-0 transactions and 290 type-2 transactions. Each receipt's gas charge was within the Helicon floor and its transaction gas limit. The per-transaction gas charges also matched the increments in cumulative receipt gas. For 124 receipts, the charged gas equaled the floor. Equality alone leaves open whether the floor changed what was charged.
- Each transaction's fee is the product of its receipt gas and executed effective gas price. The transaction, block, sender, and execution-status totals each reconcile to **1458614206042202994 wei**. [Transaction-level calculations](transactions.csv) · [Machine-readable report](codex.json)

## Scope of the burn figure

The burn amount is derived from the execution receipts and the fee routing rule. The pinned implementation applies the Helicon minimum before returning charged gas, and the C-Chain routes the base fee and priority fee to the blackhole recipient. This measures the rule-implied burn for the included transactions. It leaves atomic import and export fees, transfer principal, off-chain reimbursements, separate blob fees, a base-versus-priority split, and independent blackhole-balance reconciliation outside the result. [Protocol sources](spec.md#protocol-sources)

The archived [RPC input](rpc.jsonl) was collected on December 14, 2026 at approximately 15:37 UTC from Avalanche’s public mainnet endpoint. Its SHA-256 is `837b13ec91e42f4376f0cdc506ed254a536c40ac4b73f6160539515c2aaa65a9`.
