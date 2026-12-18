# E000 | Comparison

Both agents independently reconstructed the same synthetic ledger. Their numerical results agree with the four input rows, with a $0 reconciliation discrepancy.

| Measure | Codex | AGY | Evidence |
| --- | ---: | ---: | --- |
| Original customer payment | $100 | $100 | T001 |
| Non-refund transfers | $125 | $125 | T001–T003 |
| Refund | $10 | $10 | T004 |
| Gross transfers | $135 | $135 | T001–T004 |
| User net expenditure | $90 | $90 | T001, T004 |
| Application net receipts | $65 | $65 | T001–T004 |
| Operator net receipts | $20 | $20 | T002 |
| Network net receipts and capture | $5 | $5 | T003, with no Network outflow in T001–T004 |

## What worked

- Both agents used the same gross and net definitions. Each counted every transfer once in the $135 gross total, including payouts and the refund. Each treated network capture as the Network actor's scoped net receipts.
- Application is both an intermediary and a final recipient of its retained $65. Operator and Network are final recipients within the ledger. Both agents recorded User as the refund recipient.
- Both produced Markdown and parseable JSON. A separate CSV calculation verified all 20 actor amounts, the four ledger totals, network capture, and their source IDs. The three balance checks also agree. In a closed transfer ledger, the debit-credit check verifies accounting consistency. Independent evidence would be needed to verify that the ledger is complete.

## Disagreements and limitations

- Codex grouped the payouts and refund with the customer payment for the exercise. AGY assumed the Application funded all three directly out of T001. AGY marked that as an assumption. The flow totals hold without it. There are no timestamps, funding references, or parent IDs to establish the payment path or explicitly link T004 to T001.
- Both agents provided the relevant transaction IDs, but AGY placed the total citations inside `totals_usd` while Codex supplied the separate `total_transaction_ids` mapping requested by the spec. They also differed in how they nested recipient and reconciliation records, which the spec described without fixing their internal shapes. The review matched fields by meaning before checking them. AGY's Markdown introduction also points to Section 6 for its limits, which appear in Section 7.
- Neither report estimates profit or value created. The ledger leaves operating costs, what was purchased, willingness to pay, and the ultimate disposition of Network receipts undetermined.

## Reproducing the exercise

Run Codex and AGY separately with the same project instructions, [specification](spec.md), and [ledger](ledger.csv). AGY received byte-identical copies in a scratch directory containing only those three input files. Codex saved its findings before opening AGY's response. The reports and records are preserved separately in [Codex Markdown](codex.md), [Codex JSON](codex.json), [AGY Markdown](agy.md), and [AGY JSON](agy.json).

Ledger SHA-256 is `c232ecb264452f6d78b92eb7e26a768134c24de759500d5cd2c494e16241136f`. To verify the results, group the CSV amounts by payer and recipient, subtract gross paid from gross received for each actor, and sum the signed net flows. Match the User's $90 net expenditure to the other actors' combined $90 net receipts.

The gaps exposed by this exercise are consistent JSON field placement, source links for relating downstream flows to original payments, and additional data for interpreting cash movements as value creation or ultimate capture.
