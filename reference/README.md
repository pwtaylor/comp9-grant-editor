# reference/

What the editor *knows* — the rules it critiques against. `rules.md` says **how** to critique;
these files say **what to critique against**. Each file does one job.

## Contents
| File | Job |
|---|---|
| `audience-profile.md` | Who actually reads the work: the compliance screener, then the scoring reviewer |
| `compliance-checklist.md` | Program-independent screening — anything failing here is disqualifying |
| `rus-dlt.md` | USDA RUS Distance Learning & Telemedicine — thresholds, scoring, match |
| `svpp.md` | DOJ **COPS** School Violence Prevention Program — target hardening; eligibility, purpose areas, match |
| `stop-school-violence.md` | DOJ **BJA** STOP School Violence Program — prevention; eligibility, strategies, mechanics |

## Deliberately excluded
- **E-rate (FCC/USAC)** — the largest K-12 technology funding source, but a different discipline: forms
  (470/471), competitive bidding, and an eligible services list rather than a scored narrative. Most
  districts use E-rate consultants to file. Out of scope for this editor by design.
- **ESSER** — expired. Obligation deadlines have passed; critiquing against it would be critiquing
  against dead money.

## Adding a program
Add **one file per grant program**, following the shape of the two above:
disqualifying checks → award structure → scoring criteria → what it means for critique → sources + date.

`identity.md` and `rules.md` stay program-independent. That's the point of the architecture: supporting
a new grant is a one-file change, not a rewrite of the editor.

## Currency rule
Grant rules change every fiscal year. **Date every file** and cite official sources (the NOFO,
solicitation, or governing CFR — not vendor blogs). If a file is older than the writer's program year,
the editor must say so rather than quietly critique against stale rules.
