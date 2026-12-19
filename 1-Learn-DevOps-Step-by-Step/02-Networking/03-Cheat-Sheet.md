# 03 - Networking Cheat Sheet

One-page revision for networking in DevOps. Read it the day before an interview.

Back to the module index: [README.md](README.md)

---

## OSI vs TCP/IP in one table

| OSI | TCP/IP | Unit | Examples | Device / tool |
|-----|--------|------|----------|---------------|
| 7 Application | Application | Data | HTTP, DNS, SSH, SMTP | L7 LB, proxy, `curl`, `dig` |
| 6 Presentation | Application | Data | TLS, encoding | `openssl s_client` |
| 5 Session | Application | Data | Sessions | - |
| 4 Transport | Transport | Segment / datagram | TCP, UDP, (QUIC over UDP) | L4 LB, `ss`, `nc` |
| 3 Network | Internet | Packet | IP, ICMP | Router, `ip route`, `ping`, `traceroute` |
| 2 Data Link | Link | Frame | Ethernet, ARP, VLAN | Switch, `ip link`, `ip neigh` |
| 1 Physical | Link | Bits | Cable, radio | NIC |

---

## CIDR table (IPv4)

| CIDR | Subnet mask | Total IPs | Usable (classic) | Usable in AWS | Block size |
|------|-------------|-----------|------------------|---------------|------------|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 | - | 1st octet |
| /12 | 255.240.0.0 | 1,048,576 | 1,048,574 | - | 16 in 2nd |
| /16 | 255.255.0.0 | 65,536 | 65,534 | 65,531 | 1 in 2nd |
| /17 | 255.255.128.0 | 32,768 | 32,766 | 32,763 | 128 in 3rd |
| /18 | 255.255.192.0 | 16,384 | 16,382 | 16,379 | 64 in 3rd |
| /19 | 255.255.224.0 | 8,192 | 8,190 | 8,187 | 32 in 3rd |
| /20 | 255.255.240.0 | 4,096 | 4,094 | 4,091 | 16 in 3rd |
| /21 | 255.255.248.0 | 2,048 | 2,046 | 2,043 | 8 in 3rd |
| /22 | 255.255.252.0 | 1,024 | 1,022 | 1,019 | 4 in 3rd |
| /23 | 255.255.254.0 | 512 | 510 | 507 | 2 in 3rd |
| /24 | 255.255.255.0 | 256 | 254 | 251 | 1 in 3rd |
| /25 | 255.255.255.128 | 128 | 126 | 123 | 128 in 4th |
| /26 | 255.255.255.192 | 64 | 62 | 59 | 64 in 4th |
| /27 | 255.255.255.224 | 32 | 30 | 27 | 32 in 4th |
| /28 | 255.255.255.240 | 16 | 14 | 11 | 16 in 4th |
| /29 | 255.255.255.248 | 8 | 6 | - | 8 in 4th |
| /30 | 255.255.255.252 | 4 | 2 | - | 4 in 4th |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point) | - | 2 in 4th |
| /32 | 255.255.255.255 | 1 | 1 (single host) | - | - |

AWS subnets can be between /16 and /28 and reserve 5 IPs each.

**CIDR formulas**
- Total addresses = 2^(32 - prefix). Usable = total - 2.
- Block size = 256 - (mask value in the interesting octet).
- Network address = largest multiple of block size that is <= the IP's octet.
- Broadcast = next network address - 1.
- One prefix bit smaller = double the size (`/23` = two `/24`s).
- Hosts needed N -> smallest n with 2^n - 2 >= N -> prefix = 32 - n.

**Quick worked example:** `192.168.1.77/26` -> block 64 -> network `.64`, broadcast `.127`, hosts `.65`-`.126` (62).

**Special ranges**

| Range | Meaning |
|-------|---------|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | Private (RFC 1918) |
| 100.64.0.0/10 | Carrier-grade NAT shared space |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local; cloud metadata at 169.254.169.254 |
| 0.0.0.0/0 | Default route / "anywhere" |
| 224.0.0.0/4 | Multicast |
| ::1 | IPv6 loopback |
| fe80::/10 | IPv6 link-local |
| fc00::/7 (fd00::/8) | IPv6 unique local (private) |
| 2000::/3 | IPv6 global unicast |

---

## Common ports

| Port | Protocol | Service |
|------|----------|---------|
| 20/21 | TCP | FTP data / control |
| 22 | TCP | SSH, SFTP, SCP |
| 23 | TCP | Telnet (insecure) |
| 25 / 465 / 587 | TCP | SMTP / SMTPS / submission |
| 53 | UDP + TCP | DNS |
| 67/68 | UDP | DHCP server / client |
| 80 | TCP | HTTP |
| 110 / 995 | TCP | POP3 / POP3S |
| 123 | UDP | NTP |
| 143 / 993 | TCP | IMAP / IMAPS |
| 161/162 | UDP | SNMP / traps |
| 389 / 636 | TCP | LDAP / LDAPS |
| 443 | TCP (+ UDP for HTTP/3) | HTTPS |
| 514 | UDP | Syslog |
| 853 | TCP | DNS over TLS |
| 1433 | TCP | Microsoft SQL Server |
| 1521 | TCP | Oracle DB |
| 2049 | TCP | NFS |
| 2379-2380 | TCP | etcd client / peer |
| 3000 | TCP | Grafana (default) |
| 3306 | TCP | MySQL / MariaDB |
| 3389 | TCP | RDP |
| 4789 | UDP | VXLAN |
| 5432 | TCP | PostgreSQL |
| 5672 | TCP | AMQP (RabbitMQ) |
| 6379 | TCP | Redis |
| 6443 | TCP | Kubernetes API server |
| 8080 | TCP | Alternative HTTP / app servers |
| 9090 | TCP | Prometheus |
| 9092 | TCP | Kafka |
| 9100 | TCP | Prometheus node exporter |
| 9200 | TCP | Elasticsearch / OpenSearch |
| 10250 | TCP | Kubelet API |
| 27017 | TCP | MongoDB |
| 30000-32767 | TCP/UDP | Kubernetes NodePort range |
| 51820 | UDP | WireGuard (default) |
| 500 / 4500 | UDP | IPsec IKE / NAT-T |

---

## TCP vs UDP

| TCP | UDP |
|-----|-----|
| Connection (3-way handshake) | Connectionless |
| Reliable, ordered, retransmits | Best effort, no order |
| Flow + congestion control | None built in |
| HTTP/1.1, HTTP/2, SSH, DBs | DNS, DHCP, NTP, VoIP, QUIC/HTTP/3, VXLAN |

**Handshake:** `SYN` -> `SYN-ACK` -> `ACK`. **Close:** `FIN`/`ACK` both ways, `TIME_WAIT` on the side that closes first. **RST** = abort / port closed.

---

## HTTP status codes

| Code | Meaning | Typical DevOps cause |
|------|---------|----------------------|
| 101 | Switching Protocols | WebSocket upgrade |
| 200 | OK | Success |
| 201 | Created | Resource created by POST |
| 204 | No Content | Success, empty body |
| 301 / 308 | Moved Permanently | HTTP -> HTTPS, domain change (308 keeps method) |
| 302 / 307 | Temporary redirect | Login redirect (307 keeps method) |
| 304 | Not Modified | Cache still valid (ETag / If-Modified-Since) |
| 400 | Bad Request | Malformed request, bad JSON, header too big |
| 401 | Unauthorized | No / invalid credentials (authentication) |
| 403 | Forbidden | Authenticated but not allowed; WAF block; wrong permissions |
| 404 | Not Found | Wrong path, wrong Ingress rule, wrong Host header |
| 405 | Method Not Allowed | POST to a GET-only endpoint |
| 408 | Request Timeout | Client too slow to send request |
| 413 | Content Too Large | Upload larger than proxy limit (`client_max_body_size`) |
| 429 | Too Many Requests | Rate limiting |
| 500 | Internal Server Error | Application bug / unhandled exception |
| 502 | Bad Gateway | Proxy could not get a valid response: backend down, refused, crashed, keep-alive race |
| 503 | Service Unavailable | No healthy backends, overloaded, maintenance |
| 504 | Gateway Timeout | Backend too slow; proxy timeout reached |

---

## DNS record types

| Type | Maps | Note |
|------|------|------|
| A | name -> IPv4 | |
| AAAA | name -> IPv6 | |
| CNAME | name -> name | Not at zone apex; no other records on same name |
| ALIAS / ANAME / alias | apex name -> name | Provider feature (for example cloud DNS alias to a load balancer) |
| MX | domain -> mail servers + priority | Lower number = higher priority |
| TXT | text | SPF, DKIM, DMARC, domain verification |
| NS | zone -> authoritative servers | Delegation |
| SOA | zone metadata | Serial, refresh, negative TTL |
| PTR | IP -> name | Reverse DNS (`in-addr.arpa`, `ip6.arpa`) |
| SRV | service -> host + port | `_service._proto.name` |
| CAA | allowed certificate authorities | |
| HTTPS / SVCB | service binding | Advertises ALPN (h2, h3) and endpoints |

**Resolution flow:** app -> `/etc/hosts` -> local cache -> recursive resolver -> root -> TLD -> authoritative -> answer cached for TTL.
**Status:** `NOERROR` ok, `NXDOMAIN` name does not exist, `SERVFAIL` resolver failed, `REFUSED` server refused.
**TTL tip:** lower TTL well before a migration (at least one old TTL period), change the record, raise TTL afterwards.

---

## TLS 1.3 in 5 lines

1. ClientHello: versions, ciphers, key share, SNI, ALPN.
2. ServerHello: chosen cipher + key share -> shared secret (ephemeral ECDHE = forward secrecy).
3. Server sends encrypted Certificate, CertificateVerify, Finished.
4. Client verifies chain + hostname (SAN) + dates, sends Finished.
5. 1-RTT (TLS 1.2 was 2-RTT); resumption can be 0-RTT (replay risk).

Common cert errors: expired, name not in SAN, missing intermediate, untrusted/private CA, clock wrong on client.

---

## L4 vs L7 load balancing

| L4 | L7 |
|----|----|
| IP + port | Host, path, headers, cookies |
| Fast, any TCP/UDP | HTTP features: routing, rewrites, WAF, retries |
| Often TLS passthrough | Usually TLS termination |
| NLB, K8s `type: LoadBalancer` | ALB, Ingress / Gateway API, NGINX, HAProxy, Envoy |

---

## Tool commands

```bash
# Interfaces, addresses, routes, ARP
ip -br addr                     ip -br link
ip route                        ip route get 8.8.8.8
ip neigh                        ip -6 route

# Reachability and path
ping -c 4 host                  ping -M do -s 1472 host     # MTU test (1472 + 28 = 1500)
traceroute -n host              traceroute -T -p 443 host   # TCP traceroute (root)
tracepath host                  mtr -rwzc 50 host

# DNS
dig name +short                 dig @8.8.8.8 name A +noall +answer
dig name MX / NS / TXT / AAAA   dig -x 1.2.3.4
dig +trace name                 nslookup name 1.1.1.1
getent hosts name               resolvectl status / resolvectl flush-caches

# Ports and connections
ss -tulpn                       ss -tan state established
ss -s                           netstat -tulpn
nc -vz host 443                 nc -vzu host 53
nc -l 9000                      lsof -i :8080

# HTTP / TLS
curl -v https://site            curl -sI https://site
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL
curl --resolve name:443:1.2.3.4 https://name/
curl -H 'Host: app.example.com' http://10.0.1.5/
openssl s_client -connect host:443 -servername host </dev/null
echo | openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -ext subjectAltName

# Packets and firewall
tcpdump -i any -nn port 443     tcpdump -i eth0 -nn host 10.0.0.5 -w cap.pcap
iptables -L -n -v --line-numbers    iptables -t nat -L -n -v
nft list ruleset                ufw status verbose

# Kubernetes
kubectl get svc,endpointslices
kubectl describe svc NAME
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash
kubectl exec POD -- cat /etc/resolv.conf
kubectl -n kube-system logs -l k8s-app=kube-dns
kubectl get networkpolicy -A
```

---

## Troubleshooting flow

```
1. What exactly fails? Who -> what, from where, since when, what changed?
2. Read the error message:
      "Could not resolve host"  -> DNS
      "No route to host"        -> routing / ICMP unreachable
      "Connection timed out"    -> dropped: firewall, SG, NACL, route, host down
      "Connection refused"      -> reachable, port closed / app on 127.0.0.1
      "SSL certificate problem" -> cert expired / name / chain / CA
      HTTP 502 / 503 / 504      -> backend down / no healthy backend / too slow
3. DNS        dig name (+ dig @authoritative name) ; getent hosts name
4. Route      ip route get IP ; traceroute / mtr
5. Port       nc -vz IP PORT
6. Listener   ss -tlnp on the server (0.0.0.0 vs 127.0.0.1)
7. Firewall   iptables / SG / NACL / NetworkPolicy ; flow logs
8. TLS        openssl s_client ; curl -v
9. App        curl -v ; proxy logs ; app logs ; health checks
10. Packets   tcpdump on both sides: does it leave? arrive? get a reply?
11. Fix -> verify -> document -> add monitoring
```

---

## Cloud and Kubernetes mapping

| Classic networking | AWS (similar in other clouds) | Kubernetes |
|--------------------|-------------------------------|------------|
| Private network | VPC (Azure VNet) | Cluster network (pod CIDR) |
| Subnet | Subnet (one AZ) | Node subnet, pod CIDR per node |
| Router / routing table | Route table, IGW, NAT GW, TGW | CNI routes, kube-proxy / eBPF |
| Host firewall | Security group (stateful) | NetworkPolicy |
| Network firewall | Network ACL (stateless) | - |
| DNS server | Route 53 / VPC resolver | CoreDNS |
| L4 load balancer | NLB | Service `type: LoadBalancer` / NodePort |
| L7 load balancer / reverse proxy | ALB | Ingress, Gateway API |
| Virtual IP | Elastic IP / LB DNS name | ClusterIP |
| VPN / private link | Site-to-site VPN, Direct Connect, PrivateLink | Service mesh mTLS (not a VPN, but encrypts pod traffic) |

---

## 10 things to remember before an interview

1. **Refused vs timeout:** refused = reachable but nothing listening (RST); timeout = packets dropped (firewall, SG, NACL, routing).
2. **Longest prefix match** decides routing; `0.0.0.0/0` is the default route via the default gateway.
3. **MAC is per hop, IP is end to end.** ARP maps IP to MAC only on the local network; for remote IPs you ARP for the gateway.
4. **CIDR math:** total = 2^(32 - prefix), usable = total - 2 (AWS: - 5); block size = 256 - mask octet.
5. **DNS:** UDP and TCP 53; recursive vs authoritative; TTL controls caching; `dig` ignores `/etc/hosts`, apps do not.
6. **TLS 1.3:** 1-RTT, forward secrecy always, SNI chooses the cert, SAN must match the name, send the intermediate chain.
7. **502 vs 503 vs 504:** bad/no response from backend vs no healthy backend vs backend too slow.
8. **Security groups are stateful; NACLs are stateless** (remember ephemeral ports 1024-65535 for return traffic).
9. **Bind to 0.0.0.0** in containers; `127.0.0.1` is reachable only from inside the same container or host.
10. **Kubernetes:** Service -> selector -> EndpointSlices -> pods; DNS name `svc.ns.svc.cluster.local`; check endpoints first; allow DNS when using default-deny NetworkPolicy.
