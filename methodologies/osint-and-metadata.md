# OSINT & Metadata Analysis Methodology

Reference notes distilled from **Day 00 (The Brochure)** and **Day 06 (Overheard at Breakfast)**.

---

## 1. Image & File Metadata

- Inspect EXIF, XMP, and IPTC tags before anything else:
  ```bash
  exiftool <file>
  strings <file> | head -n 50
  ```
- Look for:
  - Creator/author fields, software versions, comments, timestamps
  - Embedded handles, URLs, or staging paths

## 2. Visual Inspection & Pivoting

- Zoom into backgrounds, reflections, signage, and edge watermarks.
- Pivot from any discovered username, domain, or email across public platforms.

## 3. Email-to-Profile Pivoting (Gravatar)

- Normalize email (trim whitespace, convert to lowercase) and hash with SHA-256 or MD5:
  ```bash
  echo -n "user@example.com" | tr '[:upper:]' '[:lower:]' | sha256sum
  ```
- Query `https://gravatar.com/<HASH>.json` to check public profile bios, avatars, and linked accounts.

---

[← Back to Index](../README.md)
