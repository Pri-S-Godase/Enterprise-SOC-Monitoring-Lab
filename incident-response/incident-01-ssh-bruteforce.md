# Incident 01 — SSH Brute Force

## Summary

| Field | Value |
|---|---|
| ID | INC-001 |
| Source | 10.0.2.5 |
| Target | 10.0.0.4 |
| Severity | High |
| Status | Lab simulation |

## Alert

Multiple failed SSH authentication attempts were observed from the Kali test host toward Ubuntu.

## Investigation

1. Identify source IP.
2. Identify target account.
3. Count failures.
4. Check for successful authentication.
5. Review post-authentication activity.
6. Confirm whether activity was authorized.

## Evidence

Add:

```text
screenshots/attacks/ssh-bruteforce.png
screenshots/kibana/ssh-bruteforce-detection.png
```

## Response

Because this is an authorized simulation, no production containment is required. In a real incident, validate the source, protect the account, review successful logons and investigate subsequent activity.

## ATT&CK

T1110 — Brute Force
