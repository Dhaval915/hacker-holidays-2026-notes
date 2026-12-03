# Day 07 — Do Not Disturb

- **Domain:** Web Exploitation & Linux Boot2Root
- **Target:** Guest privacy / smart-lock portal
- **Objective:** Bypass authentication using NoSQL injection, gain initial foothold, and pivot/escalate privileges to root.

---

## Core Concepts

- **NoSQL Injection (Authentication Bypass):** When JSON or form inputs are passed directly into MongoDB/NoSQL queries without type validation, operators like `$ne` (not equal) or `$gt` (greater than) can satisfy login checks without knowing the password.
- **Pivoting & Local Enumeration:** Once inside, enumerating internal services, local configs, sudo permissions, or SUID binaries reveals the path to root.

---

## Methodology & Workflow

1. **Enumeration:**
   ```bash
   nmap -sC -sV <TARGET_IP>
   ```
2. **NoSQL Injection Auth Bypass:**
   - Intercept the login request (e.g., in Burp Suite) and test operator injection in JSON:
     ```json
     {
       "username": {"$ne": null},
       "password": {"$ne": null}
     }
     ```
   - Or via URL-encoded form parameters (`username[$ne]=1&password[$ne]=1`).
3. **Foothold & Privilege Escalation:**
   - Enumerate authenticated endpoints for command execution, file read, or credential exposure.
   - Once on the box, check `sudo -l`, internal listening ports (`ss -tulpn`), and writable scripts/services to escalate to root.

---

## Defensive Takeaways

- Validate and coerce input types strictly (ensure `username` and `password` are strings, not objects/dicts) before passing them to NoSQL queries.
- Use schema validation or parameterized query builders that strip `$` operators from user input.

---

[← Back to Index](../README.md)
