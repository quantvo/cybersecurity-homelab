# Session 06: Isolated Attack Lab, Custom Suricata IDS Detection & Docker-Aware `iptables` Containment
**Date:** 1-2 January 2027

## Overview
This lab demonstrates a full blue-team detection and response workflow inside an isolated Proxmox VE network: deploying a containerized web application (**OWASP Juice Shop**), running controlled reconnaissance and SQL injection (SQLi) probes from **Kali Linux**, identifying a real detection blind spot in the default **Suricata ET Open** ruleset, engineering and validating a custom Suricata signature, and executing host-level active containment with raw **`iptables`** (specifically addressing the Docker `PREROUTING` bypass).

---

## Lab Architecture & Network Isolation

> **Prerequisites:** Full Proxmox SDN, `lab-isolation` firewall, and VM provisioning steps are documented in the [Lab Architecture & Environment Setup](../docs/lab-setup.md).

| Component | Role | OS / Stack | Lab IP |
| :--- | :--- | :--- | :--- |
| **Proxmox SDN (`labzone` / `vnetlab`)** | Isolated Simple Zone w/ SNAT | Proxmox VE 9.3 | `10.10.60.0/24` |
| **`ubuntu-target` (`VM 101`)** | Target Server, IDS Sensor, Firewall | Ubuntu Server 24.04.5 LTS, Docker, Juice Shop (`:3000`), Suricata | `10.10.60.10` |
| **`kali-attacker` (`VM 102`)** | Adversary Simulation | Kali Linux (Nmap, `curl`) | `10.10.60.20` |

### Mitigating the NAT Isolation Trap
SNAT provides outbound internet access for package updates, but without explicit egress filtering, VMs inside an SDN Simple Zone can still route packets to the host's home LAN (`192.168.X.0/24`). To enforce strict isolation, a Proxmox Datacenter Security Group (`lab-isolation`) was attached to both VMs to:
* **DROP** all outbound traffic to the home LAN subnet and Proxmox management IPs.
* **ALLOW** internal lab communication (`10.10.60.0/24`) and outbound SNAT internet access.

Baseline VM snapshots (`juiceshop-suricata-ready`) were taken prior to testing to ensure clean reproducibility.

---

## Phase 1: Baseline IDS Deployment & Adversary Emulation

Suricata was deployed on `ubuntu-target` monitoring `ens18` with `HOME_NET: "[10.10.60.10/32]"` and JSON telemetry written to `/var/log/suricata/eve.json`.

From `kali-attacker` (`10.10.60.20`), three controlled probes were executed:

```bash
# 1. Service & script reconnaissance
sudo nmap -sS -sV -sC -p 22,80,443,3000 10.10.60.10

# 2. Actual SQL injection payload using a standard curl User-Agent
curl -sG "[http://10.10.60.10:3000/rest/products/search](http://10.10.60.10:3000/rest/products/search)" --data-urlencode "q=' OR 1=1--" > /dev/null

# 3. Harmless query using a known scanner User-Agent
curl -s -A "sqlmap/1.8" "[http://10.10.60.10:3000/rest/products/search?q=1](http://10.10.60.10:3000/rest/products/search?q=1)" > /dev/null
```

---

## Phase 2: Alert Triage & Detection Gap Analysis

Summarizing `eve.json` alerts on `ubuntu-target` revealed both true positives and a critical blind spot:

```bash
sudo jq -r 'select(.event_type=="alert") | "\(.src_ip) -> :\(.dest_port) | \(.alert.signature)"' /var/log/suricata/eve.json | sort | uniq -c | sort -nr
```

* **Caught by ET Open:**
  * `ET SCAN Potential SSH Scan` (`:22` from Nmap)
  * `ET SCAN Sqlmap SQL Injection Scan` (`:3000` triggered solely by the `sqlmap/1.8` User-Agent on a harmless `q=1` request)
* **Protocol Fingerprinting Noise:** `nmap -sV` generated `SURICATA Applayer` / `HTTP` mismatch alerts and `ET SCAN MS Terminal Server Traffic on Non-standard Port` on `:3000` while probing the port with non-HTTP payloads.
* **The Blind Spot (Missed):** The actual SQL injection payload (`q=' OR 1=1--`) triggered **zero SQLi alerts**.

### Root Cause of the Miss
1. **Tool-centric vs. payload-centric signatures:** Community rulesets reliably catch loud scanner User-Agents (`sqlmap`), but avoid broad generic SQLi rules to minimize false positives.
2. **Non-standard port:** Juice Shop runs on port `3000`, which falls outside Suricata's default `$HTTP_PORTS` variable.
3. **URL encoding:** `--data-urlencode` transmitted the payload as `%27%20OR%201%3D1--` / `%27+OR+1%3D1--` on the wire.

> `[Insert Screenshot: images/01-et-open-alert-summary.png]`

---

## Phase 3: Custom Suricata Rule Engineering

To close the gap without modifying vendor-managed rules (which `suricata-update` overwrites), a dedicated `/etc/suricata/rules/local.rules` file was created and registered under `rule-files:` in `/etc/suricata/suricata.yaml`.

### Custom Signature (`sid:1000001`)
```suricata
alert http $EXTERNAL_NET any -> $HOME_NET 3000 (msg:"SQLi attempt on Juice Shop"; flow:established,to_server; http.uri; url_decode; content:"/rest/products/search"; nocase; pcre:"/'\s*or\s+/i"; classtype:web-application-attack; sid:1000001; rev:1;)
```

### Key Engineering & Troubleshooting Notes
* **Statefulness (`flow:established,to_server`):** Ensures alerts only fire on established client-to-server TCP sessions.
* **Decoding (`url_decode;`):** Initial testing without the `url_decode;` transform produced no alerts because `pcre:"/'\s*or\s+/i";` did not match the raw URL-encoded query string (`%27+OR+1%3D1--`). Adding `url_decode;` inside the `http.uri;` sticky buffer normalized the URI prior to regex evaluation.
* **False-Positive Validation:**
  * **Configuration test:** `sudo suricata -T -c /etc/suricata/suricata.yaml -v` confirmed `2 rule files processed` with `0` errors.
  * **Negative test (`q=apple`):** **0 alerts** (confirmed normal product searches do not trigger the rule).
  * **Positive test (`q=' OR 1=1--`):** Immediately triggered `sid:1000001` (`SQLi attempt on Juice Shop`) in `eve.json`.

> `[Insert Screenshot: images/02-custom-rule-alert-sid-1000001.png]`

---

## Phase 4: Host-Level Active Containment (`iptables` + Docker Gotcha)

Once `10.10.60.20` was confirmed as malicious, host-level containment was applied on `ubuntu-target` to log and drop all traffic from the attacker IP.

### Why `INPUT` Alone Fails for Docker Containers
Because Juice Shop is published via Docker (`-p 3000:3000`), Docker creates `PREROUTING` DNAT rules that rewrite incoming traffic for `:3000` to the container's internal bridge IP (`172.17.0.2`) and send it through the `FORWARD` path—completely bypassing the host's `INPUT` chain. Effective containment requires enforcing rules in both **`INPUT`** (host services like SSH/ICMP) and **`DOCKER-USER`** (Docker's pre-forwarding hook).

### Containment Rules Implemented
```bash
# Block and log traffic targeting the Ubuntu host (SSH, ICMP)
sudo iptables -I INPUT 1 -s 10.10.60.20 -j DROP
sudo iptables -I INPUT 1 -s 10.10.60.20 -j LOG --log-prefix "IPTABLES-DROP-HOST: " --log-level 4

# Block and log traffic destined for Docker containers (Juice Shop :3000)
sudo iptables -I DOCKER-USER 1 -i ens18 -s 10.10.60.20 -j DROP
sudo iptables -I DOCKER-USER 1 -i ens18 -s 10.10.60.20 -j LOG --log-prefix "IPTABLES-DROP-DOCKER: " --log-level 4
```

### Verification & Telemetry Proof
* **Attacker perspective (`kali-attacker`):** `curl --max-time 3 http://10.10.60.10:3000` timed out, and `ping 10.10.60.10` returned `100% packet loss`.
* **Defender perspective (`ubuntu-target`):** `iptables -nv --line-numbers` showed matching packet counters incrementing on both `LOG` and `DROP` rules, and `journalctl -k` captured structured kernel logs ready for SIEM ingestion:
  * `IPTABLES-DROP-DOCKER`: `IN=ens18 OUT=docker0 SRC=10.10.60.20 DST=172.17.0.2 PROTO=TCP DPT=3000` (proving DNAT to the container bridge was intercepted before delivery).
  * `IPTABLES-DROP-HOST`: `IN=ens18 SRC=10.10.60.20 DST=10.10.60.10 PROTO=ICMP TYPE=8` (proving host-level drops).

> `[Insert Screenshot: images/03-iptables-containment-journalctl.png]`

---

## Cleanup & Next Steps
After verifying containment, the four temporary `iptables` rules were removed and a clean Proxmox snapshot (`session06-complete`) was created.

**Next (Session 07):** Deploy a **Wazuh SIEM** VM on the lab network to centralize and correlate Suricata `eve.json` alerts, Ubuntu authentication logs, and `IPTABLES-DROP` kernel events in a single dashboard.
