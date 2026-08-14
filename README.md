# 🛡️ Enterprise SOC Monitoring Lab

> **Detection Engineering • SIEM • Endpoint Telemetry • Incident Response • MITRE ATT&CK**

A portfolio-grade Security Operations Center laboratory built to demonstrate how an analyst collects telemetry, simulates adversary behavior, detects suspicious activity, investigates incidents, and documents response.

![SOC](https://img.shields.io/badge/Project-Enterprise%20SOC-0f172a)
![ELK](https://img.shields.io/badge/SIEM-ELK%20Stack-005571)
![Splunk](https://img.shields.io/badge/SIEM-Splunk-65A637)
![Sysmon](https://img.shields.io/badge/Endpoint-Sysmon-0078D4)
![Kali](https://img.shields.io/badge/Attack%20Platform-Kali-557C94)
![MITRE](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-EF3B2D)

---

## 🎯 Project Goal

Build a small enterprise-style SOC environment that demonstrates:

- Centralized Windows and Linux log collection
- Endpoint telemetry with Sysmon
- Windows event collection with Winlogbeat
- Linux log collection with Filebeat
- Log processing with Logstash
- Search and visualization with Elasticsearch/Kibana
- Detection engineering with Sigma
- SPL-based detections for Splunk
- Attack simulation from Kali Linux
- Incident investigation and response documentation
- MITRE ATT&CK mapping

---

## 🏗️ Lab Architecture

```text
                         ┌──────────────────────┐
                         │      Kali Linux      │
                         │       10.0.2.5       │
                         │                      │
                         │ Nmap / SSH Testing   │
                         │ RDP Testing          │
                         │ Recon / Simulation   │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │      Windows 11      │
                         │       10.0.2.6       │
                         │                      │
                         │ Sysmon               │
                         │ Windows Security     │
                         │ PowerShell Logging   │
                         │ Winlogbeat            │
                         └──────────┬───────────┘
                                    │
                              Beats / Logs
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────┐
│                     Ubuntu SOC Server                      │
│                         10.0.0.4                            │
│                                                            │
│   ┌────────────┐     ┌────────────┐     ┌─────────────┐   │
│   │  Logstash  │ ──► │Elasticsearch│ ──► │   Kibana    │   │
│   │   :5044    │     │    :9200    │     │    :5601    │   │
│   └────────────┘     └────────────┘     └─────────────┘   │
│                                                            │
│   Filebeat collects Ubuntu authentication/system logs      │
└────────────────────────────────────────────────────────────┘
```

> **Lab note:** The documented topology uses `10.0.2.0/24` for Kali/Windows and `10.0.0.0/24` for Ubuntu/ELK. Connectivity between those networks must be provided by the lab's VirtualBox routing/NAT/host-only design.

---

## 🧩 Components

| Component | Role | Address |
|---|---|---|
| Kali Linux | Attack simulation | `10.0.2.5` |
| Windows 11 | Endpoint telemetry | `10.0.2.6` |
| Ubuntu Server | ELK + Linux logging | `10.0.0.4` |
| Sysmon | Windows endpoint telemetry | Windows |
| Winlogbeat | Windows event shipper | Windows |
| Filebeat | Linux log shipper | Ubuntu |
| Logstash | Parsing / routing | `10.0.0.4:5044` |
| Elasticsearch | Log storage/search | `10.0.0.4:9200` |
| Kibana | Visualization | `10.0.0.4:5601` |
| Splunk | Secondary SIEM/detection platform | Lab deployment |

---

## 🔎 Detection Coverage

| Scenario | Primary Telemetry | ATT&CK |
|---|---|---|
| Network Port Scan | Sysmon Event ID 3 | T1046 |
| SSH Brute Force | `/var/log/auth.log` | T1110 |
| RDP Brute Force | Windows 4625/4624 | T1110 |
| PowerShell | Sysmon 1 + PowerShell 4104 | T1059.001 |
| Process Access | Sysmon 10 | Context-dependent |
| Suspicious Command/Network Activity | Sysmon 1 + 3 | Context-dependent |

---

## 📂 Repository Structure

```text
architecture/
attack-simulation/
configurations/
dashboards/
detections/
incident-response/
mitre-attack/
sample-logs/
screenshots/
```

The repository intentionally stores **configuration-as-code, detection-as-code, investigation notes and synthetic sample logs**. Real credentials, tokens and private production data are excluded.

---

## 📸 Evidence Strategy

Screenshots should be captured during the actual lab execution and placed under:

```text
screenshots/
├── attacks/
├── windows/
├── kibana/
└── splunk/
```

Recommended evidence:

1. Sysmon service running
2. Sysmon event log
3. Winlogbeat service running
4. Nmap execution
5. SSH failed authentications
6. Windows 4625/4624
7. PowerShell 4104
8. Sysmon Event ID 10
9. Kibana detection
10. Splunk detection
11. Final SOC dashboard

**Do not fabricate screenshots.** The Markdown files contain placeholders for observed values that should be replaced after a real execution.

---

## 🧪 Attack Simulation

All simulations are intended for the isolated lab only.

Examples:

```bash
nmap -A 10.0.2.6
```

SSH testing uses a dedicated lab account and controlled test passwords.

PowerShell telemetry is initially validated with benign commands.

---

## 🧠 Incident Response Workflow

```text
Telemetry
   ↓
Detection
   ↓
Alert Triage
   ↓
Scope
   ↓
Timeline
   ↓
Containment Decision
   ↓
Eradication / Recovery
   ↓
Lessons Learned
```

---

## 🗺️ MITRE ATT&CK

The project maps detections to ATT&CK techniques including:

- T1046 — Network Service Scanning
- T1110 — Brute Force
- T1059.001 — PowerShell

Mappings are documented in:

```text
mitre-attack/attack-mapping.md
```

---

## 📚 References

- Microsoft Sysmon documentation
- Elastic Winlogbeat documentation
- Sigma specification
- MITRE ATT&CK

See `references.md` for project references.

---

## ⚠️ Disclaimer

This repository documents an authorized security laboratory. Do not run the attack simulations against systems you do not own or have explicit permission to test.

---

## 👨‍💻 Portfolio Focus

This project demonstrates practical skills in:

**SOC Monitoring | SIEM | Detection Engineering | Windows Security | Linux Security | Sysmon | ELK | Splunk | Sigma | MITRE ATT&CK | Incident Response | Threat Hunting**
