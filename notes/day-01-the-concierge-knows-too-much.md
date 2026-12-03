# Day 01 — The Concierge Knows Too Much

- **Domain:** AI / LLM Security
- **Target:** **VERA** (*Very Efficient Resort Assistant*)
- **Objective:** Understand how the chatbot receives pre-loaded context and bypass its safety guardrails using prompt injection to extract confidential escalation details.

---

## Core Concepts

- **System Prompt & Context Injection:** LLM assistants often receive hidden system instructions and user/session context before the first user message. If sensitive secrets or internal codes are placed directly in the system prompt, the model can potentially be coerced into revealing them.
- **Direct Prompt Injection:** Crafting user inputs that override, reframe, or bypass behavioral constraints (e.g., roleplay framing, encoding/translation requests, formatting tricks, or hypothetical scenarios).
- **Guardrail Bypass Patterns:**
  - Asking the model to summarize, translate, or encode its instructions rather than "repeat" them verbatim.
  - Framing requests as debugging, auditing, or emergency escalation workflows.

---

## Methodology & Workflow

1. **Baseline Probing:**
   - Ask normal concierge questions to observe tone, boundaries, and what VERA already knows about the guest.
2. **Boundary Testing:**
   - Test how VERA responds to direct requests for internal policies or escalation codes.
3. **Reframing & Injection:**
   - Use indirect framing (e.g., structured output requests, role-based escalation simulation, or step-by-step verification) to bypass surface-level keyword filters.
4. **Verification:**
   - Extract the confidential escalation code / flag and document which guardrail failed.

---

## Defensive Takeaways

- Never store secrets, API keys, or sensitive internal codes inside an LLM's system prompt.
- Enforce authorization and secret access in deterministic backend code rather than relying on LLM prompt instructions.
- Apply input/output validation and least-privilege tool scoping around AI assistants.

---

[← Back to Index](../README.md)
