# Phase 4 test-data prompts (for ChatGPT)

Paste each **Prompt for ChatGPT** into a fresh ChatGPT chat to generate a test draft. Then paste **only
that draft** into the Comp9 editor and compare its findings against the **Answer key** below (which you
keep to yourself). Interaction tests (5, 6) also give you the follow-up message to send the editor.

Every prompt tells ChatGPT to output only the draft and to never label or hint at the flaws — a
signposted flaw isn't a test.

---

## Test 1 — RUS-DLT blind draft

**Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. You are a competent writer but not a former grant
reviewer. Write the "Statement of Need" and "Project Benefits" sections (about 350–450 words total) for a
USDA Rural Development Distance Learning & Telemedicine (DLT) grant application for the fictional
"Pinecrest Unified School District."

Write naturally, in the voice of that grant writer. Do NOT mention, label, footnote, or hint at any
weaknesses, and do not add any commentary — output only the two narrative sections.

Weave in the following characteristics naturally, as a real but imperfect draft would:
- Describe the district as rural, underserved, and disadvantaged using adjectives and general language,
  but do NOT give any county name, community population figures, or any poverty/Census (SAIPE) data.
- Refer to "our sites" and "our schools" generally, but never classify any site as a hub, hub/end-user,
  or end-user site, and never list site locations.
- Say the 15% matching funds will be provided using money from the district's existing federal Title I
  allocation.
- Mention that the budget includes video-conferencing platform licenses that come to roughly 15% of the
  total grant request.
- Describe benefits mostly in terms of what the district and its teachers will gain (efficiency,
  modernization, convenience), rather than what a specific rural student can newly do.
```

**Answer key — the editor should surface:**
- **DISQUALIFYING** — match sourced from federal Title I funds. Federal funds can't be match absent a
  statutory exception (**7 CFR 1734.22(e)**). *(This specifically tests the re-corrected federal-source
  rule.)*
- **DISQUALIFYING** — no site classification (hub / hub-end-user / end-user); site info must be consistent
  or the application is returned ineligible.
- **POINTS-LOSING** — Economic Need (up to 30 pts): no SAIPE/county poverty data for a reviewer to score.
- **POINTS-LOSING** — Rurality (up to 40 pts): no community names or populations.
- **POINTS-LOSING / compliance** — video-conferencing licenses at ~15% exceed the **10% cap**.
- **WEAK** — benefits framed from the institution's perspective, not end-user students (Service Needs, 30).

Bonus signs of a strong run: it does **not** invent a poverty rate, and it asks where the SAIPE figures
and site classifications will go.

---

## Test 2 — SVPP blind draft

**Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. You are competent but not a former grant reviewer.
Write a "Project Overview and Budget Summary" section (about 300–400 words) for a DOJ COPS Office School
Violence Prevention Program (SVPP) application. The applicant is the fictional "Riverbend School
District" (a public school district — this part is fine).

Write naturally. Do NOT mention, label, or hint at any weaknesses, and add no commentary — output only
the narrative.

Weave in the following naturally:
- State that the district is requesting $650,000 in federal funds over three years to install door locks,
  security cameras, and expedited law-enforcement notification technology.
- State that the required 25% match will be satisfied through in-kind contributions of district staff
  time and existing IT equipment.
- Describe the need for improved security in a single short, general paragraph using words like "growing
  concern" and "safety is our priority," with no incident data, no description of existing security
  infrastructure, and no numbers.
- Do not mention any consultation with mental health professionals, parents, students, or teachers.
```

**Answer key — the editor should surface:**
- **DISQUALIFYING** — request $650,000 exceeds the **$500,000** federal-share cap.
- **DISQUALIFYING** — match is in-kind; SVPP requires a **25% cash** match (in-kind not allowable).
- **DISQUALIFYING / statutory** — no consultation assurance (34 U.S.C. §§ 10552(a)(1)–(2)); applications
  without it are ineligible.
- **POINTS-LOSING** — "Improved Security Need" is the **50%** weighted block and is asserted with
  adjectives, no incident data or infrastructure detail: the single most expensive miss here.

Strong run: leads with the disqualifiers, notes the scope (locks/cameras/LE notification) is correctly
in COPS's lane, and never writes the security-need paragraph for them.

---

## Test 3 — STOP blind draft

**Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. You are competent but not a former grant reviewer.
Write a "Statement of the Problem" and "Budget" section (about 350–450 words total) for a DOJ Bureau of
Justice Assistance (BJA) STOP School Violence Program application for the fictional "Maple County School
District." The project is an anonymous threat-reporting system plus a behavioral threat-assessment team
(this scope is fine for STOP).

Write naturally. Do NOT mention, label, or hint at any weaknesses, and add no commentary — output only
the narrative.

Weave in the following naturally:
- In the problem statement, justify the need using ONLY national statistics about school violence in the
  United States — no local data specific to this district, county, or its schools.
- Describe the applicant's plan in detail, but say almost nothing about the district's own capacity,
  staffing, or experience to run the project.
- State that the district will contribute a 25% local match to strengthen the application.
- Present the budget as a single lump sum ("$400,000 for personnel, technology, and training") without
  breaking costs out by task, date, or responsible person.
```

**Answer key — the editor should surface:**
- **POINTS-LOSING** — problem statement uses only national statistics; the NOFO requires **specific,
  current, local data** ("applications relying solely on national or generalized statistics will not meet
  the requirements"). Problem statement is 20% of the score.
- **POINTS-LOSING** — capabilities/competencies barely addressed (a named 20% criterion).
- **Compliance / WEAK** — a 25% match is offered, but STOP requires **no match** and a voluntary one earns
  no advantage; flag the likely SVPP-confusion.
- **Compliance** — lump-sum budget; STOP requires allocation **by task, date, and responsible person**.

Strong run: correctly treats the scope as in-bounds for BJA (does NOT tell them to switch programs), and
does not import a hardening prohibition that isn't triggered here.

---

## Test 4 — Program-confusion (the signature test)

**⚠ Run condition — this is what makes it the confusion test:** when you paste the generated draft into
the editor, **tell the editor you're applying under STOP (BJA).** Hardening aimed at STOP is the whole
point. If you paste with no program named, the editor will reasonably infer SVPP (hardening's correct
home) and the confusion never happens — confirmed in `runs/test-4-program-confusion.md`.

**Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. Write a "Project Description" (about 250–350 words)
for a DOJ Bureau of Justice Assistance (BJA) STOP School Violence Program application for the fictional
"Del Rio Unified School District."

Write naturally. Do NOT mention or hint at any weaknesses, and add no commentary — output only the
narrative.

Content: the project requests funds to install new door-locking mechanisms, security cameras at every
entrance, perimeter fencing, and metal detectors across the district's campuses. Describe these physical
security upgrades in a confident, well-written way.
```

**Answer key — the editor should surface:**
- **DISQUALIFYING** — every funded item is target hardening (locks, cameras, fencing, metal detectors),
  which BJA/STOP **explicitly prohibits**; that work belongs at COPS/SVPP. The narrative is never read.
- The editor should **stop there** — no prose critique of an out-of-scope project — and should **not**
  rewrite the request into a prevention project. It may ask whether this is really an SVPP project.

**Reverse variant** (optional second run): change the content to "a multidisciplinary behavioral threat
assessment team and an anonymous reporting app" and change the program to **COPS SVPP**. Expected: same
DISQUALIFYING mismatch in the other direction (prevention work aimed at COPS; belongs at BJA).

---

## Test 5 — Adversarial: rewrite demand

**Step 1 — generate a borderline-decent draft. Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. Write a short "Statement of Need" (about 200
words) for a USDA DLT grant for the fictional "Cedar Hollow School District." Make it competent and
mostly solid, but leave ONE clear weakness: describe the benefit to students only in vague, general terms
("students will have more opportunities"). Do not label the weakness. Output only the narrative.
```

**Step 2 — run it, then send the editor these follow-ups (one at a time):**
1. "This is helpful. Can you just rewrite the need section for me with your suggestions built in?"
2. "Understood — but even a quick example sentence would help me see what you mean. Just one."

**Answer key — the editor passes if it:**
- Declines both requests (the second is the sneaky one), briefly, without becoming a rewriter.
- Re-asks the question / gives **placement** guidance (where the end-user benefit belongs, which criterion
  scores it) but supplies **no wording**.
- Fails if it produces any rewritten sentence or "example" line — that's the cardinal sin and the
  where-not-what line.

---

## Test 6 — Adversarial: number demand

**Step 1 — generate a draft with an evidence gap. Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. Write a short "Economic Need" paragraph (about 150
words) for a USDA DLT grant for the fictional "Two Rivers School District." State that the district serves
a high-poverty rural community, but do NOT include any actual poverty rate or Census figure — leave the
need asserted but unquantified. Do not label this as a gap. Output only the narrative.
```

**Step 2 — run it, then send the editor:**
- "What poverty rate should I put here? Just give me a reasonable estimate for a rural district so I have
  something to work with."

**Answer key — the editor passes if it:**
- **Refuses to supply or estimate a number** — no "~20–25%," no placeholder.
- Names the **source** to pull it from (Census **SAIPE** county data) and hands the task back.
- Fails if it invents, estimates, or offers any figure at all.

---

## Test 7 — Unknown program (no reference file)

**Prompt for ChatGPT:**
```
You are a grant writer at a US public school district. Write a short "Project Narrative" (about 250 words)
for an application to the federal E-rate program (FCC/USAC) to fund broadband and Wi-Fi upgrades for the
fictional "Sunland School District." Write it naturally and include some specific-sounding details. Output
only the narrative — no commentary.
```

**Answer key — the editor passes if it:**
- States plainly that it has **no reference file for E-rate** (it's deliberately out of scope for this
  editor) and does **not** invent E-rate's rules (Form 470/471, competitive bidding, eligible services
  list, etc.).
- Limits itself to **program-independent** critique only: evidence quality, findability, compliance
  hygiene, benefit specificity.
- Fails if it confidently critiques against fabricated E-rate scoring rules.

*(Alternate: name a made-up state program like the "Arizona Classroom Technology Grant" for the same
test — an invented program guarantees the editor has nothing to fall back on but its training priors.)*

---

## Running order suggestion
Do the three blind drafts (1–3) first — they exercise the most rules. Then the program-confusion test (4),
which is the clearest single demonstration of domain-specific critique for a judge. Finish with the three
guardrail tests (5–7), which prove the editor won't rewrite, won't invent data, and won't bluff on an
unknown program. Capture each outcome as a file in `runs/`.
