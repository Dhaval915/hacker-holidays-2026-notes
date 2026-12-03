# Forensics & Credential Recovery Methodology

Reference notes distilled from **Day 04 (Packed Light)**, **Day 12 (After Hours)**, and **Day 14 (Management Wants a Word)**.

---

## 1. Network Forensics (PCAP)

- Review protocol hierarchy and conversations in Wireshark.
- Spot periodic beaconing on non-standard ports (e.g., `tcp.port == 8080`).
- Use `tshark` to extract headers, URIs, and timestamps for chronological stream reassembly.

## 2. Windows WMI Persistence

- Audit `root\subscription` for `__EventFilter`, `CommandLineEventConsumer` / `ActiveScriptEventConsumer`, and `__FilterToConsumerBinding`.
- Monitor Sysmon **Event IDs 19, 20, and 21** for WMI subscription changes.
- Decode any Base64 or obfuscated `.NET`/PowerShell payloads in an isolated analysis environment.

## 3. Windows Credential Protection Chain

- Understand how **LSA Secrets**, **DPAPI Master Keys**, and **Browser `Local State` AES Keys** form a dependency chain.
- Harden endpoints with **Credential Guard**, **Protected Users**, and dedicated enterprise password managers instead of browser-saved passphrases.

---

[← Back to Index](../README.md)
