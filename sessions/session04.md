# Session 04: Pi-hole in Proxmox LXC
**Date:** 29 December 2026  
---

Documentation of the installation of Pi-hole in Proxmox LXC

---

## 1. Proxmox & LXC setup

First download the Container Template (CT template) for the newest debian. In my case it was debian-13-standard.

<p align="center">
  <img src="screenshots/debian-template.png" alt="newest debian template" width="800"><br>
  <em>Figure 1: Picking newest debian template: debian-13-standard.</em>
</p>

Click on Create CT to create new LXC container. Set CT ID as 100 and gave LXC hostname "pihole", unchecked Unprivileged container and 
set password for the root-user.

Choose "local" and the template debian-13-standard_13.6-1_amd64.tar.zst.

Set cores to 1 and on the next tab, put allocate Memory 512 MiB and Swap 512 MiB.

Keep vmbr0 under bridge. Under IPv4, change DHCP to Static. Chose 192.168.1.100 (write reasoning). 

DNS-tab let the field stay empty (use host settings).

The container was created successfully, however, there was a warning: Systemd 257 detected. You may need to enable nesting.
Then I turned on nesting and rebooted the container.

Inside the container, I did three things:
ip a
systemctl --failed
apt update && apt upgrade

## 2. Installing Pi-hole

Next I installed curl and used curl -sSL https://install.pi-hole.net | bash to start the Pi-hole installation.

Click through the setup. I picked cloudflare and used the included standard list as blocklist.

You will get the installation complete window with summary of the containers ip address, web interface nad the password.

Can change password with pihole setpassword.
