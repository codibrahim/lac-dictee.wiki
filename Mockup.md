# Mockup — LacDictée UI

> LacDictée has a working MVP. The "mockup" is the actual running application.
> Launch: `streamlit run app.py`

---

## Main User Flow

### Step 1 — Upload Photo

```
┌─────────────────────────────────────────────┐
│  🇫🇷 LacDictée                              │
│─────────────────────────────────────────────│
│  Student Name (optional): [____________]    │
│                                             │
│  📷 Upload student's dictation photo        │
│  ┌───────────────────────────────┐          │
│  │  Drag & drop or Browse...     │          │
│  │  JPG / PNG / WEBP             │          │
│  └───────────────────────────────┘          │
└─────────────────────────────────────────────┘
```

---

### Step 2 — OCR + Confirm Text

```
┌─────────────────────────────────────────────┐
│  ✅ Photo uploaded                           │
│  [Image preview shown here]                 │
│                                             │
│  📝 Extracted text (editable):              │
│  ┌───────────────────────────────┐          │
│  │ Le chien mangé du pain...     │          │  ← OCR result, teacher can fix
│  └───────────────────────────────┘          │
│                                             │
│  📖 Correct reference text:                 │
│  ┌───────────────────────────────┐          │
│  │ Le chien mange du pain...     │          │  ← Teacher pastes correct text
│  └───────────────────────────────┘          │
│                                             │
│  [  ✏️ Correct Dictation  ]                 │
└─────────────────────────────────────────────┘
```

---

### Step 3 — Error Report

```
┌─────────────────────────────────────────────┐
│  📊 Results                                 │
│                                             │
│  Score: 85 / 100   Grade: B                 │
│  Errors: 3   Words: 20                      │
│                                             │
│  ──────────────────────────────────────     │
│  #  Wrong      Correct     Type    Why      │
│  1  mangé      mange       grammar Verb...  │
│  2  du pain    le pain     grammar Article  │
│  3  —          —           —       —        │
│  ──────────────────────────────────────     │
│                                             │
│  🖼️ Annotated image (red/green markup)      │
│  [Image with word-level error boxes]        │
│                                             │
│  [  📄 Download PDF Report  ]               │
└─────────────────────────────────────────────┘
```

---

### Sidebar — Correction History

```
┌─────────────────┐
│ 📋 History      │
│─────────────────│
│ 🟢 Marie — 92   │
│ 2026-04-22      │
│─────────────────│
│ 🟡 Paul — 71    │
│ 2026-04-22      │
│─────────────────│
│ 🔴 Luca — 45    │
│ 2026-04-21      │
└─────────────────┘
```

---

## Error Type Legend

| Type | Description |
|------|-------------|
| `spelling` | Wrong letter(s) — e.g. *chein* → *chien* |
| `accent` | Missing or wrong accent — e.g. *ecole* → *école* |
| `grammar` | Wrong verb form, agreement — e.g. *mangé* → *mange* |
| `punctuation` | Missing comma, period, capital |
| `omission` | Word missing entirely |
| `extra` | Extra word inserted |

---

## Tech Behind the UI

```
Teacher browser
     │ HTTPS
     ▼
Streamlit (Python)  ←→  src/ocr.py (pytesseract)
     │                  src/correction.py (Claude claude-sonnet-4-6)
     │                  src/annotation.py (PIL + word boxes)
     │                  src/pdf_export.py (fpdf2)
     │                  src/storage.py (SQLite)
     ▼
data/corrections.db
```

---

> **Note:** Sprint 2 replaces pytesseract with Claude Vision API for better handwriting accuracy (~85% vs ~60%).
