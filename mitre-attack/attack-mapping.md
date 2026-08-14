# MITRE ATT&CK Mapping

| Scenario | Technique | ID | Evidence |
|---|---|---|---|
| Port scan | Network Service Scanning | T1046 | Sysmon network telemetry / Nmap |
| SSH brute force | Brute Force | T1110 | auth.log |
| RDP brute force | Brute Force | T1110 | Windows 4625/4624 |
| PowerShell | Command and Scripting Interpreter: PowerShell | T1059.001 | PowerShell 4104 / Sysmon 1 |
| LSASS process access | Credential Access investigation | Context-dependent | Sysmon 10 |

## Analytical Principle

ATT&CK mapping should describe observed behavior, not simply the tool used. The final mapping should therefore be reviewed after each lab execution.
