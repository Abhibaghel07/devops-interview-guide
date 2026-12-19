# AWS DevOps Interview Questions — BONUS
## Linux & Networking Deep Dive

---

## 25. Linux System Administration

**Q1: Explain Linux file permissions. What does "755" mean?**

**Permission Basics:**
```
-rwxr-xr-x  1  user  group  1024  Jan 1 12:00  file.txt

-        → File type (- = file, d = directory, l = link)
rwx      → Owner permissions (read, write, execute)
r-x      → Group permissions (read, no-write, execute)
r-x      → Others permissions (read, no-write, execute)
1        → Hard links count
user     → Owner
group    → Group name
1024     → File size in bytes
```

**Permission Numbers:**
- **r (read)** = 4
- **w (write)** = 2
- **x (execute)** = 1

**755 breakdown:**
```
7 = 4+2+1 = rwx (owner: read, write, execute)
5 = 4+0+1 = r-x (group: read, execute, no write)
5 = 4+0+1 = r-x (others: read, execute, no write)

Example: chmod 755 script.sh
  Owner can run script, group/others can only read
```

**Common Permissions:**
- **755:** Executable by all (web scripts)
- **644:** Readable by all, writable by owner only (config files)
- **600:** Only owner can read/write (private keys)
- **700:** Only owner can do anything (sensitive scripts)

**Q2: Explain sudo. Why shouldn't applications run as root?**

**sudo Purpose:**
Execute commands with root (superuser) privileges without logging in as root.

```bash
# User with sudo permissions
sudo systemctl restart nginx

# System asks for password (user's password, not root)
# Then executes systemctl restart nginx as root
```

**Why not run as root?**
1. **Security Risk** — If app gets compromised, attacker has full system access
2. **Accidental Damage** — rm -rf / as root = unrecoverable disaster
3. **Principle of Least Privilege** — Grant minimum permissions needed
4. **Auditability** — Easier to track what normal user did vs root

**Example:**
```bash
# BAD: Run application as root
root$ /app/myapp  # If vulnerable, attacker owns system

# GOOD: Create app user, run as that user
$ sudo useradd myapp
$ sudo -u myapp /app/myapp  # Only owns /app directory
```

**Q3: What is SSH? How do key-based authentication work?**

**SSH (Secure Shell):**
- Remote terminal access to servers
- Encrypted (not Telnet which is plaintext)
- Two auth methods: password-based, key-based

**Key-based Authentication:**
```
Step 1: Generate key pair (on your computer)
  ssh-keygen -t rsa -b 4096
  → Creates private key (id_rsa) and public key (id_rsa.pub)

Step 2: Copy public key to server
  ssh-copy-id -i ~/.ssh/id_rsa.pub user@server.com
  → Server adds your public key to ~/.ssh/authorized_keys

Step 3: Connect (no password needed)
  ssh -i ~/.ssh/id_rsa user@server.com
  
Step 4: Authentication
  - Your computer sends public key challenge
  - Server verifies it matches authorized_keys
  - Connection granted (private key never sent over network)
```

**Why key-based is better:**
✅ No password to brute-force  
✅ Private key never sent over network  
✅ Stronger encryption (RSA 4096 bits)  
✅ Can revoke keys from server (remove from authorized_keys)  

**Example Answer:**
> "In production, we disable password-based SSH. All engineers have key-based authentication. For CI/CD, we use separate SSH key with limited permissions (deploy-only). If a key is compromised, we simply remove it from authorized_keys. We also use SSH bastion hosts (jump servers) so engineers don't directly access production servers."

**Q4: How do you troubleshoot a service that won't start? (systemd)**

**Troubleshooting Steps:**

```bash
# Step 1: Check if service exists
systemctl list-units --type=service | grep myapp

# Step 2: Check service status
systemctl status myapp

# Output might show:
# ● myapp.service - My Application
#    Loaded: loaded (/etc/systemd/system/myapp.service; enabled)
#    Active: failed (Result: exit-code)
#    Process: 1234 ExecStart=/app/myapp (code=exited, status=1)
#    Main PID: 1234 (code=exited, status=1)

# Step 3: Check systemd logs
journalctl -u myapp -n 50  # Last 50 lines
journalctl -u myapp -f     # Follow logs (real-time)

# Step 4: Check application logs
tail -f /var/log/myapp/application.log

# Step 5: Try to run command manually (see actual error)
/app/myapp
# Error: "Cannot find configuration file /etc/myapp/config.yaml"

# Step 6: Fix the issue
# Option 1: Create missing file
# Option 2: Check file permissions
# Option 3: Check port availability (if network)
# Option 4: Check resource limits (memory, disk)

# Step 7: Restart service
systemctl restart myapp
systemctl status myapp  # Verify it's running

# Step 8: Verify (check listening port, health endpoint)
netstat -tlnp | grep myapp
curl http://localhost:8080/health
```

**Common Failure Reasons:**
| Issue | Solution |
|-------|----------|
| Config file missing | Create file or check path |
| File permissions | Check owner, chmod 644 |
| Port already in use | Kill previous process or change port |
| Out of memory | Increase container/VM memory |
| Network unavailable | Check network settings, DNS |

**Q5: Explain processes, processes states, and signals.**

**Process Basics:**
Every running program is a process with:
- **PID** (Process ID) — unique identifier
- **State** — what it's doing
- **Priority** — how much CPU time
- **User** — who owns the process

**Process States:**
```
Running (R)      → Actually using CPU
Sleeping (S)     → Waiting for I/O or event (interruptible)
Disk Sleep (D)   → Waiting for disk I/O (not interruptible)
Stopped (T)      → Stopped by signal (SIGSTOP)
Zombie (Z)       → Dead but parent hasn't reaped (not cleaned up)
```

**Signals:**
Control how process behaves. Common ones:

| Signal | Name | Effect | Catchable? |
|--------|------|--------|-----------|
| **SIGTERM** | Terminate | Graceful shutdown | ✅ Yes |
| **SIGKILL** | Kill | Immediate termination | ❌ No |
| **SIGSTOP** | Stop | Pause process | ❌ No |
| **SIGCONT** | Continue | Resume process | ✅ Yes |
| **SIGHUP** | Hangup | Reload config | ✅ Yes |
| **SIGALRM** | Alarm | Timer expired | ✅ Yes |

**Example:**
```bash
# See all processes
ps aux

# Kill process gracefully (SIGTERM - allows cleanup)
kill -TERM 1234
# Process has time to:
# - Close database connections
# - Flush logs
# - Clean up temporary files

# Force kill (SIGKILL - no time to cleanup)
kill -KILL 1234
# Process dies immediately (data may be lost)

# Restart service
systemctl restart myapp
# → Sends SIGTERM
# → Waits for graceful shutdown (up to 90 seconds default)
# → If still running, sends SIGKILL
# → Starts new instance
```

**Best Practice:**
> "Always use SIGTERM first. Only use SIGKILL if SIGTERM doesn't work. For applications, we set a timeout (e.g., 30 seconds) for graceful shutdown. If process doesn't stop by then, we SIGKILL it."

---

## 26. Linux Networking

**Q6: Explain TCP/IP model and OSI model. Why should DevOps know this?**

**OSI Model (7 layers):**
```
7. Application     (HTTP, HTTPS, DNS, SSH, FTP)
6. Presentation    (Encryption, compression)
5. Session         (Connection management)
4. Transport       (TCP, UDP, ports)
3. Network         (IP, routing, ICMP)
2. Data Link       (MAC addresses, Ethernet)
1. Physical        (Cables, WiFi signals)
```

**TCP/IP Model (4 layers):**
```
4. Application     (HTTP, DNS, SSH, SMTP)
3. Transport       (TCP, UDP)
2. Internet        (IP, ICMP, routing)
1. Link            (Ethernet, MAC)
```

**Why DevOps needs to know:**
- **Troubleshooting** — Know which layer to check for issue
- **Performance** — Optimize at right layer
- **Security** — Firewall rules at right layer
- **Networking** — Design reliable systems

**Example Troubleshooting:**
```
Symptom: "Can't reach database"

Layer 4 (Transport) check:
  → telnet db.example.com 3306
  → If fails: network/firewall issue

Layer 3 (Network) check:
  → ping db.example.com
  → traceroute db.example.com
  → If fails: routing/DNS issue

Layer 7 (Application) check:
  → curl http://app.example.com/health
  → Check application logs
```

**Q7: Explain TCP handshake (3-way handshake). What is port number?**

**TCP 3-Way Handshake:**
```
Step 1: SYN (Synchronize)
  Client → Server: "Hey, I want to connect. Here's my sequence number."
  
Step 2: SYN-ACK
  Server → Client: "OK, I'll connect. Here's my sequence number and ACK of yours."
  
Step 3: ACK
  Client → Server: "Got it. Let's start communication."

Result: Reliable connection established. Data can flow both ways.
```

**Port Numbers:**
- Used by Transport Layer (TCP/UDP) to identify applications
- Range: 0-65535
- **Well-known ports (0-1023):** HTTP (80), HTTPS (443), SSH (22), DNS (53)
- **Registered ports (1024-49151):** Custom applications
- **Ephemeral ports (49152-65535):** Client-side temporary ports

**Example:**
```
Client connects to server:
  Source: 192.168.1.100:54321 (client's ephemeral port)
  Destination: 10.0.0.1:443 (server's well-known port HTTPS)
  
Server listens on port 443:
  Listening on: 0.0.0.0:443 (all interfaces, HTTPS port)
  Accepts connection from client
```

**Q8: What is DNS? Explain DNS resolution process.**

**DNS (Domain Name System):**
Translates human-readable domain names to IP addresses.

```
Human enters: browser.type("example.com")
  ↓
Resolver queries: "What's the IP for example.com?"
  ↓
DNS Hierarchy:
  1. Root nameserver → "Ask TLD server"
  2. TLD nameserver (.com) → "Ask authoritative server"
  3. Authoritative nameserver → "example.com = 93.184.216.34"
  ↓
Result: Browser connects to 93.184.216.34
```

**DNS Record Types:**

| Type | Purpose | Example |
|------|---------|---------|
| **A** | IPv4 address | example.com → 93.184.216.34 |
| **AAAA** | IPv6 address | example.com → 2606:2800:220:1:248:1893:25c8:1946 |
| **CNAME** | Alias | www.example.com → example.com |
| **MX** | Mail server | example.com → mail.example.com |
| **TXT** | Text record | SPF, DKIM for email verification |
| **NS** | Nameserver | Which nameserver is authoritative |

**Example Answer:**
> "In our infrastructure, we use Route 53 for DNS. For high availability, we have multiple A records (weighted routing). Each region has an A record. If one region fails (health check fails), Route 53 removes that A record from DNS. Next client query gets the healthy region. This is automatic failover via DNS."

**Q9: Explain subnet and CIDR notation. How do you plan IP addresses?**

**Subnet:**
Divides network into smaller sub-networks for organization and security.

**CIDR Notation:**
IP address + number of bits for network portion.

```
10.0.1.0/24
  10.0.1.0 = IP address
  /24 = First 24 bits are network, remaining 8 bits are host
  
Breakdown:
  Network: 10.0.1 (fixed)
  Hosts: 0-255 (variable)
  Usable: 10.0.1.1 to 10.0.1.254 (256 - 2 for network and broadcast)
```

**Common CIDR blocks:**
- `/32` = 1 IP (single host)
- `/24` = 256 IPs (small network, typical for subnet)
- `/16` = 65,536 IPs (medium network, typical for VPC)
- `/8` = 16,777,216 IPs (large network)

**IP Planning Example:**
```
VPC: 10.0.0.0/16 (65,536 addresses)

Divide into subnets:
  Public Subnet A: 10.0.1.0/24 (256 addresses)
  Public Subnet B: 10.0.2.0/24 (256 addresses)
  Private Subnet A: 10.0.10.0/24 (256 addresses)
  Private Subnet B: 10.0.11.0/24 (256 addresses)
  
  Remaining: 10.0.12.0 to 10.0.255.255 (reserved for future)
```

**Rule:** Subnets cannot overlap, must fit within VPC CIDR.

**Q10: What are DNS, DHCP, and how do they work together?**

**DHCP (Dynamic Host Configuration Protocol):**
Automatically assigns IP addresses to devices on network.

```
Device connects to network:
  1. Device broadcasts: "Hello, I need an IP address!"
  2. DHCP server responds: "Here's 192.168.1.100 for 24 hours"
  3. Device stores IP, gateway, DNS server address
  4. Device can now communicate on network

Result:
  - No manual IP configuration
  - Devices can roam (get new IP when moving)
  - Prevents IP conflicts
```

**DNS + DHCP Together:**
```
Step 1: Device gets IP via DHCP
  Device now has: IP, gateway, DNS server

Step 2: User types browser.type("example.com")
  Device queries DNS server: "What's the IP for example.com?"
  
Step 3: DNS resolves
  Device gets: 93.184.216.34
  
Step 4: Device connects
  Device connects to 93.184.216.34 via gateway
```

---

## 27. Quick Linux & Networking Reference

**Common Linux Commands:**

| Command | Purpose |
|---------|---------|
| `ps aux` | List all running processes |
| `top` | Real-time process monitor |
| `netstat -tlnp` | List listening ports |
| `ss -tlnp` | Modern alternative to netstat |
| `curl -I http://example.com` | Check HTTP headers |
| `dig example.com` | DNS lookup |
| `nslookup example.com` | DNS lookup (older) |
| `traceroute example.com` | Trace network path |
| `ifconfig` / `ip addr` | Show network interfaces |
| `iptables -L` | List firewall rules |
| `systemctl status <service>` | Check service status |
| `journalctl -u <service>` | Service logs |

**Network Troubleshooting Checklist:**

```
1. Can you reach the server?
   ping <server>  # Layer 3 (Network)
   
2. Is the port open?
   telnet <server> <port>  # Layer 4 (Transport)
   netstat -tlnp | grep <port>  # Check listening ports
   
3. Is the service responding?
   curl http://<server>:<port>/health  # Layer 7 (Application)
   
4. What's the network path?
   traceroute <server>  # Trace hops
   
5. What's the IP?
   nslookup <domain>  # DNS lookup
   
6. What's the route?
   route -n  # Linux
   netstat -rn  # Alternative
   
7. Is firewall blocking?
   Check security groups, NACLs, iptables
```

---

## Practice Strategy for Linux & Networking

**Week 1 (while doing AWS fundamentals):**
- Learn filesystem basics (ls, cd, mkdir, rm)
- Practice file permissions (chmod, chown)
- SSH key-based authentication

**Week 2:**
- Processes and signals (ps, kill, systemctl)
- Network basics (TCP/IP, ports, DNS)

**Week 3:**
- Networking tools (ping, traceroute, curl, dig)
- Firewall basics (iptables or firewalld)
- Troubleshooting methodology

**Week 4:**
- Review and practice troubleshooting scenarios
- Mock interviews with Linux questions

---

**Next Step:** Complete Day 2 (Linux Fundamentals) with hands-on practice using these concepts!

