# Day 14 — Management Wants a Word

- **Domain:** Windows Post-Exploitation & Forensics
- **Target:** Windows Credential Storage & Encrypted Container
- **Objective:** Understand the Windows credential protection chain (LSA Secrets, DPAPI, Browser AES Keys) and how forensic/incident-response workflows analyze encrypted volumes (VeraCrypt).

---

## Core Concepts

- **Windows Data Protection API (DPAPI):** A Windows API that encrypts user and system secrets (such as browser-saved passwords, Wi-Fi keys, and certificates) using keys derived from user credentials and machine-level secrets.
- **DPAPI Master Keys & LSA Secrets:** User DPAPI master keys are protected by the user's password/hash, while system-level DPAPI keys rely on LSA secrets (`DPAPI_SYSTEM`) stored in the `SECURITY` registry hive.
- **Browser Credential Storage (Chromium-based):** Modern browsers encrypt saved passwords with AES-GCM using a local `Local State` encryption key, which itself is protected by DPAPI.
- **Encrypted Containers (VeraCrypt):** Full-disk or container encryption tools protect sensitive archives; weak or reused passwords recovered elsewhere in an environment can compromise the container's protection.

---

## Analysis & Study Notes

1. **Understanding the Protection Chain:**
   ```mermaid
   flowchart LR
       LSA["LSA / User Context"] --> DPAPI["DPAPI Master Key"]
       DPAPI --> AES["Browser Local State\n(AES Key)"]
       AES --> SECRETS["Saved Credentials"]
       SECRETS --> VC["Encrypted Container\n(VeraCrypt)"]
   ```
2. **Forensic & IR Perspective:**
   - During incident response, understanding how DPAPI and browser key storage interact helps defenders assess the **blast radius** of a compromised endpoint or leaked registry hive (`SAM` / `SYSTEM` / `SECURITY`).
   - Password reuse across browser-saved accounts and encrypted containers turns a single endpoint compromise into full data exposure.

---

## Defensive Takeaways

- Enable **Credential Guard** and **Protected Users** to harden LSA secrets against unauthorized access.
- Avoid saving sensitive administrative passphrases in browser password managers; use a dedicated, MFA-protected enterprise password manager.
- Use strong, unique passphrases (and keyfiles where appropriate) for encrypted containers like VeraCrypt.

---

[← Back to Index](../README.md)
