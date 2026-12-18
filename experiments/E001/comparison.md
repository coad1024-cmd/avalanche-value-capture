# E001 | Avalanche C-Chain fee reconstruction

Between 12:00:00 and 12:01:00 UTC on December 13, 2026, senders paid **1.458614206042202994 AVAX** in EVM execution fees on Avalanche mainnet C-Chain. Codex and AGY independently obtained the same result from the frozen RPC responses.

| Execution status | Transactions | Execution fees (wei) | Execution fees (AVAX) |
| --- | ---: | ---: | ---: |
| Successful | 322 | 1244612645860965315 | 1.244612645860965315 |
| Failed | 34 | 214001560181237679 | 0.214001560181237679 |
| Total | 356 | 1458614206042202994 | 1.458614206042202994 |

## What reconciled

- Both agents matched 356 receipts to 356 transactions across settled block heights 103003092–103003156. Neighboring blocks establish the time boundaries. Receipt identity checks covered transaction hash, block hash, block height, and transaction index. No required receipt or fee field was missing.
- All 65 block records agree on hash, transaction count, and exact fees. All 205 sending-address totals also agree. The [transaction-level calculations](transactions.csv) reproduce the fees by block, sending address, and execution status.
- The **protocol-derived burn is 1.458614206042202994 AVAX**. The source implementation applies the Helicon minimum before reporting charged gas and directs base and priority fees to the blackhole recipient. All 65 block headers identify that same coinbase address. This verifies the routing used in the calculation. A balance-based burn reconciliation is outside the experiment. [Fee accounting rules](spec.md#protocol-sources) · [Pinned blackhole address](https://github.com/ava-labs/avalanchego/blob/bcbf7be7a1f63cae85954a6e8ede1c52b2a8dfbb/vms/evm/imp/blackhole/blackhole.go)

## Reproduce and interpret

Use the [frozen RPC responses](rpc.jsonl) and the [specification](spec.md). Join full block transactions to receipts by hash, verify identities, and multiply receipt `gasUsed` by `effectiveGasPrice` in integer wei. Sum by block, sending address, and receipt status. The RPC file is a byte-identical input to both runs and has SHA-256 `837b13ec91e42f4376f0cdc506ed254a536c40ac4b73f6160539515c2aaa65a9`.

The two submissions are available as [Codex Markdown](codex.md), [Codex JSON](codex.json), [AGY Markdown](agy.md), and [AGY JSON](agy.json). AGY's first headless run exited successfully without a report after a shell permission denial. A retry with a one-command allowance in its isolated workspace produced both files. The two calculations use one data provider.

The sample covers one minute of C-Chain EVM execution. It leaves out atomic import and export fees, transferred principal, any off-chain reimbursements, and a separate breakdown of base and priority fees. The observed transaction types carried no separate blob fees.
