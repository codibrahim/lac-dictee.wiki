# Minimum Viable Product (MVP)

> Architecture Defense — April 24, 2026

---

## Pitch

> **LacDictee helps French teachers automatically correct handwritten dictée exercises using AI.**
>
> We turn a 2-hour correction task into a 2-minute review.

---

## Business Overview

| Category | Answer |
|---|---|
| **WHO** (Customer) | French teachers (primary), tutors and parents (secondary) |
| **WHY** (Problem) | Teachers spend hours manually correcting dictée: reading handwriting, comparing with the original text, giving feedback |
| **WHAT** (Solution) | AI-powered system that reads handwritten dictée, detects errors, and generates corrections, feedback, and a suggested grade |
| **HOW** (Workflow) | Teacher uploads reference text + student paper → OCR + AI analysis → corrected text, error breakdown, suggested grade |
| **VALUE** (Impact) | Saves time, reduces workload, improves consistency, provides structured feedback |

---

## Business Model

### Customers & Market

| Segment | Description |
|---|---|
| Primary | French teachers — schools, language classes |
| Secondary | Tutors, parents |
| Market | EdTech + Language Learning — growing demand for AI-powered education tools |

### Revenue

| Model | Details |
|---|---|
| Freemium | Free tier for individual teachers |
| Subscription | Monthly / yearly plan |
| School Licensing | Future: institution-wide access |

### Go-To-Market

- Teacher communities (Slack, LinkedIn, Facebook groups)
- Direct outreach to schools
- Demo-based adoption
- Content marketing (teaching resources, dictée tips)

### Organization

- **MVP stage**: Solo founder
- **Future**: AI engineer, frontend developer, education domain expert

### Value in Numbers

| Metric | Before LacDictee | After LacDictee |
|---|---|---|
| Time per student | 1–2 hours/week | 2–5 minutes |
| Time saved | — | Up to 80–90% |

---

## SWOT Analysis

![SWOT Analysis](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/SWOT_analysis.png)

| | |
|---|---|
| **Strengths** | AI-powered automation (OCR + LLM), solves a real teacher pain point, saves significant time, teacher-focused design |
| **Weaknesses** | Handwriting recognition accuracy can vary, early-stage product, requires quality input images, dependency on AI APIs |
| **Opportunities** | Growing EdTech & AI adoption, expansion to other languages, integration with schools / LMS, increasing demand for teacher productivity tools |
| **Threats** | Competition from large platforms (e.g. Duolingo), data privacy concerns, AI cost & scalability, resistance to new tools in education |

---

## MVP Scope

> **Core principle:** One dictée → One student → Automated analysis

### What MVP Proves

> "Show that AI can read and evaluate a dictée."

### What MVP Does NOT Include

| Out of scope | Reason |
|---|---|
| Multi-user system | Not needed to prove the concept |
| Login / auth | Adds complexity, no value at this stage |
| Database complexity | Simple session state is sufficient |
| Classroom dashboard | Sprint 2+ feature |
| Perfect accuracy | Good enough is the goal |
| Mobile app | Web-first |

---

## 4-Day MVP Plan

### Day 1 — Input & Setup
**Goal:** Accept data from the teacher

- Teacher enters reference text
- Student uploads handwritten image
- Simple Streamlit UI

**Output:** System receives input correctly

---

### Day 2 — OCR (critical)
**Goal:** Convert handwriting to text

- Claude Vision OCR on student image
- Output: `student_text` (string)

**Demo moment:** *"We can read handwritten dictée"*

---

### Day 3 — AI Comparison
**Goal:** Find the differences

- Compare reference text vs student text via LLM
- Detect: spelling errors, missing words, grammar issues

**Output:** Error list

---

### Day 4 — Feedback + Demo
**Goal:** The "wow effect"

- AI generates feedback and grade suggestion
- Simple results screen: upload → result

**Final demo:** One complete flow, no crashes

---

## Definition of Done

- [ ] Image upload works
- [ ] OCR extracts text
- [ ] AI comparison runs
- [ ] Errors displayed
- [ ] Feedback generated
- [ ] Demo does not crash

---

## Pitch Deck — 3 Slides

### Slide 1 — Problem & Solution

> *"LacDictee is an AI-powered tool that helps French teachers automatically correct handwritten dictée exercises.
> Teachers currently spend hours doing this manually — our goal is to reduce that to just a few minutes."*

- **Problem:** Time-consuming manual correction
- **Solution:** AI automation (OCR + LLM)
- **Impact:** Up to 90% time saved

---

### Slide 2 — Business Model

> *"We target French teachers and language schools.
> We reach them through communities and direct outreach.
> Our model is freemium with subscription plans.
> The key value is saving time while improving consistency."*

- **Customer:** French teachers, schools, tutors
- **Market:** EdTech + Language Learning
- **Revenue:** Freemium + subscription
- **Go-to-market:** Teacher communities, direct outreach

---

### Slide 3 — SWOT

> *"Our strength is solving a real problem with AI.
> Our biggest challenge is handwriting accuracy.
> But the opportunity is huge with growing AI in education.
> And we must stay aware of competition and privacy concerns."*

See [SWOT diagram above](#swot-analysis).

---

## Demo Script

> *"This is the first MVP of LacDictee. It focuses on one core workflow: reading and correcting a handwritten dictée using AI."*

1. Open the app
2. Upload reference text (or paste it)
3. Upload student handwriting photo
4. Show the error list and grade
5. Show the accuracy test results: **2/2 passed**, 100% recall on dictee_1

**Key message teachers want to hear:**
> "Does this actually reduce my workload?"
