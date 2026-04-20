# Architecture

## MVP Flow

```
Teacher uploads photo
        ↓
   Streamlit UI
        ↓
  OCR (pytesseract)
   French lang pack
        ↓
  Extracted text
        ↓
  Teacher enters
  correct text
        ↓
  Claude API
  (comparison)
        ↓
  Error Report
  (score + details)
```

## File Structure

```
lac-dictee/
├── app.py           # Streamlit UI — main entry point
├── ocr.py           # Image → text extraction
├── correction.py    # Claude API — text comparison + error report
├── requirements.txt
├── .env.example     # ANTHROPIC_API_KEY template
├── .gitignore
└── README.md
```

## Tech Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| UI framework | Streamlit | Pure Python, no frontend needed for MVP |
| OCR engine | pytesseract | Open source, works offline, French support |
| AI model | Claude API | Best in class for text analysis + explanation |
| PDF export | fpdf2 | Lightweight, pure Python |
| Data storage | JSON (MVP) → SQLite later | Simple start, easy to migrate |
