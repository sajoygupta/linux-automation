# 🚀 Automated Server Monitoring & Alerting System

A robust, real-time Linux server monitoring and alerting infrastructure built with **Prometheus**, **Node Exporter**, **Alertmanager**, and **Telegram Bot Integration**.

---

## 📌 Architecture Overview

* **Monitoring Server IP:** `115.187.18.144` (Prometheus & Alertmanager)
* **Client Server IP:** `115.187.18.151` (Node Exporter)
* **Alert Receiver:** Telegram Channel/Chat via Custom Telegram Bot

---

## ⚡ Active Alert Rules Configured

| Alert Name | Metric Condition | Evaluation Time | Severity |
| :--- | :--- | :--- | :--- |
| **InstanceDown** | `up == 0` | 10s | Critical |
| **ServerRebooted** | `node_time_seconds - node_boot_time_seconds < 300` | 10s | Warning |
| **HighMemoryUsage** | RAM usage > 50% | 1m | Warning |
| **HighCpuUsage** | CPU usage > 70% | 1m | Warning |
| **HighDiskUsage** | Disk usage > 80% | 2m | Warning |

---

## 📁 Repository Structure

```text
.
├── alert.rules.yml       # Custom Prometheus alerting thresholds & rules
├── prometheus.yml        # Prometheus global & scrape configurations
├── alertmanager.yml      # Alertmanager configuration (Telegram receiver)
└── README.md             # Project documentation
