# 🔐 Attack Simulation — SSH Brute Force

## Overview

This exercise simulates repeated SSH authentication failures against the Ubuntu Server laboratory system.

The objective is to determine whether the SOC can identify abnormal authentication activity and distinguish repeated failures from legitimate login behavior.

> ⚠️ This test is restricted to the authorized Ubuntu laboratory server.

---

## 🎯 Objective

- Generate controlled SSH authentication failures.
- Collect Ubuntu authentication logs.
- Detect repeated failed authentication.
- Identify the source IP.
- Determine whether successful authentication occurs afterward.
- Investigate the activity through the SIEM.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Attacker IP | `10.0.2.5` |
| Target | Ubuntu Server |
| Target IP | `10.0.0.4` |
| Service | SSH |
| Log Source | `/var/log/auth.log` |
| Log Collector | Filebeat |
| SIEM | ELK Stack / Splunk |

---

## 👤 Laboratory Account

A dedicated laboratory account should be used.

```text
Username: labuser
Target: 10.0.0.4
