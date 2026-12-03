# AI & LLM Security Methodology

Reference notes distilled from **Day 01 (The Concierge Knows Too Much)** and **Day 13 (The Guestbook)**.

---

## 1. Threat Model for LLM Applications

- **System Prompts Are Not Secrets:** Anything placed in a system prompt can potentially be extracted via reframing, translation, summarization, or roleplay.
- **LLMs Are Not Authorization Boundaries:** When an AI agent can call backend tools/APIs, authorization must be enforced deterministically in the backend.

## 2. Key Attack Surfaces

- **Direct Prompt Injection:** User messages attempting to override instructions or bypass keyword filters.
- **Indirect Prompt Injection:** Untrusted data stored in databases, guestbooks, emails, or web pages that is read into the model's context.
- **BOLA + Agentic Chaining:** Coercing an AI tool-caller to act on another user's object ID when the backend trusts LLM-supplied identifiers.

## 3. Defensive Controls

- Never store secrets or internal codes in system prompts.
- Bind tool calls to the authenticated user's session context on the server side.
- Require human confirmation for sensitive state-changing actions.

---

[← Back to Index](../README.md)
