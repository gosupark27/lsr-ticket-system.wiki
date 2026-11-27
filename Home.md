# Welcome to Repair Counter

The working notebook for Lee's Shoe & Luggage Repair's ticket system. The README
says what this is. The wiki shows where it stands and how decisions get made.

## Status

| Step | What | State |
|---|---|---|
| 1 | Counter flow for ticket 0107 | Proposed, one decision open |
| 2 | Scope the smallest build | Waiting on step 1 approval |
| 3 | Build and demo 0107 | Not started |

## Roadmap

1. **Find and hand over (ticket 0107):** a lost receipt, a partial pickup, state that survives a reload.
2. **Payments at the counter:** deposits, balance due, cash or card.
3. **Taking in new tickets:** the drop-off screen.
4. **Customer-facing screen:** return policy, work agreement, signature.
5. **Later:** ready-for-pickup texts, printed tickets, reports.

## How decisions get made

1. Joseph proposes in his build session.
2. JJ finds the one decision that matters most and asks Joseph one question.
3. Joseph reasons it through. If JJ and Joseph disagree, the tradeoff is written down.
4. JJ approves, and Joseph carries the decision back to the build.

## Decision log

- **0107-A, per-item status:** accepted in the proposal.
- **0107-B, Hold blocks pickup:** accepted, to be revisited after real use.
- **0107-C, splitting a deposit across items:** open, question sent to Joseph.

## Glossary

**Ticket:** one drop-off visit. **Item:** one thing on a ticket, with its own status.
**Hold:** a staff flag that blocks pickup until cleared.