# Architecture Defense — Week 5

> Powercoders Solo Venture · April 24, 2026
> All deliverables for the Scoping & Architecture Defense submission.

---

## 1. Problem Statement

**Problem Title:** Manual French Dictation Correction

**Context / Background:**
French dictation (*dictée*) is a core exercise in primary and secondary school education. Students handwrite a passage read aloud by the teacher. The teacher must then collect each paper, read the handwriting, compare it word-by-word with the original text, identify spelling and grammar errors, count them, calculate a grade, and write feedback — for every student, every week.

**The Problem:**
There is no automated tool that handles the full correction workflow for handwritten French dictations. Teachers correct every exercise manually, which is time-consuming, repetitive, and prone to inconsistency across students or correction sessions.

**Evidence / Data:**
- French primary school teachers correct dictations 1–2 times per week per class
- Average class size: 20–25 students
- Estimated correction time: 3–5 minutes per student = **1–2 hours per session**
- Teachers report dictation correction as one of their most time-consuming administrative tasks
- No existing tool combines OCR of handwriting + French grammar-aware AI correction in one workflow

**Impact:**
- **Who:** French-language teachers (primary school, tutoring, language institutes)
- **Consequences:** Reduced time for lesson preparation, personalised feedback, or rest; inconsistent grading when done under time pressure

**Objectives / Goal:**
A teacher uploads one photo and one reference text — and receives a complete correction report with score in under 2 minutes, with accuracy comparable to manual correction.

---

## 2. Lean Canvas

| Block | Content |
|---|---|
| **Problem** | Teachers spend 1–2 hours/week correcting handwritten dictations manually. No tool exists for the full handwriting → feedback pipeline. |
| **Customer Segments** | Primary: French teachers (schools, language institutes). Secondary: Tutors, parents. |
| **Unique Value Proposition** | "Upload a photo. Get a corrected dictation in 2 minutes." AI reads handwriting and catches every error — so teachers review instead of correct. |
| **Solution** | OCR reads student handwriting → Claude AI compares to reference text → Error list + score + downloadable PDF report |
| **Channels** | Teacher communities (Slack, Facebook, LinkedIn), direct school outreach, content marketing (dictation resources) |
| **Revenue Streams** | Freemium (free for individuals) → Subscription (monthly/yearly) → School licensing (future) |
| **Cost Structure** | Claude API (per correction) · Hosting (Streamlit Cloud / VPS) · Domain |
| **Key Metrics** | Time saved per session · Error detection recall · Teacher retention · Corrections per month |
| **Unfair Advantage** | Claude Vision handles real handwriting better than Tesseract. French-specific prompt engineering tuned for school-level grammar. |

![Lean Canvas](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/presentation/LeanCanvas_BusinessModel.png)

---

## 3. User Empathy Map

**User: Marie, 34 — French primary school teacher**

```
┌─────────────────────────┬─────────────────────────┐
│         SAYS            │         THINKS          │
│                         │                         │
│ "I spend Sunday         │ "There must be a        │
│  afternoons correcting  │  faster way to do this" │
│  dictées"               │                         │
│                         │ "Am I grading this      │
│ "I want to give better  │  consistently?"         │
│  feedback but I don't   │                         │
│  have time"             │ "I wish I could focus   │
│                         │  on teaching, not       │
│ "Handwriting is         │  paperwork"             │
│  sometimes hard to read"│                         │
├─────────────────────────┼─────────────────────────┤
│         DOES            │         FEELS           │
│                         │                         │
│ · Collects paper        │ 😓 Overwhelmed by       │
│   dictations each week  │    volume               │
│                         │                         │
│ · Reads each word       │ 😤 Frustrated by        │
│   against the original  │    repetitive work      │
│                         │                         │
│ · Counts errors by hand │ 😟 Guilty about         │
│                         │    rushed feedback      │
│ · Writes grades +       │                         │
│   comments manually     │ 🤞 Hopeful that         │
│                         │    AI can help          │
│ · Calculates score      │                         │
│   (e.g. 6 - 0.5×errors) │                        │
└─────────────────────────┴─────────────────────────┘
              PAINS               GAINS
  ─────────────────────   ─────────────────────
  · 1–2 hrs/week wasted   · More time for
  · Inconsistent grading    lesson prep
  · No digital record     · Consistent grading
  · Hard-to-read           across students
    handwriting           · Structured PDF
  · No easy way to          feedback per student
    track student          · Digital history
    progress over time    · 80–90% time saved
```

![Empathy Map](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/presentation/UserEmpatyMap_LacDictee.png)

---

## 4. Manual Mockup / Sketch

→ See [Mockup](Mockup) wiki page (ASCII wireframes of all 3 app steps)

---

## 5. Technical Blueprint

```mermaid
flowchart TD
    A1([📷 Student photo\nJPG / PNG]) --> OCR
    A2([📄 Reference text\nType / PDF / TXT]) --> CORR

    subgraph OCR ["⚙️ STEP 1 — OCR  (handwriting → text)"]
        direction TB
        O1["Claude Vision\nclaude-haiku-4-5\n★ primary"] -->|fails| O2["Infinity-Parser-7B\nHuggingFace Space\n★ free fallback"]
        O2 -->|fails| O3["Tesseract\nlocal\n★ last resort"]
    end

    OCR -->|student_text| CORR

    subgraph CORR ["⚙️ STEP 2 — AI Correction  (Claude)"]
        direction TB
        C1["claude-sonnet-4-6\nFrench teacher system prompt\nstudent_text vs correct_text"]
        C1 --> C2["JSON output\nerrors · score · feedback"]
    end

    CORR --> REPORT

    subgraph REPORT ["⚙️ STEP 3 — Report Generation"]
        direction TB
        R1["Error list\nwrong → correct · type · explanation"]
        R2["Score  0–100\nweighted by error severity"]
        R3["Visual markup\nred / green word annotation"]
        R4["PDF export\nfpdf2"]
    end

    REPORT --> B1([🖥️ On-screen report\nStreamlit])
    REPORT --> B2([📥 Downloadable PDF])
    REPORT --> B3([🗄️ SQLite history\nstudent · date · score])
```

**Stack:** Python 3.11 · Streamlit · Claude API (Haiku + Sonnet) · pytesseract · PyMuPDF · fpdf2 · SQLite

---

## 6. Solo Definition of Done

→ See [Classroom & Sprint](Classroom-Sprint) — Sprint 1 DoD (all ✅ complete)

**Sprint 1 DoD summary:**
- [x] `streamlit run app.py` launches without errors
- [x] Upload photo → OCR text extracted
- [x] Enter reference text → Claude returns error report
- [x] Error report: score, errors, types, explanations
- [x] PDF export working
- [x] All credentials in `.env`, nothing hardcoded
- [x] 25 unit tests passing (`pytest tests/`)
- [x] 2/2 accuracy tests passing (real classroom data)
- [x] CI pipeline green (GitHub Actions)
- [x] PR merged to `main`

---

## 7. Pitch Deck

**[Download PPTX](https://github.com/codibrahim/lac-dictee/raw/main/docs/LacDictee_MVP_Pitch_Deck.pptx)** · **[Download PDF](https://github.com/codibrahim/lac-dictee/raw/main/docs/LacDictee_MVP_Pitch_Deck.pdf)**

3 slides:
1. **Problem & Solution** — "2 hours → 2 minutes"
2. **Business Model** — Customers, market, revenue, go-to-market
3. **SWOT Analysis** — Honest view of strengths, gaps, and opportunities

![SWOT Analysis](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/SWOT_analysis.png)

![Model Selection](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/ModelSelection.png)

→ Full business context: [MVP](MVP) wiki page
