# 🧠 Attack Simulation — Suspicious Process Access

## Overview

This exercise demonstrates Sysmon Process Access telemetry on the Windows laboratory endpoint.

The objective is to understand how process-to-process access can be monitored and investigated.

> ⚠️ The initial test uses a controlled laboratory process and does not require credential extraction.

---

## 🎯 Objective

- Enable Sysmon Process Access telemetry.
- Generate controlled process-access activity.
- Identify Event ID 10.
- Investigate source and target processes.
- Develop contextual detection logic.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Endpoint | Windows 11 |
| Endpoint IP | `10.0.2.6` |
| Monitoring | Sysmon |
| Log Collector | Winlogbeat |
| SIEM | ELK Stack / Splunk |

---

## 🧪 Laboratory Test

A controlled process-access test is performed against a non-sensitive laboratory process.

```text
Test Process: Completed
