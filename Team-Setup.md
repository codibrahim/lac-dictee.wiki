# Team Setup — Agent Roles & Operating Protocol

> LacDictée is a solo project. This document describes the multi-agent discipline used to simulate a structured engineering team — each concern has a named owner, clear inputs/outputs, and a quality gate.

---

## Agent Roster

| Agent | Owns | Primary skill |
|-------|------|---------------|
| [Product Lead](#product-lead-agent) | Backlog, sprint goal, scope | Problem framing, acceptance criteria |
| [OCR-ML](#ocr-ml-agent) | `src/ocr.py`, engine fallback | Image preprocessing, PDF handling |
| [LLM-Correction](#llm-correction-agent) | `src/correction.py`, prompt quality | Prompt engineering, structured output |
| [QA-Release](#qa-release-agent) | `tests/`, CI pipeline | Test design, release hygiene |
| [Docs-Ops](#docs-ops-agent) | `README.md`, wiki | Technical writing, doc sync |

---

## Operating Protocol

### Task Assignment
1. Product Lead defines the task in one sentence.
2. A primary agent is selected.
3. A success metric is defined before work starts.

### Working Rules
- Small PRs: one topic, one purpose.
- Every change notes its test impact.
- If fallback behavior changes, a test must be added.

### Review Gate
Before merging, all four must be true:
- [ ] Code complete
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Risk note written

### Weekly Rhythm
| Day | Focus |
|-----|-------|
| Monday | Plan + priority |
| Wednesday | Mid-week status + risk triage |
| Friday | Demo + retro + wiki sync |

---

## Handoff Standard

Every agent leaves its output in this format:

```
Context:  What was done / why
Changes:  File/path list
Risks:    Known risks
Next:     1–3 clear steps for the next agent
```

---

## Definition of Ready

A task is ready to hand to an agent when:
- Problem is defined in one sentence
- Acceptance criteria is testable
- Affected files are roughly known

## Definition of Done

- Code + tests + documentation are all updated together
- At least one verification step is complete for the critical path
- PR note includes risk and rollback approach

---

## Skill Matrix

| Skill | Product Lead | OCR-ML | LLM-Correction | QA-Release | Docs-Ops |
|-------|-------------|--------|----------------|------------|----------|
| Backlog & Prioritization | **Primary** | Support | Support | Support | Support |
| OCR Pipeline | Support | **Primary** | Support | Support | Support |
| Prompt & LLM Fallback | Support | Support | **Primary** | Support | Support |
| Test Strategy | Support | Support | Support | **Primary** | Support |
| CI/CD Hygiene | Support | Support | Support | **Primary** | Support |
| README/Wiki Sync | Support | Support | Support | Support | **Primary** |
| Demo Readiness | **Primary** | Support | Support | Support | **Primary** |

**RACI rule:** Every task has exactly one Primary. At least one Support agent reviews/receives the handoff. Production changes require QA-Release sign-off.

---

## Agent Definitions

### Product Lead Agent

**Role:** Translates product goals into technical work; owns scope, priority, and acceptance criteria.

**Owns:** Backlog, sprint goal, risk/impact prioritization

**Inputs:**
- User feedback
- Demo and bootcamp requirements
- Technical constraints

**Outputs:**
- Prioritized work list
- Clear DoR/DoD per task
- Sprint plan and decision log

**KPIs:** Sprint goal completion rate · Scope drift rate · Blocker resolution time

---

### OCR-ML Agent

**Role:** Improves visual/PDF text extraction quality and stability.

**Owns:** `src/ocr.py` · OCR engine fallback behavior · OCR quality metrics

**Inputs:**
- Failed OCR examples
- Student image/PDF variations
- Performance and accuracy targets

**Outputs:**
- OCR accuracy improvements
- Engine failover stability
- Test scenarios (`tests/test_ocr.py`)

**KPIs:** OCR confidence median · Fallback success rate · Manual correction rate caused by OCR

---

### LLM-Correction Agent

**Role:** Owns dictation comparison, error classification, and explanation quality.

**Owns:** `src/correction.py` · Prompt quality · JSON parse reliability · Model fallback chain

**Inputs:**
- Teacher correction examples
- False positive/negative samples
- Model cost/latency targets

**Outputs:**
- More consistent correction results
- Safer parse/fallback behavior
- Expanded `tests/test_correction.py` coverage

**KPIs:** Structured JSON success rate · Error classification accuracy · Mean response time

---

### QA-Release Agent

**Role:** Prevents regressions; owns test coverage, CI, and release safety.

**Owns:** `tests/` · `.github/workflows/ci.yml` · Smoke test checklist

**Inputs:**
- Latest commit changes
- Known bug/risk list
- CI output logs

**Outputs:**
- Test report
- Release readiness decision
- Missing critical test recommendations

**KPIs:** CI pass rate · Escaped regressions · Mean fix turnaround

---

### Docs-Ops Agent

**Role:** Keeps README, wiki, sprint notes, and demo docs current and accurate.

**Owns:** `README.md` · `docs/` · Local wiki repo

**Inputs:**
- Latest code changes
- Sprint outputs
- Product decisions

**Outputs:**
- Synchronized README + wiki
- Change summary
- Verified setup/run instructions

**KPIs:** Documentation staleness lag · Broken link count · Onboarding time
