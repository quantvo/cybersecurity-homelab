# Lab Architecture & Step-by-Step Environment Setup

This guide walks through building the entire isolated cybersecurity homelab from scratch on **Proxmox VE 9.3**. By the end, you will have a segmented virtual network (`10.10.60.0/24`) that blocks access to your home LAN while allowing outbound internet via SNAT, a hardened target server running **OWASP Juice Shop** and **Suricata IDS**, and a **Kali Linux** attacker VM—all backed by clean snapshots.

---

## Prerequisites

* **Hypervisor:** Proxmox VE 9.x host with at least **16 GB RAM** (32 GB recommended if adding a SIEM VM later) and wired Ethernet on your home LAN (`192.168.X.0/24`).
* **ISOs uploaded to Proxmox** (`Node -> local -> ISO Images -> Upload`):
  * **Ubuntu Server 24.04.5 LTS** (`.iso`)
  * **Kali Linux Installer** (`.iso`)
* **Proxmox SDN enabled:** Built into Proxmox VE 8.1+ and 9.x by default.

---

## Architecture Overview

<p align="center">
  <img src="images/lab-architecture.png" alt="Proxmox VE 9.3 Lab Network Architecture" width="600">
</p>

The lab runs on a dedicated **Proxmox VE 9.3** hypervisor on the home LAN (`192.168.X.0/24`) and uses a layered network design to safely emulate attacks without exposing the physical household network:

* **Isolated Virtual Network (`labzone` / `vnetlab`):** All lab VMs sit inside a Proxmox SDN Simple Zone on the `10.10.60.0/24` subnet (gateway `10.10.60.1`). SNAT is enabled at the Proxmox host so VMs can pull OS updates, Docker images, and Suricata rulesets from the internet without being directly reachable from the home LAN.
* **Egress Segmentation (`lab-isolation`):** A Proxmox Datacenter Security Group attached to each VM explicitly drops outbound traffic destined for `192.168.X.0/24` and the Proxmox management interface. This closes the common SNAT routing loophole while keeping internal lab traffic (`10.10.60.0/24`) and outbound internet access intact.
* **Target & Blue-Team Sensor (`VM 101` — `ubuntu-target`, `10.10.60.10`):** Hosts a containerized **OWASP Juice Shop** web application on port `3000`, monitors live traffic on `ens18` with **Suricata IDS** (`eve.json`), and enforces host- and container-level active containment via raw **`iptables`** (`INPUT` and `DOCKER-USER` chains).
* **Adversary Simulator (`VM 102` — `kali-attacker`, `10.10.60.20`):** Generates controlled reconnaissance, web probes, and SQL injection payloads against `ubuntu-target` to validate IDS detection coverage and firewall containment rules.

---

## Step 1: Create the Isolated Virtual Network (Proxmox SDN)

Instead of plugging lab VMs directly into your home router (`vmbr0`), create a dedicated internal virtual network using Proxmox Software-Defined Networking (SDN).

1. **Create a Simple Zone:**
   * Navigate to **Datacenter → SDN → Zones → Add → Simple**.
   * **ID:** `labzone`
   * Click **Add**.
2. **Create a VNet (Virtual Switch):**
   * Navigate to **Datacenter → SDN → VNets → Create**.
   * **Name:** `vnetlab`
   * **Zone:** `labzone`
   * Click **Create**.
3. **Create the Lab Subnet with SNAT:**
   * Select `vnetlab`, then in the right-hand **Subnets** pane click **Create**.
   * **Subnet:** `10.10.60.0/24`
   * **Gateway:** `10.10.60.1`
   * **SNAT:** Check the box *(allows VMs to reach the internet for `apt` and Docker pulls without exposing them to inbound home-LAN connections)*.
   * Click **Create**.
4. **Apply SDN Changes:**
   * Navigate to **Datacenter → SDN** and click **Apply**.
   * *Verification:* Wait until the task status shows `TASK OK` and `vnetlab` appears with a green status under your Proxmox node.

---

## Step 2: Block the NAT Isolation Trap (Proxmox Firewall)

> **Why this matters:** Enabling SNAT gives lab VMs internet access, but it also allows them to route traffic *into* your physical home network (`192.168.X.0/24`) and Proxmox management UI. You must explicitly drop outbound traffic toward your home LAN.

1. **Enable the Datacenter Firewall:**
   * Navigate to **Datacenter → Firewall → Options**.
   * Double-click **Firewall**, check **Yes**, and click **OK**.
   * *(Make sure you do not lock yourself out of Proxmox—default Datacenter Input policy is `DROP` only when you change it, and Proxmox automatically allows port `8006` and `22` from the management subnet, or verify your existing rules first.)*
2. **Create the `lab-isolation` Security Group:**
   * Navigate to **Datacenter → Firewall → Security Groups → Create**.
   * **Name:** `lab-isolation`
   * **Comment:** `Isolate 10.10.60.0/24 lab VMs from home LAN`
3. **Add Rules to `lab-isolation` (in this exact order):**
   Select `lab-isolation`, click **Add**, and create the following rules (check **Enable** on every rule):

   | Order | Direction | Action | Dest. IP / CIDR | Comment |
   | :--- | :--- | :--- | :--- | :--- |
   | **1** | `out` | `ACCEPT` | `10.10.60.0/24` | Allow internal lab communication |
   | **2** | `out` | `DROP` | `192.168.X.0/24` | Block home LAN & Proxmox management *(replace `X` with your actual LAN subnet)* |

   *(With the default VM outbound policy left at `ACCEPT`, anything not matching `192.168.X.0/24`—such as public internet IPs—is allowed out via SNAT.)*

---

## Step 3: Provision `VM 101` (`ubuntu-target`)

### 3.1 Create the VM in Proxmox
Click **Create VM** in the top-right corner of Proxmox and configure each tab:

* **General:** VM ID `101`, Name `ubuntu-target`
* **OS:** Select your **Ubuntu Server 24.04.5 LTS** ISO
* **System:** Leave defaults
* **Disks:** Disk size `32` GiB
* **CPU:** `2` cores
* **Memory:** `4096` MiB (4 GB)
* **Network:**
  * **Bridge:** `vnetlab`
  * **Firewall:** **Checked** *(critical—Security Groups will not apply if this is unchecked)*
* **Confirm:** Finish (do not start yet).

### 3.2 Attach the Isolation Firewall Before First Boot
1. Go to **`VM 101 (ubuntu-target)` → Firewall → Insert: Security Group**.
   * **Security Group:** `lab-isolation`
   * **Enable:** Checked → Click **Add**.
2. Go to **`VM 101` → Firewall → Options**.
   * Double-click **Firewall**, check **Yes**, and click **OK**.

### 3.3 Install Ubuntu Server with a Static IP
Start `VM 101`, open **Console**, and step through the Ubuntu Server installer:

1. **Network Connections:** Select `ens18` → **Edit IPv4** → **Manual**:
   * **Subnet:** `10.10.60.0/24`
   * **Address:** `10.10.60.10`
   * **Gateway:** `10.10.60.1`
   * **Name servers:** `1.1.1.1`
2. **Profile Setup:**
   * **Server name:** `ubuntu-target`
   * **Username:** `labuser`
3. **SSH Setup:** Check **Install OpenSSH server**.
4. Complete the installation and reboot.

### 3.4 Verify Network & Isolation
Log in as `labuser` on `ubuntu-target` and run:

```bash
# Confirm static IP on ens18
ip -4 addr show ens18

# Confirm home LAN is BLOCKED (replace X with your LAN subnet)
ping -c 2 -W 2 192.168.X.1

# Confirm outbound SNAT internet WORKS
ping -c 2 -W 2 1.1.1.1
```

*Expected Results:* `ens18` shows `10.10.60.10/24`, the home LAN ping returns **`100% packet loss`**, and `1.1.1.1` returns **`0% packet loss`**.

### 3.5 Install Docker & Deploy OWASP Juice Shop
Update packages and install Docker, `jq`, and `curl`:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io jq curl
sudo systemctl enable --now docker
```

Deploy OWASP Juice Shop exposed on port `3000`:

```bash
sudo docker run -d \
  --name juice-shop \
  --restart unless-stopped \
  -p 3000:3000 \
  bkimminich/juice-shop
```

*Verification:* Wait ~15 seconds for Node.js to initialize, then confirm the app responds:

```bash
sudo docker ps
curl -sI [http://127.0.0.1:3000](http://127.0.0.1:3000) | head -n 1
```

*Expected Result:* Container status is `Up` and `curl` returns **`HTTP/1.1 200 OK`**.

### 3.6 Install & Configure Suricata IDS
Install Suricata and pull the default **Emerging Threats (ET Open)** ruleset:

```bash
sudo apt install -y suricata
sudo suricata-update
```

Create a dedicated file for your custom detection rules (so `suricata-update` never overwrites them):

```bash
sudo mkdir -p /etc/suricata/rules
sudo touch /etc/suricata/rules/local.rules
```

Edit `/etc/suricata/suricata.yaml` (`sudo nano /etc/suricata/suricata.yaml`) and make these **three changes**:

1. **Set `HOME_NET`** (near the top under `vars: -> address-groups:`):
   ```yaml
   HOME_NET: "[10.10.60.10/32]"
   ```
2. **Set the capture interface** (search with `Ctrl+W` for `af-packet:`):
   ```yaml
   af-packet:
     - interface: ens18
   ```
3. **Register `local.rules`** (find the exact line with `grep -n "rule-files:" /etc/suricata/suricata.yaml` and add the second line with matching 2-space indentation):
   ```yaml
   rule-files:
     - suricata.rules
     - /etc/suricata/rules/local.rules
   ```

Validate the configuration and start the service:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
sudo systemctl enable --now suricata
systemctl is-active suricata
```

*Verification:* `suricata -T` finishes with `Configuration provided was successfully loaded. Exiting.` (`2 rule files processed`, `0` failed), `systemctl is-active suricata` outputs `active`, and `eve.json` logs live heartbeats:

```bash
sudo tail -n 3 /var/log/suricata/eve.json | jq '{timestamp, event_type, src_ip, dest_ip}'
```

### 3.7 Take a Baseline Snapshot
Before running any attacks, go to **`VM 101` → Snapshots → Take Snapshot**:
* **Name:** `juiceshop-suricata-ready`
* **Include RAM:** **Unchecked**

---

## Step 4: Provision `VM 102` (`kali-attacker`)

### 4.1 Create the VM & Attach the Firewall
Click **Create VM** in Proxmox:

* **General:** VM ID `102`, Name `kali-attacker`
* **OS:** Select your **Kali Linux Installer** ISO
* **Disks:** `43` GiB (40+ GiB recommended for Kali default tools)
* **CPU:** `2` cores
* **Memory:** `4096` MiB (4 GB)
* **Network:** Bridge `vnetlab`, **Firewall: Checked**

Before starting the VM, attach the same isolation controls:
1. **`VM 102` → Firewall → Insert: Security Group** → `lab-isolation` (**Enable:** Checked).
2. **`VM 102` → Firewall → Options** → **Firewall: Yes**.

### 4.2 Install Kali Linux & Set Static IP
Start `VM 102` and run through the Kali graphical installer:
* **Hostname:** `kali-attacker`
* **Network configuration:** If DHCP is not enabled on `vnetlab`, choose **Configure network manually**:
  * **IP address:** `10.10.60.20`
  * **Netmask:** `255.255.255.0`
  * **Gateway:** `10.10.60.1`
  * **Name server:** `1.1.1.1`
* Complete installation and log in.

*(If you skipped manual IP setup during installation, configure it after login via NetworkManager GUI or `nmcli` to `10.10.60.20/24`, gateway `10.10.60.1`, DNS `1.1.1.1`.)*

### 4.3 Verify Isolation & Target Reachability
Open a terminal on `kali-attacker` and run:

```bash
# 1. Confirm static IP
ip -4 addr show eth0

# 2. Confirm home LAN is BLOCKED (replace X with your LAN subnet)
ping -c 2 -W 2 192.168.X.1

# 3. Confirm ubuntu-target is reachable
ping -c 2 -W 2 10.10.60.10

# 4. Confirm OWASP Juice Shop is reachable on port 3000
curl -sI [http://10.10.60.10:3000](http://10.10.60.10:3000) | head -n 1
```

*Expected Results:*
* Home LAN ping returns **`100% packet loss`**.
* `10.10.60.10` ping returns **`0% packet loss`**.
* `curl` returns **`HTTP/1.1 200 OK`**.

### 4.4 Take a Baseline Snapshot
Go to **`VM 102` → Snapshots → Take Snapshot**:
* **Name:** `kali-clean-baseline`
* **Include RAM:** **Unchecked**

---

## Step 5: Snapshot Reference

Always take snapshots with **Include RAM unchecked** before major changes so you can roll back cleanly in seconds.

| VM | Snapshot Name | State Preserved |
| :--- | :--- | :--- |
| `VM 101` (`ubuntu-target`) | `juiceshop-suricata-ready` | Ubuntu 24.04.5 LTS, Docker + Juice Shop (`:3000`), Suricata IDS with ET Open ruleset active |
| `VM 101` (`ubuntu-target`) | `session06-complete` | Juice Shop + Suricata ET Open + validated custom SQLi rule (`sid:1000001`), clean `iptables` state |
| `VM 102` (`kali-attacker`) | `kali-clean-baseline` | Isolated Kali Linux configured on `10.10.60.20/24` with verified connectivity to `VM 101` |

---

## Lab Sessions Using This Environment
* [Session 06: Custom Suricata IDS Detection & Docker-Aware iptables Containment](../sessions/session-06.md)
