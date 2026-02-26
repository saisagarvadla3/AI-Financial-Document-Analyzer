#  AI Financial Document Analyzer – Debug & Optimization

##  Overview

This project is a **multi-agent financial document analyzer built using CrewAI**.

The original codebase had:

* Deterministic runtime bugs
* Improper agent-tool wiring
* Inefficient, high-token prompts
* Weak error handling

I debugged, refactored, and optimized the system to make it stable and production-ready.

---

#  Bugs Identified & Fixes

## 1️ Agent Initialization Errors

**Issue:** Agents were not properly configured with LLM and tools.
**Fix:** Standardized agent creation and ensured correct dependency injection.

---

## 2️ Tool Registration Issues

**Issue:** Tools were defined but not correctly attached to agents.
**Fix:** Explicitly passed tools during agent initialization and validated execution flow.

---

## 3️ Environment Variable Failures

**Issue:** Application crashed if API key was missing.
**Fix:** Added environment validation and proper error messages.

---

## 4️ Task Flow Problems

**Issue:** Task outputs were not correctly passed between agents.
**Fix:** Re-structured task sequence to ensure proper context flow.

---

## 5️ Poor Error Handling

**Issue:** Failures caused silent crashes.
**Fix:** Added try–except blocks and structured logging.

---

#  Prompt Optimization

Original prompts were verbose and token-heavy.

### Improvements:

* Reduced redundancy
* Added clear role definitions
* Enforced structured outputs
* Reduced token usage significantly

Result:

* Lower cost
* More deterministic outputs
* Faster execution

---

#  Setup Instructions

```bash
git clone <repo-link>
cd financial-document-analyzer
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Create `.env` file:

```
OPENAI_API_KEY=your_api_key
```

Run:

```bash
python main.py
```

---

#  API

### POST /analyze

Request:

```json
{
  "document_text": "Financial report content"
}
```

Response:

```json
{
  "summary": "...",
  "key_metrics": {...},
  "risk_analysis": "...",
  "recommendation": "..."
}
```

---

#  Improvements Delivered

* Fixed deterministic bugs
* Optimized prompts
* Improved reliability
* Cleaned architecture
* Added proper validation

---
