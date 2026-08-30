# PatientTriage.ai — Assumptions

Round 2's brief is explicitly open-ended: "there is no single correct architecture... make your own reasonable assumptions, state them clearly." This document is that statement, in one place, so every claim in the rest of the repository can be traced back to an explicit, stated assumption rather than an implicit one.

## 1. Simulated Patient Data

- All patient records in this prototype (18 seeded + any created via the intake form during a demo) are **entirely synthetic and fictional**. No real patient, hospital, or personally identifiable data was used anywhere.
- The roster was deliberately designed, not randomly generated, to cover specific Round 2 minimum-expectation categories: at least one ambiguous presentation (#1097), pediatric and geriatric cases (#1103, #1034, #1063, #1005, #1110), and a mix of zero-history vs. returning patients (8 of 18 are marked as first-time patients with no record on file).
- Vitals, ages, and symptom combinations were chosen to be clinically *plausible* for demonstration purposes, but were not derived from or validated against any real clinical dataset, guideline calculator, or clinician review. They should not be treated as clinically authoritative reference values.

## 2. Assumed Hospital Environment

- The prototype models a **single, general (non-specialty) adult-and-pediatric-mixed emergency department**, broadly in the 100–500+ visits/day range referenced in the Round 2 brief, rather than a specific named hospital or health system.
- "Normal" patient census for demo purposes is treated as the current seeded roster size (18); the "Simulate 3× Surge" feature triples whatever the current census is at the time it's triggered, per the brief's "e.g., 3× normal volume" framing.
- No assumption is made about specific staffing ratios, bed counts, or bay types beyond the generic routing categories used in recommendations (resuscitation/high-acuity area, acute care area, standard treatment area/fast-track, trauma bay, anaphylaxis protocol area, time-critical neurological pathway).

## 3. Regulatory Jurisdiction

- **This proposal assumes deployment in a United States hospital, governed by HIPAA** (the Health Insurance Portability and Accountability Act), as its primary regulatory reference point. This choice is explicit and stated here per the Round 2 brief's requirement to state an assumed jurisdiction.
- This assumption shapes:
  - **Audit trail design** — the append-only Audit Log (actor, action, timestamp, detail per event) is modeled as a minimum viable answer to HIPAA's Security Rule requirement for access/action accountability, not as a complete compliance solution.
  - **Data retention policy** — not implemented in this prototype (no persistence at all), but a production system would need a defined retention period aligned with the hospital's HIPAA-compliant records policy, distinct from any general audit-log retention practice.
  - **Consent model** — not modeled in this prototype. A production deployment would need to fit within the hospital's existing HIPAA treatment/payment/operations consent framework, since triage decision support would likely fall under "treatment" uses that don't require additional patient-facing consent, but this determination should be made by the hospital's compliance/legal team, not assumed by this document.
  - **What a clinician override must legally record** — this prototype records the prior priority, the new priority, the reason (optional but strongly encouraged in the UI), the actor, and the timestamp. A production system operating under HIPAA (or an equivalent framework) may need to record additional fields depending on the hospital's specific compliance requirements (e.g., clinician credential/ID, not just role).
- A deployment in the EU or another jurisdiction would instead need to be assessed against GDPR plus the applicable national health-data law, which would likely change the consent model and data-residency requirements; this is noted as a required adaptation, not addressed further in this submission.

## 4. Triage Framework / Priority Model

- Round 2 explicitly permits referencing a standard framework (e.g., a 5-level severity scale such as ESI — the Emergency Severity Index) **or proposing an alternative**.
- This prototype uses a **deliberately simplified 3-tier model — CRITICAL / URGENT / NON-URGENT** — rather than implementing a full 5-level scale, for demo clarity and speed of judge comprehension.
- **Conceptual mapping to a 5-level framework**, stated explicitly so the simplification is auditable:
  - CRITICAL ≈ ESI Level 1–2 (resuscitation / emergent)
  - URGENT ≈ ESI Level 3 (urgent)
  - NON-URGENT ≈ ESI Level 4–5 (less urgent / non-urgent)
- This is a **stated design simplification for Round 2**, not a claim that a 3-tier system is clinically superior or sufficient for production use. A production system would likely need to implement the full 5-level granularity (or another named standard) to integrate with existing hospital triage protocols and reporting requirements.

## 5. Age-Band Assumptions

- The engine uses three age bands: **pediatric (< 12 years), adult (12–64 years), geriatric (≥ 65 years)**.
- These specific cutoffs are a **reasonable simplification for demonstration purposes**, not a clinically validated boundary set. Real pediatric emergency medicine typically uses finer-grained bands (e.g., neonate, infant, toddler, school-age, adolescent) because normal vital sign ranges shift substantially even within childhood. This prototype does not implement that granularity — the single "pediatric" band is a deliberate simplification, clearly flagged here so it is not mistaken for a clinically complete pediatric model.
- When a patient's age is not provided, the engine defaults to adult-calibrated thresholds and **explicitly surfaces a warning factor** ("Age not provided — vitals scored against adult-calibrated defaults; confirm age as soon as possible") rather than silently guessing — this is a deliberate fail-safe default, not an oversight.
- Band-specific threshold values (e.g., pediatric respiratory rate ranges, geriatric blood-pressure ranges) were set using general, publicly known clinical knowledge of how normal ranges shift by age group, for illustrative purposes. **They are not sourced from a specific clinical guideline document and have not been reviewed by a clinician.** A production system must have these thresholds reviewed and validated by qualified clinical staff before any real-world use.

## 6. Escalation-Under-Uncertainty Principle

- **Stated design rule:** whenever the system's confidence is low (below 60%) and the computed score sits close under a priority-tier boundary, the system raises the priority one tier. It never does the reverse — low confidence never pulls a priority down.
- **Stated rationale:** under-triage (missing a genuinely critical patient) is assumed to be categorically worse than over-triage (giving a stable patient a higher priority than strictly necessary). This is treated as a fixed design constraint for this prototype, not a tunable optimization target — the system is not attempting to maximize "average accuracy."
- **Related, separate rule:** any detected red flag floors the priority at URGENT, regardless of the aggregate numeric score. This exists because a single qualitatively important signal (e.g., "fall while on anticoagulant therapy") can be safety-critical even when it doesn't independently produce enough numeric points to cross a score threshold.
- These are explicit, visible rules in `TriageEngine.evaluate()` (see docs/ARCHITECTURE.md) — not emergent behavior of a trained model, and therefore fully testable and auditable.

## 7. Data Availability Assumptions

- Per the Round 2 reference parameters, this prototype assumes **roughly half of arriving patients have some prior health record on file, and half do not** — implemented as a `hasHistory` boolean on each seeded patient (8 of 18 are `hasHistory: false`).
- A missing prior history reduces the computed confidence score, reflecting that the recommendation relies solely on what's observed at this visit.
- The prototype does not model *partial* history availability (e.g., allergies known but conditions unknown) — history is treated as a binary flag for simplicity. A production system would likely need a more granular, field-level completeness model.

## 8. Surge Assumptions

- "Normal" volume, for the purpose of the surge simulation, is defined as **whatever the current patient census is at the moment the surge button is pressed** (18 in the default, unmodified seed state).
- The surge simulation adds enough new, randomly generated walk-in patients to **triple** that census, per the Round 2 reference framing of "a simulated surge (e.g., 3× normal volume)."
- Surge-generated patients are randomly assigned vitals within broadly plausible ranges and a mix of common, lower-acuity complaints — they are not designed to individually test edge cases (that's the role of the 18 curated seed patients); their purpose is to test dashboard usability and the continuous-monitoring watchdog under load, not to add new clinical scenarios.
- The "HIGH ED LOAD" banner threshold (currently 20 total patients) is explicitly labeled in-app as "illustrative for the demo, not a clinical or staffing policy" — it is not derived from any hospital's actual capacity planning.

## 9. Prototype Limitations

Stated together here for completeness (see also README.md → Prototype Limitations, and docs/ARCHITECTURE.md → Section 5):

1. No machine learning or LLM component — 100% deterministic, rule-based logic (by design for Round 2's auditability and explainability requirements; see docs/ARCHITECTURE.md, Section 3, for where ML would plausibly be introduced later).
2. No persistence — all data is in-memory and resets on page reload.
3. No authentication, no role-based access control, no multi-user concurrency handling.
4. No integration with any real hospital system (EHR, bed management, staffing).
5. Symptom detection uses plain keyword/substring matching, not clinical NLP — it has known limitations around negation handling (e.g., a note saying "no chest pain" can, in principle, still match the keyword "chest pain"); specific known false-positive risks discovered during testing were fixed in the seed data, but the underlying keyword-matching approach is not a robust general solution and should not be presented as one.
6. Age-band thresholds and rule weights are illustrative and have not been reviewed or validated by a licensed clinician.
7. The 3-tier priority model is a stated simplification of standard 5-level triage frameworks.
8. No clinical validation of any kind has been performed. This prototype has not been tested against real patient outcomes, has not been reviewed by an IRB or clinical ethics body, and must not be used for any real triage decision. See docs/JUDGE_QA.md for what a genuine clinical validation pathway would require.
