# TryHackMe: Hacker Holidays 2026 — Learning Notes

Personal learning notes, methodologies, and cybersecurity concepts from the **TryHackMe Hacker Holidays 2026** event (*The Byte Lotus Hotel* — "a five-star resort with a zero-star security posture").

---

## Event Overview

- **Platform:** [TryHackMe](https://tryhackme.com/)
- **Event:** Hacker Holidays 2026 (14-Day Story-Driven CTF)
- **Theme:** Investigating security misconfigurations, OSINT trails, cloud flaws, AI agent weaknesses, and post-exploitation artifacts across **The Byte Lotus** resort.

---

## Challenge Index (Days 0–14)

| Day | Room Name | Primary Domain | Key Concepts & Techniques | Notes |
| :-: | :--- | :--- | :--- | :--- |
| 00 | **The Brochure** | OSINT | Image metadata, visual fingerprinting, social media pivoting | [Day 00 Notes](notes/day-00-the-brochure.md) |
| 01 | **The Concierge Knows Too Much** | AI / LLM Security | Prompt injection, guardrail bypass, system prompt leakage | [Day 01 Notes](notes/day-01-the-concierge-knows-too-much.md) |
| 02 | **Room 404** | Web Security | Directory enumeration, exposed `.git` repository reconstruction | [Day 02 Notes](notes/day-02-room-404.md) |
| 03 | **Complimentary** | Cloud Security (AWS) | Unauthenticated Cognito Identity Pools, over-permissive DynamoDB IAM | [Day 03 Notes](notes/day-03-complimentary.md) |
| 04 | **Packed Light** | Network Forensics | PCAP analysis, covert channel / beaconing detection, payload reassembly | [Day 04 Notes](notes/day-04-packed-light.md) |
| 05 | **Beach Bar** | Web / Linux Boot2Root | Unsafe YAML deserialization (RCE), process-argument credential leakage | [Day 05 Notes](notes/day-05-beach-bar.md) |
| 06 | **Overheard at Breakfast** | OSINT | Email normalization, SHA-256/MD5 Gravatar lookups, Base64 decoding | [Day 06 Notes](notes/day-06-overheard-at-breakfast.md) |
| 07 | **Do Not Disturb** | Web / Linux Boot2Root | NoSQL injection auth bypass, internal pivoting, privilege escalation | [Day 07 Notes](notes/day-07-do-not-disturb.md) |
| 08 | **Towel on the Sunbed** | Cloud Security (Azure) | Service Principal authentication, Azure CLI enumeration, Key Vault secrets | [Day 08 Notes](notes/day-08-towel-on-the-sunbed.md) |
| 09 | **CryptoCabana** | Cloud Security (Azure) | Secret version history enumeration, redacted secret recovery | [Day 09 Notes](notes/day-09-cryptocabana.md) |
| 10 | **The Hollow Shell** | Web Exploitation | Archive extraction flaws, Zip-Slip / path traversal to shell | [Day 10 Notes](notes/day-10-the-hollow-shell.md) |
| 11 | **Infinity Pool** | Web / Privilege Escalation | Command injection, internal service enumeration, root escalation | [Day 11 Notes](notes/day-11-infinity-pool.md) |
| 12 | **After Hours** | Windows Forensics | WMI persistence (Event Filters/Consumers), `.NET` payload decoding | [Day 12 Notes](notes/day-12-after-hours.md) |
| 13 | **The Guestbook** | AI / Authorization | Prompt injection chained with Broken Object-Level Authorization (BOLA) | [Day 13 Notes](notes/day-13-the-guestbook.md) |
| 14 | **Management Wants a Word** | Windows Post-Exploitation | LSA secrets, DPAPI decryption, browser AES key recovery, VeraCrypt | [Day 14 Notes](notes/day-14-management-wants-a-word.md) |

---

## Methodology Guides

Reusable reference guides distilled from the event:

- [OSINT & Metadata Analysis](methodologies/osint-and-metadata.md)
- [Web & API Exploitation](methodologies/web-and-api-exploitation.md)
- [Cloud IAM & Secrets Management](methodologies/cloud-iam-and-secrets.md)
- [AI & LLM Security](methodologies/ai-llm-security.md)
- [Forensics & Credential Recovery](methodologies/forensics-and-credentials.md)

---

## Repository Structure

```text
hacker-holidays-2026-notes/
├── README.md
├── methodologies/         # Topic-based reference cheatsheets
└── notes/                 # Daily room notes (Day 00 – Day 14)
```

## Skill Domains Covered

```mermaid
flowchart LR
    HH["Hacker Holidays 2026"] --> OSINT["OSINT & Metadata\n(Day 00, 06)"]
    HH --> AI["AI / LLM Security\n(Day 01, 13)"]
    HH --> WEB["Web & Boot2Root\n(Day 02, 05, 07, 10, 11)"]
    HH --> CLOUD["Cloud IAM & Secrets\n(Day 03, 08, 09)"]
    HH --> FOR["Forensics & Windows\n(Day 04, 12, 14)"]
```
