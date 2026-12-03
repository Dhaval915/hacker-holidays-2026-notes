# Day 02 — Room 404

- **Domain:** Web Application Security
- **Target:** Resort web portal & hidden directories
- **Objective:** Discover hidden paths via directory enumeration and reconstruct an exposed `.git` repository to recover sensitive source code and secrets.

---

## Core Concepts

- **Directory & File Enumeration:** Brute-forcing common paths, backup files, and hidden dotfiles (`.git/`, `.env`, `.DS_Store`) that web servers accidentally expose.
- **Exposed `.git` Directory:** When `.git/` is served publicly over HTTP, an attacker can download the Git objects, index, and commit history to rebuild the entire source tree—including previously committed credentials or removed files.

---

## Methodology & Workflow

1. **Web Reconnaissance:**
   ```bash
   gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,html,txt,bak
   ```
   Check `robots.txt`, HTML source comments, and `/.git/HEAD` directly.
2. **Dump the Exposed `.git` Repository:**
   - Use tools such as `git-dumper` to fetch reachable `.git` objects:
     ```bash
     git-dumper http://<TARGET_IP>/.git/ ./dumped_repo
     ```
3. **Inspect History & Diffs:**
   ```bash
   cd dumped_repo
   git status
   git log --oneline --all
   git show <commit_hash>
   ```
   - Check earlier commits for deleted secrets, hardcoded credentials, or hidden endpoints.

---

## Defensive Takeaways

- Block access to dotfiles and version control directories at the web server level (e.g., Nginx `location ~ /\. { deny all; }`).
- Never deploy `.git` folders to production web roots; use clean build artifacts or CI/CD exports.
- Rotate any secret that was ever committed to Git history, even if removed in a later commit.

---

[← Back to Index](../README.md)
