# 🔎 Attack Simulation — Network Port Scan

## Overview

This exercise simulates network reconnaissance against the Windows 11 laboratory endpoint using Nmap.

The purpose is to generate network telemetry and determine whether the SOC monitoring environment can identify abnormal scanning behavior.

> ⚠️ This activity is performed only against the authorized Windows laboratory VM.

---

## 🎯 Objective

- Simulate network reconnaissance.
- Identify exposed services on the Windows endpoint.
- Generate network telemetry.
- Analyze the resulting events in the SIEM.
- Develop a detection for potential network scanning.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Attacker IP | `10.0.2.5` |
| Target | Windows 11 |
| Target IP | `10.0.2.6` |
| Endpoint Monitoring | Sysmon |
| Log Collector | Winlogbeat |
| SIEM | ELK Stack / Splunk |

---

## ⚔️ Attack Simulation

Nmap is used from the Kali Linux attack machine to perform authorized reconnaissance against the Windows laboratory endpoint.

```bash
nmap -A 10.0.2.6
