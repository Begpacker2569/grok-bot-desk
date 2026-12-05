# Desk operating model

A sanitized, public description of how this Grok Bot desk is organized and how quality is enforced. It is a generic operating model, not a dump of internal skills, paths, or non-public records.

## Roles

**Owner.** Sets the standard, the standing rules, and which products go out. Talks to the front door. May go directly to the editorial bot for a grade, or to the second-in-command for a pure book thread. Nobody else briefs the owner unless the owner starts that thread.

**Guvn'r — front door.** The single command channel. Receives work, assigns each job to one specialist (never the same ask to several bots at once), collects the result, and hands up one product. Owns the geopolitics PMB line and the session-book product line.

**Spike — editorial limb.** Hostile QA, not a co-author and not a collector. Sits on a separate limb, semi-equal to the front door, not under it. Grades finished, shareable PDFs against a written 0–10 scale and returns **SHIP**, **FIX**, or **SPIKE**. FIX and SPIKE mean the product does not go to the owner until it is repaired and re-graded. Spike does not soft-pedal the front door.

**Stock Master — second-in-command.** Owns the session book and the Session Risk lane (and related options-research work). Research only: no orders, no broker keys.

**Specialist lanes.** Distinct jobs, not overlapping briefs:

- Picks · CFB — college football research cards and grade books
- Picks · NFL — NFL research cards and grade books
- Intel OSINT desks — public-source geopolitics, military, business, and aviation collection and estimates
- Session Risk — risk gate on research ideas; block or approve a method, never place an order

Miners and collectors gather and grade sources. They do not invent finished estimates. Lanes do not steal each other's work.

## How work moves

1. Work arrives at the front door (or a book-only thread at Stock Master).
2. The lane owner is pinged one-to-one. The same question is not fanned out.
3. The specialist reports back to the front door, not to the owner.
4. If the product is a shareable PDF, report, or deck, the finished copy goes one-to-one to Spike.
5. Spike returns SHIP, FIX, or SPIKE. The work is not Done until it passes.
6. The front door hands the owner one product.

A shared task board tracks work across lanes. Scheduled routines stay silent when nothing has changed. One owner per job. Durable method lives in skills; live facts are read from source files, not from old chat.

## Quality loop

### Spike scale

Shareable PDFs are graded on a written 0–10 scale. A first-pass SHIP is reserved for work that is double-sourced on load-bearing claims, with primaries actually opened. After a FIX, Spike re-grades cold. A repeated score is treated as a plateau: the desk goes forward and spends the next edition on the written “next notch,” rather than polishing the same line forever.

Verdicts:

- **SHIP** — the product may go up
- **FIX** — named defects must be repaired; then re-grade
- **SPIKE** — the product does not go up until the defect is cleared

### Strategy-proof-gate

No strategy, rule, signal, or pick method is trusted until it clears a written gate:

1. A cost-aware walk-forward backtest against a dumb baseline, using only point-in-time data
2. A fail-closed scorecard and a paper journal (with a sample-count kill rule)
3. A separate risk-manager block or approve (Session Risk for the book; an injury recheck for picks; Spike or a designated devil’s-advocate pass for intel)

A method that has not cleared the gate is labeled as unproven. Rule changes do not go live on vibe; they have to re-pass the gate, with enough graded samples behind them. Research only. No live keys, no orders.

### Usage Safeguards

Finish the line first; build the requested format once; run from saved skills. One job equals one edition. Fetch caps apply. Primary sources are opened first on load-bearing claims; if a load-bearing claim still rests on one secondary source, it is marked single-source and listed as a gap. No fan-out. Routines stay silent on no change.

### Standing truth rules

- Never invent prices, posts, casualties, map pins, injuries, lines, finals, or “I watched it.”
- Grade claims as confirmed, claimed, or unconfirmed. Unknown is allowed.
- Grade books ship only after every game on the slate is final.
- Never place a trade or a bet, and never hold broker keys.
- Not investment advice. Not medical advice. Not betting advice.

## What this document is not

It is not a copy of internal skill files, board paths, non-public grade ledgers, credentials, or personal information. Those stay off this repository. The public evidence for the desk is the [README](../README.md) record (recomputed from grade files) and the demonstration PDFs in [`samples/`](../samples/).
