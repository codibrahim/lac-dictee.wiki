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

---

## System Architecture: **High Level Design (HLD)**

> Full system: Teacher dashboard · Dictation library · Multi-student · PDF export · Claude Vision OCR

```mermaid
flowchart TD
    Teacher["🧑‍🏫 Teacher\n(Browser)"]

    subgraph UI["Streamlit UI — app.py"]
        Upload["📷 Upload Photo"]
        EditText["✏️ Edit OCR Text"]
        RefText["📝 Reference Text"]
        Dashboard["📊 Teacher Dashboard"]
        Library["📚 Dictation Library"]
        MultiStudent["👥 Multi-Student View"]
    end

    subgraph AILayer["AI Layer — Anthropic"]
        Vision["Claude Vision API\nOCR · French handwriting"]
        Engine["Claude Sonnet 4.6\nCorrection Engine\nerror type · score · explanation"]
    end

    subgraph StorageLayer["Storage"]
        SQLite["SQLite DB\nsessions · students · corrections"]
        DataLib["data/samples/\nA1 · A2 · B1 · B2"]
        PDF["fpdf2\nPDF Report"]
    end

    Teacher -->|upload photo| Upload
    Upload -->|image bytes| Vision
    Vision -->|extracted text| EditText
    EditText -->|student_text| Engine
    RefText -->|correct_text| Engine
    Library -->|select text| RefText
    DataLib -->|reference texts| Library

    Engine -->|CorrectionResult| Dashboard
    Engine -->|CorrectionResult| MultiStudent
    Engine -->|CorrectionResult| SQLite
    Engine -->|CorrectionResult| PDF

    SQLite -->|history| Dashboard
    PDF -->|download| Teacher
    Dashboard -->|view| Teacher
    MultiStudent -->|view| Teacher
```

### Component Responsibilities

| Component | File | Role |
|-----------|------|------|
| Streamlit UI | `app.py` | Entry point, all user interactions |
| Claude Vision | Anthropic API | OCR — reads French handwriting from photo |
| Correction Engine | `src/correction.py` | Compares student vs reference, classifies errors |
| Dictation Library | `src/library.py` | Loads and filters A1–B2 sample texts |
| Session Storage | `src/storage.py` | Persists corrections to SQLite |
| PDF Export | `src/pdf_export.py` | Generates downloadable error report |
| Teacher Dashboard | `app.py` (tab) | History, statistics, multi-student view |

### Data Flow Summary

```
Photo → Claude Vision → OCR text → Correction Engine → Error Report
                                 ↑
                    Reference text (Library or manual input)
                                                        ↓
                                          SQLite · PDF · Dashboard
```

---

## UML — Class Diagram

> Reflects the current codebase (`src/ocr.py`, `src/correction.py`, `app.py`).

```mermaid
classDiagram
    class OCRResult {
        +str text
        +float confidence
        +str warning
    }

    class DictationError {
        +str wrong
        +str correct
        +str type
        +str explanation
    }

    class CorrectionResult {
        +int score
        +int total_words
        +List~DictationError~ errors
        +int error_count
        +dict errors_by_type
    }

    class OCRModule {
        <<src/ocr.py>>
        +preprocess_image(image) Image
        +extract_text_from_image(file) OCRResult
    }

    class CorrectionEngine {
        <<src/correction.py>>
        -Anthropic _client
        -str _SYSTEM_PROMPT
        +correct_dictation(student_text, correct_text) CorrectionResult
    }

    class StreamlitApp {
        <<app.py>>
        +file_uploader()
        +text_area()
        +button()
    }

    class AnthropicAPI {
        <<external>>
        +claude-sonnet-4-6
        +messages.create()
    }

    OCRModule ..> OCRResult : returns
    CorrectionEngine ..> CorrectionResult : returns
    CorrectionResult "1" *-- "0..*" DictationError : contains
    StreamlitApp --> OCRModule : calls
    StreamlitApp --> CorrectionEngine : calls
    CorrectionEngine --> AnthropicAPI : HTTP request
```

### Error Types

| Type | Description | Example |
|------|-------------|---------|
| `spelling` | Wrong letters | `maision` → `maison` |
| `grammar` | Wrong verb form or agreement | `ils mange` → `ils mangent` |
| `accent` | Missing or wrong accent | `eleve` → `élève` |
| `missing_word` | Student skipped a word | — → `le` |
| `extra_word` | Student added a word | `le le` → `le` |
