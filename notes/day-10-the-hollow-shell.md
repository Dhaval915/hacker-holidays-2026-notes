# Day 10 — The Hollow Shell

- **Domain:** Web Exploitation / Vulnerability Analysis
- **Target:** Archive upload & extraction feature
- **Objective:** Understand how unsafe archive extraction (Zip-Slip / path traversal) occurs and how applications should safely validate archive entries.

---

## Core Concepts

- **Zip-Slip (Archive Path Traversal):** A vulnerability that occurs when an application extracts files from an archive (`.zip`, `.tar`) without validating that each entry's resolved destination path stays inside the intended target directory.
- **Root Cause:** Concatenating an untrusted archive entry filename (e.g., containing `../` segments) directly with the extraction base path allows files to be written outside the destination folder—potentially overwriting application files, templates, or configuration.

---

## Analysis & Study Notes

1. **Identify Archive Processing:**
   - Locate upload or import endpoints that accept `.zip` or `.tar` archives and unpack them on the server.
2. **Code Review Focus:**
   - Check how the backend resolves entry paths during extraction (e.g., `zipfile.ZipFile.extractall()` in older Python versions or manual `os.path.join(dest, member.filename)` without canonicalization checks).
3. **Verification:**
   - Confirm whether canonical path resolution (`os.path.realpath`) is checked against the intended base directory before writing any file.

---

## Defensive Takeaways

- Always canonicalize both the destination directory and the target file path (`os.path.realpath` / `Path.resolve()`), and verify the target path starts with the destination directory prefix before writing.
- Reject archives containing symlinks, absolute paths, or `..` traversal segments.
- Run extraction inside an isolated temporary directory with minimal filesystem permissions.

---

[← Back to Index](../README.md)
