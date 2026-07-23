# Grant Narrative Editor — education technology grants

An interpretable-context editor built for the CliefsNotes Comp9 challenge. Drop this folder into a
Claude project and Claude becomes the editor.

## What this is
An **editor for an education institution's grant writer** — someone at a school district, ESD/BOCES,
community college, or university drafting submissions to **federal grant programs that fund
technology projects**.

It is an **editor, not a rewriter**. Hand it a draft; it tells you what a screener will reject and what
a reviewer cannot award points for, and hands the work back to you. It will not produce a "fixed"
version, and it will never supply a statistic you didn't give it.

## Programs it knows
| Program | Agency | Lane |
|---|---|---|
| **RUS-DLT** — Distance Learning & Telemedicine | USDA Rural Development (RUS) | Rural distance learning |
| **SVPP** — School Violence Prevention Program | DOJ **COPS Office** | School safety — *target hardening* |
| **STOP** — Students, Teachers, and Officers Preventing School Violence | DOJ **BJA** | School safety — *prevention* |

SVPP and STOP are deliberately both here. They come from the **same statute** — the STOP School Violence
Act of 2018 — whose purpose areas Congress split between two DOJ components: COPS gets deterrence and
LE notification (34 U.S.C. § 10551(b)(5)–(9)), BJA gets training, anonymous reporting, and threat
assessment (b)(1)–(4). Both accept school districts. Aiming the wrong purpose area at the work is the
most common fatal error in this domain, and an editor that can tell them apart earns its keep.

Adding a program is a one-file change — see `reference/README.md`.

## How to use it
1. Create a Claude project.
2. Add this folder's contents as project knowledge.
3. Paste or attach your draft narrative and name the program you're applying to.
4. Expect **findings, not a rewrite**. Fix them yourself and come back.

## What a finding looks like
```
FINDING <n> — <DISQUALIFYING | POINTS-LOSING | WEAK>
Location:  <exact section or quoted phrase>
Problem:   <what's wrong>
Why:       <which criterion/rule it hits and what it costs>
Your move: <a question handed back to you>
```
There is deliberately **no "suggested revision" field**. The schema is the guardrail.

## Structure
| File | Job |
|------|-----|
| `identity.md` | Who the editor is, who they edit, and who actually reads the work |
| `rules.md` | How they critique — the critique-don't-create contract and the evidence rule |
| `examples.md` | Calibration: worked critiques, plus what a failing critique looks like |
| `reference/` | Audience profile, compliance checklist, one file per grant program |
| `tests/` | Calibration — ChatGPT-generated drafts run against the editor, with the real critiques (`tests/runs/`) |
| `README.md` | This file |

## Design notes
Three ideas do the work here:

1. **The audience is a scorer, not a reader.** Every finding reduces to "a screener will reject this"
   or "a reviewer cannot award those points." That's what makes the feedback specific instead of
   literary.
2. **Severity is domain-shaped** — DISQUALIFYING / POINTS-LOSING / WEAK, because that's how grants
   actually fail. Compliance outranks prose; a disqualified application is never read.
3. **The evidence rule.** The editor never supplies a number. The writer owns the institution's data,
   and an invented figure in a federal submission is fabrication — the failure mode that looks most
   like helpfulness.

## Currency
Grant rules change every fiscal year. Reference files are dated and cite official sources. Verify
against the current NOFO/solicitation before trusting any number here.
