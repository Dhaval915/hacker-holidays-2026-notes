# Day 06 — Overheard at Breakfast

- **Domain:** OSINT (Open Source Intelligence)
- **Target:** Leaked guest conversation screenshot (`conversation.png`)
- **Objective:** Extract an email address and platform clue from a chat screenshot, compute the Gravatar hash, and decode the hidden flag from the linked profile.

---

## Core Concepts

- **Gravatar Hashing:** Gravatar indexes user profiles by hashing a **normalized** (trimmed + lowercased) email address using **MD5** or **SHA-256**.
- **OPSEC & Cross-Platform Correlation:** Even when someone avoids sharing a social handle, sharing an email address can expose linked avatars, bios, and connected accounts via Gravatar's public JSON/profile endpoints.

---

## Pivot Flow

```mermaid
flowchart LR
    IMG["conversation.png"] --> EMAIL["Email + 'G' Platform Clue"]
    EMAIL --> HASH["Normalize + SHA-256 Hash"]
    HASH --> GRAV["Gravatar JSON Profile"]
    GRAV --> B64["Base64 Decode Bio/Metadata"]
```

## Methodology & Workflow

1. **Analyze the Conversation:**
   - Inspect `conversation.png` for clues:
     - Platform hint: a free profile-linking service starting with `"G"` → **Gravatar**.
     - Target email: `lambobytelotushotel@gmail.com`.
2. **Normalize & Hash the Email:**
   ```bash
   echo -n "lambobytelotushotel@gmail.com" | tr '[:upper:]' '[:lower:]' | sha256sum
   ```
   Resulting SHA-256 hash:
   ```text
   d43faafe9d7f056793bd037b8d6e321acad985c222d83775b10d6539e301e931
   ```
3. **Query Gravatar Profile / JSON:**
   - Fetch `https://gravatar.com/<SHA256_HASH>` or `https://gravatar.com/<SHA256_HASH>.json`.
4. **Decode the Payload:**
   - Locate the Base64-encoded string in the profile bio/metadata and decode it:
     ```bash
     echo "<BASE64_STRING>" | base64 -d
     ```

---

## Defensive Takeaways

- Treat email addresses as pivotable identifiers; audit public Gravatar profiles for unintended personal info or metadata.
- Never store sensitive notes or tokens in public profile bios, even if encoded.

---

[← Back to Index](../README.md)
