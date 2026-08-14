# SOC Lab Architecture

## Mission

Demonstrate an end-to-end SOC telemetry pipeline:

```text
Attack Simulation → Endpoint Telemetry → Log Collection → Processing
→ Search → Detection → Investigation → Incident Response
```

## Hosts

| Host | IP | Function |
|---|---:|---|
| Kali Linux | 10.0.2.5 | Authorized attack simulation |
| Windows 11 | 10.0.2.6 | Endpoint telemetry |
| Ubuntu | 10.0.0.4 | ELK/SOC server |

## Data Sources

### Windows

- Windows Security
- System
- Application
- Microsoft-Windows-Sysmon/Operational
- Microsoft-Windows-PowerShell/Operational

### Linux

- `/var/log/auth.log`
- `/var/log/syslog`
- Optional Apache access/error logs

## Pipeline

```text
Windows → Winlogbeat → Logstash:5044 → Elasticsearch → Kibana
Ubuntu  → Filebeat  → Logstash:5044 → Elasticsearch → Kibana
```

Splunk is maintained as a second analysis platform for selected detections.
