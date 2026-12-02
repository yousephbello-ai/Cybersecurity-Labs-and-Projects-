# TryHackMe: Passive & Active Reconnaissance

Summary of core reconnaissance concepts, OSINT workflows, and active banner-grabbing techniques covered in the **Passive Reconnaissance** and **Active Reconnaissance** rooms.

---

## 1. Passive Reconnaissance (OSINT)
Gathering target information from publicly available sources without sending direct traffic to the target's infrastructure.

* **WHOIS Lookups (`whois`):** Queries domain registration records for registrar details, creation/expiration dates, name servers, and administrative contact info.
* **DNS Enumeration (`nslookup`, `dig`):** Resolves `A`, `AAAA`, `MX`, `NS`, and `TXT` records to map mail servers, subdomains, and third-party verification records without touching the target host.
* **DNSDumpster & Shodan:** Identifies exposed subdomains, network topology, open ports, and service banners already indexed by external scanners.

---

## 2. Active Reconnaissance
Directly interacting with target systems to map network paths, verify live hosts, and fingerprint running services.

* **Browser Developer Tools (`Sources` / `Network` / `Debugger`):** Inspects client-side JavaScript files, hidden endpoints, API calls, and HTML comments loaded by the web application.
* **ICMP Echo (`ping`):** Verifies host reachability and measures round-trip latency (`ping -c 10 <target_ip>`).
* **Route Mapping (`traceroute`):** Traces the network hops (`TTL` expiration) between the attacker machine and target IP (`traceroute <target_ip>`).
* **Service Banner Grabbing (`telnet`, `nc`, `curl`):**
  * **HTTP Banner Grabbing:** Connecting to port `80` via `telnet <ip> 80` or `curl -sI http://<ip>` to inspect the `Server:` response header and software version.
  * **Raw TCP / FTP Banner Grabbing:** Connecting with Netcat (`nc -nv <ip> 21`) to capture plaintext service banners immediately upon connection.

---

## Key Takeaway
Always exhaust **passive reconnaissance** first to build a target profile silently, then use targeted **active reconnaissance** to confirm live services and software versions before moving to vulnerability analysis.
