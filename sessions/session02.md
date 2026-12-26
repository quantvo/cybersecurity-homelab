# Session 02: Automated Brute-Force Defense & Service Enumeration

**Date:** 25-26 December 2026  

---
## Objective
Expand the isolated home lab with a dedicated blue-team VM (`ubuntu-defender`) to practice automated intrusion prevention with **Fail2ban**, then perform targeted enumeration, manual verification, defender log correlation, and mitigation analysis across three distinct exposed services on Metasploitable 2: **FTP (21)**, **SMTP (25)**, and **MySQL (3306)**.

## Lab Topology (Host-Only Network)
| Machine | Role | IP Address | Notes |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | Attacker | `192.168.56.102` | Offensive tooling (Nmap, Hydra, Netcat, FTP/MySQL clients) |
| **Metasploitable 2** | Vulnerable Target | `192.168.56.101` | Target for FTP, SMTP, and MySQL enumeration |
| **Ubuntu Server (`ubuntu-defender`)** | Defender | `192.168.56.103` | Hardened target running OpenSSH + Fail2ban |

---

## Part 1: Automated SSH Brute-Force Defense (Fail2ban)

### Setup
Installed `openssh-server` and `fail2ban` on `ubuntu-defender`, verified both services were active, and isolated the VM back onto the Host-only network.

### Red Team: Triggering the Defense
Ran a 5-attempt Hydra dictionary attack against `vboxuser` on `ubuntu-defender`:

```bash
hydra -l vboxuser -P /tmp/mypasswords.txt -V -t 1 ssh://192.168.56.103
```

<p align="center">
  <img src="screenshots/pre-fail2ban.png" alt="Hydra SSH brute-force run against ubuntu-defender" width="800"><br>
  <em>Figure 1: Hydra attempting five passwords against SSH on ubuntu-defender (192.168.56.103).</em>
</p>

### Blue Team: Verifying the Ban
Checked the `sshd` jail status on `ubuntu-defender`:

```bash
sudo fail2ban-client status sshd
```

Fail2ban parsed the systemd journal for `ssh.service`, counted all **5 failed login attempts**, and automatically banned Kali's IP (`192.168.56.102`).

<p align="center">
  <img src="screenshots/fail2ban-kali-ip-banned.png" alt="Fail2ban sshd jail status showing Kali IP banned" width="800"><br>
  <em>Figure 2: Fail2ban confirming 5 failed attempts and actively banning 192.168.56.102.</em>
</p>

### Takeaway
Unlike Session 01—where brute-force attempts were only visible *after the fact* in `/var/log/auth.log`—Fail2ban turns log monitoring into an active control by dynamically dropping traffic from offending IPs once they hit the retry threshold.

---

## Part 2: Port 21 — FTP (`vsftpd 2.3.4`)

### 1. Enumeration
```bash
nmap -p 21 -sV -sC 192.168.56.101
```
* **Service:** `vsftpd 2.3.4`
* **Finding:** Anonymous FTP login enabled (`ftp-anon` script succeeded).

### 2. Manual Verification
Connected via `ftp 192.168.56.101` using the username `anonymous` and no password. While the exposed directory was restricted, unauthenticated users can connect, inspect the service banner, and check for misconfigured or accidentally exposed files.

### 3. Defender Log Correlation
Inspected `/var/log/vsftpd.log` on Metasploitable 2:

```bash
sudo tail -n 20 /var/log/vsftpd.log
```

The log cleanly separated automated reconnaissance from manual testing:
* **Nmap `ftp-anon` probe:** Multiple rapid `CONNECT` and `OK LOGIN` entries from `192.168.56.102` using Nmap's default placeholder password (`"IEUser@"`).
* **Manual test:** Subsequent login entry from `192.168.56.102` with anonymous password `"?"`.

<p align="center">
  <img src="screenshots/vsftpd-log.png" alt="Metasploitable 2 vsftpd.log showing Nmap and manual FTP logins" width="800"><br>
  <em>Figure 3: /var/log/vsftpd.log capturing both Nmap's anonymous probe (IEUser@) and manual FTP login from 192.168.56.102.</em>
</p>

### 4. Mitigations
* Disable anonymous logins (`anonymous_enable=NO` in `/etc/vsftpd.conf`).
* Replace plaintext FTP with **SFTP** (over SSH) or **FTPS** (FTP over TLS) to prevent credential and data eavesdropping.
* Patch or upgrade `vsftpd`—version `2.3.4` is famously associated with a compromised source archive containing a backdoor that opens a root shell on port `6200`.

---

## Part 3: Port 25 — SMTP (`Postfix smtpd`)

### 1. Enumeration
```bash
nmap -p 25 -sV -sC 192.168.56.101
```
Nmap revealed three notable findings:
* **`VRFY` command enabled:** Allows unauthenticated user enumeration.
* **Deprecated encryption:** `SSLv2` supported with weak `RC4`, `DES`, and `MD5` ciphers.
* **Expired certificate:** Self-signed certificate (`ubuntu804-base.localdomain`) expired in April 2010.

<p align="center">
  <img src="screenshots/nmap-SMTP.png" alt="Nmap SMTP scan output showing VRFY and weak SSLv2 ciphers" width="800"><br>
  <em>Figure 4: Nmap scan of port 25 exposing VRFY support, deprecated SSLv2 ciphers, and an expired certificate.</em>
</p>

### 2. Manual Verification
Connected directly with Netcat (`nc 192.168.56.101 25`) and queried accounts with `VRFY`:

```text
VRFY root
VRFY msfadmin
VRFY fakeuser123
QUIT
```

Valid local accounts returned `252 2.0.0`, while nonexistent accounts returned `550 5.1.1 ... User unknown`, allowing an attacker to compile a list of valid usernames for targeted attacks.

### 3. Defender Log Correlation
Inspected `/var/log/mail.log` on Metasploitable 2:

```bash
sudo tail -n 20 /var/log/mail.log
```

* **Nmap TLS probe:** Logged as `SSL_accept error` and `lost connection after STARTTLS` from `192.168.56.102`.
* **Manual `VRFY` test:** Logged explicitly as `NOQUEUE: reject: VRFY from unknown[192.168.56.102]: 550 5.1.1 <fakeuser123>: Recipient address rejected: User unknown in local recipient table`.
* **Rate tracking:** `postfix/anvil` recorded the scan burst (`max connection rate 8/60s`).

<p align="center">
  <img src="screenshots/mail-log.png" alt="Metasploitable 2 mail.log showing STARTTLS errors and rejected VRFY query" width="800"><br>
  <em>Figure 5: /var/log/mail.log capturing Nmap's TLS probe, the rejected VRFY enumeration attempt, and Postfix anvil rate statistics.</em>
</p>

### 4. Mitigations
* Disable `VRFY` in `/etc/postfix/main.cf` (`disable_vrfy_command = yes`).
* Disable SSLv2/SSLv3 and weak ciphers; enforce modern TLS (TLS 1.2+) with a valid certificate.

---

## Part 4: Port 3306 — MySQL (`5.0.51a-3ubuntu5`)

### 1. Enumeration
```bash
nmap -p 3306 -sV -sC 192.168.56.101
```
Confirmed MySQL `5.0.51a-3ubuntu5` is listening on a network-accessible interface rather than being restricted to localhost.

<p align="center">
  <img src="screenshots/nmap-mysql.png" alt="Nmap scan of port 3306 showing exposed MySQL 5.0.51a" width="800"><br>
  <em>Figure 6: Nmap confirming MySQL 5.0.51a-3ubuntu5 is exposed on port 3306.</em>
</p>

### 2. Manual Verification
Tested remote administrative access as `root` with a blank password:

```bash
mysql -h 192.168.56.101 -u root -p --skip-ssl
```

Pressing **Enter** at the password prompt granted immediate `root` database access. Running `SHOW databases;` returned all 7 databases on the host (`information_schema`, `dvwa`, `metasploit`, `mysql`, `owasp10`, `tikiwiki`, and `tikiwiki195`).

<p align="center">
  <img src="screenshots/mysql-root-entry.png" alt="Unauthenticated MySQL root login listing 7 databases" width="800"><br>
  <em>Figure 7: Remote MySQL root login with a blank password enumerating all seven databases.</em>
</p>

### 3. Mitigations
* **Restrict network exposure:** Set `bind-address = 127.0.0.1` in `/etc/mysql/my.cnf` (or restrict port 3306 via firewall rules) so the database is not directly reachable over the network.
* **Enforce authentication:** Set a strong `root` password and disable remote `root` logins (`root@%`).
* **Least privilege & patching:** Create dedicated, minimal-privilege accounts per application and upgrade from end-of-life MySQL 5.0.

---

## Summary of Findings & Controls
| Target / Port | Vulnerability / Risk | Primary Blue-Team Control |
| :--- | :--- | :--- |
| `ubuntu-defender` / `22` | SSH brute-force attempts | Fail2ban `sshd` jail (automated IP ban after 5 failures) |
| Metasploitable 2 / `21` | Anonymous FTP, plaintext traffic, `vsftpd 2.3.4` backdoor | Disable anonymous access, migrate to SFTP/FTPS, patch software |
| Metasploitable 2 / `25` | SMTP `VRFY` user enumeration, SSLv2, expired cert | `disable_vrfy_command = yes`, enforce modern TLS & valid cert |
| Metasploitable 2 / `3306` | Network-exposed MySQL with blank `root` password | Bind to `127.0.0.1`, enforce strong passwords, disable remote `root` |
