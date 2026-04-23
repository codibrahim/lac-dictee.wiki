# Sprint 1 — MVP

**Dates:** April 20 – April 27, 2026
**Goal:** End-to-end working MVP

## Sprint Goal
> By April 27, a teacher can upload a photo of a handwritten French dictation and receive a structured error report with a score.

## Issues
- #2 Project setup ✅
- #3 OCR: Image upload and text extraction ✅
- #4 AI correction: Claude vs correct text ✅
- #5 UI: Error report display ✅

## Definition of Done
- [x] `streamlit run app.py` launches without errors
- [x] Upload photo → OCR text appears
- [x] Enter correct text → Claude returns error report
- [x] Error report shows: score, errors, types, explanations
- [x] All credentials in `.env`
- [x] Tests pass (`pytest tests/` — 25 passed)
- [x] PR merged to `main`

## Sprint 1 Bonus (delivered ahead of schedule)
- [x] Visual error annotation — student text with red/green word markup
- [x] Original image overlay — teacher red-pen view
- [x] PDF export (`fpdf2`)
- [x] SQLite persistence + correction history sidebar
- [x] Free AI fallbacks (Groq, Gemma-2-9B, Infinity-Parser-7B)
- [x] CI pipeline (GitHub Actions)

## Classroom Deliverable (Apr 27)
Problem Statement · Lean Canvas · Technical Blueprint · Pitch Deck (3–5 slides)

**Status:** ✅ Delivered — [Wiki → Deliverables](Deliverables)
