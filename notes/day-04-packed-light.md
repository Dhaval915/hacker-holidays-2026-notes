# Day 04 — Packed Light

- **Domain:** Network Forensics / Packet Analysis
- **Target:** Guest network packet capture (`traffic.pcapng`)
- **Objective:** Identify suspicious beaconing on port `8080`, uncover a covert data exfiltration channel, and reassemble the exfiltrated payload.

---

## Core Concepts

- **Beaconing Detection:** Malware or covert exfiltration scripts often communicate at regular intervals over non-standard HTTP ports (e.g., `8080`).
- **Covert Exfiltration Channels:** Data can be hidden in HTTP headers, query parameters, user-agents, or custom request bodies across multiple small packets.
- **Stream Reassembly:** Extracting and ordering payloads across sequential packets to reconstruct the original script, keystrokes, or encoded message.

---

## Methodology & Workflow

1. **Initial Triage in Wireshark / `tshark`:**
   - Check protocol hierarchy and conversations (`Statistics → Conversations`).
   - Filter for the suspicious port:
     ```text
     tcp.port == 8080
     ```
2. **Inspect HTTP / TCP Streams:**
   - Follow TCP/HTTP streams to observe periodic requests and where data is embedded (headers, URLs, or payloads).
   - Extract fields programmatically with `tshark`:
     ```bash
     tshark -r traffic.pcapng -Y "tcp.port == 8080 && http.request" -T fields -e frame.time_relative -e http.request.uri
     ```
3. **Reassemble & Decode:**
   - Concatenate extracted chunks in chronological order.
   - Decode any Base64, hex, or URL-encoded layers (via Python or CyberChef) to recover the exfiltrated content and flag.

---

## Defensive Takeaways

- Monitor outbound traffic on non-standard ports and alert on periodic beaconing patterns.
- Inspect full HTTP metadata (headers, URIs, query strings) in NDR/IDS rules, not just payload bodies.

---

[← Back to Index](../README.md)
