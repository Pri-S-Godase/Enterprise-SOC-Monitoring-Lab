# 🔴 Attack Simulation — Suspicious Command and Network Activity

## Overview

This exercise demonstrates how a SOC can correlate suspicious command execution with unexpected network communication.

The test is performed exclusively inside the isolated laboratory environment.

The focus of this exercise is defensive telemetry, detection, and investigation.

---

## 🎯 Objective

- Generate controlled command-execution telemetry.
- Identify the associated process.
- Identify network communication associated with the process.
- Correlate process and network events.
- Develop a detection for suspicious command-and-control-like behavior.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Attack Platform | Kali Linux |
| Kali IP | `10.0.2.5` |
| Target | Windows 11 |
| Windows IP | `10.0.2.6` |
| Monitoring | Sysmon |
| Log Collector | Winlogbeat |
| SIEM | ELK Stack / Splunk |

---

## ⚔️ Simulation

A controlled command-session scenario is performed between:

```text
Kali Linux
10.0.2.5
