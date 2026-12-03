# Day 12 — After Hours

- **Domain:** Windows Forensics & Persistence Analysis
- **Target:** Windows WMI Repository Artifacts
- **Objective:** Investigate Windows Management Instrumentation (WMI) persistence mechanisms and decode suspicious `.NET` payloads found during forensic triage.

---

## Core Concepts

- **WMI Event Subscription Persistence:** Threat actors can achieve fileless or stealthy persistence on Windows by registering three WMI objects in the `root\subscription` namespace:
  1. `__EventFilter` — defines the trigger condition (e.g., system startup, timer, or process creation).
  2. `CommandLineEventConsumer` / `ActiveScriptEventConsumer` — defines the action/payload to run.
  3. `__FilterToConsumerBinding` — links the filter to the consumer.
- **WMI Repository (`OBJECTS.DATA`):** WMI definitions are stored in `C:\Windows\System32\wbem\Repository\OBJECTS.DATA`, which forensic analysts can parse offline to uncover hidden subscriptions.
- **Encoded `.NET` / PowerShell Payloads:** Malicious consumers frequently store Base64-encoded or compressed scripts/assemblies that must be decoded for static analysis.

---

## WMI Subscription Architecture

```mermaid
flowchart LR
    EF["__EventFilter\n(Trigger Condition)"] --> BIND["__FilterToConsumerBinding"]
    CONS["CommandLineEventConsumer\n(Encoded .NET / Script)"] --> BIND
    BIND --> EXEC["System Execution on Trigger"]
```

## Analysis & Study Notes

1. **Inspect WMI Subscriptions:**
   - On a live system or via forensic parsers (e.g., `PyWMIPersistenceFinder` / Velociraptor / `Get-CimInstance`), inspect `root\subscription` for unexpected `__EventFilter`, `CommandLineEventConsumer`, and `__FilterToConsumerBinding` entries.
2. **Extract & Decode Payloads:**
   - Extract any Base64 or obfuscated `.NET`/PowerShell strings from the consumer's `CommandLineTemplate` or `ScriptText`.
   - Decode and deobfuscate safely in an isolated analysis environment (e.g., CyberChef, `dnSpy` / `ILSpy` for `.NET` assemblies) to understand the persistence behavior.

---

## Defensive Takeaways

- Monitor WMI event subscription creation via Sysmon **Event IDs 19, 20, and 21** (`WmiEventFilter`, `WmiEventConsumer`, `WmiEventConsumerToFilter`).
- Periodically audit `root\subscription` across endpoints as part of threat hunting.

---

[← Back to Index](../README.md)
