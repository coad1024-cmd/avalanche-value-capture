# E000 | Codex findings

**Observation.** The ledger records a $100 User payment to Application (T001), $20 from Application to Operator (T002), $5 from Application to Network (T003), and a $10 refund to User (T004).

**Derived.** Gross transfers total $135 across all four rows. The non-refund transfers total $125 (T001–T003). The original customer payment and the refund are $100 (T001) and $10 (T004).

| Actor | Gross paid | Gross received | Net expenditure | Net receipts | Signed net flow | Ledger rows |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| User | $100 | $10 | $90 | $0 | −$90 | T001, T004 |
| Application | $35 | $100 | $0 | $65 | +$65 | T001–T004 |
| Operator | $0 | $20 | $0 | $20 | +$20 | T002 |
| Network | $0 | $5 | $0 | $5 | +$5 | T003 |

Gross paid and received sum each actor's outgoing and incoming transfers. Signed net flow is receipts minus payments. Net expenditure is the magnitude of a negative signed flow, and net receipts are the positive part. Each is zero when the opposite applies.

**Recipients and capture.** Application receives the initial payment and distributes part of it, retaining $65 inside the ledger (T001–T004). Operator and Network end the exercise with $20 and $5 respectively (T002, T003). User receives a $10 refund (T004). Network capture is $5 in scoped net receipts, with no Network outflow recorded in T001–T004.

**Reconciliation.** Total debits and credits each equal $135. The signed flows sum to $0. The User's $90 net expenditure equals $65 + $20 + $5 retained by the other actors. The discrepancy is $0 (T001–T004).

**Assumption and limits.** I group the payouts and refund with the customer payment for this exercise (T001–T004). The ledger has no balance or funding identifiers to establish whether any specific dollars from T001 funded the later transfers. The rows also leave production costs, profits, value added, willingness to pay, and any onward distribution or burn after T003 undetermined. No estimates or hypotheses enter these totals.
