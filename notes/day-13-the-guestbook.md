# Day 13 — The Guestbook

- **Domain:** AI Security & Authorization (BOLA)
- **Target:** Resort AI Agent & Guestbook System
- **Objective:** Understand how prompt injection can be chained with Broken Object-Level Authorization (BOLA) in agentic AI systems.

---

## Core Concepts

- **Broken Object-Level Authorization (BOLA / IDOR):** Occurs when an API or backend service fails to verify that the authenticated user is authorized to access or modify a specific object ID (e.g., another guest's record).
- **Agentic AI & Tool-Use Risks:** When an AI assistant is connected to backend tools/APIs (reading guestbooks, updating bookings, triggering actions), the LLM itself is **not** a security boundary.
- **Chaining Prompt Injection + BOLA:** If the AI's tool layer trusts the model's parameters without verifying the caller's identity and object ownership, untrusted input (e.g., stored in a guestbook entry—*indirect prompt injection*) can cause the agent to invoke tools on behalf of another user or against unauthorized objects.

---

## Trust Boundary Failure

```mermaid
flowchart LR
    INPUT["Untrusted Guestbook Entry\n(Indirect Prompt Injection)"] --> LLM["AI Agent"]
    LLM -->|"Unchecked user_id / object_id"| API["Backend Tool / API\n(Missing BOLA Check)"]
```

## Analysis & Study Notes

1. **Map Agent Capabilities:**
   - Identify what tools/functions the AI assistant can call and what parameters it accepts (e.g., `user_id`, `booking_id`, `guest_name`).
2. **Trace Trust Boundaries:**
   - Check whether authorization is enforced in the backend API/tool itself, or mistakenly delegated to the LLM prompt.
   - Distinguish **direct** prompt injection (user chat) from **indirect** prompt injection (untrusted data read from a guestbook/database).

---

## Defensive Takeaways

- Enforce object-level authorization (BOLA checks) in the **backend tool/API** using the authenticated session context—never let the LLM supply or override the acting user's identity.
- Treat all retrieved content (guestbook entries, emails, web pages) as untrusted data, not instructions.
- Require explicit human-in-the-loop confirmation for sensitive or state-changing tool calls.

---

[← Back to Index](../README.md)
