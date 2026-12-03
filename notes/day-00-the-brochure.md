# Day 00 — The Brochure

- **Domain:** OSINT (Open Source Intelligence)
- **Target:** *The Byte Lotus* promotional brochure hero image
- **Objective:** Inspect promotional media for metadata, visual clues, and AI fingerprints to pivot to linked social media accounts.

---

## Core Concepts

- **Image Metadata (EXIF / XMP / IPTC):** Images exported from cameras, editors, or web tools often retain embedded metadata (software tags, author fields, comments, timestamps, or GPS coordinates).
- **Visual & AI Fingerprinting:** Reviewing subtle artifacts, watermarks, usernames, or branding in promotional graphics can reveal the original creator or associated accounts.
- **OSINT Pivoting:** Turning a single discovered handle, domain, or tag into a broader social footprint.

---

## Methodology & Workflow

1. **Inspect Metadata:**
   ```bash
   exiftool brochure_hero.png
   strings brochure_hero.png | head -n 40
   ```
2. **Visual Inspection:**
   - Zoom in on corners, reflections, signs, and text overlays.
   - Check for embedded handles, QR codes, or subtle watermarks.
3. **Pivot to Social Platforms:**
   - Search discovered usernames or resort handles across public platforms.
   - Review pinned posts, bios, and linked accounts for the initial event clue.

---

## Defensive Takeaways

- Strip non-essential EXIF/XMP metadata from public marketing assets before publishing (`exiftool -all= image.png`).
- Audit promotional graphics for unintended text, test handles, or staging references.

---

[← Back to Index](../README.md)
