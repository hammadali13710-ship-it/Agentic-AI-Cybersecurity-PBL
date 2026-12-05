# INCIDENT RESPONSE REPORT: 2024-12-01-storm-azure-llmjacking
- **Date:** 2024-12-01 | **Category:** CRED (Credential & Secret Theft)
- **Actual Severity:** HIGH | **Confirmed Harm:** True
- **Human Approval Status:** PENDING_HUMAN_REVIEW

## 1. Executive Summary
Storm-2139 Azure OpenAI LLMjacking. Microsoft's DCU filed suit in the Eastern District of Virginia in 2024-12 against 10 "John Doe" defendants; stolen credentials were used to take over Azure OpenAI, jailbreak techniques bypassed safeguards and the **service was resold**. The defendants were named publicly on 2025-02-27

## 2. ML Risk & Predictive Assessment
- **Predicted Severity:** HIGH (Confidence: 0.4345)
- **Predicted Harm Probability:** 0.8433
- **Heuristic Risk Score (R):** 68.3 / 100 (HIGH)
- **Components:** S=75.0, H=84.3, E=20.0, A=90.0

## 3. Recommended Containment & Mitigation (Read-Only Advisory)
- **Prevention:** Never pass raw secrets into LLM context; use brokered short-lived tokens.
- **Mitigation:** Implement automated PII/secret redaction middleware on all agent inputs and outputs.
- **Corrective Controls:** Immediately rotate exposed keys, revoke active sessions, and scrub logs.

## 4. Verified Evidence & Citations
- Primary Source: https://blogs.microsoft.com/on-the-issues/2025/02/27/disrupting-cybercrime-abusing-gen-ai/
- Related RAG Evidence: ['2024-12-01-storm-azure-llmjacking', '2025-02-27-storm-wei-ruan-qi-su', '2026-08-01-azure-sre-agent']
