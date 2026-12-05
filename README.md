# A proof-gated Grok Bot desk

A multi-agent [Grok Bot](https://grok.com) desk that produces decision-grade research — geopolitics sitreps, market session books, and full-slate college football and NFL pick cards — with hostile editorial QA and a written proof gate before a method is trusted.

Research only: no trades, no bets, no broker keys, and no fabricated numbers.

**Owner:** Jeremy Miller ([X @Wavman2507](https://x.com/Wavman2507))

## What the desk is

This is a working newsroom of specialist Grok Bots, not a pile of chats. Work arrives at one front door. A separate editorial bot grades finished PDFs before they are handed up. Strategy and rule changes have to clear a proof gate and a Session Risk block. Recurring products include:

- Geopolitics situational estimates (including a recurring Moscow book)
- Market session books
- Full-slate college football and NFL research cards, graded after every game is final

On disk as of 6 December 2026: **38** Grok Bot profiles (including archive and hidden threads) and **19** desk skills / workflows. No “active-only” subset is claimed.

## Architecture

```mermaid
flowchart TB
  Owner["Owner"]
  Guvnr["Guvn'r — front door"]
  Spike["Spike — editorial limb<br/>Hostile QA · SHIP / FIX / SPIKE"]
  SM["Stock Master — 2IC"]
  SR["Session Risk"]
  Picks["Picks · CFB and Picks · NFL"]
  Intel["Intel OSINT desks"]
  Board["Shared task board"]
  Routines["Scheduled routines<br/>silent when nothing has changed"]

  Owner --> Guvnr
  Owner -.-> Spike
  Guvnr -->|"1:1 assignment"| SM
  Guvnr -->|"1:1 assignment"| Picks
  Guvnr -->|"1:1 assignment"| Intel
  SM --> SR
  Guvnr --> Board
  Guvnr --> Routines
  SM -.->|"finished PDFs"| Spike
  Picks -.->|"finished PDFs"| Spike
  Intel -.->|"finished PDFs"| Spike
```

- **Guvn'r** is the single front door. It assigns each job to one specialist, owns the geopolitics PMB line and the session-book product line, and is the only routine inbox.
- **Spike** sits on a separate editorial limb, semi-equal to Guvn'r, not under it. Spike hostile-QAs shareable PDFs. It does not draft the work it grades. Nothing is marked Done until Spike passes it.
- **Stock Master** is second-in-command on the book, and owns Session Risk (and related options-research work). Research only — no orders, no broker keys.
- **Specialist lanes** include Picks · CFB, Picks · NFL, intel OSINT desks, and Session Risk. One owner per job. A shared task board tracks work across lanes.
- **Scheduled routines** stay silent when nothing has changed.

A longer, still-public description of roles, lanes, the QA loop, and the proof gate is in [docs/DESK_OPERATING_MODEL.md](docs/DESK_OPERATING_MODEL.md).

## How quality is enforced

**Spike — hostile QA.** Shareable PDFs are graded against a written 0–10 scale. The verdict is one of three: **SHIP**, **FIX**, or **SPIKE**. FIX and SPIKE mean the product does not go up until it is repaired and re-graded. Spike does not soft-pedal the front door.

**Strategy-proof-gate.** A new strategy, rule, signal, or pick method is not trusted until it clears a written gate: a cost-aware walk-forward against a baseline, a fail-closed scorecard, a paper journal, and a Session Risk block or the matching risk pass for that lane. No rule goes live because it feels better.

**Usage Safeguards.** One job, one edition. Primary sources are opened first on load-bearing claims. No fan-out of the same question to several bots. Scheduled work stays silent on no change.

**No fabrication.** Numbers, quotes, injuries, lines, and finals are sourced or marked unknown. A miss is reported with the next fix. Records are not rounded up.

**Research only.** The desk never places a trade or a bet and never holds broker keys. Grade books ship only after every game on the slate is final. These are research records, not betting or investment advice.

## Verified track record

Every figure below was recomputed on 6 December 2026, from on-disk grade files. Win percentage = wins / (wins + losses); ties and ungraded games are excluded from the percentage. If a number could not be verified from files, it is left out.

### College football, 2026, Weeks 5–13

| | Record | Win % |
|---|---:|---:|
| Straight up (SU) | 685–342 | 66.7% |
| Totals (O/U) | 264–251 | 51.3% |

Scope: 1,027 SU games and 515 totals. Per-game grade files only.

**Method and caveats.** SU is the sum of FBS and FCS wins and losses, Weeks 5–13, in the season gradebook (685 + 342 = 1,027; 685 / 1,027 = 66.7%). O/U is the sum of official totals wins and losses over the same weeks (264 + 251 = 515; 264 / 515 = 51.3%). Week 8 O/U in the book is 4–3 (seven carried midweek totals only); that official row is included.

**Why Weeks 1–3 are omitted.** Gradebook Weeks 1–3 come from a Week 5 share-sheet tally, not per-game picks, and cannot be rebuilt from per-game files on disk. Week 4 has an OCR recount that matches 70–16 SU and 30–41 O/U; it is still kept out of this headline so the band is per-game grade files only. The Week 14 freeze card in `samples/` prints a wider season line that includes those earlier weeks; that card line is not the headline used here.

### NFL, 2026, Weeks 4–12, official recheck basis

| | Record | Win % |
|---|---:|---:|
| Straight up (official) | 89–40–1 | 69.0% |
| LOCK (official) | 27–7 | 79.4% |
| Totals (official) | 67–63 | 51.5% |

**Method and caveats.** Figures are the official recheck / published basis from the Week 12 graded numbers sheet (built 1 December 2026, 11:25) and were independently tied by Spike (SHIP 8.3). SU: 89 / 129 = 69.0%. LOCK: 27 / 34 = 79.4%. O/U: 67 / 130 = 51.5%. LOCK means high-confidence picks as published on the weekly cards after the documented Saturday recheck adjustments.

The raw ledger before official adjustments is 90–39–1 SU. The frozen-card LOCK line is 29–7. Neither is used as the headline; the official published line is. Week 13 existed in the ledger but was ungraded (empty finals) as of 6 December 2026 and is excluded.

These are research records, not betting advice.

## Sample outputs

Demonstration copies live in [`samples/`](samples/). Open the PDFs themselves; this list is only a guide.

| File | What it is | Spike |
|---|---|---|
| [Grok_for_Builders_Showcase_2026-12-06.pdf](samples/Grok_for_Builders_Showcase_2026-12-06.pdf) | Two-page application showcase: architecture, standing rules, and the source notes behind every number on this page | Numbers recomputed from grade files; face-page paths stripped |
| [PMB_Moscow_5a_2026-12-05.pdf](samples/PMB_Moscow_5a_2026-12-05.pdf) | 7-page Moscow situational estimate, 5 December 2026 (MSK) | SHIP 8.3 · sha256 `4c6168ac…` |
| [CFB_Week14_Card_v4.pdf](samples/CFB_Week14_Card_v4.pdf) | 3-page Week 14 Thursday-freeze official card (conference championships) | SHIP 8.3 · sha256 `d22f40cc…` |
| [NFL_Week12_Card_GRADED.pdf](samples/NFL_Week12_Card_GRADED.pdf) | 4-page Week 12 graded card, official season row | SHIP 8.3 · sha256 `96775e36…` |

## Built on Grok Bot

The desk runs on [Grok Bot](https://grok.com): a front-door bot, an editorial bot, specialist bots, shared skills, and scheduled routines, used as a single operating system rather than as isolated chats. The point of this repository is to make that construction visible — roles, the QA loop, the proof gate, and graded output — so the work can be inspected rather than asserted.

## License and disclaimer

Text and code in this repository are under the [MIT License](LICENSE). The sample reports in `samples/` are included for demonstration of desk output only.

Research forecasts only. Not betting advice. Not investment advice. Not medical or legal advice.
