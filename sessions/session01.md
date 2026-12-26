# Session 01: Home Lab Setup, Wireshark & SSH Brute Force

**Date:** 23 December 2026  
**Goal:** Set up a home lab on a personal laptop (AMD Ryzen 7 8845HS, 16 GB RAM) to experiment with cybersecurity tools, going slowly and starting from little prior experience.

---

## 1. Setup

* Confirmed CPU virtualization was enabled and 430 GB free disk space.
* Installed VirtualBox.
* Downloaded the official Kali Linux VirtualBox VM and imported it (4 GB RAM, 4 CPUs).
* Downloaded Metasploitable 2 (deliberately vulnerable Linux VM) and attached its `.vmdk` disk as a new VM named `target` (1024 MB RAM).
* Set both VMs' network adapters to a **Host-only Adapter**, isolating the lab from the home network and the internet.
* Took snapshots of both VMs (`fresh install` and `lab connected`) as rollback points.

## 2. First Commands and Networking

* Ran `whoami`, `pwd`, and `ip a` on Kali to get familiar with the shell.
* Found the target's IP address (shown as `<target-ip>` in this document).
* Confirmed connectivity with `ping` from Kali to the target: `4/4` packets received, `0%` loss.

## 3. Scanning with Nmap

* Basic scan (`nmap <target-ip>`) found **23 open ports** among the top 1000 scanned.
* Full-port scan (`nmap -sV -p- <target-ip>`) found **23 open ports** total, including `ftp`, `ssh`, `telnet`, `smtp`, `http`, `mysql`, `vnc`, and others.
* Discussed port states: **open**, **closed**, and **filtered** (no response).

## 4. Telnet vs. SSH with Wireshark

* **Telnet:** Captured a session in Wireshark; the full login and session were readable in plain text.
* **SSH:** Captured a session; content was unreadable, with a Diffie-Hellman key exchange and HMAC integrity checks visible instead.
* **Metadata:** Even with SSH, metadata is still visible (source/destination IPs, port numbers, packet timing, and packet sizes).
* Discussed three example scenarios (a normal login, a burst of connection attempts, and unusual data leaving at night) and reasoned through what metadata alone can and cannot confirm.

<p align="center">
  <img src="screenshots/telnet-tcp-stream.jpg" alt="Wireshark Follow TCP Stream showing plaintext Telnet session"><br>
  <em>Figure 1: Wireshark Follow TCP Stream capturing a Telnet login in plain text.</em>
</p>

<p align="center">
  <img src="screenshots/ssh-tcp-stream.jpg" alt="Wireshark Follow TCP Stream showing encrypted SSH negotiation"><br>
  <em>Figure 2: Wireshark Follow TCP Stream showing the SSH banner exchange and algorithm negotiation before traffic is encrypted.</em>
</p>

## 5. Brute-Force Exercise (Red Team / Blue Team)

Metasploitable's old SSH server only offers legacy algorithms, which modern clients reject. This first showed up as a compatibility error in Hydra.

### Manual SSH Login

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@<target-ip>
```

| Part | Meaning |
| :--- | :--- |
| `-o` | Sets a configuration option for this one connection. |
| `HostKeyAlgorithms=+ssh-rsa` | The `+` adds the legacy `ssh-rsa` (SHA-1) host key algorithm to the default list instead of replacing it. |
| `msfadmin@<target-ip>` | Log in as user `msfadmin` on the target. |

### SSH Config Fix for Hydra

Added a host-specific override in `/etc/ssh/ssh_config` for `<target-ip>`, enabling legacy `HostKeyAlgorithms`, `KexAlgorithms`, `Ciphers`, and `MACs`. Limiting it to one host keeps the stronger defaults for all other connections.

### Creating the Wordlist

```bash
echo -e "123456\npassword\nadmin\nmsfadmin\nletmein" > /tmp/mypasswords.txt
```

| Part | Meaning |
| :--- | :--- |
| `echo` | Prints the given text. |
| `-e` | Interprets escape sequences, so each `\n` becomes a new line (one password per line). |
| `> /tmp/mypasswords.txt` | Writes the output to this file, overwriting it if it exists. |

### Running Hydra

```bash
hydra -l msfadmin -P /tmp/mypasswords.txt -V -t 1 ssh://<target-ip>
```

| Part | Meaning |
| :--- | :--- |
| `-l msfadmin` | A single username to try (lowercase L). |
| `-P /tmp/mypasswords.txt` | A file of passwords to try (uppercase P). |
| `-V` | Verbose: prints every login attempt. |
| `-t 1` | One parallel task, so attempts run one at a time. |
| `ssh://<target-ip>` | The service and host to test. |

Hydra found the correct password (`msfadmin`) on the **4th attempt**.

<p align="center">
  <img src="screenshots/hydra-ssh.png" alt="Hydra SSH brute-force attempt with verbose output"><br>
  <em>Figure 3: Hydra brute-forcing SSH with verbose output (<code>-V -t 1</code>), finding the password <code>msfadmin</code> on the 4th attempt.</em>
</p>

### Defender's View

Reviewed `/var/log/auth.log` on the target to compare failed and successful SSH login attempts and their timestamps—the defender's view of the same attack.

<p align="center">
  <img src="screenshots/auth-log.png" alt="auth.log showing failed and accepted SSH logins"><br>
  <em>Figure 4: The defender's view in <code>/var/log/auth.log</code> showing rapid failed SSH login attempts followed by an accepted session from <code>192.168.56.1</code>.</em>
</p>

---
## MITRE ATT&CK Mapping

| Lab Activity | Tactic | Technique ID & Name |
| :--- | :--- | :--- |
| Nmap full-port & service scan (`-sV -p-`) | Discovery | `T1046` — Network Service Discovery |
| Wireshark capture of plaintext Telnet credentials | Credential Access | `T1040` — Network Sniffing |
| Hydra SSH dictionary attack (`-P /tmp/mypasswords.txt`) | Credential Access | `T1110.001` — Brute Force: Password Guessing |
| Remote SSH login using default `msfadmin` credentials | Initial Access / Lateral Movement | `T1078.001` — Valid Accounts: Default Accounts (`T1021.004` — SSH) |
## Key Concepts Covered

| Concept | In Short |
| :--- | :--- |
| **Host-only networking** | Isolated virtual network between VMs, no internet access |
| **Port / service** | A numbered "door" on a machine behind which a program listens |
| **Open / closed / filtered** | Door states Nmap reports for each port |
| **Diffie-Hellman** | Method for two sides to agree on a shared secret key over an open channel |
| **HMAC** | Keyed checksum that detects tampering with transmitted data |
| **Metadata** | Traffic info visible even when content is encrypted (IPs, ports, timing, size) |
| **Brute force** | Automated guessing of many password candidates |
| **`auth.log`** | Linux's log of authentication attempts, used for detection |

## Next Steps

* Try detection tools such as **Fail2ban** or **Wazuh** to automatically flag the brute-force pattern just created.
* Explore the remaining open ports found by Nmap (`ftp`, `smtp`, `mysql`) one at a time.

---

> **Note:** All testing was done against a deliberately vulnerable VM on an isolated host-only network. Only run these tools against systems you own or have permission to test.
