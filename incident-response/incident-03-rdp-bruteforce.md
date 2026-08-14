# Incident 03 — RDP Brute Force

## Summary

| Field | Value |
|---|---|
| ID | INC-003 |
| Source | 10.0.2.5 |
| Target | 10.0.2.6 |
| Severity | High |
| Status | Lab simulation |

## Investigation

Review Windows Security:

```text
4625 — Failed Logon
4624 — Successful Logon
```

Correlate:

```text
source IP + account + time
```

## Evidence

Add:

```text
screenshots/attacks/rdp-bruteforce.png
screenshots/windows/rdp-events.png
```

## Response

Validate authorization, identify the account, determine whether authentication succeeded, and review post-login activity.

## ATT&CK

T1110 — Brute Force
