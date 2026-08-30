# PatientTriage.ai

**AI-powered decision support for emergency department triage — decision support, not decision replacement.**

Accenture Innovation Challenge 2026 — Round 2 Prototype Submission
Problem Track 2: *PatientTriage.ai*

> 🚧 **DEMO / CONCEPT PROTOTYPE — NOT FOR CLINICAL USE.** All patient data is synthetic. This is not a medical device and has not been clinically validated. See [Prototype Limitations](#prototype-limitations) and [docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md).

---

## Project Overview

When an emergency department is overwhelmed, patient sequencing depends heavily on one nurse's judgment under time pressure, and mis-prioritization can cost lives. PatientTriage.ai is a decision-support console that helps ED staff prioritize and route patients as they arrive — using only the information realistically available in the first few minutes after arrival — while keeping the clinician firmly in control of every decision.

This repository contains a fully interactive, self-contained working prototype (no build step, no backend, no internet dependency) plus the supporting business proposal, architecture documentation, and demo materials required for Round 2.

## Problem Statement

*(From the official Accenture Innovation Challenge Round 1 & Round 2 briefs)*

> When a hospital emergency department is overwhelmed, patient sequencing depends heavily on one nurse's judgment under pressure — and mis-prioritization can cost lives. Design a patient triage assistant: an AI-powered decision-support tool that helps hospital staff prioritize and route patients as they arrive, reducing waiting times without replacing clinical judgment.

Round 2 sharpens this with real-world complexity: age-dependent vital sign interpretation, asymmetric costs of under- vs. over-triage, uneven data availability across patients, surge conditions, and the need for a reviewable, auditable, regulation-aware system.

## Solution Overview

PatientTriage.ai is a rule-based, fully explainable triage decision-support engine wrapped in an emergency-department-style operational dashboard. For every patient, it:

1. Computes an **AI priority score (0–100)** and a **three-tier priority recommendation** (CRITICAL / URGENT / NON-URGENT) from vitals, symptoms, age, history, and consciousness level.
2. Always attaches an **explicit confidence indicator** — never a bare score.
3. Explains **why** — every contributing factor is listed in plain language.
4. Surfaces **red flags** as a distinct, named category.
5. Recommends **routing**, never auto-routes.
6. **Refuses to guess** when critical data (SpO₂ and respiratory rate) is missing — it says so, explicitly.
7. **Escalates rather than downgrades** whenever it is uncertain, because under-triage is categorically worse than over-triage.
8. Continues watching every waiting patient and re-triages automatically when their condition or wait time changes.
9. Always defers the final call to a human, with every override captured and logged.

## Key Features

| Feature | What it demonstrates |
|---|---|
| **Age-banded vital sign scoring** (pediatric / adult / geriatric) | A single adult-calibrated scoring model is a known silent safety risk; thresholds for HR, RR, BP, and fever are evaluated per age band |
| **Explicit confidence indicator on every recommendation** | Never returns a bare score — confidence is reduced for missing vitals, zero patient history, and ambiguous presentations |
| **Escalate-under-uncertainty safety bias** | Low confidence near a tier boundary raises the priority, never lowers it |
| **Red-flag safety floor** | A detected red flag can never be diluted into a NON-URGENT classification, regardless of aggregate score |
| **"Insufficient information" gate** | When SpO₂ and respiratory rate are both missing, the system explicitly declines to recommend a priority rather than fabricating one |
| **Explainable AI panel** | Every recommendation lists its contributing factors, in the units and language a nurse actually uses |
| **Dynamic re-triage** | Updating a patient's vitals re-runs the engine and shows exactly what changed, with a visible "priority updated" alert |
| **Continuous monitoring watchdog** | Waiting patients are automatically re-checked against configurable, per-priority waiting-time thresholds and flagged for reassessment — independent of any nurse action |
| **Human override, always** | Accept / Change Priority / Request Reassessment controls on every patient; overrides require a reason and are logged |
| **Hospital-wide audit log** | Every AI recommendation, re-triage, system-triggered flag, and clinician override is recorded in an append-only trail, timestamped and attributed to an actor (AI / Nurse / System) |
| **Zero-history vs. returning-patient modeling** | ~40% of the seeded roster are first-time patients with no prior record; confidence is adjusted accordingly |
| **Simulated 3× surge** | One click triples the patient census to demonstrate behavior under a mass-casualty / high-volume scenario |
| **18 synthetic patient scenarios** | Covering critical, urgent, and non-urgent cases; pediatric and geriatric edge cases; an explicitly ambiguous presentation; trauma, stroke, anaphylaxis, and psychiatric-context cases |

## How to Run the Prototype Locally

No installation, no build step, no server required.

1. Download or clone this repository.
2. Open `index.html` directly in any modern desktop browser (Chrome, Edge, Firefox, Safari).

That's it. The entire application — UI, triage engine, and 18 synthetic patient records — is self-contained in a single HTML file with no external dependencies (no CDN calls, no network requests). It works fully offline, which also means **no patient data ever leaves the browser tab** — nothing is transmitted or persisted anywhere.

Optional: for a locally-served version instead of `file://`, run any static file server from the project root, e.g.:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

### A 90-second guided tour

1. **ED Dashboard** — see 18 synthetic patients auto-sorted into CRITICAL / URGENT / NON-URGENT columns, plus a "Needs assessment" section for patients with insufficient data.
2. Click **Patient #1103** (an 8-month-old infant) to see age-banded pediatric vital scoring in action.
3. Click **Patient #1110** (an 84-year-old fall patient on anticoagulants) to see a red flag correctly overriding an otherwise-low aggregate score.
4. Click **Patient #1063**, then **"Simulate deterioration — URGENT → CRITICAL (demo)"** to see dynamic re-triage and the priority-change alert.
5. On any patient, try **Change Priority** to log a clinician override with a reason.
6. Click **+15m** a few times on the dashboard to watch the continuous-monitoring watchdog auto-flag patients who have waited too long.
7. Click **Audit Log** to see every one of the above actions recorded in the hospital-wide trail.
8. Click **Simulate 3× Surge** to see the dashboard handle triple the normal patient volume.

## Prototype Limitations

This is a Round 2 competition prototype, not a production system. It is deliberately scoped:

- **The triage logic is a transparent, deterministic, rule-based demo engine — not a trained or clinically validated machine learning model.** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for exactly which parts are rule-based vs. where an ML/LLM component would plausibly sit in a production system.
- **No real hospital system integration** (EHR, bed management, staff rosters). See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the intended integration approach.
- **No persistence.** All data lives in browser memory for the session and resets on reload — appropriate for a demo, not for a real audit trail (see [docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md)).
- **The three-tier priority scale (CRITICAL / URGENT / NON-URGENT) is a deliberate simplification** of standard 5-level frameworks (e.g., ESI). See [docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md) for the mapping and rationale.
- **Symptom detection uses keyword matching**, not clinical NLP — it does not understand negation (e.g., "no chest pain") beyond the specific safeguards added during testing (see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)). A production system would need a proper clinical NLP or structured-entry approach.
- **No real clinical validation has been performed or claimed.** See [docs/JUDGE_QA.md](docs/JUDGE_QA.md) for how this would actually need to be validated before any real-world pilot.

## Safety / Human-in-the-Loop Principle

**"Decision support, not decision replacement."** This principle is enforced structurally, not just stated:

- The AI **never** auto-routes, auto-treats, or auto-closes a case — every recommendation requires a clinician action (Accept / Change / Request Reassessment).
- The AI **never diagnoses** — it identifies "potentially concerning indicators" and recommends a priority, explicitly labeled as an AI-generated score, not a medical diagnosis.
- When confidence is low, the system is tuned to **escalate, never downgrade** — the asymmetric cost of a missed critical case is treated as a first-class design constraint, not an afterthought.
- When it doesn't have enough information, it **says so explicitly** rather than guessing.
- Every override is captured with an optional reason and is permanently visible on the patient's timeline and the hospital-wide audit log.

## Synthetic-Data Disclaimer

All 18 patient records in this prototype are entirely fictional, generated for demonstration purposes only. No real patient data, real hospital data, or personally identifiable information is used anywhere in this repository. Any resemblance to real individuals is coincidental.

## Round 2 Requirement Coverage

| Round 2 requirement | Status | Where |
|---|---|---|
| 15–20 simulated patient records | ✅ 18 seeded records | `index.html` → `Store.seed()` |
| Ambiguous presentation | ✅ Patient #1097 | Explicitly tagged `ambiguous: true` |
| Pediatric and geriatric cases | ✅ Patients #1103 (infant), #1034 (child), #1063 / #1005 / #1110 (geriatric) | Age-banded engine |
| Zero-history / first-time patient | ✅ 8 of 18 patients have `hasHistory: false` | Patient detail badge |
| Simulated 3× surge | ✅ "Simulate 3× Surge" button | Triples current census |
| Explicit confidence indicator | ✅ Every recommendation shows a % and a label | Never a bare score |
| Clinician override + audit-log entry | ✅ Change Priority / Accept / Request Reassessment | Logged to patient timeline + global Audit Log |
| Escalation under uncertainty | ✅ Explicit rule, never downgrades | See `TriageEngine.evaluate()` |
| Continuous monitoring of waiting patients | ✅ `Monitor.check()` runs on every clock tick | Auto-flags on threshold breach |
| Reassessment on wait time or worsening vitals | ✅ Both paths implemented | Watchdog + manual re-triage |
| Patient data protection / regulatory note | ✅ Assumed HIPAA (US); no data leaves the browser | See [docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md) |
| Explainable recommendations | ✅ "Why did PatientTriage.ai recommend this?" panel | Factor-by-factor breakdown |
| Hospital-wide audit trail | ✅ Dedicated Audit Log screen | Append-only, timestamped, actor-attributed |

Full detail in [docs/JUDGE_QA.md](docs/JUDGE_QA.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Repository Structure

```
PatientTriage.ai/
│
├── index.html                      # The complete working prototype (single file, no build step)
├── README.md                       # This file
├── LICENSE                         # MIT license + non-clinical-use notice
│
├── docs/
│   ├── BUSINESS_PROPOSAL.md        # Problem framing, solution design, business case, roadmap
│   ├── ARCHITECTURE.md             # System architecture, data flow, rule-based vs. AI/ML components
│   ├── ASSUMPTIONS.md              # All explicit assumptions (jurisdiction, triage model, age bands, etc.)
│   ├── DEMO_VIDEO_SCRIPT.md        # Shot-by-shot script for the demo video, based only on real functionality
│   └── JUDGE_QA.md                 # Anticipated judge questions and concise, honest answers
│
└── demo/
    └── DEMO_FOLDER_README.md       # Notes on the demo video deliverable (see file for status)
```

## Team DS

Accenture Innovation Challenge 2026 — Round 2 submission. See competition portal for team registration details.
