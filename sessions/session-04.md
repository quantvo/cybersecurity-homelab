# Session 04: Pi-hole in Proxmox LXC
**Date:** 29 December 2026

---

Deployment, network integration, and verification of **Pi-hole** as a network-level DNS sinkhole running inside an unprivileged Proxmox VE LXC container.

---
## Overview: How Pi-hole Works

Before a device can connect to a website or service, it queries a **DNS server** to translate the domain name (e.g., `vg.no`) into an IP address. **Pi-hole** sits between your devices and the internet as a **DNS sinkhole**:

1. A client on the LAN sends a DNS query to Pi-hole (`192.168.1.100`).
2. Pi-hole checks the requested domain against its blocklists:
   * **Allowed domain:** Pi-hole forwards the query to the configured upstream DNS resolver (Cloudflare) and returns the real IP address to the client.
   * **Blocked domain (ads, trackers, telemetry):** Pi-hole "sinkholes" the request by returning `0.0.0.0` (or `::` for IPv6) instead of a real IP.
3. Because the client never receives a valid destination address, the unwanted content is never downloaded—blocking ads and telemetry at the network level, including in mobile apps and devices that do not support browser-based ad blockers.

## 1. Proxmox & LXC Setup

### Architecture Choice
I deployed Pi-hole in a dedicated **LXC container** rather than a full VM or Docker container. Because LXC shares the Proxmox host's Linux kernel, it keeps CPU and RAM overhead minimal while still providing an isolated filesystem and a dedicated static IP on the LAN. Keeping core infrastructure like DNS in its own container also isolates it from future services and lab experiments.

### Template & Container Configuration
First, I downloaded the latest Debian CT template (`debian-13-standard_13.6-1_amd64.tar.zst`) to Proxmox `local` storage.

<p align="center">
  <img src="screenshots/debian-template.png" alt="Selecting newest Debian CT template" width="800"><br>
  <em>Figure 1: Selecting the latest Debian CT template (debian-13-standard).</em>
</p>

I then created the container via **Create CT** with the following specifications:

| Setting | Value | Notes |
| :--- | :--- | :--- |
| **CT ID / Hostname** | `100` / `pihole` | — |
| **Privileges** | Unprivileged | Isolates container `root` from the Proxmox host |
| **Template** | `debian-13-standard` | Lightweight and officially supported by Pi-hole |
| **Disk** | `8 GiB` (`local-lvm`) | Sufficient for OS, Pi-hole, and query logs |
| **CPU / RAM / Swap** | `1 vCPU` / `512 MiB` / `512 MiB` | Pi-hole typically uses ~100–200 MiB RAM |
| **Network** | `vmbr0`, Static IPv4: `192.168.1.100/24`, Gateway: `192.168.1.1` | Static IP is required so clients always reach the DNS server at the same address |
| **DNS** | Empty (`use host settings`) | Ensures internet access during initial setup |

### Addressing the `systemd 257` Nesting Warning
Container creation succeeded with one warning:

> `WARN: Systemd 257 detected. You may need to enable nesting.`

Debian 13 ships with `systemd 257`, which relies on internal namespaces and cgroups for service isolation. To prevent services from failing inside the container, I enabled **`nesting=1`** under `Options → Features` and rebooted the container.

### Initial Verification & Updates
Inside the container console, I verified network configuration, confirmed no systemd units failed, and updated all packages:

```bash
ip a                      # Verified static IP (192.168.1.100/24) on eth0
systemctl --failed        # Confirmed 0 failed units under systemd 257
apt update && apt upgrade # Updated system packages and verified internet/DNS
```

---

## 2. Installing Pi-hole

Minimal Debian templates do not include `curl` by default, so I installed it and ran the official Pi-hole installer:

```bash
apt install curl
curl -sSL [https://install.pi-hole.net](https://install.pi-hole.net) | bash
```

*(Security note: Piping remote scripts directly into `bash` requires trusting the source; in higher-security environments, downloading and auditing the script before execution is preferable.)*

### Installer Choices
* **Upstream DNS Provider:** Cloudflare (fast public resolver for allowed queries).
* **Blocklist:** Included the default standard blocklist.
* **Web Admin Interface & Logging:** Enabled both the web dashboard and full query logging (`Show everything`) to inspect client traffic and troubleshoot blocked domains.

Once complete, the installer displayed the container's IP, web interface URL (`http://192.168.1.100/admin`), and an auto-generated admin password.

### Post-Install Hardening & Lifecycle
* **Password Protection:** Kept password authentication enabled on the web interface as a defense-in-depth measure, preventing other LAN devices from viewing query logs or modifying DNS records. The password can be changed anytime via:
  ```bash
  pihole setpassword
  ```
* **Service Verification:** Confirmed the DNS listener and blocking engine were active:
  ```bash
  pihole status
  ```
* **Resilience:** Enabled **Start at boot** (`Options → Start at boot`) in Proxmox and took a baseline snapshot (`pihole-working-baseline`) of the working container.

---

## 3. Router Audit & Network Trade-offs

Inspecting the ISP router (`192.168.1.1`) revealed two key constraints and one helpful default:
* **Locked DNS:** Custom DNS settings are unavailable under both LAN/DHCP and WAN (`Internet Access`).
* **IPv6 Disabled:** IPv6 is turned `OFF` on the LAN, preventing clients from bypassing Pi-hole via IPv6 DNS.
* **DHCP Pool Overlap:** The router's DHCP pool spans `192.168.1.64`–`192.168.1.243`, which overlaps with Pi-hole's static IP (`192.168.1.100`).

### Manual Per-Device DNS vs. Pi-hole DHCP
Because the ISP router locks DNS, the two standard options were:
1. Disable DHCP on the router and let Pi-hole act as the network's DHCP server.
2. Keep the router's DHCP server enabled and configure Pi-hole DNS manually on selected personal devices.

I chose **manual per-device DNS** to avoid making the Proxmox host a **Single Point of Failure (SPOF)** for the rest of the household while I continue experimenting on the server. To prevent IP collisions with the router's DHCP pool, I reserved `192.168.1.100` (via static lease / adjusting the DHCP pool range).

---

## 4. Client Configuration & Verification

### Windows PC
1. Configured the active network adapter's IPv4 DNS to **Manual**:
   * **Preferred DNS:** `192.168.1.100`
   * **Alternate DNS:** *Left empty* (adding a public fallback like `1.1.1.1` allows queries to bypass Pi-hole).
2. Flushed the local DNS cache and verified resolution using `nslookup`:

```powershell
ipconfig /flushdns
nslookup vg.no
nslookup doubleclick.net
```

* `vg.no` resolved normally via `Server: pi.hole` (`192.168.1.100`).
* `doubleclick.net` returned `0.0.0.0` / `::`, confirming the domain was sinkholed by Pi-hole.

### Android Phone
Android hides DNS fields when Wi-Fi is set to DHCP, so I switched the home Wi-Fi connection's **IP settings** to **Static**:

| Field | Value | Notes |
| :--- | :--- | :--- |
| **IP address** | `192.168.1.50` | Chosen outside the router's DHCP pool (`.64`–`.243`) to prevent conflicts |
| **Gateway** | `192.168.1.1` | — |
| **Network prefix length** | `24` | `/24` subnet mask |
| **DNS 1** | `192.168.1.100` | Pi-hole LXC |
| **DNS 2** | *Empty* | Left blank so traffic cannot leak past Pi-hole |

### Query Log Verification
Opening the Pi-hole **Query Log** confirmed active DNS filtering for the mobile client (`192.168.1.50`), blocking background app telemetry and analytics domains locally in microseconds (~12–48 µs), including:
* `logx.optimizely.com` (A/B testing & analytics)
* `eu1.clevertap-prod.com` (mobile app tracking)
* `firebaselogging.googleapis.com` & `crashlyticsreports-pa.googleapis.com` (app telemetry & crash reporting)

<p align="center">
  <img src="screenshots/pihole-dashboard.png" alt="Pi-hole web dashboard showing active DNS filtering" width="800"><br>
  <em>Figure 2: Pi-hole dashboard showing total queries, blocked percentage, and active clients.</em>
</p>

<p align="center">
  <img src="screenshots/pihole-query-log.png" alt="Pi-hole Query Log blocking mobile telemetry" width="800"><br>
  <em>Figure 3: Pi-hole Query Log showing blocked telemetry domains from the mobile client (192.168.1.50).</em>
</p>

---
## 5. Expanding Blocklists (HaGeZi Multi PRO)

To expand beyond the default StevenBlack list (85,524 exact domains) without overcomplicating maintenance, I evaluated two popular community approaches:
* **Firebog "Ticked" (25 separate lists):** Granular per-category control, but relies mostly on exact-match `hosts` lists and requires maintaining 25 independent URLs.
* **HaGeZi Multi PRO (1 consolidated list):** Actively maintained daily, aggregates ads, trackers, telemetry, scams, phishing, and malware, and uses **Adblock (ABP) syntax** (`||domain.com^`) to automatically block a domain along with all of its subdomains.

I chose **HaGeZi Multi PRO (Adblock format)** as a balanced, low-maintenance baseline that stays well within the container's 512 MiB RAM allocation:

```text
[https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt)
```

### Applying & Verifying via Gravity Update
After adding the list under **Lists** in the Pi-hole web UI, I ran **Tools → Update Gravity** (`pihole -g`) to download and compile the updated database:
* **StevenBlack (default):** `85,524` exact domains
* **HaGeZi Multi PRO:** `242,067` ABP-style domains
* **Total active blocklist:** `327,591` unique domains

<p align="center">
  <img src="screenshots/pihole-gravity-update.png" alt="Pi-hole Gravity update output showing HaGeZi Multi PRO added" width="800"><br>
  <em>Figure 4: Successful Gravity update compiling StevenBlack and HaGeZi Multi PRO (327,591 unique domains).</em>
</p>

## 6. Key Takeaways & Next Steps

### Takeaways
* **LXC vs. VM/Docker:** LXC provides near-zero overhead and native LAN networking in Proxmox, making it ideal for core infrastructure like DNS.
* **Debian 13 & `systemd 257`:** Newer systemd versions require `nesting=1` in unprivileged Proxmox LXC containers.
* **Real-World Constraints:** ISP-locked routers often force a trade-off between full-network automation (Pi-hole DHCP) and household resilience (manual DNS).
* **Blocklist Strategy:** A single consolidated Adblock-syntax list (HaGeZi Multi PRO) catches subdomains automatically and is easier to maintain than managing dozens of exact-match `hosts` lists.

### Next Steps
* Explore pairing Pi-hole with **Unbound** as a local recursive DNS resolver.
* Continue building out defensive services on Proxmox (e.g., Fail2ban, Wazuh).
