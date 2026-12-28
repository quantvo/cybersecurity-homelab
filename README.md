# Cybersecurity Homelab

A personal homelab built to learn and experiment with cybersecurity tools, networking, and self-hosting—going slowly and building up from little prior experience.

Originally started on my daily-driver laptop, the lab has now been migrated to a dedicated 24/7 Proxmox VE server.

---

## Current Homelab Server (Dedicated Host)

* **Model:** Lenovo ThinkPad P1 Gen 4
* **CPU:** 11th Gen Intel Core i7-11850H @ 2.50 GHz (8 cores / 16 threads)
* **RAM:** 32 GB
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

* [x] **Session 01:** Initial isolated VirtualBox lab setup, Nmap reconnaissance, Wireshark traffic analysis (plaintext Telnet vs. encrypted SSH), SSH brute-force exercise, and authentication log review
* [x] **Session 02:** Automated SSH brute-force prevention with Fail2ban, service enumeration and log correlation (FTP, SMTP, MySQL), MITRE ATT&CK mapping, and risk-prioritized vulnerability triage
* [x] **Session 03:** Hardware migration to a dedicated ThinkPad running Proxmox VE 9.3—24/7 headless configuration (lid switch, battery thresholds, console screen blanking), `no-subscription` repository setup, and full system upgrade
* [ ] **Session 04:** Deploy Pi-hole in a lightweight LXC container
* [ ] Rebuild and expand isolated offensive/defensive lab VMs on Proxmox (Kali Linux, Metasploitable 2, Wazuh SIEM)
