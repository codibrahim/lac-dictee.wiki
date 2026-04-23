# Classroom & Sprint

> Powercoders Bootcamp — Week 5–7 schedule, deliverables, and sprint tracker for LacDictée.

---

## Classroom Schedule

| Week | Dates | Deliverable | Due |
|------|-------|-------------|-----|
| Week 5 | Apr 21 – Apr 27 | Problem Statement · Lean Canvas · Technical Blueprint · Mockup · Pitch Deck (3–5 slides) | Apr 27 |
| Week 6 | Apr 28 – May 4 | Functional MVP · README · Triage Log · Updated DoD | May 4 |
| Week 7 | May 5 – May 11 | Final Pitch Deck · Security Audit Checklist · 300-word Reflection · Live Demo | May 11 |

---

## Evaluation Axes (Week 7)

1. Problem/Solution Fit
2. Technical Robustness (edge cases handled)
3. User Experience (intuitive for non-technical teachers)
4. Security & Ethics (no PII leaks, no exposed keys)
5. Performance (fast and reliable)
6. The Pitch (compelling impact story)

---

## Project Brief

- **Solo project** — one developer, three sprints, three weeks
- **Graduation demo:** May 11, 2026 — live in front of class + coaches
- **Key constraint:** Happy Path must work 100% during demo
- **Pitch story:** "Teachers spend 4 hours/week correcting dictations — LacDictée eliminates that"

---

## Sprint 1 — MVP

**Dates:** April 20 – April 27, 2026
**Status:** ✅ Done

**Goal:** By April 27, a teacher can upload a photo of a handwritten French dictation and receive a structured error report with a score.

| Issue | Task | Status |
|-------|------|--------|
| #2 | Project setup | ✅ |
| #3 | OCR: Image upload and text extraction | ✅ |
| #4 | AI correction: Claude vs correct text | ✅ |
| #5 | UI: Error report display | ✅ |

**Definition of Done:**
- [x] `streamlit run app.py` launches without errors
- [x] Upload photo → OCR text appears
- [x] Enter correct text → Claude returns error report
- [x] Error report shows: score, errors, types, explanations
- [x] All credentials in `.env`
- [x] Tests pass (`pytest tests/` — 25 passed)
- [x] PR merged to `main`

**Bonus (delivered ahead of schedule):**
- [x] Visual error annotation — student text with red/green word markup
- [x] Original image overlay — teacher red-pen view
- [x] PDF export (`fpdf2`)
- [x] SQLite persistence + correction history sidebar
- [x] Free AI fallbacks (Groq, Gemma-2-9B, Infinity-Parser-7B)
- [x] CI pipeline (GitHub Actions)

---

## Sprint 2 — PDF Export + Multi-Student

**Dates:** April 28 – May 4, 2026
**Status:** ⏳ In progress

**Goal:** Persist data, export PDFs, support multiple students.

| Issue | Task | Status |
|-------|------|--------|
| #6 | Export: Download error report as PDF | ⏳ |
| #7 | Multi-student: Save and manage students | ⏳ |

**Classroom Deliverable (May 4):** Functional MVP · README · Triage Log · Updated DoD

---

## Sprint 3 — Dashboard + Pitch

**Dates:** May 5 – May 11, 2026
**Status:** ⏳ Planned

**Goal:** Class analytics, dictation library, graduation-ready demo.

| Issue | Task | Status |
|-------|------|--------|
| #8 | Teacher dashboard: class overview and analytics | ⏳ |
| #9 | Dictation library: pre-loaded French texts by level | ⏳ |

**Classroom Deliverable (May 11):** Final Pitch Deck · Security Audit Checklist · 300-word Reflection · Live Demo
