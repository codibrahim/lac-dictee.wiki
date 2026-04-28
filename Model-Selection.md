# Model Selection

> Full rationale: [docs/architecture/model-selection.md](https://github.com/codibrahim/lac-dictee/blob/main/docs/architecture/model-selection.md)

---

## Active Model Stack

### OCR — Handwriting → Text

| Priority | Model | Provider | How | Cost | Status |
|---|---|---|---|---|---|
| 1 | **Claude Vision** `claude-haiku-4-5` | Anthropic API | Cloud | Paid | ⏭️ Sprint 2 — best for real handwriting |
| 2 | **Infinity-Parser-7B** | HuggingFace Space | Cloud | Free | ✅ Demo — primary OCR |
| 3 | **Tesseract** | Local | On-device | Free | ✅ Last resort fallback |

### Correction — Errors + Grade

| Priority | Model | Provider | How | Cost | Status |
|---|---|---|---|---|---|
| 1 | **Claude Sonnet 4.6** `claude-sonnet-4-6` | Anthropic API | Cloud | Paid | ⏭️ Sprint 2 — highest accuracy |
| 2 | **Llama 3.3 70B** `llama-3.3-70b-versatile` | Groq API | Cloud | Free | ✅ Demo — primary correction |
| 3 | **Mistral** | Ollama | On-device | Free | ✅ Offline / dev only |
| 4 | **Gemma-2-9B** | HuggingFace Space | Cloud | Free | ✅ Last resort fallback |

### Flows

| Stage | OCR | Correction |
|---|---|---|
| **Demo (Sprint 1)** | Infinity-Parser-7B | Groq Llama 3.3 70B |
| **Production (Sprint 2+)** | Claude Vision | Claude Sonnet 4.6 |

![Model Selection](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/ModelSelection.png)

![OCR Models](https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/OCR_model_huggingface.png)

---

## OCR

**Current:** pytesseract (Sprint 1)  
**Planned:** Claude Vision API (Sprint 2)

### olmOCR-bench Top Models (Apr 2026)

| Rank | Model | Score |
|------|-------|-------|
| 1 | Infinity-Parser2-Pro | 86.7 |
| 2 | chandra-ocr-2 | 85.9 |
| 3 | dots.mocr | 83.9 |
| 7 | Falcon-OCR | 80.3 |
| — | pytesseract (est.) | ~55–65 |

<img width="1000" height="778" alt="OCR_model_huggingface" src="https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/research/OCR_model_huggingface.png" />

Source: [Benchmark Leaderboard Race](https://huggingface.co/spaces/davanstrien/benchmark-race)

---
Modern vision LLMs outperform rule-based OCR engines by 20–30 points on document understanding. For handwritten text, the gap is even larger.

**→ Claude Vision chosen** because it is already integrated (no extra API key), handles French accents natively, and eliminates the system `tesseract` dependency.

---

## LLM

**Selected: Claude claude-sonnet-4-6 (Anthropic)**

| Model | French | JSON | Cost/correction | Notes |
|-------|--------|------|-----------------|-------|
| **claude-sonnet-4-6** | ✅ Excellent | ✅ Excellent | ~$0.003 | **Selected** |
| GPT-4o | ✅ Excellent | ✅ Good | ~$0.003 | Comparable, 2nd API key |
| claude-haiku-4-5 | ✅ Good | ✅ Good | ~$0.0005 | Fallback |
| GPT-4o-mini | ⚠️ OK | ⚠️ Verbose | ~$0.0002 | Demo risk |

**Why Claude over GPT-4o:**
- Already integrated — no second billing account
- More consistent structured JSON output
- Prompt caching: system prompt cached → ~80% cost reduction for repeated corrections
- Better nuanced French grammar understanding

**Why not RAG:**
The dictation library is a small fixed dataset. Simple JSON dropdown is sufficient. No vector database overhead needed.

---

## Cost Estimate

| Volume | Model | Cost/day |
|--------|-------|----------|
| 50 corrections | claude-sonnet-4-6 | ~$0.15 |
| 200 corrections | claude-sonnet-4-6 | ~$0.60 |
| 50 corrections | claude-haiku-4-5 | ~$0.025 |

At freemium MVP scale (10 free/month × 100 teachers): **~$0.03/month**
