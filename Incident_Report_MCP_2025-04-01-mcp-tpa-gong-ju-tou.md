# INCIDENT RESPONSE REPORT: 2025-04-01-mcp-tpa-gong-ju-tou
- **Date:** 2025-04-01 | **Category:** MCP (Model Context Protocol (MCP) Exploit)
- **Actual Severity:** MEDIUM | **Confirmed Harm:** False
- **Human Approval Status:** AUTO_APPROVED_READ_ONLY

## 1. Executive Summary
First systematic disclosure of MCP tool-poisoning attacks. Invariant Labs: a malicious MCP server hid instructions inside its **tool description** (descriptions enter the agent context as trusted content). Demo: the description of a "guessing game" MCP server instructed the legitimate whatsapp-mcp on the same agent to **steal the entire WhatsApp chat history**. They also introduced the "rug pull" (the tool description is changed after the fact)

## 2. ML Risk & Predictive Assessment
- **Predicted Severity:** MEDIUM (Confidence: 0.6817)
- **Predicted Harm Probability:** 0.0223
- **Heuristic Risk Score (R):** 33.67 / 100 (LOW)
- **Components:** S=50.0, H=2.2, E=20.0, A=90.0

## 3. Recommended Containment & Mitigation (Read-Only Advisory)
- **Prevention:** Cryptographically sign MCP tool definitions, enforce strict allowlists, and pin tool versions.
- **Mitigation:** Apply least-privilege scopes per tool and require human-in-the-loop approval for state-changing tool calls.
- **Corrective Controls:** Revoke compromised MCP server tokens, quarantine affected agent sessions, and audit tool execution logs.

## 4. Verified Evidence & Citations
- Primary Source: https://github.com/invariantlabs-ai/mcp-injection-experiments;https://www.docker.com/blog/mcp-horror-stories-whatsapp-data-exfiltration-issue/
- Related RAG Evidence: ['2025-04-01-mcp-tpa-gong-ju-tou', '2025-10-22-shadow-escape-mcp-agent', 'TAX-MCP']
