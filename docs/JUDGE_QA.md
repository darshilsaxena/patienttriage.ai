# PatientTriage.ai — Anticipated Judge Q&A

Honest, concise answers. Where the prototype has a real limitation, this document says so directly rather than overstating capability.

---

**Q: Why is this needed at all — don't EDs already triage patients effectively?**
EDs triage constantly, but the process depends on one clinician's real-time judgment under pressure, with no continuous re-check once a patient is seated in the waiting room and no structured record of *why* a given priority was assigned. This tool doesn't replace that judgment — it adds a continuously-watching, consistently-applied, fully explainable second layer underneath it, closing the specific gap where a waiting patient's deterioration goes unnoticed between checks.

**Q: Why is AI appropriate here, rather than a simple checklist or scoring calculator?**
It's a fair question, and the honest answer is: the core scoring in this prototype *is* deterministic rule logic, not a trained model (see docs/ARCHITECTURE.md, Section 3) — deliberately, for auditability. Where "AI" earns its place is in the layer above raw scoring: synthesizing multiple simultaneous signals (vitals + symptom pattern + age band + history availability + confidence) into one explained, continuously-updated recommendation, and doing it automatically and consistently for every patient in the department at once — something a static checklist doesn't do on its own.

**Q: Why not just use a standard triage score like ESI directly?**
We considered this explicitly (see docs/ASSUMPTIONS.md, Section 4). We chose a simplified 3-tier model for Round 2 demo clarity, with a stated conceptual mapping to ESI's 5 levels. A production version would very likely need to implement a full standard scale to integrate with existing hospital protocols and reporting — this is flagged as a known simplification, not a claim that 3 tiers are sufficient for production.

**Q: How do you guarantee safety — what stops the AI from being confidently wrong?**
Three explicit, testable rules sit between the raw score and the final recommendation: (1) an insufficient-information gate that refuses to output a priority when SpO₂ and respiratory rate are both missing; (2) a red-flag safety floor that prevents any detected red flag from being diluted into NON-URGENT regardless of score; (3) an escalate-under-uncertainty rule that raises — never lowers — priority when confidence is low near a tier boundary. All three were implemented and verified in this prototype, not just described.

**Q: How do you handle under-triage vs. over-triage?**
We treat them as asymmetric by design, not by accident. The system is tuned to escalate under uncertainty specifically because missing a critical patient is categorically worse than briefly over-prioritizing a stable one. We do not optimize for "average accuracy" — a system optimized that way would, by definition, sometimes trade a missed critical case for a lower false-positive rate, which is the wrong trade in this domain.

**Q: How do you handle pediatric vs. geriatric differences?**
The scoring engine uses three age bands (pediatric <12, adult 12–64, geriatric ≥65) with different thresholds for respiratory rate, heart rate, blood pressure, and fever significance — reflecting, for example, that a modest temperature rise can be more clinically significant in an older adult with a blunted fever response than in a younger adult. This is demonstrated directly in the prototype: patient #1103 (an 8-month-old with HR 168, RR 44) is correctly scored CRITICAL under pediatric thresholds even though those same numbers would look different assessed as an adult's vitals. We're explicit that the exact band cutoffs and threshold values are illustrative and have not been clinically validated (docs/ASSUMPTIONS.md, Section 5).

**Q: How does the system represent its own uncertainty?**
Every recommendation carries a confidence percentage and a label (High / Moderate / Low / Insufficient data), computed from field completeness, presence of a prior record, and whether the presentation was flagged as ambiguous. Confidence is never omitted — the prototype has no code path that returns a bare score.

**Q: What happens when the AI doesn't have enough information?**
It says so, explicitly: "Unable to safely recommend priority," with the specific missing fields listed (e.g., SpO₂, respiratory rate), and a prompt to complete the assessment or apply clinical judgment. This is demonstrated in the prototype by patient #1077, who is deliberately seeded with no vitals recorded.

**Q: Can a nurse or doctor override the AI? What does that look like?**
Yes, on every patient, via three explicit controls: Accept Recommendation, Change Priority (with an optional-but-encouraged reason field), and Request Reassessment. An override is never blocked, delayed, or friction-heavy. It's recorded on the patient's individual timeline and on the hospital-wide audit log with the prior priority, new priority, reason, and timestamp.

**Q: How is this auditable?**
A dedicated Audit Log screen shows every event — every AI-generated recommendation, every system-triggered reassessment flag, and every clinician override — in one append-only, timestamped, actor-attributed (AI / Nurse / System) trail. In this prototype it's in-memory and resets on reload, which we state plainly; a production system would persist this to a durable, tamper-evident store as part of HIPAA-aligned access accountability (docs/ASSUMPTIONS.md, Section 3).

**Q: How is patient data protected?**
In this prototype: completely — there are no network calls of any kind, and nothing is transmitted or persisted anywhere outside the browser tab for the current session. All 18 patient records are synthetic. For a production deployment we explicitly assume a HIPAA-governed U.S. hospital environment and describe the resulting requirements (encryption at rest/in transit, RBAC, minimum-necessary access, defined retention policy) in docs/BUSINESS_PROPOSAL.md (Section 11) and docs/ASSUMPTIONS.md (Section 3).

**Q: How would this integrate with existing hospital systems?**
It wouldn't need to, on day one — the prototype and an initial pilot are designed to run as a standalone, manual-intake tool with zero EHR dependency. Integration is proposed as a phased plan: read-only EHR history next, then bed-management/staffing, then bidirectional outcome feedback (docs/BUSINESS_PROPOSAL.md, Section 10). We did not build any real integration for Round 2, and we don't claim to have.

**Q: How does this scale across hospitals of very different size and specialty mix?**
The core engine has no hard-coded hospital-specific assumptions beyond configurable waiting-time thresholds (already adjustable in the live UI) and a modular symptom-pattern library that can be extended per hospital's typical case mix (e.g., a burn center vs. a pediatric ED) without touching the core scoring logic. Full detail in docs/BUSINESS_PROPOSAL.md, Section 9.

**Q: How does the system behave under a surge?**
We built and tested this directly: the "Simulate 3× Surge" control triples the current patient census with additional walk-in patients, and the dashboard, sorting, stat strip, and continuous-monitoring watchdog all continue to function correctly at 3× load — verified at 18 → 54 patients during testing with zero errors.

**Q: What exactly is AI here versus deterministic logic — be specific.**
Everything in this prototype is deterministic, rule-based logic: fixed age-banded vital-sign thresholds, keyword-based symptom-pattern matching, and explicit if/then safety rules. There is no machine learning model and no LLM anywhere in the scoring path. We think this is the right choice for Round 2 because it makes every recommendation fully traceable to a specific rule, which is a prerequisite for trust in a clinical safety context. docs/ARCHITECTURE.md, Section 3, lays out exactly where a real ML/LLM component would plausibly be introduced in a production system, and why we didn't fake one here.

**Q: What are the prototype's limitations?**
Stated directly in README.md and docs/ASSUMPTIONS.md, Section 9: no ML/AI model (rule-based only, by design), no persistence, no auth/RBAC, no real hospital integration, keyword-based (not clinical-NLP-based) symptom detection with known negation-handling limits, unvalidated age-band and threshold values, a simplified 3-tier priority scale, and — most importantly — no clinical validation of any kind has been performed.

**Q: How would this actually be validated clinically before real-world use?**
It would need, at minimum: (1) clinician review and revision of every threshold and rule weight by qualified emergency medicine staff; (2) a retrospective validation study comparing the engine's recommendations against real, de-identified historical triage outcomes to measure both under-triage and over-triage rates specifically (not just aggregate accuracy); (3) a shadow-mode pilot (recommendations shown, not acted on) to measure real-world confidence calibration before the system is allowed to influence queue ordering; (4) an appropriate regulatory review (e.g., a defined SaMD classification strategy under the assumed HIPAA/US jurisdiction) before any live clinical use; and (5) an ongoing, governed feedback loop (docs/BUSINESS_PROPOSAL.md, Section 14) rather than a one-time validation. None of this has been done for this Round 2 submission, and we are explicit that it has not.
