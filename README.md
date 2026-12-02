# Network & Infrastructure Monitoring Lab (PRTG & Grafana + Prometheus)

Hands-on Network Operations Center (NOC) and Linux Infrastructure Monitoring lab report and incident simulations executed on a virtualized environment (**Windows Host + Kali Linux VM**).

- **Author:** Shubham Akbari
- **Date:** 02 December 2026
- **Report File:** [`report/Virtual_NOC_and_Grafana_Monitoring_Project.pptx`](report/Virtual_NOC_and_Grafana_Monitoring_Project.pptx)

---

## Repository Structure

```text
├── README.md
├── report/
│   └── Virtual_NOC_and_Grafana_Monitoring_Project.pptx
└── screenshots/
    ├── project1-prtg/          # 13 screenshots covering setup, baseline, Apache outage & recovery
    └── project2-grafana/       # 11 screenshots covering Node Exporter, Prometheus, Grafana & CPU spike
```

---

## Lab Environment & Architecture

| Component | Details |
| :--- | :--- |
| **Host Machine** | Windows Laptop running PRTG Network Monitor (Local Probe at `127.0.0.1`) |
| **Target VM** | Kali Linux VM (`192.168.56.10`) on VirtualBox Host-Only Network (`192.168.56.0/24`) |
| **Project 1 Stack** | PRTG Network Monitor (Free 100 Sensors), `snmpd` (SNMP v2c, UDP 161), Apache2 (HTTP, TCP 80) |
| **Project 2 Stack** | Prometheus Node Exporter (`:9100`), Prometheus (`:9090`), Grafana (`:3000`), `stress-ng` |

---

## Project 1: Virtual NOC Network Monitoring & Incident Management (PRTG)

### Objective
Monitor core health and availability metrics (Ping, CPU Load, RAM, Disk, Network Interface Traffic, Port 80, and HTTP) of a Kali Linux VM from a Windows PRTG server, simulate a service outage, troubleshoot via elimination, restore service, and document the incident.

### Setup & Verification Highlights
1. **PRTG Installation:** Installed PRTG in Express Mode (`http://127.0.0.1`). Resolved installer Application Control block (Error 4551) by moving the installer to `C:\PRTG` and running as Administrator.
2. **Linux Services (`192.168.56.10`):** Enabled `apache2` on port 80 and configured `/etc/snmp/snmpd.conf` (`agentaddress udp:161`, `rocommunity public default -V all`, `includeAllDisks 10%`).
3. **Connectivity & SNMP Check:** Verified 0% packet loss (`TTL=64`) from Windows and confirmed interface/disk OIDs using `snmpwalk -v2c -c public 192.168.56.10`.
4. **Baseline:** Added `Kali-Linux` (`#2078`) with `Ping v2` as dependency; all **10 sensors** reported **Up** (Ping `0–1 ms`, Free RAM `~61%`, Free Disk `81 GB`).

### Incident Summary (`INC-001`)

| Field | Details |
| :--- | :--- |
| **Incident ID** | `INC-001` |
| **Title** | Apache2 Web Service Down on Kali Linux VM |
| **Severity** | P2 – Medium |
| **Affected System** | Kali Linux VM (`192.168.56.10`) |
| **Failure / Restored** | `18:28:57 IST` / `18:32:47 IST` (~3 min 50 s downtime) |
| **Detection** | PRTG triggered Down alarms on **HTTP** and **Port 80** (`Connection refused - Socket Error #10061`) while Ping, CPU, RAM, and Disk remained green |
| **Root Cause** | `apache2` service stopped intentionally (`sudo systemctl stop apache2`) |
| **Resolution** | Restarted service via `sudo systemctl start apache2` and verified all 10 PRTG sensors returned to **Up** |

### Project 1 Screenshots

| Setup & Baseline | Incident & Recovery |
| :---: | :---: |
| ![PRTG Welcome](screenshots/project1-prtg/01-prtg-welcome-dashboard.png)<br>*PRTG Welcome Dashboard* | ![Apache Stopped](screenshots/project1-prtg/08-incident-apache2-stopped-status.png)<br>*Apache2 Inactive (Dead)* |
| ![SNMP Configured](screenshots/project1-prtg/03-kali-snmpd-configured.png)<br>*SNMP Daemon Active (UDP 161)* | ![PRTG Alarms](screenshots/project1-prtg/10-incident-prtg-alarms.png)<br>*PRTG HTTP & Port Alarms* |
| ![Baseline 10 Sensors](screenshots/project1-prtg/07-prtg-baseline-all-10-sensors-up.png)<br>*All 10 Sensors Up (Baseline)* | ![All Sensors Restored](screenshots/project1-prtg/13-recovery-prtg-all-sensors-up.png)<br>*All 10 Sensors Restored* |

---

## Project 2: Linux Infrastructure Monitoring & Grafana Dashboard (Prometheus)

### Objective
Deploy an open-source time-series monitoring pipeline on Kali Linux (`192.168.56.10`) using **Node Exporter**, **Prometheus**, and **Grafana**, build a real-time dashboard with PromQL, simulate high CPU load, identify the offending process, and restore normal performance.

### PromQL Queries Configured

| Dashboard Panel | PromQL Expression | Purpose |
| :--- | :--- | :--- |
| **CPU Usage %** | `100 - avg(rate(node_cpu_seconds_total{mode="idle"}[1m]))*100` | Percentage of non-idle CPU time |
| **RAM Usage %** | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)*100` | Share of total physical memory in use |
| **Disk Usage %** | `100 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})*100` | Root filesystem utilization |
| **Network Traffic** | `rate(node_network_receive_bytes_total{device!="lo"}[1m])*8` | Inbound bits per second (excluding loopback) |
| **System Uptime** | `time() - node_boot_time_seconds` | Elapsed time since last boot |
| **Load Average** | `node_load1` | 1-minute system load average |

### Incident Summary (`INC-002`)

| Field | Details |
| :--- | :--- |
| **Incident ID** | `INC-002` |
| **Title** | High CPU Utilization on Kali Linux VM |
| **Severity** | P3 – Low (Lab Simulation) |
| **Affected System** | Kali Linux VM (`192.168.56.10`) |
| **Time Window** | `~19:50 IST` to `~19:54 IST` |
| **Detection** | Grafana CPU gauge spiked from `21.0%` to `100%` (red threshold) and 1-min load average jumped above `4` |
| **Root Cause** | Runaway CPU load generated via `stress-ng --cpu $(nproc) --timeout 300s &` (`stress-ng-cpu` at `84.9%` in `top`) |
| **Resolution** | Terminated workload using `pkill stress-ng`; CPU returned to `21.0%` and load average normalized |

### Project 2 Screenshots

| Pipeline & Dashboard | High CPU Spike & Recovery |
| :---: | :---: |
| ![Prometheus Targets](screenshots/project2-grafana/02-prometheus-targets-up.png)<br>*Prometheus Scrape Targets UP* | ![High CPU top](screenshots/project2-grafana/07-incident-stress-ng-top.png)<br>*`stress-ng-cpu` Spike in `top`* |
| ![Grafana Dashboard](screenshots/project2-grafana/05-grafana-dashboard-gauges-network.png)<br>*Grafana Gauges & Network Panel* | ![Grafana CPU 100%](screenshots/project2-grafana/08-incident-grafana-cpu-100.png)<br>*Grafana CPU Gauge at 100%* |
| ![Grafana Uptime & Load](screenshots/project2-grafana/06-grafana-dashboard-uptime-load.png)<br>*Uptime & Load Average Panels* | ![Grafana Recovered](screenshots/project2-grafana/10-recovery-grafana-cpu-normal.png)<br>*CPU Returned to Normal (21.0%)* |

---

## Key Takeaways & Next Steps
- **NOC Lifecycle Applied:** Monitor → Detect → Troubleshoot → Restore → Verify → Document.
- **Recommended Improvements:** Configure automated alerting via **PRTG Notification Triggers** (email/event log) and **Grafana Alert Rules** (CPU > 85%) to eliminate manual dashboard polling.
