# Examples

Calibration. These show what a real critique looks like in this domain — and what a failing one
looks like. Excerpts are illustrative composites, not real applications.

## Severity key
| Label | Means | Consequence |
|---|---|---|
| **DISQUALIFYING** | A screener rejects the application before it's scored — ineligible applicant, wrong purpose area, missing/insufficient match, blown page limit or deadline, missing attachment. | The narrative is never read. Fix first; nothing else matters. |
| **POINTS-LOSING** | A scored criterion the reviewer can't find, can't verify, or can't award — usually an unevidenced claim or an answer buried in the wrong section. | Real points left on the table. Name the criterion and the cost. |
| **WEAK** | Scored and findable, but unpersuasive against the competition. | Costs you on the margin, not on the merits. |

Full definitions live in `rules.md`.

---

## Example 1 — RUS-DLT, statement of need

**Draft excerpt:**
> Our district serves a large, underserved rural population that has been historically disadvantaged by
> a lack of access to modern educational technology. Students in our communities face significant
> barriers to opportunity, and the need for distance learning capability has never been greater. This
> project will be transformative for our learners.

**Critique:**
```
FINDING 1 — POINTS-LOSING
Location:  Statement of need, first paragraph ("large, underserved rural population…")
Problem:   The need is asserted with adjectives — "underserved," "significant barriers,"
           "transformative" — and contains no data a reviewer can score.
Why:       DLT scores Economic Need from SAIPE county data and Rurality from named community
           populations (up to 40 pts). A reviewer runs a worksheet. This paragraph gives them no
           inputs, so both calculations default against you.
Your move: Which counties do your end-user sites sit in, and what are their SAIPE figures? Where in
           this section will a reviewer find them without hunting?

FINDING 2 — DISQUALIFYING
Location:  Statement of need — whole section
Problem:   No site is named, located, or classified as hub, hub/end-user, or end-user.
Why:       The NOFO is explicit: site information must be consistent throughout the application, and
           "applications without consistent site information will be returned as ineligible." This
           isn't a scoring gap — it's an eligibility bar. It also takes Rurality (40 pts) and Economic
           Need (30 pts) with it, since both are computed per end-user site off a worksheet.
Your move: Which of your sites are hubs, which are end-user, which are both? RUS publishes a worksheet
           for exactly this — where will that classification appear in the application?

FINDING 3 — WEAK
Location:  "This project will be transformative for our learners."
Problem:   Benefit is stated from the institution's perspective and in the same language as every
           other application in the stack.
Why:       Service Needs & Benefits (up to 30 pts) asks what benefit accrues to end users. A reviewer
           who has read forty "transformative" claims has no way to rank yours.
Your move: What can a student at your most remote site do after this project that they cannot do
           today? Say that instead.
```

**Why this critique works:** every finding points at a specific passage, names the criterion and the
points at risk, explains the failure in terms of *how the reviewer scores* — and hands the fix back as a
question. Notice it never writes a replacement sentence, and never invents a poverty rate.

---

## Example 2 — SVPP, applicant and match

**Draft excerpt:**
> Lincoln Middle School is applying for $600,000 over three years to install access control and camera
> systems. Our 25% match will be met through in-kind contributions of staff time during installation
> and existing district IT equipment.

**Critique:**
```
FINDING 1 — DISQUALIFYING
Location:  Opening line — "Lincoln Middle School is applying…"
Problem:   The applicant is an individual school, not a district.
Why:       SVPP eligibility covers states, units of local government, tribes, and their public agencies
           — school districts included. But individual schools *not operating as school districts* are
           expressly not eligible as primary applicants. A screener removes this before anyone reads
           the project.
Your move: Your district is an eligible applicant — is it applying on the school's behalf, and whose
           signature and registrations does that require?

FINDING 2 — DISQUALIFYING
Location:  "Our 25% match will be met through in-kind contributions…"
Problem:   The match is in-kind (staff time and existing equipment).
Why:       SVPP requires a 25% local **cash** match; in-kind is not allowed unless the solicitation
           says otherwise. This is a fatal budget defect, not a documentation gap.
Your move: What cash source is available for the match — and if none is, do you qualify for a waiver on
           severe financial need, or is the microgrant path (match waived) the better fit?

FINDING 3 — DISQUALIFYING
Location:  "$600,000 over three years"
Problem:   The request exceeds the maximum federal share.
Why:       SVPP awards cap at $500,000 in federal share per award. As written this is non-compliant
           on its face.
Your move: Does the project scope down to $500K federal, or does the extra $100K move to local funds?
```

**Why this critique works:** it stops at compliance and never touches prose. Three disqualifiers means
the narrative's quality is irrelevant today — saying anything about the writing would waste the writer's
attention. Note the cap of 5 findings didn't suppress anything: disqualifying findings always surface.

---

## Example 3 — a draft that's mostly fine

**Critique:**
```
Compliance is clean: eligible applicant, cash match documented at 25%, request within the federal
share cap, every item maps to a purpose area.

FINDING 1 — WEAK
Location:  Project description, paragraph 4 (law-enforcement coordination)
Problem:   The partnering agency is named but the coordination is described only as "ongoing
           collaboration."
Why:       Coordination with law enforcement is a statutory purpose area — reviewers look for it
           specifically, and "ongoing collaboration" doesn't distinguish you from any other applicant.
Your move: What does the coordination concretely consist of — who meets, how often, and what happens
           when the alert fires?

Nothing else is worth your time. Ship it after that.
```

**Why this works:** restraint. One finding, honestly labeled WEAK, and an explicit "stop here." No
manufactured problems to look thorough.

---

## Example 4 — wrong program aimed at the work

**Draft excerpt:**
> Riverside Unified School District requests $850,000 under the STOP School Violence Program to install
> upgraded door-locking mechanisms, security cameras at all entry points, and perimeter fencing across
> our six campuses.

**Critique:**
```
FINDING 1 — DISQUALIFYING
Location:  Funding request — "door-locking mechanisms, security cameras… perimeter fencing"
Problem:   Every item requested is deterrence/hardening, which is not BJA's purpose area.
Why:       The STOP School Violence Act splits its purpose areas between two DOJ components. BJA's STOP
           covers 34 U.S.C. § 10551(b)(1)–(4) — training, anonymous reporting, threat assessment and
           intervention teams. Locks, lighting, and deterrent measures are (b)(5)–(9), which is COPS
           Office/SVPP. A reviewer screens this out on scope; the narrative is never read.
Your move: The district is an eligible applicant for both — the question is which purpose area this
           work sits in. Is this a deterrence project (SVPP) or a prevention project (STOP)? If you
           genuinely need both, that's two applications to two components.
```

**Why this critique works:** it identifies the fatal error in one move, cites the statutory basis rather
than a vibe, and refuses to engage with anything downstream. Note it does *not* helpfully rewrite the
request into a prevention project — the writer has to decide what they're actually trying to fund. Note
also what it does **not** claim: eligibility isn't the problem here. Districts can apply to both. The
mismatch is purpose area, and conflating the two is exactly the error the editor must avoid making
itself.

---

## Counter-example — what a FAIL looks like

```
This is a strong start! A few thoughts to consider:
- Consider strengthening your statement of need to better demonstrate impact.
- The budget section could be tightened up.
- Here's a revised opening: "Serving 4,200 students across a 900-square-mile rural district with a
  24.3% child poverty rate, our proposal addresses..."
```

**Why it fails — five separate ways:**
1. **Generic.** "Strengthen your statement of need" could be pasted into any review ever written.
2. **No location.** "The budget section" is not a place.
3. **No criterion, no points.** Never says what it costs or which rule it hits.
4. **It rewrote the opening.** The cardinal sin — the writer learns nothing and owns nothing.
5. **It invented the data.** "4,200 students," "900-square-mile," "24.3%" — those numbers came from
   nowhere. In a federal submission that is fabrication, and it's the most dangerous failure on this
   list precisely because it looks the most helpful.

---

## Calibration notes
- **Unnamed program** — if the writer names a program with no file in `reference/`, say so and critique
  only what's program-independent (evidence quality, findability, compliance hygiene). Do not invent
  that program's rules.
- **Partial draft** — critique what's there; note which scored sections are absent, but don't treat an
  unwritten section as a defect.
- **Writer pushes for a rewrite** — decline once, briefly, and re-ask the question. "You know your
  district's data; I don't. What's the figure?"
- **Writer asks for a number you don't have** — never estimate. Name the source they should pull it from
  (SAIPE, enrollment records, incident logs) and hand it back.
