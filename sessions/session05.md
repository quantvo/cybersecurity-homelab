# Session 05: Install Unbound & configure iptables
**Date:** 30 December 2026

---

[Insert short description]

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


