# Incident 05 — Suspicious Process Access

## Summary

| Field | Value |
|---|---|
| ID | INC-005 |
| Host | 10.0.2.6 |
| Severity | High |
| Status | Lab simulation |

## Telemetry

Sysmon Event ID 10 — Process Access.

## Investigation

Review:

- SourceImage
- TargetImage
- GrantedAccess
- User
- Process lineage
- Related process/network events

Targeting `lsass.exe` can be security-sensitive, but legitimate security and management tools may also generate this event.

## Evidence

Add:

```text
screenshots/attacks/process-access.png
screenshots/windows/sysmon-event-10.png
```

## ATT&CK

Map the final technique according to the exact behavior observed.
