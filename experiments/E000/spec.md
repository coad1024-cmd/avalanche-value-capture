# E000 | Synthetic Economic Flow Reconstruction

Use only the four fictional transactions in `ledger.csv`. Treat the rows as complete for this exercise and the amounts as USD. Independently reconstruct the flows before reading another agent's findings.

- For each actor, report gross outgoing and incoming transfers, net expenditure, net receipts, and signed net flow. Include refunds in transfer totals and report them separately. Also report the original user payment, total non-refund transfers, total refunds, and total gross transfers. Define the measures so that an original customer payment can be distinguished from its subsequent distribution.
- Trace the intermediate and final recipients for the exercise. Report network capture as the Network actor's net receipts within the ledger. State what is assumed about the path from the original payment to the other transfers.
- Reconcile total incoming and outgoing transfers, signed net flows, and the net user payment against the amounts retained by the other actors. Give any discrepancy and explain it.
- State which economic conclusions the ledger leaves open. Cite transaction IDs in calculations, explanations, and supporting JSON records. Distinguish observed entries from derived results, estimates, and hypotheses.

Submit a short Markdown report and a JSON record with the same findings. Use numeric USD amounts in JSON. Include `experiment_id`, `currency`, and these sections:

- `definitions` for the meanings and sign conventions used.
- `totals_usd` with `original_user_payment`, `non_refund_transfers`, `refunds`, and `gross_transfers`, plus supporting `total_transaction_ids`.
- `actors` keyed by actor name, each with `gross_paid_usd`, `gross_received_usd`, `net_expenditure_usd`, `net_receipts_usd`, `signed_net_flow_usd`, and `transaction_ids`.
- `recipients`, `network_capture`, and `reconciliation` with the relevant transaction IDs. Include `amount_usd` under network capture.
- `assumptions` and `limits`. Identify any estimates or hypotheses if used.
