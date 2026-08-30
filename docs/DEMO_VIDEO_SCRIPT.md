# PatientTriage.ai — Demo Video Script

**Target length: 2:30–3:00.** Every shot below references a control or screen that actually exists and was tested in `index.html`. No feature described here is aspirational.

Format: faceless screen recording + voiceover + on-screen captions. No webcam required.

---

## 0:00 – 0:20 — Hook

**Screen:** Open on the ED Dashboard (`index.html`, default load state — 18 patients, three priority columns visible).

**Caption:** `PatientTriage.ai — Decision support, not decision replacement.`

**Voiceover:**
> "In an overloaded emergency department, the hardest question isn't who arrived first — it's who needs attention first. And that call has to be made in seconds, with incomplete information, by one nurse managing several patients at once."

---

## 0:20 – 0:45 — The Dashboard

**Screen:** Slow pan/zoom across the three columns (CRITICAL / URGENT / NON-URGENT) and the "Needs assessment — insufficient information" section at the bottom. Hover briefly over the stat strip (Total / Critical / Urgent / Non-urgent / Average waiting / Longest waiting).

**Caption:** `18 synthetic patients. Live-sorted by AI-recommended priority.`

**Voiceover:**
> "PatientTriage.ai is a decision-support console, not a diagnostic tool. It watches every patient in the department, continuously — not just once at check-in — and it always tells a nurse exactly why it recommends what it recommends."

---

## 0:45 – 1:15 — Age-Aware Scoring (Patient #1103, the infant)

**Screen:** Click Patient #1103 ("Fever and poor feeding"). Show the detail page: age "0.7 (pediatric)" badge, vitals tiles (HR 168, RR 44 flagged red), the CRITICAL priority block with score and confidence, and the "Why did PatientTriage.ai recommend this?" panel showing "Respiratory rate — 44/min — critically abnormal for pediatric range."

**Caption:** `Same numbers. Different age. Different urgency.`

**Voiceover:**
> "A heart rate of 168 and a respiratory rate of 44 would be alarming in an adult — and they're just as alarming in an eight-month-old, but for different, age-specific reasons. A single adult-calibrated scoring model would miss that nuance. This system doesn't."

---

## 1:15 – 1:40 — Explainability, Confidence, and Red Flags

**Screen:** Navigate back to Dashboard, click Patient #1110 ("Fall at home, hip pain, unable to bear weight" — 84-year-old, geriatric). Show the "Red flags detected" panel: "Fall while on anticoagulant therapy — bleeding risk," and the URGENT badge despite a low aggregate score (25/100).

**Caption:** `A red flag is never buried under a low score.`

**Voiceover:**
> "This patient's vitals look almost entirely normal. But he's an 84-year-old on a blood thinner who just fell. The system flags that combination as a red flag on its own — and a detected red flag can never be diluted into a 'non-urgent' recommendation, no matter how reassuring the raw numbers look."

---

## 1:40 – 2:10 — Dynamic Re-Triage

**Screen:** Navigate to Patient #1063 ("Fatigue, shortness of breath, leg swelling" — currently URGENT, score 55). Click **"Simulate deterioration — URGENT → CRITICAL (demo)."** Show the resulting orange "Priority recommendation updated" alert banner and the timeline entries updating live (SpO₂ dropping, consciousness changing to "Verbal," new CRITICAL recommendation).

**Caption:** `Triage doesn't stop at arrival.`

**Voiceover:**
> "A patient's condition ten minutes into their wait isn't guaranteed to match their condition at check-in. When new vitals come in — or when this system's own continuous-monitoring watchdog notices a patient has waited too long — it re-runs the full assessment automatically, and it tells staff exactly what changed."

---

## 2:10 – 2:35 — Human Override, Always

**Screen:** Navigate to Patient #1028 ("Chest tightness," known panic disorder). Click **"Change priority,"** select NON-URGENT, type a reason ("Known panic disorder, consistent with prior non-cardiac episodes, ECG unremarkable"), click **"Confirm change."** Show the resulting "Nurse-adjusted" badge and the timeline entry recording the override with its reason.

**Caption:** `The clinician always makes the final call.`

**Voiceover:**
> "Every recommendation can be accepted, changed, or sent back for reassessment — in one click. When a nurse overrides the AI, the reason is captured, and it's visible on the patient's record for good. This system is built to support a decision, never to make one on its own."

---

## 2:35 – 2:50 — Accountability at Scale

**Screen:** Click "Audit Log" in the top nav. Scroll briefly through entries showing a mix of `AI` (initial recommendations), `System` (auto-flagged reassessments), and `Nurse` (override) actor badges. Then click "Simulate 3× Surge" on the dashboard and show the patient count jump (e.g., 18 → 54) while the queue stays correctly sorted.

**Caption:** `Every decision, logged. Every surge, handled.`

**Voiceover:**
> "Every AI recommendation, every system-triggered reassessment, and every human override is written to a single, hospital-wide audit trail — because a recommendation that can't be reviewed afterward isn't one a hospital can trust. And when volume triples during a surge, the same logic keeps working, at scale."

---

## 2:50 – 3:00 — Closing

**Screen:** Return to the Dashboard. Hold on the "AI does / AI does not" panel at the bottom of the screen.

**Caption:** `PATIENTTRIAGE.AI — Decision support, not decision replacement.`

**Voiceover:**
> "PatientTriage.ai doesn't diagnose, and it doesn't decide. It watches, it explains, it escalates when it isn't sure — and it always leaves the final call where it belongs: with the clinician."

**End screen (static, 3 seconds):**
```
PATIENTTRIAGE.AI
Decision support, not decision replacement.
Accenture Innovation Challenge 2026 — Round 2
DEMO / CONCEPT PROTOTYPE — NOT FOR CLINICAL USE
```

---

## Production Notes

- All screen recordings should be captured directly from `index.html` running locally — no mockups, no slides standing in for real UI.
- Recommended: 1440×900 or 1920×1080 browser window, cursor highlighting enabled, no browser chrome/bookmarks bar visible.
- Suggested tools: OBS Studio or QuickTime Screen Recording (macOS) for capture; any straightforward voiceover recording (e.g., a USB mic + Audacity, or a natural-sounding TTS voice) for narration. Keep the narrator voice measured and professional — this is a clinical safety tool, not a consumer app.
- Captions should appear as simple, clean lower-third text — avoid busy animation given the seriousness of the subject matter.
- Do not add background music that competes with narration; if used at all, keep it subtle and low in the mix.
