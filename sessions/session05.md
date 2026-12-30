# Session 05: Local Recursive DNS (Unbound + DNSSEC) & Proxmox Firewall Hardening
**Date:** 30 December 2026

---

Eliminated third-party upstream DNS providers by deploying **Unbound** as a local recursive, DNSSEC-validating resolver alongside Pi-hole in CT 100, then hardened the container's network boundary using the **Proxmox VE built-in firewall** with a default-deny, least-privilege ruleset.

---

## Overview: What Is Unbound? Why Pair It With Pi-hole?

DNS (Domain Name System) translates human-readable domain names into IP addresses. 
A recursive resolver handles this lookup in steps: it starts by querying a root DNS server, 
moves on to the appropriate top-level domain server (such as .com), and finally retrieves the IP address 
from the website's authoritative server. It also caches the answers, so it doesn't have to repeat every step 
each time.

Pi-hole filters out ads and trackers, but forwards the remaining requests to a 
third-party resolver such as Cloudflare or Google. Unbound is a recursive resolver 
you can run yourself, so adding it to an existing Pi-hole removes that middleman. This gives you more control 
over your DNS configuration and keeps your query history out of a single public provider's hands, although your 
internet provider can still see the unencrypted lookups.

---

## Part 1: Installing & Configuring Unbound

### 1. Pre-Change Snapshot & ISP Port 53 Verification
Before making changes to CT 100, I created a Proxmox snapshot named `pre-unbound` as a clean rollback point.

Some ISPs and consumer routers silently intercept outbound DNS queries on port 53 and redirect them to their own resolvers. If that happens, Unbound cannot communicate directly with the DNS root servers and will fail unpredictably. To verify direct reachability, I queried `a.root-servers.net` (`198.41.0.4`) directly from CT 100:

```bash
apt update && apt install -y dnsutils # installs dig, nslookup, host, nsupdate
dig @198.41.0.4 . NS                  # request root nameserver list directly
dig @198.41.0.4 id.server CH TXT      # verify real anycast root node identity
```

**Result:**
* Reached Verisign's Stockholm anycast node (`nnn1-sesto-1`) in **10 ms**.
* Received the `aa` (Authoritative Answer) flag and `WARNING: recursion requested but not available`, confirming the response came from a real root server rather than an ISP proxy.

### 2. Installing & Hardening Unbound
Installed Unbound inside CT 100 (`apt install -y unbound`) and created `/etc/unbound/unbound.conf.d/pi-hole.conf`:

```yaml
server:
    verbosity: 0

    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes

    # IPv6 disabled on home LAN
    do-ip6: no
    prefer-ip6: no

    # Debian apt-maintained root hints
    root-hints: "/usr/share/dns/root.hints"

    # Security & DNSSEC hardening
    harden-glue: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: no
    edns-buffer-size: 1232

    # Performance (tuned for 1 vCPU)
    prefetch: yes
    num-threads: 1

    # DNS rebinding protection (block public domains resolving to RFC1918/private IPs)
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8
    private-address: fd00::/8
    private-address: fe80::/10
```

**Key design choices:**
* **Loopback isolation (`127.0.0.1:5335`):** Binding Unbound to localhost prevents LAN clients from bypassing Pi-hole's blocklists, and port `5335` avoids conflicting with `pihole-FTL` on port `53`.
* **DNSSEC & Rebinding Hardening:** `harden-dnssec-stripped` blocks signature downgrade attacks, while `private-address` rules prevent external domains from resolving to internal LAN IPs.

Validated the syntax (`unbound-checkconf`), restarted the service (`systemctl restart unbound`), and confirmed `unbound-resolvconf.service` was `inactive` to avoid `/etc/resolv.conf` conflicts. Unbound idled at **7.9 MB RAM**.

### 3. Verifying Recursion, Caching & DNSSEC
Tested Unbound directly before connecting Pi-hole:

```bash
# Recursive resolution & caching test (run twice)
dig vg.no @127.0.0.1 -p 5335
dig vg.no @127.0.0.1 -p 5335

# DNSSEC validation test (broken vs. valid signature)
dig fail01.dnssec.works @127.0.0.1 -p 5335
dig dnssec.works @127.0.0.1 -p 5335
```

| Test | Observed Output | What It Proves |
| :--- | :--- | :--- |
| `vg.no` (1st lookup) | `NOERROR`, **114 ms** | Unbound walked the DNS hierarchy from root to authoritative server |
| `vg.no` (2nd lookup) | `NOERROR`, **0 ms** | Answer served immediately from Unbound's local RAM cache |
| `fail01.dnssec.works` | `SERVFAIL`, 0 answers | Unbound detected an invalid cryptographic signature and refused the response |
| `dnssec.works` | `NOERROR`, **`ad` flag** | Cryptographic DNSSEC chain validated (*Authenticated Data*) |

### 4. Integrating Pi-hole with Unbound
In the Pi-hole web UI (**Settings → DNS**), unchecked Cloudflare and set the custom upstream DNS server to `127.0.0.1#5335`. Verified end-to-end from a Windows LAN client:

```powershell
nslookup vg.no <PIHOLE_IP>                # Resolved normally via Pi-hole -> Unbound
nslookup fail01.dnssec.works <PIHOLE_IP>  # Returned "Server failed" (DNSSEC enforced)
nslookup doubleclick.net <PIHOLE_IP>      # Returned 0.0.0.0 / :: (ad-blocking intact)
```

---

## Part 2: Firewall Hardening (Proxmox VE Firewall)

### 1. Attack Surface Audit
Before writing firewall rules, I audited every listening socket inside CT 100 using `ss -tulpn`:

| Port / Protocol | Service | Bind Address | Decision |
| :--- | :--- | :--- | :--- |
| `53` (UDP & TCP) | `pihole-FTL` (DNS) | `0.0.0.0` | **Allow** from LAN (TCP required for large/DNSSEC responses) |
| `80`, `443` (TCP) | `pihole-FTL` (Web UI) | `0.0.0.0` | **Allow** from LAN |
| `5335` (UDP & TCP) | `unbound` | `127.0.0.1` | **Loopback only** (no firewall rule needed) |
| `25` (TCP) | `master` (Postfix) | `127.0.0.1` | **Loopback only** (local mail) |
| `22` (TCP) | `sshd` | `*` | **Drop** (managed via Proxmox console; reduces brute-force surface) |
| `123` (UDP) | `pihole-FTL` (NTP) | `0.0.0.0` | **Drop** (unused time server feature) |

### 2. Why Proxmox Firewall Instead of In-Guest `iptables`?
Although the original plan considered configuring `iptables` inside CT 100, I opted for the **Proxmox VE built-in firewall** for this infrastructure container:
* **Hypervisor-level isolation:** Rules are enforced on the host bridge (`vmbr0`) before packets reach CT 100, meaning a misconfiguration or compromise inside the container cannot flush or disable the rules.
* **Centralized management & zero loopback friction:** Rules live in the Proxmox UI and never interfere with internal `127.0.0.1:5335` traffic between Pi-hole and Unbound.
* **Right tool for the job:** Raw host-based `iptables` will be used in the upcoming isolated attack/defense lab (Ubuntu target + Suricata) for active SOC incident containment against Kali Linux.

### 3. Applying Default-Deny, Least-Privilege Rules
Configured CT 100 with **`Input Policy: DROP`** and **`Output Policy: ACCEPT`** (stateful tracking automatically allows return traffic for Unbound's outbound queries and `apt` updates). Added five explicit inbound rules scoped strictly to `<LAN_SUBNET>` (`/24`) rather than a broad `/16`:

| Direction | Action | Protocol | Source | Dest. Port | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `in` | `ACCEPT` | `udp` | `<LAN_SUBNET>` | `53` | Allow DNS (UDP) from LAN |
| `in` | `ACCEPT` | `tcp` | `<LAN_SUBNET>` | `53` | Allow DNS (TCP/DNSSEC) from LAN |
| `in` | `ACCEPT` | `tcp` | `<LAN_SUBNET>` | `80` | Allow Pi-hole Web UI (HTTP) |
| `in` | `ACCEPT` | `tcp` | `<LAN_SUBNET>` | `443` | Allow Pi-hole Web UI (HTTPS) |
| `in` | `ACCEPT` | `icmp` | `<LAN_SUBNET>` | *(echo-request)* | Allow Ping (ICMP) from LAN |

Enabled all three required Proxmox firewall switches in order:
1. **CT 100 → Network (`net0`)** → ticked `Firewall` (`firewall=1`).
2. **CT 100 → Firewall → Options** → `Firewall: Yes` (`Input: DROP`, `Output: ACCEPT`).
3. **Datacenter → Firewall → Options** → `Firewall: Yes` (verified Web UI `8006` remained accessible from the management subnet).

### 4. Active Verification
Tested allowed vs. dropped services from a Windows PC on the LAN:

```powershell
# 1. Allowed DNS still resolves
nslookup nrk.no <PIHOLE_IP>
# Result: Resolved normally via pi.hole

# 2. Allowed ICMP echo-request succeeds
ping -n 2 <PIHOLE_IP>
# Result: 2/2 replies (3-4 ms)

# 3. Blocked SSH (listening inside CT 100, dropped by Proxmox firewall)
Test-NetConnection -ComputerName <PIHOLE_IP> -Port 22
# Result: PingSucceeded : True | TcpTestSucceeded : False
```

---

## Key Takeaways
* **Recursive DNS + DNSSEC:** Removing third-party upstream resolvers eliminates a single-provider query log while cryptographic DNSSEC validation (`SERVFAIL` on broken signatures, `ad` flag on valid ones) protects against DNS spoofing.
* **Default Deny & Least Privilege:** Auditing listening sockets (`ss -tulpn`) first ensures firewall rules only expose required ports (`53`, `80`, `443`) to the exact subnet that needs them, while dropping unused services (`22`, `123`).
* **Defense in Depth:** Enforcing the firewall at the Proxmox hypervisor layer protects CT 100 from lateral movement on the home LAN and establishes the Datacenter firewall baseline needed for the upcoming isolated Kali/Suricata lab.
