# 🖥️ Attack Simulation — RDP Brute Force

## Overview

This exercise simulates controlled authentication failures against the Windows Remote Desktop service.

The objective is to identify repeated failed logons and determine whether successful authentication occurs after the failures.

> ⚠️ Testing is performed only against the authorized Windows laboratory VM.

---

## 🎯 Objective

- Generate controlled RDP authentication failures.
- Collect Windows Security events.
- Identify failed logons.
- Identify successful logons.
- Correlate authentication activity.
- Investigate the source IP.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Attacker IP | `10.0.2.5` |
| Target | Windows 11 |
| Target IP | `10.0.2.6` |
| Service | RDP |
| Log Source | Windows Security |
| Endpoint Monitoring | Sysmon |
| Log Collector | Winlogbeat |
| SIEM | ELK Stack / Splunk |

---

## 👤 Laboratory Account

```text
Username: [LAB-USERNAME]
Target: 10.0.2.6
