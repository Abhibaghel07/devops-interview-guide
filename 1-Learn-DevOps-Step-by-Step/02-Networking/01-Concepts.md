# 01 - Networking Concepts for DevOps

This file explains each concept one at a time, from basic to advanced. Every concept uses the same structure:

- **In simple words** - a short explanation, often with an everyday analogy.
- **How it works** - the key mechanics in short bullets.
- **Example** - a command, snippet, or text diagram.
- **Why it matters in DevOps / how it connects** - where you will meet this in real work and in other topics.

Back to the module index: [README.md](README.md)

---

## Table of contents

**Part A - Foundations**
1. What is a network
2. The OSI model
3. The TCP/IP model
4. Packets, frames and encapsulation
5. MAC address
6. IPv4 addressing
7. IPv6 addressing
8. Public vs private IP addresses
9. Subnet mask and subnets
10. CIDR notation and subnet math (worked examples)
11. Default gateway and routing
12. ARP
13. Switches vs routers
14. NAT

**Part B - Transport and application**
15. TCP vs UDP
16. Ports and sockets
17. TCP 3-way handshake and connection close
18. DNS basics
19. DNS record types
20. DNS resolution flow
21. TTL and DNS caching
22. HTTP basics and methods
23. HTTP status codes
24. HTTP headers
25. Keep-alive and connection reuse
26. HTTP/1.1 vs HTTP/2 vs HTTP/3
27. HTTPS and TLS
28. The TLS 1.3 handshake
29. Certificates and the chain of trust

**Part C - Traffic management and security**
30. Load balancing: L4 vs L7
31. Reverse proxy (NGINX, HAProxy)
32. Forward proxy
33. CDN
34. Firewalls and stateful filtering
35. iptables basics
36. VPN

**Part D - Putting it together**
37. What happens when you type a URL
38. Troubleshooting tools
39. A troubleshooting method
40. Networking in the cloud: VPC, subnets, route tables
41. Security groups vs network ACLs
42. Kubernetes networking basics
43. Kubernetes Services
44. Kubernetes DNS, Ingress and NetworkPolicy

---

# Part A - Foundations

### 1. What is a network

**In simple words:** A network is a group of devices that can send data to each other. Think of it like a postal system: every house has an address, letters are packed into envelopes, and post offices decide where each envelope goes next.

**How it works:**
- Devices (hosts) are connected by links: cables, Wi-Fi, or virtual links inside a cloud or a container host.
- Data is split into small pieces (packets) instead of being sent as one big block.
- Each packet carries a source address and a destination address.
- Devices in the middle (switches and routers) forward packets toward the destination.
- Protocols are agreed rules that both sides follow (for example TCP, IP, DNS, HTTP).

**Example:**
```
[Laptop] --wifi--> [Home router] --ISP--> [Internet] --> [Web server]
 192.168.1.20        192.168.1.1                         93.184.215.14
```

**Why it matters in DevOps / how it connects:** Every service you deploy (a container, a VM, a Kubernetes pod) talks over a network. CI/CD runners download code and push images over the network. When "it does not work", you must know whether the problem is in the application or in the path between two machines. See [../05-Docker/](../05-Docker/) and [../07-Kubernetes/](../07-Kubernetes/) for networks inside containers and clusters.

---

### 2. The OSI model

**In simple words:** The OSI model is a reference model that splits networking into 7 layers. Each layer has one job and only talks to the layer above and below it. It is like a company where each department does one task and passes the work to the next department.

**How it works:**

| Layer | Name | What it does | Examples |
|-------|------|--------------|----------|
| 7 | Application | Data the user's application understands | HTTP, DNS, SSH, SMTP |
| 6 | Presentation | Formatting, encoding, encryption | TLS (often placed here), JSON, UTF-8 |
| 5 | Session | Opening and managing sessions | Session setup, RPC sessions |
| 4 | Transport | End-to-end delivery between processes, ports | TCP, UDP, QUIC (runs over UDP) |
| 3 | Network | Logical addressing and routing between networks | IP, ICMP, routers |
| 2 | Data Link | Delivery inside one local network, MAC addresses | Ethernet, Wi-Fi frames, switches, ARP |
| 1 | Physical | Bits on the wire, radio, or fibre | Cables, signals, NICs |

- A common memory trick (top to bottom): "All People Seem To Need Data Processing".
- In real life, layers 5, 6 and 7 are usually handled together by the application.

**Example:** Locating a problem by layer:
```
Cable unplugged                   -> Layer 1
Wrong VLAN / ARP fails            -> Layer 2
No route to host / wrong IP       -> Layer 3
Port closed / connection refused  -> Layer 4
Certificate expired               -> Layer 6 (TLS)
HTTP 500 from the app             -> Layer 7
```

**Why it matters in DevOps / how it connects:** Engineers use layer numbers every day: "L4 load balancer", "L7 routing", "it is an L3 issue". The model gives you a structured way to troubleshoot from bottom to top. See concept 30 for L4 vs L7 load balancing.

---

### 3. The TCP/IP model

**In simple words:** The TCP/IP model is the practical model the internet really uses. It has 4 layers instead of 7, because it merges some OSI layers together.

**How it works:**

| TCP/IP layer | Matching OSI layers | Protocols |
|--------------|---------------------|-----------|
| Application | 7, 6, 5 | HTTP, DNS, TLS, SSH, FTP |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IPv4, IPv6, ICMP |
| Link (Network Access) | 2, 1 | Ethernet, Wi-Fi, ARP |

- OSI is a teaching and reference model. TCP/IP is the implementation model.
- Some books show a 5-layer version that splits Link into Data Link and Physical.

**Example:**
```
Browser request "GET /"            -> Application (HTTP)
Put into TCP segment, port 443     -> Transport (TCP)
Put into IP packet, dst 1.2.3.4    -> Internet (IP)
Put into Ethernet frame, dst MAC   -> Link (Ethernet)
```

**Why it matters in DevOps / how it connects:** Interviewers often ask "OSI vs TCP/IP". The short answer: OSI has 7 layers and is conceptual; TCP/IP has 4 layers and is what is actually implemented. Linux tools follow this structure: `ip link` (link), `ip addr` and `ip route` (internet), `ss` (transport), `curl` (application).

---

### 4. Packets, frames and encapsulation

**In simple words:** Each layer wraps the data from the layer above in its own "envelope" with its own header. This is called encapsulation. The receiver opens the envelopes in reverse order (decapsulation).

**How it works:**
- Application data -> TCP adds a header (ports, sequence numbers) -> this is a **segment** (for UDP: a **datagram**).
- IP adds a header (source IP, destination IP, TTL) -> this is a **packet**.
- Ethernet adds a header (source MAC, destination MAC) and a trailer -> this is a **frame**.
- The **MTU** (Maximum Transmission Unit) is the largest packet a link can carry. Standard Ethernet MTU is 1500 bytes. Larger packets must be fragmented or dropped.

**Example:**
```
+-----------+---------+----------+----------------+---------+
| Eth hdr   | IP hdr  | TCP hdr  | HTTP data      | Eth FCS |
| MACs      | IPs,TTL | ports    | GET / HTTP/1.1 |         |
+-----------+---------+----------+----------------+---------+
   L2          L3        L4          L7
```

**Why it matters in DevOps / how it connects:** MTU problems are a classic hidden issue in VPNs, overlay networks (VXLAN in Kubernetes) and tunnels: small requests work, large ones hang. Tools like `tcpdump` show you these headers directly (see concept 38).

---

### 5. MAC address

**In simple words:** A MAC address is the hardware address of a network interface. It is like the serial number of a network card. It is used to deliver frames inside one local network only.

**How it works:**
- It is 48 bits long, written as 6 pairs of hexadecimal digits: `52:54:00:ab:cd:ef`.
- The first half often identifies the vendor (OUI); the second half identifies the device.
- MAC addresses work at Layer 2. They do not cross routers: at each router hop, the frame is rebuilt with new source and destination MACs, while the IP addresses stay the same (unless NAT changes them).
- `ff:ff:ff:ff:ff:ff` is the broadcast MAC address (all devices on the local network).
- Virtual machines, containers and cloud interfaces have virtual MAC addresses.

**Example:**
```bash
ip link show
# 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
#     link/ether 52:54:00:12:34:56 brd ff:ff:ff:ff:ff:ff
```

**Why it matters in DevOps / how it connects:** MAC addresses matter when you debug local network problems, ARP issues (concept 12), Docker bridge networks, and duplicate interfaces in cloned VMs. Remember the rule: **IP = end-to-end address, MAC = next-hop address**.

---

### 6. IPv4 addressing

**In simple words:** An IPv4 address is a logical address that identifies a host on a network, like a house address. It has 32 bits, written as four numbers from 0 to 255 separated by dots.

**How it works:**
- Format: `A.B.C.D`, each part is one octet (8 bits). Example: `192.168.10.25`.
- Total space: 2^32 = about 4.3 billion addresses, which is not enough for today's internet (this is why we have NAT and IPv6).
- Every address has a **network part** and a **host part**. The subnet mask or CIDR prefix tells you where the split is.
- Special addresses:
  - `127.0.0.0/8` - loopback (`127.0.0.1` = this machine, "localhost").
  - `0.0.0.0` - "any address" when a server binds to it; "default route" as `0.0.0.0/0`.
  - `169.254.0.0/16` - link-local (auto-assigned when DHCP fails; also used by cloud metadata services at `169.254.169.254`).
  - `255.255.255.255` - limited broadcast.
- Old "classes" (A, B, C) are no longer used for allocation; CIDR replaced them. You may still hear "a class C network" meaning a `/24`.

**Example:** Binary view of an address:
```
192      .168      .10       .25
11000000 .10101000 .00001010 .00011001
```

**Why it matters in DevOps / how it connects:** You assign IP ranges to VPCs, subnets, Docker networks and Kubernetes pod CIDRs. A server listening on `127.0.0.1` cannot be reached from outside, while one listening on `0.0.0.0` can. This is one of the most common "works locally, not in the container" bugs.

---

### 7. IPv6 addressing

**In simple words:** IPv6 is the newer version of IP with 128-bit addresses, so there are enough addresses for every device on Earth many times over. It removes the need for NAT in most cases.

**How it works:**
- Written as 8 groups of 4 hex digits: `2001:0db8:0000:0000:0000:ff00:0042:8329`.
- Shortening rules: remove leading zeros in each group, and replace one run of all-zero groups with `::` (only once). The example becomes `2001:db8::ff00:42:8329`.
- Important types:
  - `::1` - loopback.
  - `fe80::/10` - link-local (every interface has one).
  - `fc00::/7` (in practice `fd00::/8`) - unique local addresses, similar to private IPv4.
  - `2000::/3` - global unicast (public addresses).
- A typical subnet size is `/64`. Hosts can auto-configure addresses (SLAAC) or use DHCPv6.
- IPv6 uses **NDP** (Neighbor Discovery Protocol, over ICMPv6) instead of ARP.
- Many systems run **dual stack**: both IPv4 and IPv6 at the same time.

**Example:**
```bash
ip -6 addr show
ping -6 ::1
curl -6 https://example.com
dig AAAA example.com +short
```

**Why it matters in DevOps / how it connects:** Cloud providers now charge for public IPv4 addresses, and many networks (mobile, some cloud and Kubernetes setups) are IPv6-first or dual stack. A common bug: a client prefers IPv6 (`AAAA` record exists) but the firewall only allows IPv4, so connections hang. DNS `AAAA` records are covered in concept 19.

---

### 8. Public vs private IP addresses

**In simple words:** Public IPs are unique on the whole internet, like a phone number anyone can call. Private IPs are only unique inside one organisation's network, like office extension numbers. Many offices can use the same extension numbers without conflict.

**How it works:**
- Private IPv4 ranges (RFC 1918):

| Range | CIDR | Size |
|-------|------|------|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 | 16,777,216 addresses |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 | 1,048,576 addresses |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 | 65,536 addresses |

- Also special: `100.64.0.0/10` is "shared address space" used by carrier-grade NAT (and some Kubernetes and VPN setups).
- Private addresses are not routed on the public internet. To reach the internet, traffic from a private address must go through NAT (concept 14).
- A public IP is assigned by an ISP or cloud provider and must be globally unique.

**Example:**
```bash
ip -4 addr show                 # your private address, e.g. 192.168.1.20
curl -s https://ifconfig.me     # the public address the internet sees
```

**Why it matters in DevOps / how it connects:** When you design a cloud VPC you pick a private range (for example `10.0.0.0/16`). Ranges must **not overlap** if you later want to connect VPCs, on-premises networks or VPNs. Plan IP ranges early; changing them later is painful. See concept 40.

---

### 9. Subnet mask and subnets

**In simple words:** A subnet is a smaller network carved out of a bigger one. The subnet mask tells a device which part of an IP address is the "street" (network) and which part is the "house number" (host).

**How it works:**
- The mask has 1-bits for the network part and 0-bits for the host part. `255.255.255.0` = 24 ones = `/24`.
- To find the network address, do a bitwise AND of the IP and the mask.
- In each IPv4 subnet, two addresses are reserved:
  - **Network address** - all host bits 0 (first address).
  - **Broadcast address** - all host bits 1 (last address).
- Usable hosts = 2^(host bits) - 2. (Exceptions: `/31` is used for point-to-point links with 2 usable addresses, and `/32` is a single host.)
- A host decides "is the destination on my subnet?" If yes, it sends directly (using ARP). If no, it sends to the default gateway.

**Example:**
```
IP:      192.168.10.25    11000000.10101000.00001010.00011001
Mask:    255.255.255.0    11111111.11111111.11111111.00000000
AND  ->  192.168.10.0     (network address)
Broadcast: 192.168.10.255
Usable:    192.168.10.1 - 192.168.10.254  (254 hosts)
```

**Why it matters in DevOps / how it connects:** You will split VPCs into public and private subnets, often one per availability zone. A wrong mask can make two hosts think they are on different networks (or the same network), which breaks communication in confusing ways.

---

### 10. CIDR notation and subnet math (worked examples)

**In simple words:** CIDR (Classless Inter-Domain Routing) writes a network as `address/prefix`, for example `10.0.0.0/16`. The number after the slash is how many bits are the network part. The smaller the number, the bigger the network.

**How it works:**
- Host bits = 32 - prefix.
- Total addresses = 2^(32 - prefix).
- Usable hosts (classic) = total - 2.
- **Block size** in the "interesting octet" = 256 - mask value in that octet. Subnets start at multiples of the block size.
- Each extra prefix bit halves the size of the network: a `/24` splits into two `/25`s or four `/26`s.

Quick table:

| Prefix | Mask | Total addresses | Usable hosts |
|--------|------|-----------------|--------------|
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 4,096 | 4,094 |
| /22 | 255.255.252.0 | 1,024 | 1,022 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |
| /32 | 255.255.255.255 | 1 | 1 (single host) |

**Example - Worked example 1: What is in `192.168.1.77/26`?**
```
/26 -> host bits = 32 - 26 = 6 -> total = 2^6 = 64 addresses
Mask: 255.255.255.192 -> block size = 256 - 192 = 64
Subnets in the last octet start at: 0, 64, 128, 192
77 is between 64 and 127 -> subnet is 192.168.1.64/26
Network:    192.168.1.64
First host: 192.168.1.65
Last host:  192.168.1.126
Broadcast:  192.168.1.127
Usable:     62 hosts
```

**Worked example 2: What is in `10.20.37.5/20`?**
```
/20 -> mask 255.255.240.0 -> interesting octet is the 3rd
Block size = 256 - 240 = 16 -> 3rd octet subnets: 0, 16, 32, 48, ...
37 is between 32 and 47 -> network is 10.20.32.0/20
Broadcast:  10.20.47.255
Host range: 10.20.32.1 - 10.20.47.254
Total: 2^12 = 4096 addresses, 4094 usable
```

**Worked example 3: Split `10.0.0.0/16` into 4 equal subnets.**
```
4 subnets = 2^2 -> borrow 2 bits -> /18
Each /18 has 2^14 = 16,384 addresses; block size in 3rd octet = 64
10.0.0.0/18    (10.0.0.0   - 10.0.63.255)
10.0.64.0/18   (10.0.64.0  - 10.0.127.255)
10.0.128.0/18  (10.0.128.0 - 10.0.191.255)
10.0.192.0/18  (10.0.192.0 - 10.0.255.255)
```

**Worked example 4: Smallest subnet for 50 hosts.**
```
Need 50 usable -> 2^n - 2 >= 50 -> n = 6 (64 - 2 = 62)
Prefix = 32 - 6 = /26
(In AWS, 5 addresses per subnet are reserved, so a /26 gives 59 usable - still enough.)
```

**Worked example 5: Are `10.1.5.10` and `10.1.6.10` in the same `/23`?**
```
/23 -> mask 255.255.254.0 -> block size 2 in 3rd octet: 0, 2, 4, 6, ...
10.1.5.10 -> 3rd octet 5 -> block starts at 4 -> network 10.1.4.0/23
10.1.6.10 -> 3rd octet 6 -> block starts at 6 -> network 10.1.6.0/23
Different networks -> traffic must go through a router.
```

**Worked example 6: Do `10.0.0.0/16` and `10.0.128.0/17` overlap?**
```
10.0.0.0/16 covers 10.0.0.0 - 10.0.255.255
10.0.128.0/17 covers 10.0.128.0 - 10.0.255.255
Yes, the /17 is fully inside the /16 -> they overlap (cannot peer these VPCs).
```

**Why it matters in DevOps / how it connects:** You write CIDR blocks in Terraform for VPCs and subnets, in security group rules (`0.0.0.0/0` means "anywhere"), in Kubernetes (`--pod-network-cidr`, `--service-cidr`), and in Docker network settings. Overlapping CIDRs are a top cause of broken VPC peering and VPN setups. See [../09-Terraform-Ansible/](../09-Terraform-Ansible/) and [../08-AWS/](../08-AWS/).

---

### 11. Default gateway and routing

**In simple words:** Routing is choosing the next hop for a packet. The default gateway is the router a host sends packets to when the destination is not on its own subnet. It is like the main door of a building: anything going outside leaves through it.

**How it works:**
- Every host and router has a **routing table**: a list of destination networks and where to send packets for each.
- The rule used is **longest prefix match**: the most specific route wins. A `/24` route beats a `/16` route, which beats the `0.0.0.0/0` default route.
- The default route `0.0.0.0/0` (IPv6: `::/0`) matches everything not matched elsewhere.
- Each router hop decreases the IP **TTL** (time to live) by 1. When TTL reaches 0, the packet is dropped and an ICMP "time exceeded" message is sent back. `traceroute` uses this.
- Routes can be static (configured by hand) or dynamic (learned from protocols such as BGP or OSPF).

**Example:**
```bash
ip route
# default via 192.168.1.1 dev eth0 proto dhcp metric 100
# 192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.20
# 172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1

ip route get 8.8.8.8
# 8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.20
```

**Why it matters in DevOps / how it connects:** Cloud route tables (concept 40) decide whether a subnet is "public" (route to an internet gateway) or "private" (route to a NAT gateway or nowhere). "No route to host" and asymmetric routing are common causes of failures after VPN or peering changes. BGP is how the internet itself routes, and also how some Kubernetes CNIs (such as Calico) advertise pod routes.

---

### 12. ARP

**In simple words:** ARP (Address Resolution Protocol) finds the MAC address that belongs to an IP address on the local network. It is like shouting in an office: "Who is 192.168.1.1? Please tell me your desk number."

**How it works:**
- Host A wants to send to an IP on its subnet (or to its gateway) but knows only the IP.
- A broadcasts an ARP request: "Who has 192.168.1.1? Tell 192.168.1.20."
- The owner replies directly (unicast): "192.168.1.1 is at aa:bb:cc:dd:ee:ff."
- A stores the answer in its **ARP cache** (neighbour table) for a short time.
- ARP only works inside one Layer 2 broadcast domain. For remote IPs, the host ARPs for the **gateway's** MAC, not the remote host's MAC.
- IPv6 uses NDP instead of ARP.

**Example:**
```bash
ip neigh show
# 192.168.1.1 dev eth0 lladdr aa:bb:cc:dd:ee:ff REACHABLE
```

**Why it matters in DevOps / how it connects:** ARP problems appear as "host is up but unreachable", duplicate IP conflicts, or failover issues when a virtual IP moves between servers (keepalived uses gratuitous ARP to announce the move). In clouds, ARP is handled by the virtual network, so you rarely debug it there, but you will on bare metal and in some Kubernetes load balancer setups (for example MetalLB in Layer 2 mode).

---

### 13. Switches vs routers

**In simple words:** A switch connects devices inside one local network and forwards frames using MAC addresses. A router connects different networks and forwards packets using IP addresses. A switch is like the internal mail room of a building; a router is like the post office that sends mail between cities.

**How it works:**

| | Switch | Router |
|--|--------|--------|
| OSI layer | Layer 2 (Data Link) | Layer 3 (Network) |
| Address used | MAC | IP |
| Table | MAC address table (CAM) | Routing table |
| Connects | Devices in the same network / VLAN | Different networks / subnets |
| Broadcasts | Forwards them inside the VLAN | Stops them (each interface is a separate broadcast domain) |

- A switch learns which MAC is on which port by looking at source MACs of incoming frames.
- **VLANs** split one physical switch into multiple separate Layer 2 networks.
- A "Layer 3 switch" can also route between VLANs.
- A **hub** (old) just repeats every frame to every port; switches replaced hubs.

**Example:**
```
  [PC1]   [PC2]           [Server]
     \     /                 |
    [Switch]  --------  [Router] -------- [Internet]
  192.168.1.0/24         10.0.0.0/24
```

**Why it matters in DevOps / how it connects:** Docker's default `bridge` network is a virtual switch (`docker0`) on the host. Linux can act as a router when IP forwarding is enabled (`net.ipv4.ip_forward=1`), which is exactly what Docker and Kubernetes nodes do. Cloud VPCs hide switches and routers, but the same ideas apply: subnets are L2-like segments and route tables are the router.

---

### 14. NAT

**In simple words:** NAT (Network Address Translation) changes IP addresses (and often ports) in packets as they pass through a device. It lets many private devices share one public IP, like many employees calling out through one company phone number.

**How it works:**
- **SNAT / masquerade (source NAT):** replaces the private source IP with a public IP when traffic leaves. Used for outbound internet access.
- **PAT / NAPT (port address translation):** many hosts share one public IP; the NAT device uses different source ports to tell connections apart. This is what home routers and cloud NAT gateways do.
- **DNAT (destination NAT) / port forwarding:** changes the destination IP or port of incoming traffic, for example "public IP port 8080 -> 10.0.1.5 port 80".
- The NAT device keeps a **translation table** (connection tracking) so replies are translated back.
- Hosts behind NAT cannot be reached from outside unless you add DNAT/port forwarding or use a load balancer.

**Example:**
```
Inside:  10.0.1.5:51000  --->  NAT (public 203.0.113.10)  --->  93.184.215.14:443
Outside sees: 203.0.113.10:62001 -> 93.184.215.14:443

# Docker port publishing is DNAT:
docker run -d -p 8080:80 nginx
sudo iptables -t nat -L DOCKER -n
# DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp dpt:8080 to:172.17.0.2:80
```

**Why it matters in DevOps / how it connects:** Cloud private subnets use a NAT gateway for outbound access (to pull images or call APIs). Docker `-p` and Kubernetes `NodePort` Services use DNAT through iptables or similar. NAT also explains why servers see the NAT's IP instead of the real client IP, which is why headers like `X-Forwarded-For` exist (concept 24).

---

# Part B - Transport and application

### 15. TCP vs UDP

**In simple words:** TCP and UDP are the two main Layer 4 protocols. TCP is like a registered letter with tracking: reliable, ordered, confirmed. UDP is like a postcard: fast and simple, but nobody guarantees it arrives.

**How it works:**

| | TCP | UDP |
|--|-----|-----|
| Connection | Connection-oriented (handshake first) | Connectionless |
| Reliability | Retransmits lost data, acknowledgements | No retransmission |
| Order | Delivers bytes in order | No ordering |
| Flow / congestion control | Yes | No (application must handle it) |
| Header size | 20+ bytes | 8 bytes |
| Speed / latency | More overhead | Lower overhead |
| Used by | HTTP/1.1, HTTP/2, SSH, databases, SMTP | DNS (mostly), DHCP, NTP, VoIP, video, QUIC/HTTP/3, syslog, VXLAN |

- TCP is a **byte stream**; UDP sends independent **datagrams**.
- QUIC (used by HTTP/3) runs on UDP but adds its own reliability, ordering per stream, and built-in encryption.
- DNS uses UDP port 53 for most queries, and TCP port 53 for large responses and zone transfers.

**Example:**
```bash
nc -l 9000            # TCP listener
nc localhost 9000     # TCP client
nc -u -l 9001         # UDP listener
nc -u localhost 9001  # UDP client
```

**Why it matters in DevOps / how it connects:** Firewall and security group rules are written per protocol: opening TCP 53 does not open UDP 53. Load balancers differ too (for example, some L4 load balancers support UDP, many L7 ones do not). Health checks for UDP services are harder because there is no handshake to test.

---

### 16. Ports and sockets

**In simple words:** An IP address identifies a machine; a port identifies a specific program on that machine. If the IP is the building address, the port is the apartment number.

**How it works:**
- Port numbers are 16-bit: 0 to 65535.
  - 0-1023: well-known ports (need root or the `CAP_NET_BIND_SERVICE` capability to bind on Linux).
  - 1024-49151: registered ports.
  - 49152-65535: dynamic / ephemeral ports (Linux default ephemeral range is 32768-60999; see `/proc/sys/net/ipv4/ip_local_port_range`).
- A **socket** is an endpoint: IP + port + protocol.
- A TCP connection is uniquely identified by the **5-tuple**: protocol, source IP, source port, destination IP, destination port.
- A server **listens** on a port. A client uses a random ephemeral source port.
- Common ports: 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 3306 MySQL, 5432 PostgreSQL, 6379 Redis, 6443 Kubernetes API, 2379-2380 etcd, 9090 Prometheus, 3000 Grafana, 8080 common app/alt HTTP. Full list in [03-Cheat-Sheet.md](03-Cheat-Sheet.md).

**Example:**
```bash
ss -tlnp
# State   Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
# LISTEN  0      511    0.0.0.0:80          0.0.0.0:*         users:(("nginx",pid=812,fd=6))
# LISTEN  0      128    127.0.0.1:5432      0.0.0.0:*         users:(("postgres",pid=640,fd=5))
```
Here nginx is reachable from other machines (bound to `0.0.0.0`), but PostgreSQL is only reachable from the same machine (bound to `127.0.0.1`).

**Why it matters in DevOps / how it connects:** "Connection refused" usually means nothing is listening on that IP and port. Containers map ports (`-p 8080:80`), Kubernetes Services map `port` to `targetPort`, and security groups open ports. Ephemeral port exhaustion can happen on busy proxies or NAT gateways that open many outbound connections.

---

### 17. TCP 3-way handshake and connection close

**In simple words:** Before sending data, TCP opens a connection with three messages, like a phone call: "Can you hear me?" - "Yes, can you hear me?" - "Yes." Then they talk. At the end, both sides say goodbye.

**How it works:**
- **Open (3-way handshake):**
  1. Client -> Server: `SYN` (with initial sequence number x).
  2. Server -> Client: `SYN-ACK` (its own sequence number y, acknowledges x+1).
  3. Client -> Server: `ACK` (acknowledges y+1). Connection is `ESTABLISHED`.
- **Close (4-way):** each side sends `FIN` and gets an `ACK`. The side that closes first enters `TIME_WAIT` for a while (often 60 seconds on Linux) so late packets do not confuse a new connection.
- **RST (reset):** an immediate abort. A `RST` in reply to a `SYN` means "nothing is listening on that port" -> "connection refused".
- No reply at all to a `SYN` usually means a firewall is dropping packets -> "connection timed out".
- Important states seen in `ss`: `LISTEN`, `SYN-SENT`, `SYN-RECV`, `ESTABLISHED`, `FIN-WAIT`, `CLOSE-WAIT`, `TIME-WAIT`.

**Example:**
```
Client                          Server
  | ---- SYN seq=100 ----------->  |
  | <--- SYN-ACK seq=300 ack=101 - |
  | ---- ACK ack=301 ----------->  |
  |        ESTABLISHED             |

sudo tcpdump -i any -nn 'tcp port 80 and tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0'
```

**Why it matters in DevOps / how it connects:** The difference between "refused" (RST, port closed) and "timed out" (dropped, often firewall or routing) is one of the most useful troubleshooting facts you can know. Many `CLOSE_WAIT` sockets mean the application is not closing connections (an app bug). Many `TIME_WAIT` sockets on a client often mean no connection reuse (see keep-alive, concept 25). A full SYN backlog can mean a SYN flood or an overloaded server.

---

### 18. DNS basics

**In simple words:** DNS (Domain Name System) is the phone book of the internet. It translates names like `www.example.com` into IP addresses that computers use.

**How it works:**
- DNS is a distributed, hierarchical database:
  - **Root** (`.`) -> **TLD** (`.com`, `.org`, `.io`) -> **domain** (`example.com`) -> **subdomain** (`www.example.com`).
- **Authoritative name servers** hold the real records for a zone (for example, a cloud DNS service).
- **Recursive resolvers** (your ISP, `8.8.8.8`, `1.1.1.1`, or a resolver in your VPC) look up answers for clients and cache them.
- The **stub resolver** on your machine (part of the OS) sends queries to the recursive resolver listed in `/etc/resolv.conf` (or managed by `systemd-resolved`).
- `/etc/hosts` is checked before DNS on most Linux systems (order set in `/etc/nsswitch.conf`).
- DNS mainly uses UDP 53; TCP 53 for large responses and zone transfers. Encrypted options exist: DNS over TLS (port 853) and DNS over HTTPS (port 443).

**Example:**
```bash
cat /etc/resolv.conf
# nameserver 127.0.0.53
dig www.example.com +short
getent hosts www.example.com   # uses the same path as applications (includes /etc/hosts)
```

**Why it matters in DevOps / how it connects:** "It is always DNS" is a well-known joke because DNS issues look like everything else. Service discovery in Kubernetes is DNS-based (concept 44). Blue-green and failover deployments often switch DNS records. Certificates (concept 29) are tied to DNS names.

---

### 19. DNS record types

**In simple words:** A DNS zone holds different kinds of records, each answering a different question: "What is the IPv4 address?", "Where do I send email?", "Who is in charge of this domain?"

**How it works:**

| Type | Purpose | Example |
|------|---------|---------|
| A | Name -> IPv4 address | `app.example.com. 300 IN A 203.0.113.10` |
| AAAA | Name -> IPv6 address | `app.example.com. 300 IN AAAA 2001:db8::10` |
| CNAME | Alias: name -> another name | `www.example.com. CNAME app.example.com.` |
| MX | Mail servers for the domain, with priority | `example.com. MX 10 mail.example.com.` |
| TXT | Free text; used for SPF, DKIM, DMARC, domain verification | `example.com. TXT "v=spf1 include:_spf.example.net ~all"` |
| NS | Authoritative name servers for a zone | `example.com. NS ns1.dnsprovider.net.` |
| SOA | Start of authority: primary server, serial, timers, negative-cache TTL | One per zone |
| PTR | Reverse lookup: IP -> name | `10.113.0.203.in-addr.arpa. PTR app.example.com.` |
| SRV | Service location: host and port | `_sip._tcp.example.com. SRV 10 5 5060 sip.example.com.` |
| CAA | Which certificate authorities may issue certs for the domain | `example.com. CAA 0 issue "letsencrypt.org"` |

- A **CNAME cannot exist at the zone apex** (`example.com` itself), and a name with a CNAME cannot have other records. Many DNS providers offer "ALIAS", "ANAME" or "alias records" (for example in cloud DNS) to work around this.
- Wildcard records (`*.example.com`) match any subdomain that has no explicit record.

**Example:**
```bash
dig example.com A +short
dig example.com AAAA +short
dig www.example.com CNAME +short
dig example.com MX +short
dig example.com NS +short
dig -x 8.8.8.8 +short          # PTR lookup
```

**Why it matters in DevOps / how it connects:** You create A/CNAME/alias records for load balancers, TXT records for domain verification and email security, and CAA records to control certificate issuance. Tools like ExternalDNS create records automatically from Kubernetes resources. Terraform manages DNS zones as code.

---

### 20. DNS resolution flow

**In simple words:** When you look up a name, your computer asks a resolver. If the resolver does not already know the answer, it asks the root, then the TLD, then the domain's own name servers, step by step, until it gets the answer.

**How it works:**
1. The application calls the OS resolver (for example `getaddrinfo()`).
2. The OS checks `/etc/hosts` and its local cache (if any, for example `systemd-resolved`).
3. The query goes to the configured **recursive resolver**.
4. If not cached, the resolver asks a **root server**: "Where is `.com`?" -> referral to `.com` TLD servers.
5. It asks a **TLD server**: "Where is `example.com`?" -> referral to the domain's NS servers.
6. It asks the **authoritative server**: "What is `www.example.com`?" -> the answer (A record, or a CNAME to follow).
7. The resolver caches the answer for the TTL and returns it to the client.

- Client -> resolver is a **recursive** query ("give me the final answer").
- Resolver -> root/TLD/authoritative are **iterative** queries ("tell me who to ask next").
- `NXDOMAIN` means the name does not exist. `SERVFAIL` means the resolver could not get a valid answer (for example, a DNSSEC failure or unreachable authoritative servers).

**Example:**
```bash
dig +trace www.example.com
# .            518400 IN NS a.root-servers.net.
# com.         172800 IN NS a.gtld-servers.net.
# example.com. 172800 IN NS a.iana-servers.net.
# www.example.com. 300 IN A 93.184.215.14
```

**Why it matters in DevOps / how it connects:** When a new record "does not work", you need to know where in this chain the answer is wrong: the authoritative server (wrong record), the resolver (old cached answer), or the client (`/etc/hosts` override, wrong `resolv.conf`). Querying the authoritative server directly with `dig @ns1.provider.net name` removes caching from the picture.

---

### 21. TTL and DNS caching

**In simple words:** TTL (time to live) tells resolvers how many seconds they may keep (cache) a DNS answer before asking again. A long TTL means fewer lookups but slower changes; a short TTL means faster changes but more lookups.

**How it works:**
- Each record has a TTL, for example `300` (5 minutes) or `86400` (1 day).
- Caches exist in many places: browser, OS, local resolver (`systemd-resolved`, `nscd`), recursive resolver, and sometimes the application runtime (for example, some JVM settings cache DNS for a long time).
- In `dig` output from a resolver, the TTL counts down: it shows how many seconds remain in that cache.
- **Negative caching:** "does not exist" (NXDOMAIN) answers are cached too, for a time based on the SOA record.
- DNS changes "propagate" only as old cached entries expire. There is no push.

**Example:**
```bash
dig app.example.com +noall +answer
# app.example.com. 287 IN A 203.0.113.10    <- 287 seconds left in cache

# Before a planned migration:
# 1. Lower TTL from 3600 to 60 at least one old-TTL period (1 hour) before.
# 2. Change the record.
# 3. After everything is stable, raise the TTL again.

resolvectl flush-caches   # flush local cache on systemd-resolved systems
```

**Why it matters in DevOps / how it connects:** TTL planning is part of every DNS-based cutover (blue-green, region failover, data centre migration). Forgetting about long TTLs or application-level DNS caching is a frequent cause of "half the users still go to the old server".

---

### 22. HTTP basics and methods

**In simple words:** HTTP (HyperText Transfer Protocol) is the request-response protocol of the web and of most APIs. A client sends a request (method + path + headers + optional body), and the server sends back a response (status code + headers + optional body).

**How it works:**
- HTTP is stateless: each request stands alone. State is kept with cookies, tokens or server-side sessions.
- Common methods:

| Method | Purpose | Safe | Idempotent |
|--------|---------|------|------------|
| GET | Read a resource | Yes | Yes |
| HEAD | Like GET but headers only | Yes | Yes |
| POST | Create a resource or trigger an action | No | No |
| PUT | Replace a resource fully | No | Yes |
| PATCH | Partially update a resource | No | Not guaranteed |
| DELETE | Delete a resource | No | Yes |
| OPTIONS | Ask which methods/options are allowed (used by CORS preflight) | Yes | Yes |

- **Safe** = does not change server state. **Idempotent** = doing it many times has the same effect as doing it once. Idempotent requests are safe to retry, which matters for load balancers and retries.

**Example:**
```
GET /api/users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
User-Agent: curl/8.5.0

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 27

{"id":42,"name":"example"}
```

**Why it matters in DevOps / how it connects:** Health checks, readiness probes, webhooks, REST APIs, CI/CD triggers and cloud APIs all use HTTP. Knowing which methods are idempotent helps you configure safe retries in proxies and service meshes.

---

### 23. HTTP status codes

**In simple words:** The status code is a three-digit number in every HTTP response that tells the client what happened. The first digit gives the category.

**How it works:**

| Class | Meaning | Common codes |
|-------|---------|--------------|
| 1xx | Informational | 101 Switching Protocols (WebSocket upgrade) |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified, 307/308 temporary/permanent redirect keeping the method |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized (not authenticated), 403 Forbidden (authenticated but not allowed), 404 Not Found, 405 Method Not Allowed, 408 Request Timeout, 409 Conflict, 413 Content Too Large, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

- **502 Bad Gateway:** the proxy/load balancer got an invalid response or a connection error from the backend (backend crashed, refused the connection, closed it early).
- **503 Service Unavailable:** no healthy backend, or the server is overloaded or in maintenance.
- **504 Gateway Timeout:** the proxy waited too long for the backend to answer.

**Example:**
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://example.com
# 200
curl -sI http://github.com | head -n 3
# HTTP/1.1 301 Moved Permanently
# Location: https://github.com/
```

**Why it matters in DevOps / how it connects:** Monitoring and alerting are built on status codes (error rate = 5xx / total). SLOs often use them (see [../10-Monitoring-SRE/](../10-Monitoring-SRE/)). In incidents, telling 502 from 504 points you straight to "backend crashed or refused" vs "backend too slow".

---

### 24. HTTP headers

**In simple words:** Headers are key-value pairs that carry extra information about a request or response: who is asking, what format is wanted, how long to cache, and so on.

**How it works:**
- Request headers:
  - `Host` - which website on this server (required in HTTP/1.1; enables name-based virtual hosting).
  - `User-Agent`, `Accept`, `Accept-Encoding` (gzip, br), `Authorization` (for example `Bearer <token>`), `Cookie`.
- Response headers:
  - `Content-Type`, `Content-Length`, `Set-Cookie`, `Location` (redirect target), `Cache-Control`, `ETag`.
- Proxy-related headers:
  - `X-Forwarded-For` - original client IP (list of IPs, one per proxy).
  - `X-Forwarded-Proto` - original protocol (http or https).
  - `Forwarded` - the standard version of the above.
- Security headers: `Strict-Transport-Security` (HSTS), `Content-Security-Policy`, `X-Content-Type-Options`.
- CORS headers: `Access-Control-Allow-Origin` and related.
- Header names are case-insensitive. HTTP/2 and HTTP/3 send them in lowercase and compress them.

**Example:**
```bash
curl -sI https://example.com
curl -H 'Host: app.example.com' http://10.0.1.5/     # test a virtual host directly on a backend IP
curl -H 'Authorization: Bearer TOKEN' https://api.example.com/v1/items
```

**Why it matters in DevOps / how it connects:** Reverse proxies route on the `Host` header and must set `X-Forwarded-*` so the app sees the real client IP and protocol (otherwise you get redirect loops or wrong logs). `Cache-Control` controls CDN behaviour (concept 33). HSTS forces browsers to use HTTPS.

---

### 25. Keep-alive and connection reuse

**In simple words:** Keep-alive means reusing one TCP (and TLS) connection for many HTTP requests instead of opening a new one every time. It is like keeping a phone call open for several questions instead of hanging up and redialling for each one.

**How it works:**
- In HTTP/1.1, connections are persistent by default. `Connection: close` asks to close after the response.
- Reuse saves a TCP handshake (1 round trip) and a TLS handshake (1 more round trip in TLS 1.3) per request.
- Servers and proxies have **idle timeouts**. If a client reuses a connection that the server has just closed, the request can fail. The rule of thumb: the backend's keep-alive idle timeout should be **longer** than the proxy's or load balancer's idle timeout.
- Connection pools in applications and proxies (for example NGINX `upstream` with `keepalive`) manage reuse.
- Do not confuse this with **TCP keepalive**, which is a separate, low-level probe that checks if an idle connection is still alive.

**Example:**
```bash
curl -v https://example.com https://example.com 2>&1 | grep -i 're-using\|reusing\|connected to'
# * Connected to example.com (93.184.215.14) port 443
# * Re-using existing connection with host example.com
```
NGINX upstream keep-alive:
```nginx
upstream app {
    server 10.0.1.10:8080;
    keepalive 32;
}
server {
    location / {
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_pass http://app;
    }
}
```

**Why it matters in DevOps / how it connects:** Missing keep-alive causes high latency, CPU spent on TLS, and many `TIME_WAIT` sockets. Wrong idle timeout order between a load balancer and backend is a classic cause of random intermittent 502 errors.

---

### 26. HTTP/1.1 vs HTTP/2 vs HTTP/3

**In simple words:** These are versions of HTTP. The meaning (methods, status codes, headers) is the same; what changes is how the data is carried on the wire, to make it faster.

**How it works:**

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|--|----------|--------|--------|
| Transport | TCP | TCP | QUIC over UDP |
| Format | Text | Binary frames | Binary frames |
| Requests per connection | One at a time (pipelining rarely used) | Many in parallel (multiplexing streams) | Many in parallel, independent streams |
| Header compression | No | HPACK | QPACK |
| Head-of-line blocking | Yes, at HTTP level | Solved at HTTP level, still at TCP level | Solved (lost packet only blocks its own stream) |
| Encryption | Optional | Required in practice (browsers need TLS) | Always (TLS 1.3 built into QUIC) |

- HTTP/2 is negotiated during the TLS handshake using **ALPN** (`h2`).
- HTTP/3 is usually discovered via the `Alt-Svc` response header or a DNS `HTTPS` record; the client then connects over UDP 443.
- QUIC supports connection migration (for example, switching from Wi-Fi to mobile data without breaking the connection) and faster setup (1-RTT, 0-RTT resumption).
- gRPC uses HTTP/2.

**Example:**
```bash
curl -sI --http2 https://www.google.com | head -n 1
# HTTP/2 200
curl -sI --http3 https://www.google.com | head -n 1   # needs a curl build with HTTP/3 support
```

**Why it matters in DevOps / how it connects:** To serve HTTP/3 you must allow **UDP 443** in firewalls and security groups, not just TCP 443. Load balancers must support HTTP/2 to the backend for gRPC. Many L7 proxies terminate HTTP/2 or HTTP/3 on the front side and talk HTTP/1.1 to the backends.

---

### 27. HTTPS and TLS

**In simple words:** HTTPS is HTTP sent inside a TLS-encrypted connection. TLS (Transport Layer Security) gives three things: **encryption** (nobody can read it), **integrity** (nobody can change it unnoticed), and **authentication** (you are really talking to the right server).

**How it works:**
- HTTPS default port: TCP 443 (and UDP 443 for HTTP/3).
- TLS uses **asymmetric cryptography** (public/private keys) during the handshake to authenticate the server and agree on keys, then **symmetric encryption** (for example AES-GCM or ChaCha20-Poly1305) for the actual data, because symmetric encryption is much faster.
- Versions: SSL 2/3 and TLS 1.0/1.1 are deprecated and insecure. Use **TLS 1.2** (minimum) and **TLS 1.3** (preferred).
- **SNI** (Server Name Indication): the client sends the hostname in the handshake so one IP can serve many certificates. (Encrypted Client Hello, ECH, is the newer extension that hides this name; adoption is growing.)
- **TLS termination**: a load balancer or proxy decrypts TLS and forwards plain HTTP (or re-encrypts) to the backend.
- **mTLS** (mutual TLS): the client also presents a certificate. Used in service meshes and zero-trust setups.

**Example:**
```bash
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null 2>/dev/null | grep -E 'Protocol|Cipher'
# Protocol  : TLSv1.3
# Cipher    : TLS_AES_256_GCM_SHA384
```

**Why it matters in DevOps / how it connects:** You will manage certificates on ingress controllers and load balancers, choose where to terminate TLS, set minimum TLS versions in security policies, and debug handshake errors. Service meshes (Istio, Linkerd) automate mTLS between pods.

---

### 28. The TLS 1.3 handshake

**In simple words:** Before encrypted data can flow, the client and server do a short "handshake" to agree on how to encrypt and to prove the server's identity. TLS 1.3 does this in only one round trip.

**How it works (TLS 1.3, full handshake):**
1. **ClientHello:** supported TLS versions, cipher suites, a random value, SNI (hostname), ALPN (for example `h2`), and a **key share** (its half of an (EC)DHE key exchange, for example X25519).
2. **ServerHello:** chosen cipher suite and the server's key share. Now both sides can compute the same shared secret. Everything after this point is encrypted.
3. Server also sends (encrypted): **EncryptedExtensions**, its **Certificate** (chain), **CertificateVerify** (a signature proving it owns the private key), and **Finished**.
4. Client verifies the certificate chain and hostname, then sends **Finished**. Application data can now flow.

- TLS 1.3 = **1-RTT** for a new connection (TLS 1.2 needed 2 round trips). Session resumption can use **0-RTT** early data (fast, but can be replayed, so only for safe requests).
- TLS 1.3 removed old, weak options: RSA key exchange, static DH, CBC mode ciphers, SHA-1, renegotiation. It always uses ephemeral key exchange, so it has **forward secrecy** (stealing the server key later does not decrypt old traffic).
- Post-quantum hybrid key exchange (for example X25519 combined with ML-KEM) is now enabled by default in major browsers and many servers.

**Example:**
```
Client                                   Server
ClientHello + key_share  -------------->
                         <-------------- ServerHello + key_share
                                         {EncryptedExtensions}
                                         {Certificate}
                                         {CertificateVerify}
                                         {Finished}
{Finished}               -------------->
[Application data]       <------------->  [Application data]
```
```bash
curl -v https://example.com 2>&1 | grep -E 'SSL connection|ALPN|subject:|issuer:|expire'
```

**Why it matters in DevOps / how it connects:** Handshake errors (version mismatch, no shared cipher, wrong SNI, missing intermediate certificate) are common after migrations or when old clients talk to modern servers. Knowing 1-RTT vs 2-RTT explains why TLS 1.3 and connection reuse reduce latency.

---

### 29. Certificates and the chain of trust

**In simple words:** A certificate is a digital ID card for a server. It says "this public key belongs to `app.example.com`" and is signed by a trusted Certificate Authority (CA), like a passport is signed by a government.

**How it works:**
- An X.509 certificate contains: subject, **Subject Alternative Names (SANs)** (the DNS names it is valid for; browsers check SAN, not CN), public key, issuer, validity dates (`notBefore`, `notAfter`), and the CA's signature.
- **Chain of trust:** leaf (server) certificate -> signed by an **intermediate CA** -> signed by a **root CA**. Root CAs are pre-installed in the OS/browser trust store.
- The server must send the leaf **and the intermediate(s)**. A missing intermediate works in some browsers (they fetch or cache it) but fails in `curl`, Java, and other clients.
- Certificate types by validation: DV (domain validated), OV, EV. Wildcards (`*.example.com`) cover one level of subdomain only.
- Free automated certificates come from ACME CAs (for example Let's Encrypt) via tools like certbot or cert-manager in Kubernetes. Public certificate lifetimes are getting shorter (industry rules are reducing maximum validity in steps from 398 days down to 47 days by 2029), so **automation is essential**.
- Revocation: CRL and OCSP exist, but the industry is moving to short-lived certificates instead.
- Private keys must stay secret; store them in a secret manager or Kubernetes Secret, never in Git.

**Example:**
```bash
# See the chain the server sends
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null

# Check expiry dates and SANs
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer -ext subjectAltName

# Create a self-signed cert for a lab
openssl req -x509 -newkey rsa:2048 -nodes -keyout lab.key -out lab.crt -days 30 \
  -subj "/CN=lab.local" -addext "subjectAltName=DNS:lab.local"
```

**Why it matters in DevOps / how it connects:** Expired certificates cause real outages. Monitor expiry (for example with Prometheus blackbox exporter), automate renewal (cert-manager, managed cloud certificates), and test the full chain after every change. Internal services often use a private CA, so containers need that CA in their trust store.

---

# Part C - Traffic management and security

### 30. Load balancing: L4 vs L7

**In simple words:** A load balancer spreads incoming traffic across several servers so no single server is overloaded and a failed server is taken out of rotation. An L4 load balancer looks only at IPs and ports. An L7 load balancer reads the HTTP request (host, path, headers) and can make smarter decisions.

**How it works:**

| | Layer 4 (transport) | Layer 7 (application) |
|--|---------------------|------------------------|
| Sees | IP, port, protocol (TCP/UDP) | Full HTTP: host, path, headers, cookies |
| Routing options | By IP/port only | By host, path, header, method, cookie |
| TLS | Usually passes it through (or terminates in some products) | Usually terminates TLS |
| Performance | Very fast, low overhead | More CPU, more features |
| Protocols | Any TCP/UDP (databases, MQTT, DNS, gRPC as raw TCP) | HTTP/1.1, HTTP/2, gRPC, WebSocket |
| Extra features | Simple | Rewrites, redirects, WAF, sticky sessions by cookie, retries, rate limiting |
| Cloud examples | AWS NLB, GCP Network LB, Azure Load Balancer | AWS ALB, GCP HTTP(S) LB, Azure Application Gateway |

- Algorithms: round robin, weighted round robin, least connections, least response time, IP hash / consistent hashing.
- **Health checks** remove unhealthy backends automatically (TCP check at L4, HTTP check like `GET /healthz` expecting 200 at L7).
- **Sticky sessions** (session affinity) send a user to the same backend, which helps stateful apps but hurts even distribution.
- **Connection draining** (deregistration delay) lets in-flight requests finish before a backend is removed, which is important for zero-downtime deployments.

**Example:**
```
                 L7 rule: Host=api.example.com, Path=/v1/*  -> api pool
Client -> [ L7 LB ]  rule: Path=/static/*                    -> static pool
                     default                                  -> web pool
```

**Why it matters in DevOps / how it connects:** Choosing L4 vs L7 is a common design decision. Kubernetes `Service type: LoadBalancer` usually creates an L4 cloud load balancer; an Ingress or Gateway API resource usually uses an L7 proxy. Rolling and blue-green deployments depend on health checks and draining (see [../06-CI-CD/](../06-CI-CD/)).

---

### 31. Reverse proxy (NGINX, HAProxy)

**In simple words:** A reverse proxy is a server that sits in front of your application servers and receives client requests on their behalf. Clients talk to the proxy; the proxy talks to the backends. It is like a hotel receptionist who takes all guest requests and passes them to the right staff.

**How it works:**
- Common jobs: TLS termination, load balancing, routing by host/path, caching, compression, rate limiting, adding headers, hiding backend details, serving static files.
- **NGINX:** web server and reverse proxy, configured with `server` and `location` blocks, `proxy_pass`, `upstream`.
- **HAProxy:** high-performance L4/L7 load balancer, configured with `frontend`, `backend`, `acl`, `use_backend`.
- Others: Envoy (used by many service meshes and gateways), Traefik, Caddy.
- A reverse proxy must pass the original client info to the backend with `X-Forwarded-For`, `X-Forwarded-Proto`, and `Host` headers.

**Example - NGINX:**
```nginx
upstream app_backend {
    least_conn;
    server 10.0.1.10:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;
    ssl_certificate     /etc/nginx/tls/app.crt;
    ssl_certificate_key /etc/nginx/tls/app.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://app_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

**Example - HAProxy:**
```
frontend fe_https
    bind :443 ssl crt /etc/haproxy/certs/app.pem alpn h2,http/1.1
    acl is_api path_beg /api
    use_backend be_api if is_api
    default_backend be_web

backend be_api
    balance roundrobin
    option httpchk GET /healthz
    server api1 10.0.1.20:8080 check
    server api2 10.0.1.21:8080 check

backend be_web
    server web1 10.0.1.30:8080 check
```

**Why it matters in DevOps / how it connects:** The NGINX Ingress Controller and many API gateways are reverse proxies. When you see 502/504 errors, the reverse proxy logs (upstream address, upstream response time, upstream status) are usually the first place to look. Always test config before reload: `nginx -t` and `haproxy -c -f /etc/haproxy/haproxy.cfg`.

---

### 32. Forward proxy

**In simple words:** A forward proxy sits in front of **clients** and sends their requests out to the internet for them. A reverse proxy protects servers; a forward proxy represents clients. It is like a company assistant who makes all outside calls on behalf of employees.

**How it works:**
- Clients are configured to use the proxy (environment variables, browser settings, or transparent interception).
- Uses: control and log outbound traffic, allow-list domains, caching, hiding internal IPs, meeting compliance rules.
- For HTTPS, the client sends `CONNECT host:443` and the proxy creates a TCP tunnel (it cannot see the content unless it does TLS interception with its own CA).
- Common tools: Squid, corporate secure web gateways, cloud egress proxies.
- Linux tools read `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY` environment variables (lowercase versions are also common; support differs by tool).

**Example:**
```bash
export HTTPS_PROXY=http://proxy.internal:3128
export NO_PROXY=localhost,127.0.0.1,.svc,.cluster.local,10.0.0.0/8
curl -v https://example.com 2>&1 | grep -i 'connect\|proxy'
```

**Why it matters in DevOps / how it connects:** In restricted environments, Docker pulls, package installs, and CI jobs fail until proxy settings are correct for every tool (Docker daemon, containerd, apt, pip, git). A missing `NO_PROXY` entry for internal names (like Kubernetes `.svc` names) sends internal traffic to the proxy and breaks it.

---

### 33. CDN

**In simple words:** A CDN (Content Delivery Network) is a large network of servers around the world that keeps copies of your content close to users. Users download from a nearby "edge" server instead of your faraway origin server, so pages load faster and your origin gets less traffic.

**How it works:**
- DNS (often a CNAME to the CDN) or anycast routing sends the user to the nearest edge location (point of presence, PoP).
- If the edge has a fresh cached copy (**cache hit**), it returns it immediately. If not (**cache miss**), it fetches from the **origin**, stores it, and returns it.
- Caching rules come from `Cache-Control` headers (`max-age`, `s-maxage`, `no-store`, `private`) and CDN configuration. The **cache key** is usually host + path + selected query strings/headers.
- **Invalidation/purge** removes stale content. Versioned file names (`app.3f9a1c.js`) avoid the need to purge.
- CDNs also provide TLS at the edge, DDoS protection, WAF, HTTP/3, and edge compute.
- Examples: CloudFront, Cloudflare, Akamai, Fastly, Azure Front Door, Google Cloud CDN.

**Example:**
```bash
curl -sI https://www.example-cdn-site.com/logo.png | grep -iE 'cache-control|age|x-cache|cf-cache-status'
# cache-control: public, max-age=86400
# age: 3021
# x-cache: Hit from cloudfront
```

**Why it matters in DevOps / how it connects:** After a deployment, users may still see old content because of CDN caching; your pipeline may need a purge step or versioned assets. Misconfigured caching can leak private data (caching a logged-in page for everyone), so `Cache-Control: private` or `no-store` matters for personal content.

---

### 34. Firewalls and stateful filtering

**In simple words:** A firewall decides which network traffic is allowed and which is blocked, based on rules. It is like a security guard at the gate checking each visitor against a list.

**How it works:**
- Rules match on source/destination IP, port, protocol, interface, and connection state. Each rule has an action: ACCEPT (allow), DROP (silently discard), REJECT (discard and tell the sender).
- **Stateless** firewall: checks each packet alone; you must allow return traffic explicitly (for example, cloud network ACLs).
- **Stateful** firewall: tracks connections. If an outbound connection is allowed, its reply traffic is allowed automatically (for example, cloud security groups, iptables with conntrack).
- Default policy: "deny all, allow what is needed" is the secure approach (least privilege).
- Types: host firewalls (iptables/nftables, ufw, firewalld, Windows Firewall), network firewalls, cloud security groups and NACLs, WAFs (web application firewalls, which inspect HTTP at L7).
- DROP causes clients to **time out**; REJECT causes an immediate error (**connection refused** or ICMP unreachable).

**Example:**
```bash
# ufw (simple frontend on Ubuntu)
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

**Why it matters in DevOps / how it connects:** Many "network is down" tickets are firewall rules. In the cloud, security groups are your main firewall (concept 41). In Kubernetes, NetworkPolicy is a firewall for pods (concept 44).

---

### 35. iptables basics

**In simple words:** iptables is the classic Linux tool to configure the kernel's packet filtering and NAT (netfilter). It organises rules into tables and chains. Modern systems often use **nftables** underneath, but iptables commands and concepts are still everywhere, especially in Docker and Kubernetes.

**How it works:**
- **Tables:**
  - `filter` - allow or block (default table).
  - `nat` - address translation (SNAT, DNAT, MASQUERADE).
  - `mangle` - modify packets (marks, TOS).
  - `raw` - exceptions to connection tracking.
- **Built-in chains:**
  - `PREROUTING` - as packets arrive (DNAT happens here).
  - `INPUT` - packets for this host.
  - `FORWARD` - packets routed through this host (containers, routers).
  - `OUTPUT` - packets created by this host.
  - `POSTROUTING` - just before packets leave (SNAT/MASQUERADE happens here).
- Rules are checked **top to bottom**; the first matching rule with a terminating action (ACCEPT/DROP/REJECT) wins. If none match, the chain **policy** applies.
- `-A` appends to the end, `-I` inserts at the top (or a position). Order matters.
- Rules are not persistent by default; save with `iptables-save` / `netfilter-persistent` or manage them with firewalld/ufw.
- `iptables` on modern distributions is often `iptables-nft` (iptables syntax, nftables backend).

**Example:**
```bash
# View rules with counters and line numbers
sudo iptables -L -n -v --line-numbers

# Basic host firewall
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -P INPUT DROP

# Block one IP (insert at top so it is checked first)
sudo iptables -I INPUT 1 -s 198.51.100.7 -j DROP

# Port forward 8080 -> internal 10.0.0.5:80 and masquerade outbound
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.5:80
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Delete a rule by number, save rules
sudo iptables -D INPUT 1
sudo iptables-save > rules.v4
```
Warning: on a remote server, always allow SSH **before** setting the INPUT policy to DROP, or you will lock yourself out.

**Why it matters in DevOps / how it connects:** Docker writes iptables rules for port publishing and container networking (chains like `DOCKER`, `DOCKER-USER`). kube-proxy in iptables mode writes rules (`KUBE-SERVICES`, `KUBE-SVC-*`, `KUBE-SEP-*`) to implement Services. Understanding chains helps you debug "port published but unreachable" issues. See [../05-Docker/](../05-Docker/) and [../07-Kubernetes/](../07-Kubernetes/).

---

### 36. VPN

**In simple words:** A VPN (Virtual Private Network) creates an encrypted tunnel over the public internet so that remote networks or users can talk as if they were on the same private network. It is like a private, locked tunnel through a public road.

**How it works:**
- **Site-to-site VPN:** connects two networks (for example an office or data centre to a cloud VPC). Usually IPsec. Routes for the remote CIDRs point into the tunnel.
- **Remote access (client) VPN:** connects a single user device to a network. Examples: OpenVPN, WireGuard, IPsec/IKEv2, vendor SSL VPNs.
- **WireGuard:** modern, simple, fast, uses UDP, built into the Linux kernel. Each peer has a key pair and an `AllowedIPs` list.
- **Split tunnel:** only traffic for private ranges goes through the VPN; **full tunnel:** all traffic goes through it.
- Tunnels add headers, so the effective MTU is smaller. Too-large packets can be dropped, which causes hangs (fix with MTU or TCP MSS clamping).
- **Zero-trust network access** (identity-aware proxies, mesh VPNs) is replacing some traditional VPN use cases.
- Overlapping CIDRs on both sides break routing through the VPN.

**Example - WireGuard peer config:**
```ini
[Interface]
PrivateKey = <client-private-key>
Address = 10.200.0.2/32
DNS = 10.0.0.2

[Peer]
PublicKey = <server-public-key>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.0.0.0/16        # split tunnel: only VPC traffic
PersistentKeepalive = 25
```

**Why it matters in DevOps / how it connects:** Hybrid cloud setups use site-to-site VPNs or dedicated links (AWS Direct Connect, Azure ExpressRoute, GCP Interconnect). Engineers use VPNs or bastion hosts to reach private resources. VPN and MTU issues are a classic cause of "SSH connects but large file copies hang".

---

# Part D - Putting it together

### 37. What happens when you type a URL

**In simple words:** When you type `https://www.example.com/page` and press Enter, many of the concepts above happen in order within a fraction of a second: DNS finds the IP, TCP connects, TLS secures the connection, HTTP asks for the page, and the browser renders it.

**How it works:**
1. **Parse the URL:** scheme `https`, host `www.example.com`, port 443 (default), path `/page`. If HSTS is known for the domain, the browser uses HTTPS even if you typed `http`.
2. **DNS lookup:** browser cache -> OS cache and `/etc/hosts` -> recursive resolver -> (root -> TLD -> authoritative if not cached). Result: an IP address (A/AAAA), possibly after following a CNAME to a CDN or load balancer. The browser may also get an `HTTPS` record that advertises HTTP/3.
3. **Routing:** the OS checks its routing table. The IP is not local, so the packet goes to the default gateway. ARP finds the gateway's MAC. The packet travels across routers (NAT at the home router or cloud NAT changes the source IP).
4. **TCP handshake:** SYN, SYN-ACK, ACK with port 443 (or a QUIC handshake over UDP 443 for HTTP/3).
5. **TLS handshake:** ClientHello with SNI and ALPN, ServerHello, certificate check (chain, hostname, expiry), keys agreed. HTTP/2 negotiated via ALPN.
6. **HTTP request:** `GET /page` with `Host`, cookies, `Accept-Encoding` and other headers.
7. **Server side:** the request may hit a CDN edge (cache hit returns immediately), then a load balancer, a reverse proxy/ingress, and finally the application, which may call databases and other services.
8. **HTTP response:** status code, headers (`Content-Type`, `Cache-Control`, `Set-Cookie`), and body (HTML).
9. **Rendering:** the browser parses HTML, builds the DOM, downloads CSS/JS/images (reusing the connection; HTTP/2 multiplexes them), runs JavaScript, and paints the page.
10. **Connection reuse or close:** the connection is kept alive for more requests, then closed after an idle timeout.

**Example:**
```bash
curl -v -o /dev/null -w 'dns=%{time_namelookup}s connect=%{time_connect}s tls=%{time_appconnect}s ttfb=%{time_starttransfer}s total=%{time_total}s\n' https://www.example.com/
```
This one command shows the DNS, TCP, TLS and server time for one request, which is perfect for finding which step is slow.

**Why it matters in DevOps / how it connects:** This is one of the most common interview questions because it tests the whole stack. It is also a practical debugging map: when a site is slow or broken, find which of these steps fails.

---

### 38. Troubleshooting tools

**In simple words:** Each tool tests one part of the path. Use the right tool for the layer you are checking.

**How it works:**

| Tool | Layer | What it answers |
|------|-------|-----------------|
| `ip addr`, `ip link` | L2/L3 | Do I have an interface, is it up, what is my IP? |
| `ip route`, `ip route get <ip>` | L3 | Which route and gateway will be used? |
| `ip neigh` | L2 | Do I know the MAC of my neighbour/gateway? |
| `ping` | L3 (ICMP) | Is the host reachable and what is the latency? (ICMP may be blocked even when the service works.) |
| `traceroute`, `tracepath` | L3 | Which hops does the path go through, where does it stop? |
| `mtr` | L3 | Continuous traceroute with loss and latency per hop. |
| `dig`, `nslookup`, `host` | L7 (DNS) | What does DNS return, from which server, with what TTL? |
| `nc` (netcat) | L4 | Is a TCP/UDP port open? Simple listener/client. |
| `curl -v` | L4-L7 | Full HTTP(S) request with DNS, TCP, TLS and HTTP details. |
| `openssl s_client` | TLS | Certificate chain, TLS version, cipher. |
| `ss`, `netstat` | L4 | What is listening, which connections exist and in which state? |
| `tcpdump` | All | What packets are really on the wire? |
| `iptables -L -n -v`, `nft list ruleset` | L3/L4 | Is a local firewall rule dropping traffic? |

**Example - commands you should know by heart:**
```bash
# Interfaces, routes, neighbours
ip -br addr
ip route
ip route get 10.0.2.15
ip neigh

# Reachability and path
ping -c 4 8.8.8.8
traceroute -n example.com          # UDP probes by default; -I uses ICMP, -T uses TCP (root)
tracepath example.com              # no root needed, also shows path MTU
mtr -rwzc 50 example.com           # report mode, 50 cycles

# DNS
dig example.com +short
dig @1.1.1.1 example.com A +noall +answer
dig example.com +trace
nslookup example.com 8.8.8.8
getent hosts example.com

# Ports and HTTP
nc -vz db.internal 5432            # TCP port test
nc -vzu 10.0.0.2 53                # UDP (results are less reliable)
curl -v https://example.com
curl -sv --resolve app.example.com:443:10.0.1.5 https://app.example.com/healthz  # force an IP
curl -o /dev/null -s -w '%{http_code} %{time_total}\n' https://example.com

# Sockets
ss -tulpn                          # listening TCP/UDP with process
ss -tan state established
ss -s                              # summary counts
netstat -tulpn                     # older equivalent (net-tools package)

# Packet capture
sudo tcpdump -i any -nn port 443
sudo tcpdump -i eth0 -nn host 10.0.1.5 and port 5432 -w capture.pcap
sudo tcpdump -i any -nn 'udp port 53'
```

**Why it matters in DevOps / how it connects:** Containers often lack these tools. Use a debug container (for example `kubectl debug` or a `nicolaka/netshoot` image) that shares the network namespace of the broken pod. See concept 42 and the labs.

---

### 39. A troubleshooting method

**In simple words:** Do not guess. Follow the path of a request step by step, and test one layer at a time until you find the step that fails.

**How it works:**
1. **Define the problem:** Who cannot reach what? From where? Since when? Is it all users or some? What changed (deploy, config, certificate, DNS, firewall)?
2. **Read the exact error.** Each one points to a layer:

| Error | Most likely meaning |
|-------|---------------------|
| `Could not resolve host` / `NXDOMAIN` | DNS problem |
| `No route to host` | Routing problem, or a REJECT with ICMP host-unreachable |
| `Connection timed out` | Packets dropped: firewall, security group, NACL, routing, or host down |
| `Connection refused` | Host reachable, but nothing listening on that port (or app bound to 127.0.0.1) |
| `SSL certificate problem` | Expired, wrong name, missing intermediate, untrusted CA |
| HTTP 502 / 503 / 504 | Proxy reached, backend failed / unavailable / slow |
| HTTP 4xx | Request problem: auth, path, permissions, rate limit |

3. **Test bottom-up (or from the error layer):**
   - DNS: `dig name` - is the IP correct?
   - Route: `ip route get IP` - is the path correct?
   - Reachability: `ping`, `traceroute`/`mtr` (remember ICMP may be blocked).
   - Port: `nc -vz IP PORT` - open, refused, or timed out?
   - Service: `ss -tlnp` on the server - is it listening, and on which address?
   - TLS: `openssl s_client` / `curl -v`.
   - Application: `curl -v`, app logs, proxy logs.
4. **Compare working vs not working:** from another host, another subnet, another pod, the server itself (`curl localhost`).
5. **Capture packets** when unsure: `tcpdump` on both sides shows whether packets leave, arrive, and get answered.
6. **Fix, verify, and document** (and add monitoring so it is detected faster next time).

**Example - common scenarios:**
```
Scenario: "curl https://api.internal times out from pod, works from node"
-> Check NetworkPolicy, pod CIDR routing, egress rules.

Scenario: "Works by IP, fails by name"
-> DNS: dig, /etc/resolv.conf, search domains, CoreDNS logs.

Scenario: "Small requests work, big uploads hang"
-> MTU / MSS issue on VPN or overlay: tracepath, ping -M do -s 1472.

Scenario: "Random 502s under load"
-> Keep-alive idle timeout mismatch between LB and backend, or backend crashing / OOM.
```

**Why it matters in DevOps / how it connects:** On-call work is mostly structured troubleshooting. A clear method helps you during incidents and is exactly what interviewers want to hear in scenario questions. See [04-Interview-QA.md](04-Interview-QA.md) for full scenarios and [../10-Monitoring-SRE/](../10-Monitoring-SRE/) for incident practices.

---

### 40. Networking in the cloud: VPC, subnets, route tables

**In simple words:** A VPC (Virtual Private Cloud; called VNet in Azure) is your own private, isolated network inside a cloud provider. You choose its IP range, split it into subnets, and control traffic with route tables and gateways, just like a physical network but defined in software.

**How it works (AWS terms; other clouds are similar):**
- **VPC CIDR:** for example `10.0.0.0/16`. Choose a private range that does not overlap with other VPCs or on-premises networks.
- **Subnets:** smaller CIDRs inside the VPC, each in **one availability zone** (AWS). Example: `10.0.1.0/24` public in AZ-a, `10.0.11.0/24` private in AZ-a. AWS reserves **5 addresses** in every subnet (first four and last one).
- **Route tables:** each subnet is associated with one. The `local` route (VPC CIDR) always exists so subnets can talk to each other.
- **Public subnet:** its route table has `0.0.0.0/0 -> Internet Gateway (IGW)` and instances have public IPs.
- **Private subnet:** no direct route to the IGW. For outbound internet, `0.0.0.0/0 -> NAT Gateway` (which sits in a public subnet). Inbound from the internet is not possible directly.
- **Connecting networks:** VPC peering (non-transitive, CIDRs must not overlap), Transit Gateway (hub for many VPCs and VPNs), site-to-site VPN, dedicated links.
- **VPC endpoints / PrivateLink:** private access to cloud services (like object storage) without going through the internet or NAT.
- **Cloud DNS:** the VPC resolver (in AWS at the VPC base address + 2, for example `10.0.0.2`, also reachable at `169.254.169.253`) and private hosted zones.
- **Flow logs:** record accepted and rejected traffic for troubleshooting and security.

**Example:**
```
VPC 10.0.0.0/16
|
+-- Public subnet 10.0.1.0/24 (AZ-a)   route: 0.0.0.0/0 -> igw-123
|      [ALB]  [NAT Gateway]
|
+-- Private subnet 10.0.11.0/24 (AZ-a) route: 0.0.0.0/0 -> nat-456
       [App servers / EKS nodes]
|
+-- DB subnet 10.0.21.0/24 (AZ-a)      route: local only
       [RDS]
```
Terraform snippet:
```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
}

resource "aws_subnet" "private_a" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.11.0/24"
  availability_zone = "us-east-1a"
}
```

**Why it matters in DevOps / how it connects:** Almost every cloud deployment starts with VPC design. Mistakes like overlapping CIDRs, missing NAT routes, or too-small subnets (running out of IPs for Kubernetes pods) are expensive to fix later. See [../08-AWS/](../08-AWS/) and [../09-Terraform-Ansible/](../09-Terraform-Ansible/).

---

### 41. Security groups vs network ACLs

**In simple words:** Both are cloud firewalls. A security group protects individual resources (like a door lock on each room). A network ACL protects a whole subnet (like a guard at the corridor entrance).

**How it works (AWS):**

| | Security group | Network ACL |
|--|----------------|-------------|
| Applies to | Network interface (instance, load balancer, pod ENI) | Subnet |
| State | **Stateful** - return traffic allowed automatically | **Stateless** - must allow return traffic (ephemeral ports 1024-65535) |
| Rules | Allow rules only | Allow and deny rules |
| Evaluation | All rules evaluated together | Rules evaluated in number order, first match wins |
| Default | Deny all inbound, allow all outbound (default SG also allows traffic from itself) | Default NACL allows all; custom NACL denies all until rules are added |
| Source can be | CIDR or **another security group** | CIDR only |

- Referencing security groups ("allow 5432 from the app-sg") is better than hard-coding IPs because it follows instances as they scale.
- Azure uses Network Security Groups (NSGs, stateful, with priorities and allow/deny). GCP uses VPC firewall rules (stateful, with priorities, applied by network tags or service accounts).

**Example:**
```
alb-sg:  inbound 443 from 0.0.0.0/0
app-sg:  inbound 8080 from alb-sg
db-sg:   inbound 5432 from app-sg
```
```hcl
resource "aws_security_group_rule" "db_from_app" {
  type                     = "ingress"
  from_port                = 5432
  to_port                  = 5432
  protocol                 = "tcp"
  security_group_id        = aws_security_group.db.id
  source_security_group_id = aws_security_group.app.id
}
```

**Why it matters in DevOps / how it connects:** "Connection timed out" in the cloud is very often a security group or NACL. A common NACL mistake is forgetting the outbound ephemeral port range, so requests arrive but responses are blocked. Security groups are also used for Kubernetes nodes, load balancers, and (with some CNIs) individual pods.

---

### 42. Kubernetes networking basics

**In simple words:** Kubernetes gives every pod its own IP address, and every pod can talk to every other pod directly, without NAT, across all nodes. A plugin called a CNI builds this network.

**How it works:**
- **The Kubernetes network model:**
  - Every pod gets a unique IP from the **pod CIDR**.
  - Pods can reach all other pods without NAT.
  - Nodes can reach all pods.
  - Containers in the same pod share one network namespace and talk over `localhost`.
- **CNI plugins** implement this: Calico, Cilium, Flannel, Weave, and cloud-native ones (AWS VPC CNI gives pods real VPC IPs; Azure CNI; GKE dataplane). They use routing (BGP), overlays (VXLAN, Geneve), or cloud-native IPs.
- **Three IP ranges** to plan: node network (VPC subnets), pod CIDR, and Service CIDR (virtual IPs). They must not overlap with each other or with networks you connect to.
- **kube-proxy** (iptables or IPVS mode, nftables mode in newer releases) or an eBPF data plane (for example Cilium) implements Service virtual IPs on every node.
- Each pod has a virtual ethernet pair (veth) connecting its namespace to the node.

**Example:**
```bash
kubectl get pods -o wide                 # pod IPs and nodes
kubectl get nodes -o wide                # node IPs
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash
# inside: ip addr; ip route; dig kubernetes.default.svc.cluster.local; curl -v http://my-svc:80
kubectl debug -it mypod --image=nicolaka/netshoot --target=app   # ephemeral debug container
```

**Why it matters in DevOps / how it connects:** Pod-to-pod failures, IP exhaustion (AWS VPC CNI uses VPC IPs for pods, so small subnets run out), and overlay MTU problems are common cluster issues. See [../07-Kubernetes/](../07-Kubernetes/).

---

### 43. Kubernetes Services

**In simple words:** Pods come and go and their IPs change. A Service gives a stable name and virtual IP in front of a group of pods (selected by labels) and load balances traffic across them. It is like a company's main phone number that always reaches someone on the team, even when people change.

**How it works:**
- A Service selects pods by **labels**. Ready pods are listed in **EndpointSlices**.
- `port` = port of the Service; `targetPort` = port on the pod; `nodePort` = port on every node (for NodePort type).
- **Service types:**

| Type | What it does |
|------|--------------|
| ClusterIP (default) | Virtual IP reachable only inside the cluster |
| NodePort | ClusterIP + a port (default range 30000-32767) open on every node |
| LoadBalancer | NodePort + a cloud load balancer (usually L4) pointing to it |
| ExternalName | DNS CNAME to an external name, no proxying |
| Headless (`clusterIP: None`) | No virtual IP; DNS returns pod IPs directly (used by StatefulSets) |

- Only pods that pass their **readiness probe** receive traffic.
- `externalTrafficPolicy: Local` keeps the client source IP and avoids an extra hop, but only nodes with local pods receive traffic.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```
```bash
kubectl get svc web
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe svc web          # check Endpoints is not empty
```

**Why it matters in DevOps / how it connects:** The most common Service bug is a **selector that does not match the pod labels**, so there are no endpoints and connections fail. The second is a wrong `targetPort`. Always check endpoints first.

---

### 44. Kubernetes DNS, Ingress and NetworkPolicy

**In simple words:** CoreDNS lets pods find Services by name. Ingress (and the newer Gateway API) routes external HTTP traffic to Services by host and path. NetworkPolicy is a firewall for pods.

**How it works:**
- **DNS (CoreDNS):**
  - Service name format: `<service>.<namespace>.svc.cluster.local` -> ClusterIP.
  - Pods' `/etc/resolv.conf` points to the cluster DNS Service IP and has search domains, so `web` (same namespace) or `web.prod` (other namespace) also work.
  - Headless Services return pod IPs; StatefulSet pods get names like `db-0.db.prod.svc.cluster.local`.
  - `ndots:5` in pod `resolv.conf` means names with fewer than 5 dots are tried with each search domain first. External lookups like `api.example.com` may generate several extra queries. Using a trailing dot (`api.example.com.`) or lowering `ndots` reduces this.
- **Ingress:** L7 HTTP(S) routing rules (host, path, TLS) implemented by an **Ingress controller** (for example NGINX Ingress, Traefik, HAProxy, cloud controllers). **Gateway API** (Gateway, HTTPRoute) is the newer, more expressive standard and is the recommended direction for new setups.
- **NetworkPolicy:** selects pods and defines allowed ingress/egress by pod labels, namespace labels, CIDRs and ports. Once a pod is selected by any policy for a direction, all traffic in that direction not explicitly allowed is denied. It only works if the CNI supports it (Calico, Cilium do; basic Flannel does not).

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-from-api
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
```
```bash
kubectl exec -it mypod -- cat /etc/resolv.conf
kubectl exec -it mypod -- nslookup web.prod.svc.cluster.local
kubectl -n kube-system logs -l k8s-app=kube-dns
```

**Why it matters in DevOps / how it connects:** If a default-deny egress NetworkPolicy is applied and you forget to allow DNS (UDP and TCP 53 to CoreDNS), every name lookup in those pods fails. Ingress and certificates (cert-manager) together give you HTTPS for apps. This is where everything in this module comes together: DNS, L7 load balancing, TLS, and firewalls.

---

Next: practise these concepts in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
