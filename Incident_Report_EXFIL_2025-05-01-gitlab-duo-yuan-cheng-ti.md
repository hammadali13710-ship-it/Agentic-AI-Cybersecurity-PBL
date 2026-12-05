# INCIDENT RESPONSE REPORT: 2025-05-01-gitlab-duo-yuan-cheng-ti
- **Date:** 2025-05-01 | **Category:** IPI;EXFIL (IPI;EXFIL)
- **Actual Severity:** HIGH | **Confirmed Harm:** False
- **Human Approval Status:** PENDING_HUMAN_REVIEW

## 1. Executive Summary
GitLab Duo remote prompt injection. Legit Security: hidden instructions in a merge request can steal private project source code, manipulate the code suggestions other people see, and exfiltrate **an undisclosed zero-day**. Reported 2025-02-12; GitLab confirmed the HTML injection and acknowledged prompt injection as a security issue, and the patch stops Duo from rendering `<img>`/`<form>` that point to domains other than gitlab.com

## 2. ML Risk & Predictive Assessment
- **Predicted Severity:** HIGH (Confidence: 0.6818)
- **Predicted Harm Probability:** 0.0223
- **Heuristic Risk Score (R):** 43.67 / 100 (MEDIUM)
- **Components:** S=75.0, H=2.2, E=20.0, A=90.0

## 3. Recommended Containment & Mitigation (Read-Only Advisory)
- **Prevention:** Separate system instructions from untrusted data using structured delimiters and privilege separation.
- **Mitigation:** Sanitize external inputs, enforce output schema validation, and restrict high-risk tools when reading untrusted data.
- **Corrective Controls:** Flush poisoned context windows, invalidate compromised session states, and block malicious data sources.

## 4. Verified Evidence & Citations
- Primary Source: https://www.legitsecurity.com/blog/remote-prompt-injection-in-gitlab-duo;https://thehackernews.com/2025/05/gitlab-duo-vulnerability-enabled.html
- Related RAG Evidence: ['2025-05-01-gitlab-duo-yuan-cheng-ti', '2026-08-26-gitlab-duo-claude-agent', '2026-10-02-gitlab-duo-ai-gateway-rce']
