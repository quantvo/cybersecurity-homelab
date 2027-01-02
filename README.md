# Cybersecurity Homelab

A personal homelab built to learn and experiment with cybersecurity tools, networking, and self-hosting—going slowly and building up from little prior experience.

Originally started on my daily-driver laptop, the lab has now been migrated to a dedicated 24/7 Proxmox VE server.

---

## Current Homelab Server (Dedicated Host)

* **Model:** Lenovo ThinkPad P1 Gen 4
* **CPU:** 11th Gen Intel Core i7-11850H @ 2.50 GHz (8 cores / 16 threads)
* **RAM:** 32 GB (2 × 16 GB Samsung DDR4-3200)
* **Storage:** 512 GB NVMe SSD
* **Hypervisor:** Proxmox VE 9.3 (`no-subscription` repo, fully updated)
* **Networking:** Conecto USB-C 2.5 Gbps Ethernet Adapter (Cat 6)
* **24/7 Config:** Headless operation (lid-close suspend disabled, 60-second automatic console screen blanking, and persistent 75%–80% battery charge thresholds)

---

## Previous Lab Host / Management Laptop

* **Laptop:** ASUS Vivobook S 14 (M5406UA)
* **Processor:** AMD Ryzen 7 8845HS w/ Radeon 780M Graphics 3.80 GHz
* **Installed RAM:** 16 GB LPDDR5X-7500
* **Storage:** 500 GB SSD
* **OS:** Windows 11 Pro

---

## Roadmap

## Roadmap

- [x] **Session 01:** Initial isolated VirtualBox lab setup, Nmap reconnaissance, Wireshark traffic analysis (plaintext Telnet vs. encrypted SSH), SSH brute-force exercise, and authentication log review
- [x] **Session 02:** Automated SSH brute-force prevention with Fail2ban, service enumeration and log correlation (FTP, SMTP, MySQL), MITRE ATT&CK mapping, and risk-prioritized vulnerability triage
- [x] **Session 03:** Hardware migration to a dedicated ThinkPad running Proxmox VE 9.3—24/7 headless configuration (lid switch, battery thresholds, console screen blanking), `no-subscription` repository setup, and full system upgrade
- [x] **Session 04:** Deploy Pi-hole as a network-level DNS sinkhole in an unprivileged Debian 13 LXC container (`nesting=1`), audit ISP router DNS/DHCP constraints, configure manual per-device DNS to avoid a household SPOF, add HaGeZi Multi PRO (Adblock syntax), and verify filtering via `nslookup` and Query Log
- [x] **Session 05**: Pair Pi-hole with Unbound as a local recursive DNS resolver (with DNSSEC validation) and harden the container using the Proxmox VE built-in firewall (default-deny, least-privilege ruleset) with active port and DNS verification (dig, nslookup, ping, and Test-NetConnection).
- [x] **Session 06:** Build an isolated offensive/defensive Proxmox subnet with **Kali Linux** and a modern **Ubuntu Server target VM** (hosting OWASP Juice Shop / DVWA in Docker), deploy **Suricata IDS**, trigger real network/web alerts, and write custom detection rules
- [ ] **Session 07:** Deploy **Wazuh SIEM** to centralize authentication logs, firewall drops, and Suricata `eve.json` alerts from the isolated lab into a unified mini-SOC dashboard
- [ ] **Session 08 *(Optional)*:** Expand the mini-SOC with a **Windows endpoint** (Sysmon + Wazuh agent) to practice Windows event log analysis and detection engineering
