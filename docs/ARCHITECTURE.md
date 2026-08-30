# PatientTriage.ai — Architecture

This document describes the architecture of the Round 2 prototype as actually implemented in `index.html`, and separately, how a production system would extend it. Nothing in this document claims capabilities beyond what is in the shipped code — where production architecture differs from the prototype, it is explicitly marked **[Production only — not implemented in this prototype]**.

## 1. System Architecture (Prototype)

The prototype is a single self-contained HTML file with no backend, no build step, and no external network calls. It runs entirely client-side.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Browser (client-only)                    │
│                                                                   │
│  ┌───────────┐   ┌────────────────┐   ┌────────────────────┐     │
│  │  Router   │──▶│   UI Views     │──▶│   Rendering (DOM)   │     │
│  │ (hash-free │   │ Dashboard /    │   │ innerHTML templates │     │
│  │  view mgr) │   │ Intake /       │   │                     │     │
│  └───────────┘   │ Patient Detail │   └────────────────────┘     │
│        ▲         │ / Audit Log    │                              │
│        │         └────────┬───────┘                              │
│        │                  │                                      │
│        │                  ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Store (in-memory)                     │    │
│  │  - patients[]        (18 seeded + any created at runtime)│    │
│  │  - thresholds{}      (per-priority waiting-time config)  │    │
│  └───────────────────┬───────────────────────────────────────┘   │
│                       │                                           │
│                       ▼                                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              TriageEngine.evaluate(patient)               │    │
│  │  Deterministic, rule-based scoring + explanation engine    │   │
│  └───────────────────┬───────────────────────────────────────┘   │
│                       │                                           │
│           ┌───────────┴───────────┐                              │
│           ▼                       ▼                              │
│  ┌─────────────────┐     ┌─────────────────┐                     │
│  │  SimClock        │     │  AuditLog        │                    │
│  │  (demo time,     │     │  (append-only,   │                    │
│  │  drives waiting  │     │  in-memory event  │                   │
│  │  times & ticks)  │     │  trail)           │                   │
│  └────────┬─────────┘     └─────────────────┘                     │
│           │                                                        │
│           ▼                                                        │
│  ┌─────────────────┐                                               │
│  │   Monitor        │  Runs on every clock tick: checks all        │
│  │  (continuous     │  waiting patients against configured         │
│  │  monitoring)     │  thresholds; auto-flags for reassessment     │
│  └─────────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
```

**Modules, as implemented in `index.html`:**

| Module | Responsibility |
|---|---|
| `SimClock` | A simulated ED clock (starts at 10:00). Drives arrival times, waiting-time calculations, and the timeline. Advanced manually via +5m/+15m controls for demo purposes. |
| `TriageEngine` | Pure, deterministic scoring function: `evaluate(patient) → { score, priority, confidence, confidenceLabel, factors[], redFlags[], insufficient, missing[], routing[], escalatedForUncertainty, band }`. No side effects, no external calls. |
| `Store` | In-memory patient records, per-priority waiting-time thresholds, and the seeded synthetic roster (`Store.seed()`). |
| `AuditLog` | Append-only, in-memory, hospital-wide event log (`log(patientId, actor, action, detail)` / `all()`). |
| `Monitor` | Runs on every `SimClock` tick; re-checks every waiting patient against `Store.thresholds` and flags for reassessment on breach. |
| `Router` | Minimal view manager switching between Dashboard / Intake / Patient Detail / Audit Log without a page reload. |
| `Dashboard`, `Intake`, `PatientDetail`, `AuditView` | UI rendering modules — each owns one screen's DOM templates and event wiring. |
| `Demo` | Demo-only controls: `simulateOverload()` triples the current census (the "3× surge" feature). |

## 2. Data Flow: Intake → Scoring → Confidence → Routing → Monitoring → Re-triage → Human Override → Audit Log

This is the single most important flow in the system, and it is fully implemented end-to-end in the prototype:

1. **Intake** (`Intake` module) — nurse enters age, complaint, symptoms, vitals, consciousness, conditions, allergies, notes. A live preview calls `TriageEngine.evaluate()` on every keystroke.
2. **Scoring** (`TriageEngine.evaluate`) — band-aware vital sign scoring (see Section 4), symptom-pattern keyword detection, age modifier, comorbidity modifier, all summed into a 0–100 score.
3. **Confidence** — computed from how many of the 6 key fields (HR, RR, SpO₂, temp, BP, consciousness) are present, further reduced if there's no narrative, no prior history (`hasHistory: false`), or the presentation is tagged `ambiguous: true`.
4. **Safety layer** — three explicit, ordered rules applied after the raw score:
   a. **Insufficient-information gate**: if SpO₂ AND respiratory rate are both missing (or ≤1 field present overall), the engine returns `priority: 'UNKNOWN'` and a list of missing fields, rather than a guessed tier.
   b. **Red-flag safety floor**: if any red flag was detected, the priority can never be NON-URGENT — it is floored at URGENT regardless of aggregate score.
   c. **Escalate-under-uncertainty**: if confidence is below 60% and the score is close under a tier boundary, priority is raised one tier (never lowered).
5. **Routing** — a suggested destination is derived from the final priority and any detected symptom pattern (e.g., trauma → "Trauma bay notification"; stroke → "Time-critical neurological pathway"). This is advisory text only — nothing is auto-applied.
6. **Monitoring** (`Monitor.check()`) — runs on every `SimClock` tick. For every patient not already flagged, if their current wait exceeds their priority's configured threshold, they are flagged `needsReassessment: true`, a timeline entry is added, and the event is written to `AuditLog`.
7. **Re-triage** — triggered either by a nurse updating vitals (`PatientDetail.retriage`) or by the scripted deterioration demo buttons. Runs the full scoring pipeline again, compares the new priority to the previous one, and if it changed, shows a visible "Priority recommendation updated" alert.
8. **Human override** — `Accept`, `Change Priority` (with a reason field), or `Request Reassessment`. All three clear the `needsReassessment` flag and write to both the patient's own timeline and the global audit log.
9. **Audit log** (`AuditLog` + `AuditView`) — every one of steps 2–8 that produces a decision-relevant event writes an entry: timestamp, patient ID, actor (`AI` / `Nurse` / `System`), action, and detail. The Audit Log screen renders the full, hospital-wide, reverse-chronological trail.

## 3. Deterministic / Rule-Based vs. AI/ML Conceptual Components

This is stated explicitly because the brief requires it, and because overstating "AI" in a system like this is itself a safety and trust risk.

### What is implemented in this prototype (100% deterministic, rule-based):

- **All vital-sign scoring** — fixed, age-banded numeric thresholds and point values, fully visible in `TriageEngine.evaluate()`.
- **All symptom-pattern detection** — plain keyword/substring matching against a fixed list (`SYMPTOM_KEYWORDS`), not a trained NLP model.
- **The three safety rules** (insufficient-info gate, red-flag floor, escalate-under-uncertainty) — explicit `if` logic, not learned behavior.
- **Confidence scoring** — a deterministic function of field completeness, narrative presence, history availability, and ambiguity tagging — not a model-calibrated probability.
- **Routing suggestions** — a fixed lookup from priority + detected pattern to a suggested destination string.

**There is no machine learning, no LLM, and no trained model anywhere in this prototype.** Every number the system produces can be traced, by a human, to a specific line of rule logic. This is a deliberate choice for Round 2: it makes the system's behavior fully auditable and testable, and it directly demonstrates the requirement to distinguish deterministic logic from AI/ML rather than presenting an opaque model as if it were more sophisticated than it is.

### Where AI/ML would plausibly sit in a production system **[Production only — not implemented in this prototype]**:

| Candidate component | Why ML/AI, not rules | Why NOT in this prototype |
|---|---|---|
| **Symptom/complaint understanding** | Real nurse free-text is far messier than keyword matching can handle reliably (negation, synonyms, abbreviations, multiple languages) | Requires real clinical text data and a validated clinical NLP pipeline — out of scope and unsafe to fake for a demo |
| **Outcome-calibrated risk scoring** | A model trained on real, de-identified hospital outcome data could weight factors more precisely than hand-set point values, and could be recalibrated per hospital/case-mix | Requires real, IRB-approved outcome data this prototype does not have and should not fabricate |
| **Deterioration prediction (early-warning trend model)** | Detecting a *trajectory* of subtle decline across multiple vitals-over-time readings is a genuinely different (and harder) problem than single-snapshot scoring | Requires longitudinal real patient data; the prototype's manual re-triage is a reasonable stand-in for a demo |
| **Explanation-language generation** | An LLM could turn the same underlying rule-based factors into more natural, context-sensitive nurse-facing language | The current explanation panel already meets the "explainable, not opaque" bar using plain templated text — adding an LLM here would add cost/latency/hallucination risk without adding real explanatory power at this stage |

**The design principle carried into any future ML component:** the rule-based safety floor (insufficient-info gate, red-flag floor, escalate-under-uncertainty) should remain a hard, deterministic layer *on top of* any future ML score — not something an ML model is trusted to reproduce on its own. This mirrors the "decision support, not decision replacement" principle one level down: rules constrain the model, the model does not replace the rules.

## 4. Why Each Component Is Used

- **Age-banded thresholds** exist because Round 2 explicitly identifies a single adult-calibrated scale as a *silent* safety risk — the infant scenario (#1103) in the seed data is a direct, testable demonstration of why this matters (see README "guided tour").
- **The insufficient-information gate** exists because a system that always produces a confident-looking number, even from near-zero data, is more dangerous than a system that admits it doesn't know — this is the single most important safety property requested in both Round 1 and Round 2 briefs.
- **The red-flag safety floor** exists because raw point-sum scoring can under-weight a single, qualitatively important signal (e.g., "fall while on anticoagulants") if it doesn't happen to also produce abnormal vitals. A floor rule catches this class of failure without requiring the point weights to be perfectly tuned.
- **Escalate-under-uncertainty** exists because Round 2 explicitly calls out the asymmetric cost of under- vs. over-triage and requires the design choice to be demonstrated, not just described.
- **Continuous monitoring (the `Monitor` module)** exists because a triage system that only evaluates a patient once, at arrival, ignores the well-documented risk of unnoticed deterioration in the waiting room — Round 2 explicitly requires the system to "monitor patients already in the waiting queue."
- **The audit log** exists both as a safety/QA tool and as a compliance requirement — HIPAA's Security Rule (and equivalents) requires access and action accountability, and any AI-influenced clinical recommendation needs to be reconstructable after the fact.
- **hasHistory / ambiguous modeling** exists because Round 2 explicitly calls out uneven data availability (roughly half of patients have no prior record) and non-standard presentations as real complexities the system must not silently ignore.

## 5. How the Prototype Differs From a Production Architecture

| Aspect | Prototype (this repo) | Production **[not implemented here]** |
|---|---|---|
| **Persistence** | None — in-memory only, resets on page reload | Durable, encrypted, access-controlled database; audit log in a tamper-evident/append-only store (e.g., event-sourced table, write-once log) |
| **Authentication / access control** | None — single implicit user | Role-based access control (RBAC): nurse, physician, charge nurse, administrator, compliance/audit-only roles |
| **Integration** | None — fully standalone | Read/write integration with EHR (patient history, allergies, conditions), bed-management systems, and staffing rosters (see docs/BUSINESS_PROPOSAL.md, Section 10) |
| **Scoring engine** | 100% deterministic rules | Deterministic rules as a safety floor, with an optional, separately validated ML risk-scoring layer on top (Section 3) |
| **Multi-user / concurrency** | Single browser tab, no concurrency handling | Multi-user, real-time sync across every workstation in the ED; conflict resolution for simultaneous overrides |
| **Deployment** | A single static HTML file opened via `file://` or any static server | Deployed hospital application (on-prem or cloud, per hospital IT policy), likely with a proper backend API and database |
| **Regulatory posture** | Explicitly "demo / concept prototype — not for clinical use" | Would require a defined regulatory strategy (e.g., SaMD classification) and formal clinical validation before any real patient use (see docs/JUDGE_QA.md) |
| **Monitoring cadence** | Manual clock advance (+5m / +15m buttons) for demo control | Real wall-clock time, running continuously and silently in the background |
| **Feedback loop** | Override reasons are logged but not fed back into scoring | A governed process where aggregated override patterns and confirmed outcomes are periodically reviewed by clinical staff and used to retune rule weights or train the ML layer — always with human sign-off, never a silent auto-update |
