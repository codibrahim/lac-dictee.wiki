# Data Pipeline & Security

> How LacDictée handles data from upload to storage — and what never leaves the teacher's device.

---

## Data Flow Overview

```
Teacher uploads photo / PDF
         │
         ▼  (in memory only — never written to disk)
   Streamlit session
         │
         ▼
   OCR Engine
   pytesseract / Claude Vision
   extracts text → image DISCARDED
         │
         ▼  (text only from this point)
   Teacher reviews / edits OCR text
         │
         ▼
   Claude API  ←── only student_text + correct_text
   (no image, no student name, no PII)
         │
         ▼
   CorrectionResult (score, errors, explanations)
         │
         ├──▶  UI display
         ├──▶  PDF export (ephemeral, downloaded on demand)
         └──▶  SQLite (data/corrections.db)
                    student_name (optional, plaintext)
                    correct_text
                    student_text
                    score, error_count, errors_json
                    created_at
```

---

## What Is — and Is Not — Stored

| Data | Stored | Where | Notes |
|------|--------|-------|-------|
| Photo / scanned PDF | ❌ Never | — | Held in memory only during session |
| OCR-extracted text | ✅ Yes | SQLite | Plaintext |
| Correct reference text | ✅ Yes | SQLite | Plaintext |
| Error report (JSON) | ✅ Yes | SQLite | Score + error list |
| Student name | ⚠️ Optional | SQLite | Plaintext — teacher's choice |
| Correction date | ✅ Yes | SQLite | Timestamp only |
| API key | ❌ Never | `.env` only | Never committed, never logged |

---

## PII & GDPR Considerations

**Handwriting is personal data.** A student's handwritten text can be linked to an individual — it falls under GDPR Article 4 (personal data) in Swiss/EU jurisdictions.

### Current implementation

- Images are **never persisted** — Streamlit holds the upload in memory; once the session ends, it is gone.
- Student names are **optional** — the field defaults to empty string if left blank.
- Only **extracted text** reaches the database — not the original handwriting.
- Claude API receives **only text** — no image, no student identifier.

### What this means in practice

| Risk | Mitigation |
|------|-----------|
| Photo of student handwriting leaked | ✅ Not stored — in memory only |
| Student identity exposed to Claude API | ✅ Name never sent to any API |
| Student name stored in plain text | ⚠️ Implemented — masking planned (Sprint 3) |
| Corrections linked to identifiable student | ⚠️ Possible if teacher enters full name |

---

## Masking Plan (Sprint 3)

Student names in the database should be masked or pseudonymised before any data export or sharing.

### Proposed approach

```python
# Instead of storing "Marie Dupont"
# store a deterministic pseudonym per teacher session

import hashlib

def mask_name(name: str, salt: str) -> str:
    if not name:
        return ""
    h = hashlib.sha256(f"{salt}:{name}".encode()).hexdigest()[:8]
    return f"student_{h}"
```

- Salt = teacher's session token (never stored)
- Same name always produces same pseudonym within a session
- Pseudonym is meaningless without the salt
- Teacher sees "student_3a7f2b1c" in history instead of a real name

### Acceptance criteria (Sprint 3)
- [ ] Student name masked before writing to SQLite
- [ ] Teacher can optionally assign a label (class code, not real name)
- [ ] Existing records not affected (migration optional)

---

## API Security

### What is sent to Claude

```
SYSTEM: <French language expert prompt — static, cached>
USER:
  STUDENT TEXT:
  <ocr extracted text>

  CORRECT TEXT:
  <teacher's reference text>
```

**Never sent to any external API:**
- The original image
- Student name or any identifier
- Teacher account information
- School or class data

### Prompt caching

The system prompt is static and eligible for Anthropic's prompt caching:
- ~80% cost reduction on repeated corrections
- Cache hit confirmed when `cache_read_input_tokens > 0` in API response

### Fallback chain security

| Engine | Data sent | Auth |
|--------|-----------|------|
| Claude (primary) | Text only | `ANTHROPIC_API_KEY` in `.env` |
| Groq (fallback) | Text only | `GROQ_API_KEY` in `.env` |
| Ollama (fallback) | Text only | Local — no key |
| Gemma via Gradio (fallback) | Text only | No key — public endpoint |

> ⚠️ **Gradio fallback risk:** The Gemma-2-9B public endpoint is unauthenticated. Student text could be logged by the Gradio host. This fallback should be **disabled in production** or replaced with a self-hosted model.

---

## Storage Security

### SQLite file

- Stored at `data/corrections.db` — local to the server
- Listed in `.gitignore` — never committed to the repository
- No encryption at rest (current implementation)
- **Sprint 3 planned:** AES encryption for the database file if deployed to a shared server

### `.env` file

```
ANTHROPIC_API_KEY=sk-ant-...
GROQ_API_KEY=gsk_...
```

- Never committed (`.gitignore` rule: `.env`)
- `.env.example` in repo shows required keys without values
- Rotation policy: rotate if repo is ever made public

---

## Threat Model

| Actor | Capability | Risk | Mitigation |
|-------|-----------|------|-----------|
| Teacher (user) | Full app access | Low | Intended user |
| Anthropic (API) | Receives text payloads | Medium | No PII sent; text-only |
| Groq (fallback API) | Receives text payloads | Medium | Same — text only, no name |
| Gradio public (fallback) | Receives text payloads | High | Disable in production |
| Attacker with file access | SQLite + `.env` | High | Server hardening; encrypt DB at rest (Sprint 3) |
| Accidental git commit | `.env` or `corrections.db` | High | `.gitignore` enforced; CI blocks secrets |

---

## Week 7 Security Audit Checklist

- [x] API keys in `.env`, never hardcoded
- [x] `.env` in `.gitignore`
- [x] Images never persisted to disk
- [x] Student name optional — defaults to empty
- [x] No PII sent to external APIs
- [x] `corrections.db` in `.gitignore`
- [ ] Student name masking / pseudonymisation
- [ ] Gradio fallback disabled or replaced in production
- [ ] Database encryption at rest
- [ ] HTTPS enforced on deployment
- [ ] Session expiry / logout for shared devices
