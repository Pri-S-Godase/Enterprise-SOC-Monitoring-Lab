# ⚡ Attack Simulation — Suspicious PowerShell Activity

## Overview

This exercise demonstrates how PowerShell activity can be monitored using Windows process telemetry and PowerShell Script Block Logging.

The initial validation uses benign commands to verify that the telemetry pipeline is functioning correctly.

> ⚠️ All testing is performed on the Windows laboratory VM.

---

## 🎯 Objective

- Verify PowerShell logging.
- Generate process creation telemetry.
- Generate PowerShell Script Block telemetry.
- Investigate PowerShell execution.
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

## ⚔️ Simulation

A benign PowerShell command can be executed:

```powershell
powershell.exe -NoProfile -Command "Write-Host 'SOC LAB TEST'"
