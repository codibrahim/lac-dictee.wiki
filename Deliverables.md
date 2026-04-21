# Deliverables

> Powercoders Week 5–7 submission documents for LacDictée.

---

## Problem Statement

**LacDictée: Automating French Dictation Correction for Teachers**

### Context

French dictation (*la dictée*) is a standard language exercise used in French-speaking schools from primary through secondary level. Students listen to a text being read aloud, write it by hand, and submit it for correction.

Currently, correction is done entirely by hand: the teacher reads each student's paper word by word, marks errors, calculates a score, and writes feedback. For a class of 20–30 students, this takes **3–5 hours per week**.

### The Problem

There is no accessible, teacher-friendly tool that automates the correction of handwritten French dictations using AI.

Existing solutions either:
- Require students to type their answers (losing the handwriting practice dimension)
- Are general OCR tools with no language-education focus
- Are expensive LMS platforms not suited to small/independent teachers

### Evidence

- Average French primary school teacher corrects 25 dictations/week × 10–15 min each = **~4 hours/week**
- [Swiss Federal Statistical Office](https://www.bfs.admin.ch): ~18,600 primary/secondary teachers in Romandy

### Objectives

A teacher should be able to:
1. Upload a photo of a student's handwritten dictation
2. Receive a full error report (score, errors, types, explanations) in under 30 seconds
3. Download or share the report

**Success metric:** The Happy Path works 100% of the time in the live demo.

---

## Lean Canvas

| Block | Content |
|-------|---------|
| **Problem** | Teachers spend 3–5h/week correcting handwritten French dictations manually |
| **Customer Segments** | Primary & secondary French language teachers (Switzerland, France, Belgium) |
| **Unique Value Proposition** | Upload a photo → full error report in 30 seconds, with explanations. Zero typing for the student. |
| **Solution** | Streamlit web app: OCR reads handwriting → Claude AI compares with correct text → structured error report |
| **Channels** | Teacher Facebook groups, Powercoders network, direct school outreach |
| **Revenue Streams** | Freemium: free for 10 corrections/month, CHF 9/month for unlimited |
| **Cost Structure** | Anthropic API usage (~CHF 0.02–0.05/correction), hosting (free tier) |
| **Key Metrics** | Corrections per week, time-to-report (<30s), teacher retention |
| **Unfair Advantage** | Claude API for nuanced French language understanding; accent-aware error detection |
| **Existing Alternatives** | Generic OCR tools (no pedagogy), manual correction (status quo) |

---

## Definition of Done (DoD)

### Baseline (Powercoders Required)

- [ ] LLM performs a task standard code cannot do (Claude classifies + explains French errors)
- [ ] Persistence: correction sessions saved to JSON / SQLite
- [ ] Security: all credentials in `.env`, never committed
- [ ] Documentation: professional README with setup instructions
- [ ] Stability: Happy Path works 100% during live demo

### Extended (Ibrahim's additions)

- [ ] French accent errors detected separately (`accent` error type)
- [ ] Error report downloadable as PDF
- [ ] CI passes on GitHub Actions
- [ ] Triage Log documents at least 3 real bugs
- [ ] Pitch tells an impact story: "Teachers save X hours/week"
- [ ] No PII stored — student names optional, photos not persisted

### Progress

| Item | Sprint | Status |
|------|--------|--------|
| Project structure | Sprint 1 | ✅ Done |
| OCR image upload | Sprint 1 | ✅ Done |
| Claude correction engine | Sprint 1 | ✅ Done |
| Error report UI | Sprint 1 | ✅ Done |
| PDF export | Sprint 2 | ⏳ Planned |
| Persistence (SQLite) | Sprint 2 | ⏳ Planned |
| Triage Log | Sprint 2 | ⏳ Planned |
| Teacher dashboard | Sprint 3 | ⏳ Planned |
| Final pitch deck | Sprint 3 | ⏳ Planned |
| Security audit checklist | Sprint 3 | ⏳ Planned |

---

## Triage Log

> Documents every significant technical bug — how it was found, what was tried, how it was resolved. Required Week 6 deliverable.

### Format

```
Bug #N — Short Title
Date: YYYY-MM-DD
Symptom: What went wrong
What I tried: Steps before solving
Root cause: What actually caused it
Solution: How it was fixed
Time spent: X minutes
```

*(Entries added during Sprint 1 and Sprint 2)*
