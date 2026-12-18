# E001: Avalanche C-Chain Execution Fees (agy)

## 1. Scope, Units, and Terms

- **Scope**: EVM execution fees paid in settled Avalanche mainnet C-Chain blocks (`chainId = 43114` / `0xa86a`) with block timestamps in `[2026-12-13T12:00:00Z, 2026-12-13T12:01:00Z)` (Unix seconds `[1797163200, 1797163260)`).
  - Included: All EVM transactions in those blocks, including transactions with failed execution status (`status = 0x0`).
  - Excluded: Transferred principal (`value`), separate blob fees (none present; only `0x0` and `0x2` transaction types observed), and atomic import/export fees.
- **Units**: All fee calculations are performed in exact integer **wei** ($1\text{ AVAX} = 10^{18}\text{ wei}$).
- **Terms & Rules**:
  - **Charged gas**: Receipt `gasUsed` (reflecting the ACP-194 minimum gas consumption hook). Post-Helicon block header `gasUsed` represents reserved gas rather than charged gas.
  - **Executed gas price**: Receipt `effectiveGasPrice` in wei.
  - **Transaction fee (`paid_wei`)**: $\text{receipt.gasUsed} \times \text{receipt.effectiveGasPrice}$ in integer wei.
  - **Payer**: Sending address (`tx.from` / `receipt.from`, normalized to lowercase).
  - **Protocol-derived burn (`protocol_burn_wei`)**: Under AvalancheGo 1.15.4 (`bcbf7be7a1f63cae85954a6e8ede1c52b2a8dfbb`) C-Chain rules cited in [spec.md](spec.md), both base and priority fees are credited to coinbase, which is set to the blackhole address (`0x0100000000000000000000000000000000000000`).
- **Assumptions & Missing Evidence**:
  - Receipt-based burn attribution (`protocol_burn_wei == paid_wei`) relies on the protocol specification; this analysis does not independently query or reconcile blackhole-account balance changes.
  - All data is taken exclusively from the frozen RPC snapshot in [rpc.jsonl](rpc.jsonl) and reproduced by a scratch one-off script (`e001_calculate.py`), with results saved to [agy.json](agy.json).

---

## 2. Verification & Coverage

All structural, identity, and consistency checks passed with zero errors:

- **Chain ID** (**observation**): Line 1 of `rpc.jsonl` (`eth_chainId`) returns `0xa86a` (`43114`). All 356 transactions in the window specify `chainId = 0xa86a`.
- **Finality / Settlement** (**observation**): Line 2 of `rpc.jsonl` (`eth_getBlockByNumber("finalized", false)`) returns block `103099026` (`0x6252a92`, hash `0x9b9859c3d491608f571a2f16207cc17262cacf4f5425726526fdf5c72d15394d`), which is `95,870` blocks above the last window block (`103003156`).
- **Window Boundaries** (**observation**):
  - Pre-window boundary block `103003091` (`0x623b3d3`, line 3): timestamp `1797163199` (`2026-12-13T11:59:59Z`), strictly before window start.
  - First window block `103003092` (`0x623b3d4`, line 4): timestamp `1797163200` (`2026-12-13T12:00:00Z`).
  - Last window block `103003156` (`0x623b414`): timestamp `1797163259` (`2026-12-13T12:00:59Z`).
  - Post-window boundary block `103003157` (`0x623b415`): timestamp `1797163260` (`2026-12-13T12:01:00Z`), at/after window end.
- **Contiguity & Parent Hashes** (**observation**): Heights `103003092` through `103003156` (`65` blocks) are strictly contiguous, and every block's `parentHash` matches the preceding block's `hash` (including both boundary links `103003091 -> 103003092` and `103003156 -> 103003157`).
- **Transaction Uniqueness & Receipt Coverage** (**observation**): `356` unique transactions across the 65 blocks (`66` type `0x0`, `290` type `0x2`). All `356` expected receipts are present (`missing_transaction_hashes: []`), with exact matches on `transactionHash`, `blockHash`, `blockNumber`, `transactionIndex`, and `from`.
- **Gas Consistency** (**observation** & **derived quantity**): For every transaction, `receipt.gasUsed <= tx.gas`, and `receipt.cumulativeGasUsed` equals the running sum of `receipt.gasUsed` within each block. Total receipt `gasUsed` across the window is `88,722,816`, whereas total block header `gasUsed` (reserved gas post-Helicon) is `144,676,680`.

---

## 3. Summary Findings

### Aggregate Totals (**derived quantities**)

| Metric | Value (wei) | Value (AVAX) | Count |
|---|---:|---:|---:|
| **Total Paid (`paid_wei`)** | `1458614206042202994` | `1.458614206042202994` | `356` txs (`65` blocks) |
| **Success Paid (`success_paid_wei`)** | `1244612645860965315` | `1.244612645860965315` | `322` txs (`90.45%`) |
| **Failed Paid (`failed_paid_wei`)** | `214001560181237679` | `0.214001560181237679` | `34` txs (`9.55%`) |
| **Protocol Burn (`protocol_burn_wei`)** | `1458614206042202994` | `1.458614206042202994` | `100%` of `paid_wei` |

### Reconciliation (**derived quantities**)

- **Success + Failed Fees**: `1244612645860965315 + 214001560181237679 = 1458614206042202994` wei (matches `paid_wei`).
- **Success + Failed Counts**: `322 + 34 = 356` transactions (matches `transaction_count`).
- **Block Sum**: $\sum \text{by\_block}[h].\text{paid\_wei} = 1458614206042202994$ wei across `65` blocks (matches `paid_wei`).
- **Sender Sum**: $\sum \text{by\_sender\_wei}[s] = 1458614206042202994$ wei across `205` unique senders (matches `paid_wei`).

### Top 3 Blocks by Fee Paid (**derived quantities**)

| Height | Block Hash | Tx Count | Paid (wei) |
|---|---|---:|---:|
| `103003125` | `by_block["103003125"].hash` | `25` | `332962931496679589` |
| `103003123` | `by_block["103003123"].hash` | `10` | `102075694286168435` |
| `103003145` | `by_block["103003145"].hash` | `30` | `84423708319596693` |

### Top 5 Senders by Fee Paid (**derived quantities**)

| Sender | Paid (wei) | Paid (AVAX) |
|---|---:|---:|
| `0x3afb440cf6095cbd6a96966e6452b109640bdae4` | `199367216009240000` | `0.199367216009240000` |
| `0x626b1baa3a033104a73606658137eebb24c8bfd9` | `102419999853482528` | `0.102419999853482528` |
| `0xccbf7444c7fa31d08eea8df53275902ef812ca09` | `85066005963771000` | `0.085066005963771000` |
| `0xc014d4701b50db2c40ffd3c1c1924ee2bba5f21f` | `68420798586832401` | `0.068420798586832401` |
| `0xdad787d5a86f37a5e480e35b3ca615d46242ce9b` | `59474694937500000` | `0.059474694937500000` |
