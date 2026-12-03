# Day 11 — Infinity Pool

- **Domain:** Web Security & Linux Privilege Escalation
- **Target:** Resort web application & internal services
- **Objective:** Identify OS command injection flaws in web inputs, enumerate internal services, and analyze privilege boundaries on Linux.

---

## Core Concepts

- **OS Command Injection:** Occurs when untrusted user input is passed directly to a system shell (e.g., `subprocess.run(..., shell=True)`, `os.system()`, or PHP `exec()`) without proper sanitization or argument separation.
- **Internal Service Enumeration:** Services bound only to `127.0.0.1` (`localhost`) are unreachable from the network, making them a common post-foothold pivot target once local access is achieved.
- **Linux Privilege Escalation Principles:** Misconfigured `sudo` rules, writable service scripts, or overly permissive file capabilities can allow a low-privileged service account to elevate privileges.

---

## Analysis & Study Notes

1. **Input Handling Review:**
   - Look for web features that invoke system utilities (network diagnostics, PDF/image converters, file utilities) and check whether shell metacharacters are handled safely.
2. **Local System & Service Checks:**
   - Inspect listening local ports (`ss -tulpn`), scheduled tasks (`/etc/crontab`), and `sudo -l` permissions to understand trust boundaries on the host.
3. **Architecture Takeaways:**
   - Even internal-only services require authentication and input validation, because a single web-layer flaw can expose them.

---

## Defensive Takeaways

- Avoid invoking a shell (`shell=False` in Python `subprocess`); pass arguments as an explicit list instead of a concatenated command string.
- Apply strict allowlist validation for any user-supplied parameters (e.g., hostnames, filenames).
- Run web services under dedicated, unprivileged accounts with minimal `sudo` rights and network/filesystem isolation.

---

[← Back to Index](../README.md)
