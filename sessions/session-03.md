# Session 03: Proxmox VE Homelab Setup
**Date:** 28 December 2026  

---

Documentation of the hardware migration, Proxmox VE installation, 24/7 headless laptop configuration, system updates, and kernel/thermal troubleshooting for the dedicated cybersecurity homelab node (`pve`).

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

**2. Verify `/etc/default/grub`, update GRUB, and reboot:**
```bash
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub && update-grub && reboot
```

**3. Post-reboot verification (battery cap + screen blanking):**
```bash
head -n 1 /sys/class/power_supply/BAT0/charge_control_*threshold /sys/class/power_supply/BAT0/capacity /sys/class/power_supply/BAT0/status && grep -o 'consoleblank=[0-9]*' /proc/cmdline
```
*Verified output:* Battery capped at `79%` (`Not charging`), `consoleblank=60` active.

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

Rebooted the host after upgrading and verified the running version with `pveversion`:
```text
pve-manager/9.3.1/4cbab754a7da645d (running kernel: 7.0.14-36-pve)
```

---

## 6. Thermal & Fan Noise Troubleshooting (USB Bus 3 Wake Loop)

### Symptom
Noticeable constant fan noise while the host was completely idle with no VMs or containers running.

### Diagnosis
**1. Check fan speed and thermal zones:**
```bash
cat /proc/acpi/ibm/fan && grep -H . /sys/class/thermal/thermal_zone*/temp
```
*Findings:* Fan running at **4,073 RPM** with idle temperatures of **77–82°C** (`thermal_zone0`: 77°C, `thermal_zone1`: 82.05°C, `thermal_zone8`: 77.05°C).

**2. Check CPU governor, GPU, and top CPU processes:**
```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor && lspci | grep -iE 'vga|3d' && ps -eo pcpu,comm --sort=-pcpu | head -n 6
```
*Findings:*
* CPU scaling governor defaulted to `performance`.
* Integrated Intel UHD Graphics only (no discrete NVIDIA GPU).
* Multiple `kworker` threads (`pm` and `events_unbound`) were consuming **~73% CPU continuously**.
* `dmesg -T | tail -n 25` showed no kernel error spam.

**3. Trace runtime power management (`ftrace`, 1-second sample):**
```bash
echo > /sys/kernel/tracing/trace && echo 1 > /sys/kernel/tracing/events/rpm/rpm_resume/enable && sleep 1 && echo 0 > /sys/kernel/tracing/events/rpm/rpm_resume/enable && grep -o 'rpm_resume: [^ ]*' /sys/kernel/tracing/trace | sort | uniq -c | sort -nr | head -n 10 && echo > /sys/kernel/tracing/trace
```
*Findings:* USB Bus 3 root hub (`3-0:1.0`) was firing **15,624 `rpm_resume` events/second**.

**4. Trace workqueue execution (`ftrace`, 1-second sample):**
```bash
echo > /sys/kernel/tracing/trace && echo 1 > /sys/kernel/tracing/events/workqueue/workqueue_execute_start/enable && sleep 1 && echo 0 > /sys/kernel/tracing/events/workqueue/workqueue_execute_start/enable && grep -o 'function [^ ]*' /sys/kernel/tracing/trace | sort | uniq -c | sort -nr | head -n 10 && echo > /sys/kernel/tracing/trace
```
*Findings:* Confirmed **169,479 `usb_giveback_urb_bh`**, **9,421 `hub_event`**, and **9,416 `pm_runtime_work`** calls/second.

**5. Inspect USB topology and PCI parent controller:**
```bash
lsusb -t && readlink -f /sys/bus/usb/devices/usb3
```
*Findings:* Bus 3 (`/sys/devices/pci0000:00/0000:00:14.0/usb3`) only hosts internal peripherals (webcam, Bluetooth, unbound vendor device), while the Conecto USB-C Ethernet adapter (`r8152`) operates separately on Bus 2.

### Resolution & Persistence
**1. Switch CPU governor to `powersave` and disable runtime PM on `usb3` and its parent xHCI PCI controller (`0000:00:14.0`):**
```bash
echo powersave | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
echo on > /sys/bus/usb/devices/usb3/power/control && echo on > /sys/bus/usb/devices/usb3/../power/control
```

**2. Verify thermal, fan, and CPU recovery:**
```bash
top -bn1 | head -n 15 && cat /proc/acpi/ibm/fan && cat /sys/class/thermal/thermal_zone1/temp
```
*Verified results:*
* **CPU Temperature:** Dropped from **81–82°C → 43°C** (`43050`)
* **Fan Speed:** Dropped from **4,076 RPM → 2,588 RPM**
* **CPU Idle:** **99.4% idle**

**3. Persist settings across reboots via `systemd-tmpfiles`:**
```bash
printf 'w /sys/bus/usb/devices/usb3/power/control - - - - on\nw /sys/devices/pci0000:00/0000:00:14.0/power/control - - - - on\nw /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor - - - - powersave\n' > /etc/tmpfiles.d/thinkpad-power.conf && systemd-tmpfiles --create /etc/tmpfiles.d/thinkpad-power.conf
```

**4. Verify persisted values:**
```bash
cat /sys/bus/usb/devices/usb3/power/control /sys/devices/pci0000:00/0000:00:14.0/power/control /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```
*Verified output:* `on`, `on`, `powersave`.

---

## 7. Checklist & Next Steps

* [x] Configure lid-close ignore (`systemd-logind`)
* [x] Configure persistent 75%–80% battery charge thresholds (`systemd-tmpfiles`)
* [x] Enable 60-second automatic console screen blanking (`consoleblank=60`)
* [x] Switch to `pve-no-subscription` repository and run `apt update && apt full-upgrade`
* [x] Diagnose and resolve USB Bus 3 runtime PM wake loop and configure persistent `powersave` CPU governor (`/etc/tmpfiles.d/thinkpad-power.conf`)
* [ ] **Next (Session 04):** Deploy **Pi-hole** in a lightweight LXC container with a static IP
* [ ] Rebuild and expand isolated cybersecurity lab VMs (Kali Linux, Metasploitable 2, Wazuh SIEM)
