# 04 - Networking Interview Questions and Answers

Questions go from easy to hard. The last part contains troubleshooting scenarios, which are very common in DevOps interviews.

How to practise:
- Read the question, cover the answer, and answer aloud in your own words.
- Then read the **Answer (say this)** part aloud. It is written in first person so you can say it naturally.
- Learn the **Key points** - interviewers listen for these.
- Prepare for the **Follow-up**.

Back to the module index: [README.md](README.md) | Revision: [03-Cheat-Sheet.md](03-Cheat-Sheet.md)

---

## Part 1 - Fundamentals (easy)

### Q1. What is the OSI model and why is it useful?

**Answer (say this):** The OSI model is a reference model that splits network communication into seven layers: physical, data link, network, transport, session, presentation and application. Each layer has one job and serves the layer above it. For example, layer 3 handles IP addressing and routing, layer 4 handles TCP and UDP ports, and layer 7 is the application protocol like HTTP or DNS. I find it most useful for troubleshooting and communication. When something fails, I can ask "is this a layer 3 problem, like a missing route, or a layer 7 problem, like an HTTP 500?" It also gives teams a shared language, for example when we say "L4 load balancer" or "L7 routing".

**Key points:**
- 7 layers: Physical, Data Link, Network, Transport, Session, Presentation, Application.
- It is a conceptual model; real stacks follow TCP/IP.
- Useful for structured troubleshooting and for terms like L4/L7.

**Follow-up:** At which layer do switches and routers work? Switches work at layer 2 using MAC addresses, and routers work at layer 3 using IP addresses.

---

### Q2. What is the difference between the OSI model and the TCP/IP model?

**Answer (say this):** The OSI model has seven layers and is mainly a teaching and reference model. The TCP/IP model has four layers and describes how the internet is actually built. TCP/IP merges OSI's application, presentation and session layers into one application layer, keeps transport as transport, calls the network layer the internet layer, and merges data link and physical into a link layer. In daily work I use OSI numbers to talk about problems, like "a layer 4 issue", and the TCP/IP model to understand the real protocols: HTTP over TCP over IP over Ethernet.

**Key points:**
- OSI: 7 layers, conceptual. TCP/IP: 4 layers, practical.
- Application (OSI 5-7), Transport (4), Internet (3), Link (1-2).
- Both describe encapsulation: data -> segment -> packet -> frame.

**Follow-up:** Where does TLS fit? It sits between TCP and the application; in OSI terms it is usually placed at layer 6 (presentation), and in TCP/IP it is part of the application layer.

---

### Q3. What is an IP address, and what is the difference between IPv4 and IPv6?

**Answer (say this):** An IP address is a logical address that identifies a network interface so packets can be routed to it. IPv4 addresses are 32 bits, written as four decimal numbers like 192.168.1.10, which gives about 4.3 billion addresses. That is not enough today, so we rely on NAT and private ranges. IPv6 addresses are 128 bits, written in hexadecimal like 2001:db8::1, which gives a practically unlimited number of addresses. IPv6 also uses neighbor discovery instead of ARP and supports auto-configuration. In real environments I often see dual stack, where both run together, so I check both A and AAAA records and both IPv4 and IPv6 firewall rules.

**Key points:**
- IPv4 = 32 bits, dotted decimal; IPv6 = 128 bits, hex with colons.
- IPv4 exhaustion led to NAT and private ranges.
- IPv6: `::` shortening, `/64` subnets, NDP instead of ARP, dual stack is common.

**Follow-up:** How do you shorten an IPv6 address? Remove leading zeros in each group and replace one run of zero groups with `::`, so `2001:0db8:0000:0000:0000:0000:0000:0001` becomes `2001:db8::1`.

---

### Q4. What is the difference between public and private IP addresses?

**Answer (say this):** A public IP address is globally unique and routable on the internet. A private IP address is only used inside a private network and is not routed on the internet. The private IPv4 ranges from RFC 1918 are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Many companies reuse the same private ranges, which is fine because they never appear on the internet directly. When a private host needs internet access, a NAT device translates its private address to a public one. In cloud work, I put most servers in private subnets with private IPs, and only expose load balancers publicly. I also make sure private ranges do not overlap between VPCs and on-premises networks.

**Key points:**
- Private: 10/8, 172.16/12, 192.168/16. Not routed on the internet.
- Internet access from private IPs needs NAT.
- Avoid overlapping private ranges if networks will be connected.

**Follow-up:** Is 172.32.1.1 private? No. The private 172 range is 172.16.0.0 to 172.31.255.255, so 172.32.1.1 is a public address.

---

### Q5. What is a MAC address and how is it different from an IP address?

**Answer (say this):** A MAC address is a 48-bit hardware address of a network interface, written like 52:54:00:ab:cd:ef. It works at layer 2 and is only used to deliver frames inside one local network. An IP address works at layer 3 and identifies the destination end to end, across many networks. The simple way I remember it: the IP address is the final destination, and the MAC address is the next hop. When a packet crosses a router, the source and destination MAC addresses change at every hop, but the IP addresses stay the same, unless NAT changes them.

**Key points:**
- MAC: 48 bits, layer 2, local network only.
- IP: layer 3, end-to-end, routable.
- MACs change at every hop; IPs do not (except with NAT).

**Follow-up:** How does a host learn a MAC address? It uses ARP for IPv4 (or NDP for IPv6) and stores the result in its neighbour cache, which you can see with `ip neigh`.

---

### Q6. What is the difference between a switch and a router?

**Answer (say this):** A switch connects devices within the same local network, or VLAN, and forwards frames based on MAC addresses. It learns which MAC address is on which port. A router connects different networks and forwards packets based on IP addresses using a routing table. A switch keeps traffic inside one broadcast domain, while a router separates broadcast domains. In a typical setup, servers connect to a switch, and the switch connects to a router, which is the default gateway to other networks. In DevOps, I see the same idea in software: Docker's docker0 bridge acts like a switch, and a Linux host with IP forwarding enabled acts like a router.

**Key points:**
- Switch: layer 2, MAC table, same network/VLAN.
- Router: layer 3, routing table, between networks.
- Routers stop broadcasts; Linux bridges and IP forwarding are software versions.

**Follow-up:** What is a layer 3 switch? It is a switch that can also route between VLANs in hardware, combining both roles in one device.

---

### Q7. What is a subnet and a subnet mask?

**Answer (say this):** A subnet is a smaller network created by dividing a bigger IP range. The subnet mask tells which part of an IP address is the network part and which part is the host part. For example, with 192.168.10.25 and mask 255.255.255.0, the first 24 bits are the network, so the network is 192.168.10.0, and hosts can use 1 to 254. The first address is the network address and the last is the broadcast address. Hosts use the mask to decide whether a destination is local, so they send directly, or remote, so they send to the default gateway. Subnets help with organisation, security boundaries, and limiting broadcast traffic.

**Key points:**
- Mask splits network bits and host bits; `255.255.255.0` = `/24`.
- Network address = IP AND mask; broadcast = all host bits set to 1.
- Local destination -> direct (ARP); remote -> default gateway.

**Follow-up:** Why split a VPC into subnets? To separate public and private resources, to place resources in different availability zones, and to apply different route tables and network ACLs.

---

### Q8. What is CIDR notation? How many hosts are in a /24 and a /26?

**Answer (say this):** CIDR notation writes a network as an address followed by a slash and the number of network bits, like 10.0.0.0/16. The remaining bits are host bits. The number of addresses is two to the power of the host bits. A /24 has 8 host bits, so 256 addresses and 254 usable hosts after removing the network and broadcast addresses. A /26 has 6 host bits, so 64 addresses and 62 usable hosts. In AWS, five addresses are reserved per subnet, so a /24 gives 251 usable and a /26 gives 59. A smaller prefix number means a bigger network: a /16 is much bigger than a /24.

**Key points:**
- Total = 2^(32 - prefix); usable = total - 2 (AWS: total - 5).
- /24 = 256 / 254; /26 = 64 / 62.
- Block size = 256 - mask octet (for /26: 256 - 192 = 64).

**Follow-up:** Which subnet contains 192.168.1.77/26? The block size is 64, so subnets start at 0, 64, 128, 192; 77 is in 192.168.1.64/26, with broadcast 192.168.1.127.

---

### Q9. What is a default gateway?

**Answer (say this):** The default gateway is the router a host sends traffic to when the destination is not in its own subnet. In the routing table it appears as the default route, 0.0.0.0/0, pointing to the gateway's IP. For example, a server at 10.0.1.20/24 that wants to reach 8.8.8.8 sees that 8.8.8.8 is not in 10.0.1.0/24, so it sends the packet to its gateway, maybe 10.0.1.1. It uses ARP to find the gateway's MAC, and the gateway forwards the packet onward. I check it with `ip route`. If the default route is missing, the host can talk only to its local subnet.

**Key points:**
- Default route `0.0.0.0/0` -> gateway IP.
- Used for any destination not matched by a more specific route.
- Check with `ip route` and `ip route get <ip>`.

**Follow-up:** What happens if two routes match a destination? The router uses longest prefix match, so the most specific route, for example a /24 over a /16 or the default route, wins.

---

### Q10. What is ARP and how does it work?

**Answer (say this):** ARP, the Address Resolution Protocol, maps an IPv4 address to a MAC address on the local network. When my host wants to send a packet to an IP in the same subnet, or to its gateway, it needs the MAC address. So it broadcasts an ARP request: "who has 10.0.1.1?" The owner replies with its MAC address, and my host caches the answer in its ARP table for a short time. ARP only works inside one broadcast domain, so for remote destinations the host asks for the gateway's MAC, not the remote server's MAC. IPv6 does the same job with neighbor discovery. I can see the cache with `ip neigh`.

**Key points:**
- IP -> MAC on the local network; request is broadcast, reply is unicast.
- Results cached in the neighbour table.
- For remote IPs, ARP resolves the gateway's MAC.

**Follow-up:** What is gratuitous ARP? A host announces its own IP-to-MAC mapping without being asked; tools like keepalived use it to move a virtual IP to a new server during failover.

---

### Q11. What is NAT, and what types do you know?

**Answer (say this):** NAT, network address translation, rewrites IP addresses, and often ports, as packets pass through a device. Source NAT changes the source address of outgoing traffic, usually from a private IP to a public IP, so private hosts can reach the internet. When many hosts share one public IP using different ports, it is called PAT or masquerading; home routers and cloud NAT gateways do this. Destination NAT changes the destination of incoming traffic, which is port forwarding, for example public port 8080 to an internal server on port 80. The NAT device keeps a connection tracking table to translate replies back. Docker port publishing and Kubernetes NodePort Services use DNAT with iptables.

**Key points:**
- SNAT / masquerade / PAT: outbound, many-to-one.
- DNAT / port forwarding: inbound.
- Connection tracking translates replies; NAT hides the real client IP (hence `X-Forwarded-For`).

**Follow-up:** What problem can NAT gateways cause at scale? Source port exhaustion: one public IP has only about 64,000 ports per destination IP and port, so very many connections to the same destination can fail.

---

### Q12. What is the difference between TCP and UDP?

**Answer (say this):** Both are layer 4 protocols that use ports. TCP is connection-oriented: it opens a connection with a three-way handshake, numbers every byte, acknowledges data, retransmits lost packets, delivers data in order, and controls the sending rate with flow and congestion control. That makes it reliable but adds overhead and latency. UDP is connectionless: it just sends independent datagrams with a small header, with no delivery guarantee or ordering. TCP is used for HTTP/1.1 and HTTP/2, SSH and databases. UDP is used for DNS, DHCP, NTP, streaming and VoIP. Interestingly, HTTP/3 uses QUIC, which runs on UDP but adds its own reliability and encryption.

**Key points:**
- TCP: handshake, reliable, ordered, flow and congestion control.
- UDP: connectionless, low overhead, no guarantees.
- Firewall rules are per protocol: TCP 53 is not UDP 53.

**Follow-up:** Does DNS use TCP? Yes. Most queries use UDP 53, but DNS uses TCP 53 for large responses, zone transfers, and when a UDP response is truncated.

---

### Q13. Explain the TCP three-way handshake.

**Answer (say this):** Before TCP sends data, the client and server open a connection in three steps. First, the client sends a SYN packet with its initial sequence number. Second, the server replies with SYN-ACK: it sends its own sequence number and acknowledges the client's number plus one. Third, the client sends an ACK acknowledging the server's number plus one. Now the connection is established and data can flow. Closing uses FIN and ACK from each side, and the side that closes first stays in TIME_WAIT for a short time. If the server replies to a SYN with RST, the port is closed, which the client sees as "connection refused". If there is no reply at all, a firewall is probably dropping it.

**Key points:**
- SYN -> SYN-ACK -> ACK; sequence numbers are synchronised.
- Close: FIN/ACK each way; TIME_WAIT on the active closer.
- RST = refused; no answer = timeout (dropped).

**Follow-up:** What is a SYN flood? An attacker sends many SYNs without completing the handshake to fill the server's backlog; SYN cookies and rate limiting or DDoS protection help.

---

### Q14. What is a port, and which common ports should a DevOps engineer know?

**Answer (say this):** A port is a 16-bit number that identifies a specific application or service on a host, so one IP address can run many services. A connection is identified by protocol, source IP, source port, destination IP and destination port. Ports below 1024 are well-known ports and need special privileges to bind on Linux. Clients use random high ephemeral ports. Ports I use often are 22 for SSH, 53 for DNS, 80 and 443 for HTTP and HTTPS, 3306 for MySQL, 5432 for PostgreSQL, 6379 for Redis, 6443 for the Kubernetes API, 2379 and 2380 for etcd, 9090 for Prometheus, and 30000 to 32767 for Kubernetes NodePorts.

**Key points:**
- 0-65535; well-known < 1024; ephemeral range (Linux default 32768-60999).
- The 5-tuple identifies a connection.
- Check listeners with `ss -tulpn`.

**Follow-up:** How do you see which process uses port 8080? I run `sudo ss -tlnp | grep :8080` or `sudo lsof -i :8080`.

---

### Q15. What is DNS and how does name resolution work?

**Answer (say this):** DNS translates human-friendly names into IP addresses. When an application looks up a name, the operating system first checks /etc/hosts and any local cache. Then it asks a recursive resolver, for example the VPC resolver or a public one. If the resolver does not have the answer cached, it asks a root server, which refers it to the TLD servers, like .com. The TLD server refers it to the domain's authoritative name servers, which return the actual record. The resolver caches the answer for the record's TTL and returns it to the client. Client-to-resolver is a recursive query; resolver-to-servers are iterative queries. I debug it with `dig` and `dig +trace`.

**Key points:**
- hosts file -> local cache -> recursive resolver -> root -> TLD -> authoritative.
- Answers cached for TTL; negative answers are cached too.
- UDP/TCP 53; `dig`, `dig +trace`, `getent hosts`.

**Follow-up:** What is the difference between a recursive resolver and an authoritative server? The authoritative server holds the real records for a zone, while a recursive resolver finds answers on behalf of clients and caches them.

---

## Part 2 - Core protocols (medium)

### Q16. What DNS record types do you know? What is the difference between an A record and a CNAME?

**Answer (say this):** The most common record types are A, which maps a name to an IPv4 address; AAAA, which maps a name to an IPv6 address; CNAME, which is an alias from one name to another name; MX for mail servers; TXT for text such as SPF, DKIM and domain verification; NS for the authoritative name servers; SOA for zone metadata; PTR for reverse lookups; SRV for service host and port; and CAA to control which certificate authorities can issue certificates. An A record points directly to an IP, while a CNAME points to another name that must then be resolved. A CNAME cannot be used at the zone apex, so for a root domain pointing to a load balancer, I use the DNS provider's alias record.

**Key points:**
- A/AAAA -> IP; CNAME -> name; MX, TXT, NS, SOA, PTR, SRV, CAA.
- CNAME cannot be at the apex or coexist with other records on the same name.
- Cloud "alias" records solve the apex problem.

**Follow-up:** Why point to a load balancer with CNAME or alias instead of an A record? Because cloud load balancer IPs can change; the DNS name is stable.

---

### Q17. What is TTL in DNS, and how do you use it during a migration?

**Answer (say this):** TTL, time to live, is the number of seconds a resolver may cache a DNS answer. A high TTL, like one day, reduces query load and makes lookups faster, but changes take a long time to reach everyone. A low TTL, like 60 seconds, makes changes visible quickly. Before a planned migration, I lower the TTL at least one full old-TTL period in advance, so all caches pick up the short TTL. Then I change the record, and clients move within about a minute. After the migration is stable, I raise the TTL again. I also remember that some applications and runtimes cache DNS themselves and may ignore TTL, so I check that too.

**Key points:**
- TTL = cache lifetime in seconds.
- Lower TTL in advance, change, then raise it again.
- Watch for application-level caching and negative caching.

**Follow-up:** How can you see if an answer is cached? Query the same resolver twice with `dig`; if the TTL in the answer decreases, it came from cache.

---

### Q18. What are the main HTTP methods? What is the difference between PUT and POST?

**Answer (say this):** The main HTTP methods are GET to read, POST to create or trigger an action, PUT to replace a resource, PATCH to partially update it, DELETE to remove it, HEAD to get only headers, and OPTIONS to ask what is allowed, which browsers use for CORS preflight. The key difference between PUT and POST is idempotency. PUT is idempotent: sending the same PUT ten times leaves the resource in the same state as sending it once. POST is not idempotent: sending it ten times might create ten orders. This matters for operations because proxies, service meshes and clients can safely retry idempotent requests, but retrying POST can create duplicates unless the API uses idempotency keys.

**Key points:**
- GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS.
- Safe = no state change (GET, HEAD, OPTIONS); idempotent = same result if repeated (GET, PUT, DELETE).
- Retries are safe for idempotent methods.

**Follow-up:** Is PATCH idempotent? Not necessarily; it depends on the patch. "Set name to X" is idempotent, but "increment counter" is not.

---

### Q19. Explain HTTP status code classes. What is the difference between 401 and 403, and between 502, 503 and 504?

**Answer (say this):** Status codes have five classes: 1xx informational, 2xx success, 3xx redirection, 4xx client errors and 5xx server errors. 401 means the request is not authenticated, so the client has no valid credentials or token. 403 means the client is authenticated, or authentication does not matter, but it is not allowed to access the resource. For gateway errors: 502 Bad Gateway means the proxy or load balancer got an invalid response or connection error from the backend, for example the backend crashed or refused the connection. 503 means no healthy backend is available or the service is overloaded. 504 means the backend did not answer in time, so the proxy timed out.

**Key points:**
- 401 = who are you? 403 = I know you, but no.
- 502 = backend failed/refused; 503 = unavailable/no healthy targets; 504 = backend too slow.
- 5xx rate is a core monitoring signal.

**Follow-up:** When would you use 301 vs 302? 301 (or 308) for permanent moves like HTTP to HTTPS, because clients and search engines cache it; 302 (or 307) for temporary redirects such as login flows.

---

### Q20. What is the difference between HTTP and HTTPS?

**Answer (say this):** HTTPS is HTTP running inside a TLS-encrypted connection. Plain HTTP sends everything in clear text, so anyone on the path can read or change requests, including passwords and cookies. HTTPS adds three protections: encryption, so data cannot be read; integrity, so changes are detected; and authentication, because the server proves its identity with a certificate signed by a trusted certificate authority. HTTP usually uses port 80 and HTTPS uses port 443. Today, HTTPS should be used everywhere, including internal services. Browsers mark HTTP sites as not secure, HTTP/2 in browsers requires it, and I usually add a redirect from HTTP to HTTPS plus an HSTS header.

**Key points:**
- HTTPS = HTTP over TLS: confidentiality, integrity, authentication.
- Ports 80 vs 443 (UDP 443 for HTTP/3).
- Redirect HTTP to HTTPS and use HSTS.

**Follow-up:** What does HSTS do? The `Strict-Transport-Security` header tells browsers to use only HTTPS for that domain for a period, which prevents downgrade attacks.

---

### Q21. Walk me through the TLS 1.3 handshake.

**Answer (say this):** In TLS 1.3, the client starts with a ClientHello. It contains the supported versions and cipher suites, a random value, the server name in the SNI extension, the application protocols in ALPN like h2, and a key share for an ephemeral Diffie-Hellman exchange. The server replies with a ServerHello that chooses the cipher suite and includes its own key share. Now both sides compute the same secret, and everything after this is encrypted. The server then sends its certificate chain, a CertificateVerify signature proving it owns the private key, and a Finished message. The client validates the certificate and sends Finished. This takes one round trip, compared with two in TLS 1.2.

**Key points:**
- ClientHello (key share, SNI, ALPN) -> ServerHello (key share) -> encrypted cert, CertificateVerify, Finished -> client Finished.
- 1-RTT; resumption can use 0-RTT (replay risk).
- Always ephemeral key exchange = forward secrecy; old weak ciphers removed.

**Follow-up:** What is forward secrecy? Session keys come from ephemeral keys, so even if the server's private key is stolen later, past recorded traffic cannot be decrypted.

---

### Q22. What is a TLS certificate and what is the chain of trust?

**Answer (say this):** A certificate is a signed document that binds a public key to identities, mainly DNS names listed in the Subject Alternative Name field. It also has a validity period and the issuer's signature. The chain of trust works like this: the server's leaf certificate is signed by an intermediate certificate authority, and the intermediate is signed by a root certificate authority. Root certificates are pre-installed in operating system and browser trust stores. The server must send its leaf and the intermediate certificates. The client checks the signatures up to a trusted root, checks that the hostname matches a SAN entry, and checks the dates. I automate issuance and renewal with ACME tools like cert-manager, because certificate lifetimes keep getting shorter.

**Key points:**
- Leaf -> intermediate -> root (in trust store).
- Hostname must match SAN; dates must be valid; server must send intermediates.
- Automate renewal and monitor expiry.

**Follow-up:** Why does a site work in the browser but fail with curl? Often the server does not send the intermediate certificate; browsers may have it cached or fetch it, but curl and many libraries do not.

---

### Q23. What is HTTP keep-alive and why does it matter?

**Answer (say this):** Keep-alive means reusing one TCP connection, and its TLS session, for many HTTP requests instead of opening a new connection each time. In HTTP/1.1 it is the default. It saves the TCP handshake and the TLS handshake for every request, which reduces latency and CPU, and it avoids building up many sockets in TIME_WAIT. In production, I care about idle timeouts. A load balancer keeps idle connections to backends for some time. If the backend closes idle connections earlier than the load balancer, the load balancer can send a request on a connection that is just being closed, and the user gets a 502. So the backend's keep-alive timeout should be longer than the load balancer's idle timeout.

**Key points:**
- Reuses TCP + TLS connections; HTTP/1.1 default.
- Lower latency, less CPU, fewer TIME_WAIT sockets.
- Backend idle timeout > LB idle timeout to avoid random 502s.

**Follow-up:** Is HTTP keep-alive the same as TCP keepalive? No; TCP keepalive is a kernel feature that sends probes on idle connections to detect dead peers, while HTTP keep-alive is about reusing connections for more requests.

---

### Q24. What are the differences between HTTP/1.1, HTTP/2 and HTTP/3?

**Answer (say this):** All three have the same semantics: methods, status codes and headers. The difference is the transport. HTTP/1.1 is text-based and handles one request at a time per connection, so browsers open several connections. HTTP/2 is binary and multiplexes many streams over one TCP connection, with header compression. But because it uses TCP, one lost packet still blocks all streams, which is TCP head-of-line blocking. HTTP/3 runs over QUIC, which uses UDP. QUIC has independent streams, built-in TLS 1.3, faster connection setup, and connection migration when a phone changes network. Operationally, HTTP/3 needs UDP 443 open, and gRPC needs HTTP/2 end to end.

**Key points:**
- 1.1: text, one request at a time per connection.
- 2: binary, multiplexing, HPACK, still TCP head-of-line blocking.
- 3: QUIC over UDP, TLS 1.3 built in, no transport HOL blocking; open UDP 443.

**Follow-up:** How does a client discover HTTP/3? Through the `Alt-Svc` response header or a DNS HTTPS record, then it tries QUIC on UDP 443 and falls back to TCP if it fails.

---

### Q25. What is the difference between a layer 4 and a layer 7 load balancer?

**Answer (say this):** A layer 4 load balancer works with IP addresses, ports and protocol. It forwards TCP or UDP connections without reading the content, so it is very fast and works for any protocol, like databases or MQTT. It often passes TLS through to the backend. A layer 7 load balancer understands HTTP. It terminates TLS, reads the host, path, headers and cookies, and can route by them, for example /api to one service and /static to another. It can also do redirects, header changes, retries, rate limiting and WAF rules. In AWS, NLB is layer 4 and ALB is layer 7. In Kubernetes, a LoadBalancer Service is usually layer 4, while Ingress or Gateway API is layer 7.

**Key points:**
- L4: IP/port, fast, any TCP/UDP, TLS passthrough possible.
- L7: HTTP-aware routing and features, TLS termination.
- Choose by protocol, features, performance, and need to see client IP.

**Follow-up:** How does the backend get the client IP behind an L7 load balancer? From the `X-Forwarded-For` header; for L4, from the source IP directly if the load balancer preserves it, or from the PROXY protocol.

---

### Q26. What is a reverse proxy, and how is it different from a forward proxy?

**Answer (say this):** A reverse proxy sits in front of servers. Clients connect to the proxy, and the proxy forwards requests to backend servers. It is used for TLS termination, load balancing, routing by host or path, caching, compression and hiding the backends. NGINX, HAProxy, Envoy and Traefik are common examples, and Kubernetes ingress controllers are reverse proxies. A forward proxy sits in front of clients. Clients send their outbound requests through it, and it reaches the internet for them. Companies use forward proxies to control and log outbound traffic. So the reverse proxy represents the servers, and the forward proxy represents the clients. In CI systems, I often configure HTTP_PROXY and NO_PROXY for forward proxies.

**Key points:**
- Reverse proxy: in front of servers (NGINX, HAProxy, Envoy, ingress).
- Forward proxy: in front of clients (Squid, egress proxies).
- Reverse proxies must set `Host` and `X-Forwarded-*` headers.

**Follow-up:** What happens if NO_PROXY is wrong in Kubernetes? Internal traffic, like calls to `.svc.cluster.local` names or the API server, is sent to the corporate proxy and fails, so internal names and CIDRs must be in NO_PROXY.

---

### Q27. What is a CDN and how does it work?

**Answer (say this):** A CDN is a global network of edge servers that cache content close to users. DNS or anycast routing sends a user to a nearby edge location. If the edge has a fresh copy, it is a cache hit and the response is very fast. If not, it is a cache miss, so the edge fetches from the origin, stores the object, and returns it. Cache behaviour is controlled by headers like Cache-Control and by CDN rules. Besides speed, CDNs reduce origin load and provide TLS at the edge, DDoS protection, a web application firewall, and HTTP/3. In deployments I use versioned file names for static assets, so I rarely need to purge the cache.

**Key points:**
- Edge locations, cache hit vs miss, origin.
- `Cache-Control`, cache key, TTL, purge or versioned assets.
- Extra: DDoS protection, WAF, edge TLS.

**Follow-up:** What is a risk of CDN caching? Caching personal or logged-in content and serving it to other users; such responses need `Cache-Control: private` or `no-store`.

---

### Q28. What is the difference between a stateful and a stateless firewall? Compare security groups and network ACLs.

**Answer (say this):** A stateful firewall tracks connections. If a connection is allowed in one direction, the reply traffic is allowed automatically. A stateless firewall checks each packet independently, so I must write rules for both directions, including replies on ephemeral ports. In AWS, security groups are stateful, are attached to network interfaces, have only allow rules, and can reference other security groups as the source. Network ACLs are stateless, apply to a whole subnet, support allow and deny rules, and are evaluated in rule number order. A common mistake is a NACL that allows inbound 443 but forgets outbound ephemeral ports 1024 to 65535, so responses are dropped.

**Key points:**
- Stateful = replies allowed automatically (SG, iptables conntrack).
- Stateless = both directions explicit (NACL).
- SG: instance level, allow only, SG references. NACL: subnet level, allow + deny, ordered.

**Follow-up:** How would you block one malicious IP in AWS? Security groups cannot deny, so I would add a deny rule in the network ACL, or use a WAF rule if the traffic comes through an ALB or CDN.

---

### Q29. Explain iptables tables and chains.

**Answer (say this):** iptables configures the Linux kernel's netfilter framework. Rules are grouped into tables by purpose: filter for allowing and blocking, nat for address translation, mangle for changing packet fields, and raw for connection tracking exceptions. Each table has chains that are hook points in the packet path. PREROUTING sees packets as they arrive, and that is where DNAT happens. INPUT handles packets for the local host. FORWARD handles packets being routed through the host, like container traffic. OUTPUT handles locally generated packets. POSTROUTING is just before packets leave, where SNAT and masquerade happen. Rules are checked top to bottom, the first match wins, and if nothing matches, the chain policy applies.

**Key points:**
- Tables: filter, nat, mangle, raw.
- Chains: PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING.
- Order matters (`-I` vs `-A`); allow ESTABLISHED,RELATED; rules are not persistent by default.

**Follow-up:** How do Docker and Kubernetes use iptables? Docker adds DNAT rules for published ports and masquerade for outbound traffic; kube-proxy in iptables mode adds KUBE-SERVICES and related chains to DNAT Service IPs to pod IPs.

---

### Q30. What is a VPN? Compare site-to-site and remote access VPNs.

**Answer (say this):** A VPN creates an encrypted tunnel over an untrusted network, like the internet, so that private networks can communicate as if they were directly connected. A site-to-site VPN connects two networks, such as an on-premises data centre and a cloud VPC, usually with IPsec, and routes for the remote CIDRs point into the tunnel. A remote access VPN connects individual users' devices to a private network, using tools like WireGuard, OpenVPN or IPsec clients. Important design points are non-overlapping CIDRs on both sides, split versus full tunnelling, redundant tunnels, and MTU, because tunnel headers reduce the packet size that fits, which can cause large transfers to hang.

**Key points:**
- Encrypted tunnel; site-to-site (IPsec) vs remote access (WireGuard, OpenVPN).
- Non-overlapping CIDRs, routing, redundancy.
- MTU/MSS issues with tunnels.

**Follow-up:** Why is WireGuard popular? It is simple, fast, built into the Linux kernel, uses modern cryptography, and has a small configuration based on key pairs and allowed IPs.

---

## Part 3 - Advanced and design (medium to hard)

### Q31. What happens when you type https://www.example.com into a browser and press Enter?

**Answer (say this):** First, the browser parses the URL and checks HSTS, so it knows to use HTTPS on port 443. Then it resolves the name: browser cache, OS cache and hosts file, then the recursive resolver, which may walk root, TLD and authoritative servers. It may follow a CNAME to a CDN or load balancer. With the IP, the OS checks its routing table, sends the packet to the default gateway using ARP for the gateway's MAC, and NAT translates the source address. Next comes the TCP handshake, then the TLS 1.3 handshake with SNI, ALPN and certificate validation. The browser sends the HTTP GET with headers and cookies. The request may pass a CDN, load balancer and reverse proxy to the application. The response comes back, the browser renders HTML and loads more resources over the same connection.

**Key points:**
- URL parse/HSTS -> DNS -> routing/ARP/NAT -> TCP -> TLS -> HTTP -> CDN/LB/proxy/app -> response -> render.
- HTTP/3 replaces TCP + TLS with QUIC over UDP.
- `curl -w` timings measure each phase.

**Follow-up:** How do you find which step is slow? I run `curl -w` with `time_namelookup`, `time_connect`, `time_appconnect` and `time_starttransfer` to see DNS, TCP, TLS and server time separately.

---

### Q32. How would you design a VPC with public and private subnets?

**Answer (say this):** I start with a private CIDR that does not overlap with other VPCs, on-premises networks or VPN ranges, for example 10.20.0.0/16, and I leave room to grow. I create subnets in at least two or three availability zones. Public subnets have a route table with 0.0.0.0/0 to an internet gateway, and they hold only load balancers, NAT gateways and maybe bastion hosts. Private subnets have 0.0.0.0/0 to a NAT gateway, ideally one per zone for resilience, and hold application servers and Kubernetes nodes. Databases go in isolated subnets without internet routes. I size private subnets large, like /20, if Kubernetes pods get VPC IPs. I add security groups that reference each other, VPC endpoints for cloud services, and flow logs.

**Key points:**
- Non-overlapping CIDR, multi-AZ, room to grow.
- Public: route to IGW. Private: route to NAT GW. DB: no internet route.
- SG chaining, VPC endpoints, flow logs, infrastructure as code.

**Follow-up:** What makes a subnet "public"? Its route table has a default route to an internet gateway; instances also need a public or elastic IP to be reachable from the internet.

---

### Q33. How does a Kubernetes Service work?

**Answer (say this):** Pods are temporary and their IPs change, so a Service gives a stable virtual IP and DNS name in front of a set of pods. The Service uses a label selector, and the control plane keeps EndpointSlices with the IPs of ready pods that match. On every node, kube-proxy, in iptables, IPVS or nftables mode, or an eBPF data plane like Cilium, programs rules so that traffic to the ClusterIP and port is load balanced and DNAT-ed to one of the pod IPs and the targetPort. ClusterIP is internal only. NodePort also opens a port on every node. LoadBalancer adds a cloud load balancer in front of the nodes. A headless Service has no virtual IP and returns pod IPs in DNS.

**Key points:**
- Selector -> EndpointSlices (ready pods only) -> kube-proxy/eBPF rules -> pod IP:targetPort.
- Types: ClusterIP, NodePort, LoadBalancer, ExternalName, headless.
- Readiness probes control which pods receive traffic.

**Follow-up:** What does `externalTrafficPolicy: Local` do? It sends external traffic only to pods on the receiving node, which preserves the client source IP and avoids an extra hop, but nodes without local pods fail health checks and get no traffic.

---

### Q34. How does DNS work inside Kubernetes?

**Answer (say this):** Kubernetes runs CoreDNS as the cluster DNS, exposed by a Service usually named kube-dns. The kubelet writes each pod's /etc/resolv.conf with the cluster DNS IP, search domains like namespace.svc.cluster.local, svc.cluster.local and cluster.local, and options ndots:5. A Service named api in namespace shop is api.shop.svc.cluster.local and resolves to its ClusterIP. Inside the same namespace, just "api" works because of the search list. A headless Service returns the pod IPs, and StatefulSet pods get stable names. CoreDNS forwards external names to upstream resolvers. Because of ndots:5, an external name may be tried with every search domain first, which creates extra queries; a trailing dot or lower ndots reduces that.

**Key points:**
- CoreDNS; `svc.namespace.svc.cluster.local`.
- Search domains + `ndots:5` in pod `resolv.conf`.
- Headless Services return pod IPs; external names are forwarded upstream.

**Follow-up:** How would you reduce DNS load in a large cluster? Use NodeLocal DNSCache, tune `ndots` or use fully qualified names with a trailing dot, and scale CoreDNS.

---

### Q35. You get the range 10.0.0.0/16. Create four equal subnets, then tell me the smallest subnet for 1000 hosts.

**Answer (say this):** Four equal subnets need two extra bits, because two to the power of two is four, so each subnet is a /18. A /18 has 14 host bits, so 16,384 addresses, and the block size in the third octet is 64. The four subnets are 10.0.0.0/18, 10.0.64.0/18, 10.0.128.0/18 and 10.0.192.0/18. For 1000 hosts, I need the smallest n where two to the power of n minus two is at least 1000. Two to the ninth is 512, which is too small. Two to the tenth is 1024, which gives 1022 usable hosts, so I need 10 host bits, which is a /22. In AWS it would have 1019 usable addresses, which is still enough.

**Key points:**
- 4 subnets -> +2 bits -> /18; block size 64 in the third octet.
- 1000 hosts -> 2^10 = 1024 -> /22 (1022 usable; 1019 in AWS).
- Show the method: bits, block size, ranges.

**Follow-up:** What is the range of the third /18? It is 10.0.128.0 to 10.0.191.255, with broadcast 10.0.191.255.

---

### Q36. How do pods communicate across nodes, and how do you restrict that traffic?

**Answer (say this):** The Kubernetes network model says every pod gets its own IP and can reach every other pod without NAT. A CNI plugin implements this. Some CNIs, like Flannel with VXLAN, build an overlay that encapsulates pod packets inside node-to-node packets. Others, like Calico in BGP mode, route pod CIDRs directly. Cloud CNIs, like the AWS VPC CNI, give pods real VPC IP addresses. To restrict traffic, I use NetworkPolicies. They select pods by label and allow ingress or egress from specific pods, namespaces, CIDRs and ports. Once a pod is selected by a policy in a direction, everything else in that direction is denied. NetworkPolicy only works if the CNI supports it, like Calico or Cilium.

**Key points:**
- Flat pod network, no NAT between pods; CNI implements it (overlay, BGP routing, or cloud-native IPs).
- NetworkPolicy = pod firewall by labels, namespaces, CIDRs, ports.
- Needs a CNI that enforces policies; remember to allow DNS egress.

**Follow-up:** What is a common mistake with a default-deny egress policy? Forgetting to allow UDP and TCP 53 to CoreDNS, so all DNS lookups in the namespace fail.

---

## Part 4 - Troubleshooting scenarios (hard)

### Q37. A user says "the website is down". How do you troubleshoot?

**Answer (say this):** First I clarify the scope: is it everyone or some users, one region or all, since when, and what changed, like a deployment, DNS, certificate or firewall change. Then I reproduce it and read the exact error. I check DNS with dig to confirm the name resolves to the correct IP. Then I test connectivity with curl -v, which shows whether DNS, TCP connect, TLS or the HTTP response fails. A timeout points to a firewall, security group or routing problem. Connection refused means nothing is listening. A certificate error means expiry or chain issues. A 5xx means the backend. I then check load balancer target health, proxy logs and application logs, fix the issue, verify, and update monitoring.

**Key points:**
- Scope + what changed.
- Read the error; test DNS -> TCP -> TLS -> HTTP with `dig` and `curl -v`.
- Check monitoring, LB target health, logs; fix, verify, document.

**Follow-up:** What if it works for you but not for some users? I would compare their DNS answers and location, check for CDN or regional problems, IPv6 vs IPv4 differences, and stale DNS caches with long TTLs.

---

### Q38. You get "connection timed out" when connecting to a service, but a colleague gets "connection refused". What does each tell you?

**Answer (say this):** They point to different problems. Connection refused means the packet reached the host, but the host answered with a TCP reset. That usually means nothing is listening on that port, the service is down, it listens on a different port, it is bound only to 127.0.0.1, or a firewall rule uses REJECT. Connection timed out means no answer came back at all, so packets were silently dropped somewhere: a security group, network ACL, host firewall with DROP, a missing route, or the host is down. So for refused I check the server with ss -tlnp and the service status. For timeout I check firewalls, security groups, routes, and use tcpdump to see where packets stop.

**Key points:**
- Refused = RST: reachable, port closed / wrong bind / REJECT.
- Timeout = dropped: firewall, SG, NACL, routing, host down.
- Tools: `ss -tlnp`, `nc -vz`, `tcpdump`, flow logs.

**Follow-up:** Why might two people get different errors for the same service? They may come from different networks, hitting different firewall rules or security group sources, or resolving to different IPs through DNS.

---

### Q39. An application can reach a service by IP address but not by its hostname. How do you troubleshoot?

**Answer (say this):** If the IP works, routing and the port are fine, so the problem is name resolution. I run getent hosts with the name, because that uses the same path as the application, including /etc/hosts. Then I run dig against the configured resolver from /etc/resolv.conf, and then against another resolver to compare. I look for NXDOMAIN, which means the name does not exist; SERVFAIL, which means a resolver problem; or no response, which means the resolver is unreachable, maybe because UDP 53 is blocked. I also check /etc/hosts overrides, search domains, and whether it is a private DNS zone that is only visible from certain networks. In Kubernetes, I check CoreDNS pods and network policies.

**Key points:**
- IP works -> DNS problem.
- `getent hosts` vs `dig`; check `/etc/resolv.conf`, `/etc/hosts`, search domains.
- NXDOMAIN vs SERVFAIL vs timeout; private zones; port 53 blocked.

**Follow-up:** Why can dig show the right IP while the app uses a wrong one? Because dig queries DNS directly and ignores `/etc/hosts` and application caches; the app may use a hosts entry or a cached old answer.

---

### Q40. You cannot SSH into a new cloud VM. What do you check?

**Answer (say this):** I first look at the error. If it times out, it is a network path problem. I check that the instance is running and has a public IP, or that I am connecting through a VPN or bastion if it is private. I check the security group allows TCP 22 from my current public IP, the network ACL allows inbound 22 and outbound ephemeral ports, and the subnet's route table has a route to the internet gateway. If it says connection refused, the network is fine but SSH is not running or is on another port. If it says permission denied, it is authentication: wrong user name for the image, wrong key, or key file permissions. I can also use the cloud's serial console or session manager.

**Key points:**
- Timeout: public IP, SG port 22 from my IP, NACL both directions, route to IGW.
- Refused: sshd not running / different port / host firewall.
- Permission denied: user, key, `chmod 600`; use `ssh -v`.

**Follow-up:** What is a safer alternative to opening port 22? Use a session manager style service or an identity-aware proxy, which needs no inbound port, or a bastion host with restricted access.

---

### Q41. An instance in a private subnet cannot reach the internet, for example to download packages. What do you check?

**Answer (say this):** A private subnet has no direct internet access, so it needs a NAT gateway. I check that the private subnet's route table has 0.0.0.0/0 pointing to a NAT gateway, and that the NAT gateway itself is in a public subnet whose route table points 0.0.0.0/0 to the internet gateway. I check the NAT gateway is available and has an elastic IP. Then I check the instance security group allows outbound traffic, and that the network ACLs on both subnets allow outbound traffic and the inbound return traffic on ephemeral ports. I also test DNS resolution from the instance. If only certain services are needed, VPC endpoints can avoid the NAT gateway.

**Key points:**
- Private RT: `0.0.0.0/0 -> NAT GW`; NAT GW in public subnet with `0.0.0.0/0 -> IGW`.
- SG outbound, NACL both directions (ephemeral ports), DNS.
- VPC endpoints for cloud services; corporate proxy settings if required.

**Follow-up:** How do you test from the instance? `curl -v https://example.com` to see if DNS or TCP fails, `ip route` to check the default route, and `dig` to test DNS separately.

---

### Q42. Users see random HTTP 502 errors behind a load balancer. What could cause this and how do you investigate?

**Answer (say this):** A 502 means the load balancer could not get a valid response from a backend. I start with load balancer metrics and logs to see which targets return 502 and whether it correlates with deployments, traffic, or specific instances. Common causes are backends crashing or restarting, for example out of memory, which I check in application and container logs. Another is deployments without proper draining, so connections go to stopping instances. A very common one is a keep-alive timeout mismatch: the backend closes idle connections before the load balancer does, so the load balancer reuses a closed connection. The fix is a backend idle timeout longer than the load balancer's. I also check health checks and backend protocol or port settings.

**Key points:**
- 502 = bad/no response from backend.
- Causes: crashes/OOM, no draining during deploys, keep-alive mismatch, wrong backend port/protocol.
- Use LB logs, target health, app logs; correlate with deploys.

**Follow-up:** How do you avoid 502s during rolling deployments? Use readiness checks, connection draining or deregistration delay, a preStop sleep in Kubernetes, and graceful shutdown in the app.

---

### Q43. A pod cannot connect to a Service in the same cluster. How do you debug it?

**Answer (say this):** I start a debug pod with network tools, like netshoot, in the same namespace. First I test DNS: does the Service name resolve to the ClusterIP? If not, I check CoreDNS pods, logs and network policies on port 53. If DNS works, I check the Service with kubectl describe and the EndpointSlices. Empty endpoints usually mean the selector does not match the pod labels, or the pods are not ready because the readiness probe fails. Then I check that the targetPort matches the port the container really listens on, and that the app listens on 0.0.0.0. I try curl directly to a pod IP. If pod IP works but the Service does not, I look at kube-proxy. Finally, I check NetworkPolicies.

**Key points:**
- DNS -> Service -> EndpointSlices -> targetPort -> pod listening -> NetworkPolicy.
- Empty endpoints = selector mismatch or pods not ready.
- Use `kubectl describe svc`, `kubectl get endpointslices`, netshoot, `kubectl debug`.

**Follow-up:** How do you test without the Service? `kubectl port-forward pod/NAME 8080:PORT` or curl the pod IP from a debug pod; if that works, the problem is in the Service layer.

---

### Q44. Over a VPN, SSH and small requests work, but large file transfers or some HTTPS pages hang. What is the likely cause?

**Answer (say this):** This is a classic MTU problem. A VPN tunnel adds headers, so the largest packet that fits through the tunnel is smaller than the normal 1500 bytes. Small packets pass, but full-size packets are too big. Normally, the sender gets an ICMP "fragmentation needed" message and lowers its packet size, which is path MTU discovery. If a firewall blocks that ICMP, large packets just disappear and the connection hangs. I confirm it with ping using the do-not-fragment flag and different sizes, like ping -M do -s 1472, or with tracepath. The fix is to lower the MTU on the tunnel interface, enable TCP MSS clamping on the VPN gateway, or allow the necessary ICMP messages.

**Key points:**
- Small works, big hangs = MTU / blackholed PMTUD.
- Test: `ping -M do -s <size>`, `tracepath`.
- Fix: lower MTU, MSS clamping, allow ICMP type 3 code 4 (IPv6: Packet Too Big).

**Follow-up:** Where else do you see MTU issues? In overlay networks like VXLAN in Kubernetes, which add about 50 bytes of headers, so pod interface MTU must be lower than the node MTU.

---

### Q45. You changed a DNS record to point to a new server, but some users still reach the old server hours later. Why, and what do you do?

**Answer (say this):** DNS is cached at many levels, and changes only appear when caches expire. If the old record had a long TTL, like a day, resolvers can keep the old answer for up to that long. There is also caching in operating systems, browsers, and applications; for example, some runtimes cache DNS longer than the TTL. Some clients also keep long-lived connections to the old server. To handle it now, I keep the old server running, or redirect or proxy it to the new one, until traffic drops to zero. I verify the authoritative answer with dig against the authoritative name server. Next time, I lower the TTL well before the change.

**Key points:**
- Old TTL + multi-level caching + long-lived connections.
- Keep the old server serving or proxying until traffic stops.
- Verify with `dig @authoritative`; lower TTL in advance next time.

**Follow-up:** Can you force public resolvers to refresh? Some public resolvers offer a cache flush page, but you cannot flush every resolver in the world, so planning TTLs is the real solution.

---

### Q46. After renewing a TLS certificate, browsers work but curl and some API clients fail with certificate errors. What happened?

**Answer (say this):** The most likely cause is an incomplete certificate chain. The server is sending only the leaf certificate without the intermediate certificate. Many browsers can still build the chain because they cache intermediates or download them, but curl, Java, Python and many other clients cannot, so they fail with "unable to get local issuer certificate". I verify it with openssl s_client with -showcerts, which shows how many certificates the server sends. The fix is to configure the server or load balancer with the full chain file, leaf first, then intermediates. Other possible causes after renewal are a missing name in the SAN list, an old root in the clients' trust store, or the wrong certificate on one of several servers.

**Key points:**
- Missing intermediate -> works in browsers, fails in curl/libraries.
- Check with `openssl s_client -showcerts` and `curl -v`.
- Fix: serve the full chain; check SANs and all servers behind the LB.

**Follow-up:** How do you prevent certificate outages? Automate renewal with ACME tools like cert-manager or managed certificates, and alert on expiry well in advance, for example with blackbox exporter.

---

### Q47. An application in a Docker container works when you curl it inside the container, but you cannot reach it from the host, even though the port is published. What is wrong?

**Answer (say this):** The most common cause is that the application listens only on 127.0.0.1 inside the container. Each container has its own network namespace, so 127.0.0.1 inside the container is only that container's loopback. Docker forwards published ports to the container's eth0 address, where nothing is listening, so the host gets a reset or an empty reply. I confirm it with ss -tlnp inside the container, or docker exec with netstat. The fix is to make the app listen on 0.0.0.0. Other causes I check: the -p mapping uses the wrong container port, the host firewall or DOCKER-USER chain blocks it, or the app takes time to start.

**Key points:**
- App bound to `127.0.0.1` inside the container -> unreachable via published port.
- Fix: bind to `0.0.0.0`; verify with `ss -tlnp`.
- Also check `-p host:container` mapping, `docker ps`, firewall rules.

**Follow-up:** How does Docker publish a port? It adds DNAT rules in iptables (and may use a userland proxy) that forward host port traffic to the container's IP and port.

---

You have finished the module. Revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md), practise with [02-Labs-and-Practice.md](02-Labs-and-Practice.md), and continue with the next topic: [../03-Git/](../03-Git/).
