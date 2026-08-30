# PatientTriage.ai — Business Proposal

Accenture Innovation Challenge 2026 — Round 2
Problem Track 2: PatientTriage.ai

---

## 1. Executive Summary

Emergency departments (EDs) make life-or-death sequencing decisions under time pressure, with a single nurse often assessing several patients simultaneously against incomplete information. PatientTriage.ai is an AI-powered decision-support layer — not a replacement for clinical judgment — that continuously analyzes the information realistically available at and after patient arrival, recommends a priority and routing, explains its reasoning, states its own confidence, and defers every final decision to a licensed clinician.

The system is explicitly engineered around one design principle: **the cost of missing a critical patient is categorically higher than the cost of over-prioritizing a minor one.** Every uncertain or ambiguous case is therefore biased toward escalation, not efficiency. This proposal describes the problem, the solution, the target users, the business case, and a phased path from this Round 2 prototype to a pilot-ready product.

## 2. Problem and Real-World Context

- ED sequencing today depends heavily on the judgment of one triage nurse, applied consistently under highly inconsistent conditions — fatigue, interruptions, and simultaneous patient load all degrade decision quality over a shift.
- Mis-prioritization is not a rare edge case: subtle presentations (an atypical stroke, a septic elderly patient with only a mild fever, an anaphylaxis case with survivable-looking vitals) are exactly where human pattern-matching under pressure is most likely to miss the signal.
- No two EDs look alike. Patient mix, staffing levels, and existing systems vary enormously — from ~100 to 500+ visits/day. A workflow that fits a large urban trauma center will not automatically fit a small rural ED.
- Vital sign thresholds and symptom weights differ significantly across pediatric, adult, and geriatric populations. A single adult-calibrated scoring model applied uniformly is a *silent* safety risk: it can under-triage an infant whose "unremarkable" vitals are, for their age, severely abnormal — or dismiss a geriatric patient's blunted fever response.
- Data completeness varies hugely at intake. Roughly half of arriving patients have a rich prior record; the other half — new patients, tourists, unconscious patients without ID — have almost nothing beyond what is directly observed.
- Any recommendation must be produced and explained within seconds, because the clinician reading it is very likely mid-triage on another patient at the same time.
- Under-triage and over-triage are not symmetric costs. Missing a critical case is categorically worse than a brief unnecessary escalation. Any credible solution must be deliberately tuned to escalate under uncertainty, not optimized for "average" accuracy.
- Clinical accountability requires that every recommendation remain reviewable and overridable by a licensed clinician, with a clear, regulation-compliant audit trail behind every decision.

## 3. Target Users

| User | What they get from PatientTriage.ai |
|---|---|
| **Triage nurse** (primary user) | A fast, explainable second opinion at the point of intake and throughout a patient's wait — never a replacement for their judgment, always overridable in one click |
| **Charge nurse / ED shift lead** | A live, whole-department view of acuity mix, load, and which patients are approaching unsafe waiting thresholds |
| **Attending physician** | Structured, explainable context (red flags, contributing factors, confidence) when picking up a new patient, rather than a fresh cold read every time |
| **ED medical director / hospital administrator** | An auditable record of every triage decision and override, load/throughput analytics, and a defensible, explainable process to point to during incident review or accreditation |
| **Compliance / risk / legal** | A system designed from the outset to be reviewable, attributable, and non-autonomous, reducing liability exposure relative to an opaque "black box" recommender |

## 4. Proposed Solution

A browser-based, decision-support console layered on top of (eventually) the hospital's existing intake workflow, structured around three pillars:

1. **A transparent scoring core.** Deterministic, explainable, rule-based logic scores each patient on vitals, symptoms, age-band-adjusted thresholds, consciousness, comorbidities, and known-pattern symptom combinations (e.g., chest pain + breathing difficulty; sudden neurological signs; anaphylaxis pattern). Every point awarded is visible and labeled.
2. **A safety-first decision layer** sitting above the score: an explicit "insufficient information" gate that refuses to fabricate a recommendation when SpO₂ and respiratory rate are both missing; a red-flag safety floor that prevents any detected red flag from being diluted into a NON-URGENT classification regardless of aggregate score; and an escalate-under-uncertainty rule that raises (never lowers) priority when confidence is low near a tier boundary.
3. **A continuous-monitoring loop**, not a one-time gate. Waiting patients are automatically re-checked against configurable, per-priority waiting-time thresholds, and any vitals update triggers a full re-triage with a visible "priority updated" alert — because a patient's condition at minute 40 is not guaranteed to match their condition at minute 2.

Every recommendation is explained in plain language, tagged with a confidence level, and paired with Accept / Change Priority / Request Reassessment controls. Every action — AI or human — writes to a permanent, hospital-wide audit log.

## 5. Detailed Workflow

1. **Intake.** A nurse enters what is realistically available in the first few minutes: age, chief complaint, reported symptoms, vitals (HR, RR, SpO₂, temperature, BP), consciousness (AVPU), known conditions, allergies, and brief notes. A live preview shows the AI's read as fields are filled in.
2. **Scoring.** On "Run AI Triage," the engine computes an age-band-aware score, a three-tier priority, and a confidence percentage — or explicitly declines to recommend a priority if SpO₂ and respiratory rate are both missing.
3. **Explanation.** The nurse sees exactly which factors drove the recommendation ("SpO₂ 88% — critically low", "Chest pain reported together with breathing difficulty"), any detected red flags, and the AI's own confidence and its basis.
4. **Routing recommendation.** A suggested destination (e.g., resuscitation bay, trauma bay, standard fast-track) is offered — never auto-applied.
5. **Human review.** The nurse accepts, overrides (with an optional but encouraged reason), or requests reassessment. All three actions are timestamped and logged.
6. **Queue placement.** The ED dashboard reflects the (possibly overridden) priority immediately, sorted within each tier by score.
7. **Continuous monitoring.** While waiting, the patient is watched on two fronts: (a) elapsed wait time against a configurable, priority-specific safety threshold, and (b) any new vitals entered by staff. Either can trigger a fresh AI re-triage and, if the priority changes, a visible alert.
8. **Audit.** Every one of the above steps — AI-originated or human-originated — is written to the patient's individual timeline and to a hospital-wide, append-only audit log, attributed to an actor (AI / Nurse / System).

## 6. Value Proposition

- **Reduces missed-deterioration risk.** A system that never stops watching a waiting patient closes the specific, well-documented failure mode where a patient's condition worsens quietly in the waiting room.
- **Standardizes the floor, not the ceiling.** It does not try to replace expert judgment; it guarantees that no patient falls through the cracks due to fatigue, distraction, or an atypical presentation that doesn't match a nurse's pattern library that day.
- **Makes triage explainable and defensible.** Every recommendation is auditable after the fact — valuable for incident review, accreditation, and legal defense, and a meaningful improvement over an unrecorded, undocumented mental judgment call.
- **Improves flow visibility for leadership** without adding new hardware, new sensors, or a new EHR — it consumes exactly the same data a nurse already collects at intake.
- **Designed to be trusted, not just accurate.** The escalate-under-uncertainty bias and the red-flag safety floor are deliberately conservative — the system is tuned to be a nurse's ally against systemic risk, not a productivity tool that quietly shifts risk tolerance.

## 7. Business Impact / Measurable KPIs

A production pilot should be evaluated against measurable, ED-relevant outcomes, for example:

| KPI | What it measures | Direction of hoped-for impact |
|---|---|---|
| Time-to-first-clinical-contact for CRITICAL patients | Speed of escalation for the highest-acuity arrivals | Decrease |
| Rate of undetected deterioration in the waiting room | Patients whose condition worsened materially before reassessment | Decrease |
| Nurse override rate and reasons | How often and why clinicians disagree with the AI | Tracked, not minimized — a healthy system sees overrides, and they are the primary signal for tuning |
| Waiting-time-threshold breach rate | How often patients exceed their priority's configured safe wait | Decrease |
| Average and 90th-percentile wait time by priority tier | Overall ED flow | Decrease, without over-triage inflation |
| Audit completeness | % of triage decisions with a full, reviewable record | Increase toward 100% |
| Staff trust / adoption rate | Voluntary usage vs. workaround rate after go-live | Increase over the pilot period |
| Confidence-calibration accuracy (retrospective) | Whether "high confidence" recommendations were in fact more often correct/accepted than "low confidence" ones | Track and report — this is the core trust metric for a probabilistic decision-support tool |

None of these are claimed as achieved outcomes in this prototype — they are the intended measurement framework for a real pilot (see Section 13, Risks and Mitigations, and docs/JUDGE_QA.md for how this would be validated).

## 8. Adoption Strategy

Clinical staff are time-pressured and rightly skeptical of tools that add friction or feel like surveillance. Adoption strategy:

1. **Frame it as a second pair of eyes, not a checklist.** The UI leads with "decision support, not decision replacement" and makes override effortless — the system must lose gracefully every time a nurse disagrees, with no penalty or friction.
2. **Start as advisory-only, shadow mode.** In an initial deployment phase, recommendations are shown but not used to auto-order the queue, so staff can build trust before the system has any operational effect.
3. **Make overrides useful, not just logged.** Override reasons feed directly into a visible feedback loop that clinical staff can see improves the system over time (see docs/ARCHITECTURE.md, Feedback Loops).
4. **Champion model.** Recruit a small number of respected charge nurses/physicians per shift as early testers and internal advocates before wider rollout.
5. **Publish the calibration, not just the score.** Regularly share how well confidence levels have actually correlated with acceptance/accuracy, which is the credibility currency for any clinical decision-support tool.

## 9. Scalability Across Hospitals

- **Configuration over customization.** Waiting-time thresholds, the load-alert census level, and (in a production system) the underlying scoring weights should be hospital-configurable rather than hard-coded, so the same core engine serves a 100-visit/day rural ED and a 500+/day urban trauma center without a rebuild.
- **Progressive data dependency.** The engine is designed to degrade gracefully: it works from vitals and symptoms alone (the zero-history case), and can incorporate a prior record when available, rather than requiring full EHR integration on day one.
- **Deployment tiers.** A small ED can run the rule-based core with minimal integration (manual intake, no EHR link); a large academic center can layer in EHR-fed history, bed-management integration, and eventually the ML-based refinements described in docs/ARCHITECTURE.md.
- **Specialty-mix flexibility.** The symptom-pattern library (stroke, anaphylaxis, trauma, psychiatric-context) is modular — new patterns relevant to a given hospital's typical case mix (e.g., a burn center, a pediatric ED) can be added without touching the core scoring logic.

## 10. Integration Approach

This prototype has zero external integrations by design — everything runs in-browser, in-memory. A production rollout would integrate incrementally:

1. **Phase 1 (this prototype → pilot):** Standalone, manual-intake tool running alongside existing triage practice, no EHR write access.
2. **Phase 2:** Read-only EHR integration to auto-populate known history, conditions, and allergies for returning patients (addressing the zero-history vs. rich-history split directly).
3. **Phase 3:** Bed-management and staffing-roster integration so routing recommendations reflect real-time bay availability and current staffing, not just clinical acuity.
4. **Phase 4:** Bidirectional integration — triage outcomes, overrides, and confirmed diagnoses flow back into the hospital's clinical data warehouse to support the feedback and monitoring loops described in docs/ARCHITECTURE.md.

Each phase is additive; the core scoring and safety logic does not require any of the later phases to function.

## 11. Data Protection

- **Prototype:** No data leaves the browser. There are no network calls, no analytics, no external storage. All 18 patient records are synthetic and hardcoded; anything entered via the intake form lives only in browser memory for the session.
- **Production assumption:** The system would process protected health information (PHI) and must be designed for encryption at rest and in transit, role-based access control (RBAC) scoped to clinical need, minimum-necessary data handling, and a defined retention and deletion policy.
- **Assumed jurisdiction:** HIPAA (United States) is assumed as the primary regulatory reference for this proposal; see docs/ASSUMPTIONS.md for the full statement and what it implies for audit trail design, consent, and data retention. An EU deployment would instead be scoped against GDPR plus applicable national health-data law.
- **Audit trail as a data-protection control, not just a safety control:** the append-only audit log (who saw what recommendation, who overrode it, and when) is itself part of the access-accountability requirement under HIPAA's Security Rule and equivalent frameworks.

## 12. Regulatory Assumptions

- Deployment jurisdiction: **United States, HIPAA-governed hospital environment** (stated explicitly here and in docs/ASSUMPTIONS.md; adaptable to GDPR-equivalent jurisdictions with corresponding changes to consent and retention design).
- The system is positioned as **clinical decision support**, not an autonomous diagnostic device — this shapes both its regulatory classification path and its UX (mandatory human review, no auto-action).
- A real deployment would need a defined regulatory strategy for whether/how the tool is classified as Software as a Medical Device (SaMD) or an equivalent category under the relevant jurisdiction, which is outside the scope of this Round 2 prototype but is flagged as a required next step in the roadmap below.

## 13. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| **Automation bias** — staff start trusting the AI recommendation without independent judgment | Shadow-mode rollout; UI never hides the "why"; override is a first-class, frictionless action; track and report override rates as a health metric, not a failure metric |
| **Alert fatigue** from over-flagging (too many red flags / reassessment prompts) | Configurable thresholds; deliberately tiered escalation logic rather than blanket alerts; ongoing false-positive/negative tracking (see docs/ARCHITECTURE.md, Metrics & Monitoring) |
| **Under-triage of an atypical presentation the rule engine doesn't recognize** | Escalate-under-uncertainty bias and the red-flag safety floor are explicit, tested safeguards; the system explicitly declines to score when critical data is absent rather than silently defaulting low |
| **Age-band misclassification risk** (e.g., missing age defaults to adult-calibrated thresholds) | Explicit UI/factor warning whenever age is not provided, prompting immediate collection rather than silent scoring |
| **Liability exposure from a wrong recommendation** | System is explicitly and structurally advisory only; every recommendation is labeled "AI-generated prioritization score — not a medical diagnosis"; full audit trail of every recommendation and every human decision |
| **Integration risk with legacy hospital IT** | Phased integration plan (Section 10) that delivers value with zero EHR integration in Phase 1 |
| **Regulatory reclassification risk** as the system takes on more autonomous behavior over time | Governance policy layer (see docs/ARCHITECTURE.md) with hospital-configurable behavior and a hard architectural rule: the system never auto-executes a clinical action |
| **Uneven adoption across shifts/staff** | Champion-nurse program; transparent calibration reporting; keep override cost near zero |

## 14. Phased Implementation Roadmap

| Phase | Scope | Primary goal |
|---|---|---|
| **Phase 0 — Round 2 (this submission)** | Standalone rule-based prototype, synthetic data, in-browser only | Prove the core mechanism, safety rules, and UX end-to-end |
| **Phase 1 — Shadow pilot (1 ED, 4–8 weeks)** | Manual intake, no EHR write-back, recommendations shown but not used to reorder the live queue | Build trust, gather real override data, calibrate confidence against real outcomes |
| **Phase 2 — Active pilot (1–2 EDs)** | Recommendations inform queue ordering; read-only EHR integration for returning-patient history | Measure real KPI movement (Section 7); begin feedback loop tuning |
| **Phase 3 — Multi-site rollout** | Bed-management/staffing integration; hospital-configurable thresholds and weights; formal clinical validation study | Scale across hospitals of different size/specialty mix (Section 9) |
| **Phase 4 — Continuous learning** | Structured feedback loop from overrides and confirmed outcomes feeding periodic, governed model/rule updates (human-reviewed, not silently auto-updating) | Sustained accuracy and trust over time |

## 15. Future Extensions

- **ML-assisted scoring layer** trained on real, de-identified, hospital-specific outcome data to complement (not replace) the transparent rule-based core — with the rule-based core retained as an explainable, auditable floor.
- **Multi-modal intake**, e.g., structured voice-to-text nurse notes feeding directly into symptom detection.
- **Predictive surge staffing** — using historical arrival patterns to recommend proactive staffing adjustments before a surge fully materializes, rather than only reacting to census once it's high.
- **Cross-department extension** — the same continuous-monitoring and explainable-scoring pattern is plausibly reusable for urgent care, inpatient deterioration monitoring (e.g., early-warning scores on the ward), and telehealth triage.
- **Patient-facing status transparency** — a plain-language, non-clinical wait-time and status view for patients/families in the waiting room, reducing perceived wait anxiety without exposing clinical detail.
