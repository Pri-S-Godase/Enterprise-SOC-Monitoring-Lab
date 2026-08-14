# Incident 04 — Suspicious PowerShell

## Summary

| Field | Value |
|---|---|
| ID | INC-004 |
| Host | 10.0.2.6 |
| Severity | High |
| Status | Lab simulation |

## Telemetry

- Sysmon Event ID 1
- PowerShell Event ID 4104

## Investigation

Review:

- Command line
- Script block
- Parent process
- User
- Execution path
- Network connections

PowerShell is a legitimate administrative tool; context is required before classifying it as malicious.

## Evidence

Add:

```text
screenshots/attacks/powershell.png
screenshots/windows/powershell-4104.png
```

## ATT&CK

T1059.001 — PowerShell
