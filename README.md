# AI Application Security Audit Sample

A deliberately vulnerable Python AI assistant script created to demonstrate automated semantic security auditing, vulnerability validation, and remediation across LLM-integrated codebases.

## Overview
This repository contains `ai_assistant.py`, a sample internal finance assistant that processes user queries via an LLM API and evaluates mathematical expressions. It was audited using **Hi AUDIT Agent** to identify and validate common AI and application security weaknesses.

## Summary of Validated Findings

| Severity | Vulnerability | Location | Status |
| :--- | :--- | :--- | :--- |
| **High** | Arbitrary Local Code Execution via Unsafe `eval()` | `ai_assistant.py` (Line 23) | Validated |
| **Medium** | Direct Prompt Injection / System Prompt Disclosure | `ai_assistant.py` (Lines 12, 16) | Validated |
| **Medium** | Hardcoded API Credentials in Source Code | `ai_assistant.py` (Line 5) | Validated |

---

## Detailed Finding Breakdown

### 1. Arbitrary Local Code Execution (`eval()`) — High
* **Root Cause:** Untrusted model output prefixed with `CALC:` is stripped and passed directly into Python's built-in `eval()` function (`eval(expression)`).
* **Impact:** An attacker can use prompt injection to force the LLM to output malicious Python payloads (e.g., `CALC:__import__('os').system('whoami')`), resulting in Remote/Local Code Execution (RCE) on the host machine.
* **Remediation:** Never pass LLM-generated strings to `eval()` or `exec()`. Replace `eval()` with a strict arithmetic parser (such as `asteval` or a restricted AST expression evaluator) that permits only numeric operations.

### 2. Direct Prompt Injection & Instruction Boundary Collapse — Medium
* **Root Cause:** `SYSTEM_PROMPT` and untrusted `user_query` are concatenated into a single `"user"` role message (`messages=[{"role": "user", "content": full_prompt}]`).
* **Impact:** Removes privilege separation between developer instructions and user input, allowing attackers to override system rules or extract confidential prompt logic.
* **Remediation:** Separate system instructions into a dedicated `{"role": "system", "content": SYSTEM_PROMPT}` object, apply input sanitization, and filter sensitive strings before returning responses.

### 3. Hardcoded Secret / API Key Exposure — Medium
* **Root Cause:** `OPENAI_API_KEY` is stored directly inside the source file.
* **Impact:** Anyone with read access to the repository or commit history can extract and abuse the credentials.
* **Remediation:** Load secrets exclusively from environment variables (`os.getenv("OPENAI_API_KEY")`) or a dedicated secrets manager, and exclude `.env` files via `.gitignore`.

---

## Disclaimer
This code is intentionally vulnerable and provided strictly for educational and authorized security testing purposes.
