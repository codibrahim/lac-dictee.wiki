# Architecture

> Full HLD with Mermaid diagrams: [docs/architecture/hld.md](https://github.com/codibrahim/lac-dictee/blob/main/docs/architecture/hld.md)
> Model selection rationale: [docs/architecture/model-selection.md](https://github.com/codibrahim/lac-dictee/blob/main/docs/architecture/model-selection.md)

---

## Sprint 1 MVP Flow

```
Teacher (Browser)
       │
       ▼ Upload JPG/PNG
  Streamlit UI (app.py)
       │
       ▼ Image bytes
  OCR Module (src/ocr.py)
  pytesseract + Pillow
  lang='fra'
       │
       ▼ Extracted text (editable)
  Teacher enters correct text
       │
       ▼ student_text + correct_text
  Correction Engine (src/correction.py)
  Claude claude-sonnet-4-6
       │
       ▼ CorrectionResult JSON
  Streamlit UI
       │
       ▼ Score + Error list + Explanations
  Teacher (Browser)
```

---

## Sprint 2+ Enhanced Flow

```
Teacher (Browser)
       │
       ▼ Upload photo
  Streamlit UI
    ┌──┴──┐
    │     ▼
    │  Claude Vision API  ← NEW: replaces pytesseract
    │  (OCR + French understanding in one call)
    │     │
    ▼     ▼ Extracted text
  Dictation Library
  (JSON — A1/A2/B1/B2)
    │
    ▼ Reference text
  Claude claude-sonnet-4-6
  (Correction engine)
    │
    ├──▶ SQLite DB (session log)
    ├──▶ PDF Export (fpdf2)
    └──▶ Error Report UI
```

---

## OCR Decision

| Option | Handwriting | French | Cost | Setup |
|--------|-------------|--------|------|-------|
| pytesseract (Sprint 1) | ⚠️ ~60% | Needs `fra` pack | Free | System install |
| **Claude Vision (Sprint 2)** | ✅ ~85% | Native | ~$0.003/img | Already integrated |
| Google Cloud Vision | ✅ ~90% | Good | $1.50/1000 | New API key |

**Benchmark reference:** [olmOCR-bench leaderboard](https://huggingface.co/spaces/davanstrien/benchmark-race) — modern vision LLMs score 75–87 vs traditional OCR engines at ~55–65.

→ **Migration to Claude Vision planned for Sprint 2**

---

## LLM Decision

**Selected: Claude claude-sonnet-4-6**

| Model | Quality | JSON | Cost | Verdict |
|-------|---------|------|------|---------|
| **Claude claude-sonnet-4-6** | ✅ Excellent | ✅ Excellent | ~$0.003 | ✅ Selected |
| GPT-4o | ✅ Excellent | ✅ Excellent | ~$0.003 | Comparable, extra key |
| Claude Haiku 4.5 | ✅ Good | ✅ Good | ~$0.0005 | Backup |
| GPT-4o-mini | ⚠️ Good | ⚠️ Verbose | ~$0.0002 | Demo risk |

**Why not ChatGPT:** Equivalent quality but requires separate API key and billing. No architectural advantage. Claude prompt caching reduces cost ~80% for repeated corrections.

---

## File Structure

```
lac-dictee/
├── app.py                    # Streamlit UI — entry point
├── src/
│   ├── ocr.py                # Image preprocessing + text extraction
│   └── correction.py         # Claude AI correction engine
├── tests/
│   ├── test_ocr.py           # 5 tests (mocked)
│   └── test_correction.py    # 6 tests (mocked)
├── data/samples/             # A1–B2 French dictation texts
├── docs/
│   ├── architecture/         # HLD + model selection
│   ├── classroom/            # Powercoders assignments
│   ├── deliverables/         # Week 5/6/7 submissions
│   └── sprints/              # Sprint planning
├── .github/workflows/ci.yml  # GitHub Actions CI
├── .env.example
└── requirements.txt
```

---

## Security

- `ANTHROPIC_API_KEY` in `.env` locally, Streamlit Secrets in production
- `.env` excluded by `.gitignore` — never committed
- Student photos processed in memory — not persisted
- No PII stored (student names optional)
