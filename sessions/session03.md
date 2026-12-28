# Session 03: Proxmox VE Homelab Setup

Documentation of the hardware migration, Proxmox VE installation, 24/7 headless laptop configuration, and initial repository/system updates for the dedicated cybersecurity homelab node (`pve`).

---

## 1. Hardware & Equipment

### Host Machine
| Component | Specification |
| :--- | :--- |
| **Model** | Lenovo ThinkPad P1 Gen 4 |
| **CPU** | 11th Gen Intel Core i7-11850H @ 2.50 GHz (8 cores / 16 threads) |
| **RAM** | 32 GB |
| **Storage** | 512 GB NVMe SSD |
| **Power Supply** | 135W Lenovo AC Adapter |

### Networking & Installation Equipment
* **Ethernet Adapter:** Conecto USB-C/USB-A 2.5 Gbps Ethernet Adapter (connected directly via USB-C for permanent 24/7 use)
* **Network Cable:** Cat 6 UTP 26AWG Ethernet cable (connected to a router LAN port)
* **Installation Media:** 64 GB USB flash drive
* **OS Image:** Proxmox VE 9.3 (`proxmox-ve_9.3-1.iso`, initial Linux kernel `7.0.14-30-pve`)

---

## 2. Creating Bootable Installation Media

1. Attempted to flash `proxmox-ve_9.3-1.iso` with **Balena Etcher** on Windows, which failed with:
   > `Error: Failed to start the flasher sidecar process.`
2. Switched to **Rufus 4.16.2445** on Windows.
3. Selected the 64 GB USB drive and `proxmox-ve_9.3-1.iso`.
4. Rufus detected an ISOHybrid image and automatically enforced **DD Image mode** (required for Proxmox).
5. Confirmed partition overwrite warnings and flashed the USB drive.

---

## 3. BIOS Configuration & Proxmox VE Installation

### BIOS Settings (`F1` on boot)
* **Security → Virtualization:** Verified **Intel (R) Virtualization Technology (VT-x)** and **Intel (R) VT-d Feature** were enabled.
* **Security → Secure Boot:** Disabled.
* Saved and exited (`F10`).

### Proxmox VE 9.3 Installation (`F12` Boot Menu)
1. Connected the 135W charger, Conecto Ethernet adapter (with Cat 6 cable to router), and Proxmox USB drive.
2. Booted from the USB drive and selected **Install Proxmox VE (Graphical)**.
3. **Target Harddisk:** Selected the internal 512 GB NVMe SSD (`nvme0n1`) with default `ext4` (LVM-thin; ~93.9 GiB allocated to root filesystem).
4. **Localization:**
   * Country: `Norway`
   * Time zone: `Europe/Oslo`
   * Keyboard Layout: `Norwegian`
5. **Credentials:** Configured `root` password and email address.
6. **Network Configuration:**
   * Selected the wired Conecto Ethernet interface (`nic0`/`nic1` with active link).
   * Hostname: `pve`
   * Management URL: `https://192.168.1.x:8006/`
7. Removed the USB drive upon completion/reboot and verified access to the Proxmox Web GUI from another device on the LAN.

---

## 4. Post-Install 24/7 Laptop Configuration

All commands below were executed as `root` via the Proxmox Web Shell (`Node pve → Console/Shell`). Single-line commands were used to prevent newline mangling in the mobile web shell (`?cmd=`).

### A. Disable Suspend on Lid Close
Prevents the ThinkPad from suspending when the lid is closed during 24/7 headless operation.

**Apply configuration and restart `systemd-logind`:**
```bash
sed -i 's/#HandleLidSwitch=suspend/HandleLidSwitch=ignore/' /etc/systemd/logind.conf && sed -i 's/#HandleLidSwitchExternalPower=suspend/HandleLidSwitchExternalPower=ignore/' /etc/systemd/logind.conf && sed -i 's/#HandleLidSwitchDocked=ignore/HandleLidSwitchDocked=ignore/' /etc/systemd/logind.conf && systemctl restart systemd-logind
```

**Verify configuration:**
```bash
grep HandleLidSwitch /etc/systemd/logind.conf
```
*Verified output:*
```text
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

---

### B. Battery Charge Thresholds (75% Start / 80% Cap)
Protects the internal battery from degradation while kept continuously plugged into AC power.

**1. Check existing sysfs battery threshold nodes:**
```bash
head -n 1 /sys/class/power_supply/BAT0/charge_control_*threshold 2>&1
```
*Initial values:* `charge_control_start_threshold = 0`, `charge_control_end_threshold = 100`.

**2. Set thresholds (start charging below 75%, stop at 80%):**
```bash
echo 75 > /sys/class/power_supply/BAT0/charge_control_start_threshold; echo 80 > /sys/class/power_supply/BAT0/charge_control_end_threshold
```

**3. Verify applied thresholds, battery percentage, and status:**
```bash
head -n 1 /sys/class/power_supply/BAT0/charge_control_*threshold /sys/class/power_supply/BAT0/capacity /sys/class/power_supply/BAT0/status
```
*Verified output:* `charge_control_start_threshold = 75`, `charge_control_end_threshold = 80`, capacity `74%` (`Charging`).

**4. Persist thresholds across reboots using `systemd-tmpfiles`:**
```bash
printf 'w /sys/class/power_supply/BAT0/charge_control_start_threshold - - - - 75\nw /sys/class/power_supply/BAT0/charge_control_end_threshold - - - - 80\n' > /etc/tmpfiles.d/battery-threshold.conf && systemd-tmpfiles --create /etc/tmpfiles.d/battery-threshold.conf
```

---

### C. Automatic Console Screen Blanking
Turns off the built-in laptop display after 60 seconds of inactivity while keeping local console access available if a key is pressed.

**1. Add `consoleblank=60` to GRUB kernel parameters:**
```bash
sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="\([^"]*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 consoleblank=60"/' /etc/default/grub
```

**2. Verify `/etc/default/grub`:**
```bash
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
```

**3. Update GRUB and reboot:**
```bash
update-grub && reboot
```

**4. Verify active kernel parameter after reboot:**
```bash
cat /proc/cmdline
```
*(Confirmed `consoleblank=60` active and display blanking after 60 seconds.)*

---

## 5. APT Repository Configuration & System Upgrade

By default, Proxmox VE 9.3 enables enterprise repositories (`deb822` `.sources` format under `/etc/apt/sources.list.d/`), which return `401 Unauthorized` without a paid subscription.

### Repository Changes (`Node pve → Updates → Repositories`)
* **Disabled:** `/etc/apt/sources.list.d/pve-enterprise.sources` (`https://enterprise.proxmox.com/debian/pve`)
* **Disabled:** `/etc/apt/sources.list.d/ceph.sources` (`https://enterprise.proxmox.com/debian/ceph-tentacle`)
* **Kept Enabled:** `/etc/apt/sources.list.d/debian.sources` (`trixie`, `trixie-updates`, `trixie-security`)
* **Added & Enabled:** `pve-no-subscription` (`http://download.proxmox.com/debian/pve`, suite `trixie`)

### Package Update & Full Upgrade
Executed via Proxmox Web Shell (`apt full-upgrade` is used instead of `apt upgrade` to properly handle Proxmox kernel and dependency updates):

```bash
apt update && apt full-upgrade
```

Rebooted the host after upgrading and verified the running version with `pveversion`.

---

## 6. Checklist & Next Steps

* [x] Configure lid-close ignore (`systemd-logind`)
* [x] Configure persistent 75%–80% battery charge thresholds (`systemd-tmpfiles`)
* [x] Enable 60-second automatic console screen blanking (`consoleblank=60`)
* [x] Switch to `pve-no-subscription` repository and run `apt update && apt full-upgrade`
* [ ] **Next (Session 04):** Deploy **Pi-hole** in a lightweight LXC container with a static IP
* [ ] Rebuild and expand isolated cybersecurity lab VMs (Kali Linux, Metasploitable 2, Wazuh SIEM)
