# E000: Synthetic Economic Flow Reconstruction

## 1. Scope, Units, and Epistemic Labels
- **Scope**: Complete reconstruction of the four fictional transactions (`T001`–`T004`) in `experiments/E000/ledger.csv`.
- **Units**: All monetary amounts are in USD.
- **Epistemic Labels**:
  - **Observation**: Values read directly from `experiments/E000/ledger.csv` (`T001`–`T004`).
  - **Derived quantity**: Totals, actor-level gross/net flows, network capture, and reconciliation checks calculated from the cited ledger rows.
  - **Estimate**: None used in this exercise.
  - **Hypothesis**: None used in this exercise; open economic questions are documented in Section 6.

## 2. Definitions and Sign Conventions
- **Gross Outgoing (`gross_paid_usd`)**: Sum of `amount_usd` across all ledger rows where the actor is `payer` (includes both `payment` and `refund` events).
- **Gross Incoming (`gross_received_usd`)**: Sum of `amount_usd` across all ledger rows where the actor is `recipient` (includes both `payment` and `refund` events).
- **Signed Net Flow (`signed_net_flow_usd`)**: `gross_received_usd - gross_paid_usd`. Positive (`+`) denotes net inflow/retention; negative (`-`) denotes net outflow/expenditure.
- **Net Expenditure (`net_expenditure_usd`)**: `max(0, gross_paid_usd - gross_received_usd)`.
- **Net Receipts (`net_receipts_usd`)**: `max(0, gross_received_usd - gross_paid_usd)`.
- **Original User Payment (`original_user_payment`)**: Initial customer payment from `User` (`T001`: 100 USD), separated from subsequent distributions (`T002`, `T003`) and refund (`T004`).
- **Non-Refund Transfers (`non_refund_transfers`)**: Sum of `amount_usd` for all `event = payment` rows (`T001`, `T002`, `T003`).
- **Refunds (`refunds`)**: Sum of `amount_usd` for all `event = refund` rows (`T004`).
- **Gross Transfers (`gross_transfers`)**: Sum of `amount_usd` across all ledger rows (`non_refund_transfers + refunds`).

## 3. Ledger Totals (Derived Quantities)
| Measure | Amount (USD) | Epistemic Status | Transaction IDs |
| --- | ---: | --- | --- |
| Original User Payment | 100 | Observation / Derived | `T001` |
| Non-Refund Transfers | 125 | Derived quantity | `T001`, `T002`, `T003` |
| Refunds | 10 | Observation / Derived | `T004` |
| **Gross Transfers** | **135** | **Derived quantity** | **`T001`, `T002`, `T003`, `T004`** |

## 4. Actor-Level Flows (Derived Quantities)
| Actor | Gross Paid (USD) | Gross Received (USD) | Net Expenditure (USD) | Net Receipts (USD) | Signed Net Flow (USD) | Transaction IDs |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `User` | 100 | 10 | 90 | 0 | -90 | `T001`, `T004` |
| `Application` | 35 | 100 | 0 | 65 | +65 | `T001`, `T002`, `T003`, `T004` |
| `Operator` | 0 | 20 | 0 | 20 | +20 | `T002` |
| `Network` | 0 | 5 | 0 | 5 | +5 | `T003` |

- **Refund Breakdown**: `T004` (10 USD, `event = refund`) is paid by `Application` (included in its 35 USD gross paid) and received by `User` (included in its 10 USD gross received), reducing `User` net expenditure from 100 USD (`T001`) to 90 USD.

## 5. Recipients, Path Assumption, and Network Capture
- **Intermediate Recipient**: `Application` receives 100 USD from `User` (`T001`) and distributes 20 USD to `Operator` (`T002`), 5 USD to `Network` (`T003`), and 10 USD back to `User` (`T004`), retaining 65 USD net.
- **Final Recipients (Non-User Net Retention)**:
  - `Application`: 65 USD (`T001` minus `T002`, `T003`, `T004`)
  - `Operator`: 20 USD (`T002`)
  - `Network`: 5 USD (`T003`)
- **Path Assumption**: `ledger.csv` contains no timestamps or parent-transaction IDs. We assume `Application` acts as an intermediary funding `T002`, `T003`, and `T004` directly out of the 100 USD received in `T001`.
- **Network Capture (Derived quantity)**: **5 USD** (`Network` actor's `net_receipts_usd` = 5 USD received in `T003` minus 0 USD paid).

## 6. Reconciliation (Derived Quantities)
1. **Gross Incoming vs. Gross Outgoing Transfers**:
   - Total Gross Paid = 100 (`User`) + 35 (`Application`) + 0 (`Operator`) + 0 (`Network`) = **135 USD** (`T001`–`T004`).
   - Total Gross Received = 10 (`User`) + 100 (`Application`) + 20 (`Operator`) + 5 (`Network`) = **135 USD** (`T001`–`T004`).
   - **Discrepancy**: **0 USD**.
2. **Signed Net Flows**:
   - Sum = -90 (`User`) + 65 (`Application`) + 20 (`Operator`) + 5 (`Network`) = **0 USD** (`T001`–`T004`).
   - **Discrepancy**: **0 USD**.
3. **Net User Payment vs. Amounts Retained by Other Actors**:
   - Net User Payment (`User.net_expenditure_usd`) = 100 (`T001`) - 10 (`T004`) = **90 USD**.
   - Sum of Net Receipts Retained by Other Actors = 65 (`Application`) + 20 (`Operator`) + 5 (`Network`) = **90 USD** (`T001`–`T004`).
   - **Discrepancy**: **0 USD**.
4. **Explanation**: Every dollar paid by a ledger actor is received by another ledger actor, so gross inflows, gross outflows, and signed net flows balance exactly. Gross transfers (135 USD) exceed the original user payment (100 USD) by 35 USD because downstream distributions (`T002` + `T003` = 25 USD) and the refund (`T004` = 10 USD) are included in gross transfer volume.

## 7. Assumptions and Open Economic Questions (Limits)
- **Assumptions**:
  - The four rows in `experiments/E000/ledger.csv` are complete for this exercise and denominated in USD.
  - `T002`, `T003`, and `T004` are funded from `T001` rather than external balances.
  - No off-ledger fees, taxes, or subsequent reversals exist within the scope.
- **Limits (Conclusions Left Open by the Ledger)**:
  - **Underlying Value & Purpose**: The ledger records only `payment` and `refund` labels, not what goods, services, or blockspace were exchanged, nor whether `T004` is a partial refund of `T001`.
  - **Profit vs. Cash Retention**: Net receipts (`Application`: 65 USD, `Operator`: 20 USD, `Network`: 5 USD) reflect gross cash retention within the ledger, not economic profit, because off-ledger operating costs, infrastructure expenses, and token incentives are unobserved.
  - **Causality & Timing**: Absence of timestamps and parent-transaction links means the sequential path from `T001` to `T002`–`T004` is assumed rather than observed.
  - **Ultimate Disposition of Network & Operator Receipts**: The ledger does not show whether `Network` receipts (5 USD) are burned, paid to validators, or held in a treasury, nor how `Operator` distributes its 20 USD.
