# 02 - Labs and Practice

These labs use only free tools that run on your own machine: a Linux system (a VM or WSL2 on Windows is fine) and Docker. Each lab has a **Goal**, **Setup**, **Steps** with exact commands, an **Expected result**, and a **Break it & fix it** step, because learning to fix broken things is the most valuable DevOps skill.

Back to the module index: [README.md](README.md) | Concepts: [01-Concepts.md](01-Concepts.md)

---

## Before you start

Install the basic tools (Ubuntu/Debian example):

```bash
sudo apt update
sudo apt install -y iproute2 iputils-ping traceroute mtr-tiny dnsutils netcat-openbsd \
  curl tcpdump iptables ipcalc openssl python3
```

Check Docker works:

```bash
docker version
docker run --rm hello-world
```

Many labs use the `nicolaka/netshoot` image. It is a container full of network tools (`dig`, `curl`, `nc`, `tcpdump`, `iptables`, `mtr`, `ss`, `socat`), so you can experiment safely without changing your host.

```bash
docker pull nicolaka/netshoot
docker pull nginx:alpine
docker pull traefik/whoami
```

Notes:
- Commands that start with `sudo` change your host. Labs that change firewall rules run inside containers, so your host stays safe.
- On Docker Desktop (Windows/macOS), Docker runs inside a small VM, so some host-level commands (like looking at the `DOCKER` iptables chain) will not show anything on your host. Everything that runs inside containers works the same.
- Clean up at the end of each lab with the commands in the "Cleanup" line.

## Lab overview

| Lab | Topic | Concepts used |
|-----|-------|---------------|
| 1 | Explore your own machine's network | IP, MAC, routes, ports, DNS config |
| 2 | Subnet and CIDR math with tools | Subnets, CIDR |
| 3 | Build a tiny routed network with namespaces | Routing, default gateway, ARP |
| 4 | Refused vs timed out | TCP, ports, firewalls |
| 5 | Watch the TCP 3-way handshake | TCP, tcpdump |
| 6 | DNS deep dive with dig | DNS, record types, TTL, caching |
| 7 | HTTP with curl | Methods, status codes, headers, timing |
| 8 | TLS and certificates | HTTPS, TLS 1.3, SAN, chain |
| 9 | Docker networking and NAT | Bridge, DNS in Docker, port publishing |
| 10 | Reverse proxy, load balancing, 502 and 504 | NGINX, L7 LB, troubleshooting |
| 11 | Firewall rules with iptables | iptables, stateful filtering |
| 12 | Kubernetes Services and DNS with kind | Services, CoreDNS, endpoints |

---

## Lab 1 - Explore your own machine's network

**Goal:** Find your IP address, MAC address, default gateway, DNS server, listening ports and public IP. These are the first things you check on any server.

**Setup:** Any Linux machine or WSL2.

**Steps:**
1. List interfaces with their IP addresses in a short format:
   ```bash
   ip -br addr
   ```
2. Show the MAC address of each interface:
   ```bash
   ip -br link
   ```
3. Show the routing table and find the default gateway:
   ```bash
   ip route
   ```
4. Ask the kernel which route it would use for a public IP and for a local IP:
   ```bash
   ip route get 1.1.1.1
   ip route get 127.0.0.1
   ```
5. Show the ARP/neighbour table (you should see your gateway):
   ```bash
   ip neigh
   ```
6. Check which DNS server your machine uses:
   ```bash
   cat /etc/resolv.conf
   resolvectl status 2>/dev/null | head -n 20
   ```
7. List listening TCP and UDP ports and the processes behind them:
   ```bash
   sudo ss -tulpn
   ```
8. Find your public IP (the address after NAT):
   ```bash
   curl -s https://ifconfig.me; echo
   ```
9. Start two small web servers, one bound to localhost and one to all addresses, and compare:
   ```bash
   python3 -m http.server 8001 --bind 127.0.0.1 &
   python3 -m http.server 8002 --bind 0.0.0.0 &
   sleep 1
   ss -tlnp | grep -E '8001|8002'
   ```

**Expected result:**
- Step 1 shows `lo` with `127.0.0.1/8` and a main interface (for example `eth0`) with a private IP such as `172.x.x.x/20` (WSL2) or `192.168.x.x/24`.
- Step 3 shows a line starting with `default via <gateway-ip>`.
- Step 8 shows a public IP that is different from your private IP. This proves NAT is happening.
- Step 9 shows `127.0.0.1:8001` and `0.0.0.0:8002`. Only port 8002 can be reached from other machines.

**Break it & fix it:**
- From another machine or container on your network, try `curl http://<your-ip>:8001` (fails: connection refused) and `curl http://<your-ip>:8002` (works). On WSL2 or a single machine, you can test with Docker: `docker run --rm nicolaka/netshoot curl -s -m 3 http://host.docker.internal:8001` (works on Docker Desktop; on Linux add `--add-host=host.docker.internal:host-gateway`).
- Fix: the app must bind to `0.0.0.0` (or the specific interface IP) to accept remote connections.

**Cleanup:** `kill %1 %2`

---

## Lab 2 - Subnet and CIDR math with tools

**Goal:** Check your manual CIDR calculations with tools, and learn to split and compare networks.

**Setup:** `ipcalc` and `python3` installed.

**Steps:**
1. First calculate by hand (see [01-Concepts.md](01-Concepts.md), concept 10): network, broadcast, first host, last host and host count for `192.168.1.77/26`.
2. Check with `ipcalc`:
   ```bash
   ipcalc 192.168.1.77/26
   ```
3. Check with Python's built-in `ipaddress` module:
   ```bash
   python3 - <<'EOF'
   import ipaddress as ip
   n = ip.ip_network("192.168.1.77/26", strict=False)
   hosts = list(n.hosts())
   print("network  :", n)
   print("netmask  :", n.netmask)
   print("broadcast:", n.broadcast_address)
   print("first    :", hosts[0])
   print("last     :", hosts[-1])
   print("total    :", n.num_addresses, "usable:", len(hosts))
   EOF
   ```
4. Split a VPC range `10.0.0.0/16` into `/18` subnets and into `/24` subnets (show the first 4):
   ```bash
   python3 -c "import ipaddress as ip; print(list(ip.ip_network('10.0.0.0/16').subnets(new_prefix=18)))"
   python3 -c "import ipaddress as ip; print(list(ip.ip_network('10.0.0.0/16').subnets(new_prefix=24))[:4])"
   ```
5. Check whether two networks overlap, and whether an IP belongs to a network:
   ```bash
   python3 -c "import ipaddress as ip; print(ip.ip_network('10.0.0.0/16').overlaps(ip.ip_network('10.0.128.0/17')))"
   python3 -c "import ipaddress as ip; print(ip.ip_address('10.1.5.10') in ip.ip_network('10.1.6.0/23'))"
   ```
6. Check whether an address is private:
   ```bash
   python3 -c "import ipaddress as ip; [print(a, ip.ip_address(a).is_private) for a in ['10.2.3.4','172.20.1.1','172.32.1.1','192.168.0.5','8.8.8.8']]"
   ```

**Expected result:**
- Step 3 prints network `192.168.1.64/26`, netmask `255.255.255.192`, broadcast `192.168.1.127`, first `192.168.1.65`, last `192.168.1.126`, total 64, usable 62.
- Step 4 prints four `/18` networks: `10.0.0.0/18`, `10.0.64.0/18`, `10.0.128.0/18`, `10.0.192.0/18`.
- Step 5 prints `True` (overlap) and `False` (`10.1.5.10` is in `10.1.4.0/23`, not `10.1.6.0/23`).
- Step 6 shows `172.32.1.1` is **not** private (the private range ends at `172.31.255.255`) and `8.8.8.8` is not private.

**Break it & fix it:**
- Run `python3 -c "import ipaddress as ip; ip.ip_network('192.168.1.77/26')"`. It fails with `has host bits set`, because `192.168.1.77` is not the network address. Fix: use the network address `192.168.1.64/26`, or pass `strict=False`. Terraform and cloud APIs give similar errors when you write a CIDR with host bits set.

**Cleanup:** nothing to clean.

---

## Lab 3 - Build a tiny routed network with namespaces

**Goal:** Build two networks connected by a router, using Linux network namespaces. You will see routing, default gateways, IP forwarding and ARP in action. This is exactly how containers and Kubernetes pods are wired under the hood.

**Setup:** Linux or WSL2 with root access (`sudo`). The `ip netns` command is part of `iproute2`.

```
 [red] 10.10.1.2/24 --- 10.10.1.1 [router] 10.10.2.1 --- 10.10.2.2/24 [blue]
```

**Steps:**
1. Create three namespaces:
   ```bash
   sudo ip netns add red
   sudo ip netns add blue
   sudo ip netns add router
   ```
2. Create two veth pairs (virtual cables) and move each end into a namespace:
   ```bash
   sudo ip link add veth-red type veth peer name veth-r1
   sudo ip link add veth-blue type veth peer name veth-r2
   sudo ip link set veth-red netns red
   sudo ip link set veth-r1 netns router
   sudo ip link set veth-blue netns blue
   sudo ip link set veth-r2 netns router
   ```
3. Assign IP addresses:
   ```bash
   sudo ip -n red    addr add 10.10.1.2/24 dev veth-red
   sudo ip -n router addr add 10.10.1.1/24 dev veth-r1
   sudo ip -n blue   addr add 10.10.2.2/24 dev veth-blue
   sudo ip -n router addr add 10.10.2.1/24 dev veth-r2
   ```
4. Bring all interfaces up:
   ```bash
   for ns in red blue router; do sudo ip -n "$ns" link set lo up; done
   sudo ip -n red    link set veth-red up
   sudo ip -n blue   link set veth-blue up
   sudo ip -n router link set veth-r1 up
   sudo ip -n router link set veth-r2 up
   ```
5. Try to ping blue from red before adding routes:
   ```bash
   sudo ip netns exec red ping -c 2 10.10.2.2
   ```
6. Enable routing in the router namespace and add default gateways:
   ```bash
   sudo ip netns exec router sysctl -w net.ipv4.ip_forward=1
   sudo ip -n red  route add default via 10.10.1.1
   sudo ip -n blue route add default via 10.10.2.1
   ```
7. Ping again and look at routes and ARP:
   ```bash
   sudo ip netns exec red ping -c 3 10.10.2.2
   sudo ip -n red route
   sudo ip -n red neigh
   sudo ip netns exec red traceroute -n 10.10.2.2
   ```

**Expected result:**
- Step 5 fails with `Network is unreachable`, because red has no route to `10.10.2.0/24`.
- Step 7 succeeds. `ip -n red route` shows `default via 10.10.1.1`. `ip -n red neigh` shows the router's MAC for `10.10.1.1`, **not** blue's MAC: for a remote network you only need the gateway's MAC. `traceroute` shows 2 hops: `10.10.1.1` then `10.10.2.2`.

**Break it & fix it:**
1. Remove blue's default route:
   ```bash
   sudo ip -n blue route del default
   sudo ip netns exec red ping -c 2 -W 1 10.10.2.2
   ```
   The ping fails with 100% packet loss. The request reaches blue, but blue has no route back to `10.10.1.0/24`. **Lesson: routing must work in both directions.**
   Fix: `sudo ip -n blue route add default via 10.10.2.1`
2. Disable forwarding on the router:
   ```bash
   sudo ip netns exec router sysctl -w net.ipv4.ip_forward=0
   sudo ip netns exec red ping -c 2 -W 1 10.10.2.2
   ```
   It fails again; a Linux box only routes when forwarding is enabled. This is why Docker and Kubernetes nodes enable `net.ipv4.ip_forward`.
   Fix: `sudo ip netns exec router sysctl -w net.ipv4.ip_forward=1`

**Cleanup:**
```bash
sudo ip netns del red; sudo ip netns del blue; sudo ip netns del router
```

---

## Lab 4 - Refused vs timed out

**Goal:** See with your own eyes the difference between "connection refused" (nothing listening, or REJECT) and "connection timed out" (packets dropped). This is one of the most useful troubleshooting skills.

**Setup:** Docker. We create a private Docker network with a web server and a client that has permission to change its own firewall (`NET_ADMIN`).

```bash
docker network create labnet
docker run -d --name web --network labnet nginx:alpine
docker run -it --rm --name client --network labnet --cap-add NET_ADMIN nicolaka/netshoot bash
```
All following commands run **inside the client container**.

**Steps:**
1. Test the open port 80:
   ```bash
   nc -vz -w 3 web 80
   curl -s -o /dev/null -w '%{http_code}\n' http://web/
   ```
2. Test a port where nothing listens:
   ```bash
   nc -vz -w 3 web 81
   curl -m 5 http://web:81/
   ```
3. Add a firewall rule in the client that **drops** traffic to port 80, then test:
   ```bash
   iptables -A OUTPUT -p tcp --dport 80 -j DROP
   time nc -vz -w 5 web 80
   curl -m 5 http://web/
   ```
4. Replace DROP with **REJECT** and test:
   ```bash
   iptables -F OUTPUT
   iptables -A OUTPUT -p tcp --dport 80 -j REJECT --reject-with tcp-reset
   nc -vz -w 5 web 80
   ```
5. Look at the rule counters:
   ```bash
   iptables -L OUTPUT -n -v
   ```

**Expected result:**
- Step 1: `succeeded` / `open` and HTTP `200`.
- Step 2: `Connection refused` immediately. The host is reachable, but nothing listens on 81, so the server answers with a TCP RST.
- Step 3: the command waits about 5 seconds and then reports a timeout (`Operation timed out` / `Connection timed out after 5000 milliseconds`). Packets are silently dropped.
- Step 4: `Connection refused` immediately, because REJECT sends a reset.
- Step 5: the packet counter (`pkts`) increases for the rule that matched.

**Break it & fix it:** The "break" is step 3. Fix it by removing the rule:
```bash
iptables -F OUTPUT
nc -vz web 80
```
Remember: **refused = reachable but closed; timeout = something in the path drops the packets** (firewall, security group, NACL, routing, or host down).

**Cleanup:** `exit`, then `docker rm -f web; docker network rm labnet`

---

## Lab 5 - Watch the TCP 3-way handshake

**Goal:** Capture real packets and identify SYN, SYN-ACK, ACK, data, FIN and RST.

**Setup:**
```bash
docker network create labnet
docker run -d --name web --network labnet nginx:alpine
docker run -it --rm --name client --network labnet nicolaka/netshoot bash
```
Commands below run inside the client.

**Steps:**
1. Start a capture in the background, limited to 20 packets on port 80:
   ```bash
   tcpdump -i eth0 -nn -c 20 'tcp port 80' &
   sleep 1
   ```
2. Make one HTTP request:
   ```bash
   curl -s -o /dev/null http://web/
   sleep 1
   ```
3. Read the tcpdump output. Find the flags:
   - `[S]` = SYN, `[S.]` = SYN-ACK, `[.]` = ACK, `[P.]` = data (push + ACK), `[F.]` = FIN, `[R]` / `[R.]` = RST.
4. Now capture a connection to a closed port:
   ```bash
   tcpdump -i eth0 -nn -c 4 'tcp port 81' &
   sleep 1
   curl -s http://web:81/ ; sleep 1
   ```
5. Save a capture to a file for later analysis (you can open `.pcap` files in Wireshark):
   ```bash
   tcpdump -i eth0 -nn -c 20 -w /root/http.pcap 'tcp port 80' &
   sleep 1; curl -s -o /dev/null http://web/; sleep 1
   tcpdump -nn -r /root/http.pcap | head
   ```
   (This file is inside the container and disappears when the container exits.)

**Expected result:** Step 3 shows something like:
```
IP 172.18.0.3.48212 > 172.18.0.2.80: Flags [S], seq 1234567890, ...
IP 172.18.0.2.80 > 172.18.0.3.48212: Flags [S.], seq 987654321, ack 1234567891, ...
IP 172.18.0.3.48212 > 172.18.0.2.80: Flags [.], ack 987654322, ...
IP 172.18.0.3.48212 > 172.18.0.2.80: Flags [P.], ... length 70: HTTP: GET / HTTP/1.1
IP 172.18.0.2.80 > 172.18.0.3.48212: Flags [P.], ... HTTP: HTTP/1.1 200 OK
... Flags [F.] ... (connection close)
```
Notice the client uses a random high source port (ephemeral port) and the server uses port 80. In step 4 you see `[S]` followed directly by `[R.]`: the server resets the connection because nothing is listening.

**Break it & fix it:** Stop the web server from another terminal (`docker stop web`) and run `curl -m 5 http://web/` in the client. You will see a DNS error, because Docker's embedded DNS no longer returns the stopped container's name: `Could not resolve host: web`. Start it again (`docker start web`) and it works. **Lesson: the same symptom ("it does not work") can be DNS, not TCP. Read the error.**

**Cleanup:** `exit`, then `docker rm -f web; docker network rm labnet`

---

## Lab 6 - DNS deep dive with dig

**Goal:** Query different record types, follow the full resolution path, observe TTL caching, and see how `/etc/hosts` overrides DNS.

**Setup:** Linux/WSL2 with `dnsutils` (or run inside `docker run -it --rm nicolaka/netshoot bash`). Internet access is required.

**Steps:**
1. Query common record types:
   ```bash
   dig example.com A +short
   dig example.com AAAA +short
   dig www.github.com CNAME +short
   dig gmail.com MX +short
   dig example.com NS +short
   dig example.com TXT +short
   dig example.com SOA +short
   dig -x 1.1.1.1 +short
   ```
2. Read a full answer and find the sections:
   ```bash
   dig example.com
   ```
   Look for `status: NOERROR`, the `ANSWER SECTION`, the TTL (second column), and `SERVER:` (which resolver answered).
3. Query a specific public resolver:
   ```bash
   dig @1.1.1.1 example.com +noall +answer
   dig @8.8.8.8 example.com +noall +answer
   ```
4. Watch the TTL count down in a resolver's cache. Run this twice, 10 seconds apart:
   ```bash
   dig @8.8.8.8 www.wikipedia.org +noall +answer
   sleep 10
   dig @8.8.8.8 www.wikipedia.org +noall +answer
   ```
5. Follow the full resolution path from the root:
   ```bash
   dig +trace www.example.com
   ```
6. Ask a name that does not exist:
   ```bash
   dig does-not-exist-12345.example.com | grep status
   ```
7. Use the same path applications use (`/etc/hosts` + DNS):
   ```bash
   getent hosts example.com
   ```

**Expected result:**
- Step 1 returns IPs for A/AAAA, a name for CNAME, priority + host for MX, name servers for NS.
- Step 4: the TTL is often lower in the second query (the answer came from cache). With anycast resolvers you may hit different cache servers, so the number can sometimes jump. That is normal.
- Step 5 shows referrals: root servers (`.`) -> `com.` servers -> `example.com` name servers -> final answer.
- Step 6 shows `status: NXDOMAIN`.

**Break it & fix it:**
1. Add a wrong entry to `/etc/hosts` (on a lab machine or inside the netshoot container):
   ```bash
   echo "10.255.255.1 example.com" | sudo tee -a /etc/hosts
   getent hosts example.com
   dig example.com +short
   curl -m 5 -sI http://example.com | head -n 1
   ```
   `getent` and `curl` use `10.255.255.1` (from `/etc/hosts`) and curl times out, while `dig` still shows the real IP, because **dig asks DNS directly and ignores `/etc/hosts`**. This is a classic trap: "DNS looks correct but the app goes to the wrong IP".
2. Fix: remove the line:
   ```bash
   sudo sed -i '/^10.255.255.1 example.com$/d' /etc/hosts
   getent hosts example.com
   ```

**Cleanup:** make sure the `/etc/hosts` line is removed.

---

## Lab 7 - HTTP with curl

**Goal:** Use `curl` like a professional: see headers, methods, status codes, redirects, and timing for each phase.

**Setup:** Run a local HTTP testing service:
```bash
docker run -d --name httpbin -p 8081:8080 mccutchen/go-httpbin
```

**Steps:**
1. Verbose request (lines with `>` are sent, `<` are received):
   ```bash
   curl -v http://localhost:8081/get
   ```
2. Only headers:
   ```bash
   curl -sI http://localhost:8081/get
   ```
3. Different methods and a JSON body:
   ```bash
   curl -s -X POST http://localhost:8081/post -H 'Content-Type: application/json' -d '{"name":"lab"}'
   curl -s -X PUT http://localhost:8081/put -d 'x=1'
   curl -s -X DELETE http://localhost:8081/delete
   curl -s -o /dev/null -w '%{http_code}\n' -X POST http://localhost:8081/get
   ```
4. Status codes:
   ```bash
   for c in 200 201 301 404 429 500 502 503; do
     printf '%s -> ' "$c"; curl -s -o /dev/null -w '%{http_code}\n' "http://localhost:8081/status/$c"
   done
   ```
5. Redirects:
   ```bash
   curl -sI "http://localhost:8081/redirect-to?url=/get" | grep -iE 'HTTP/|location'
   curl -sL "http://localhost:8081/redirect-to?url=/get" -o /dev/null -w '%{http_code} after %{num_redirects} redirect(s)\n'
   ```
6. Send custom headers and see what the server received:
   ```bash
   curl -s http://localhost:8081/headers -H 'X-Request-Id: lab-123' -H 'Authorization: Bearer test-token'
   ```
7. Timing breakdown against a real HTTPS site:
   ```bash
   curl -s -o /dev/null -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com
   ```
8. Check the HTTP version negotiated:
   ```bash
   curl -sI https://www.google.com -o /dev/null -w '%{http_version}\n'
   ```

**Expected result:**
- Step 3: POST to `/get` returns `405` (Method Not Allowed).
- Step 4 prints each code back. Step 5 shows `302` with a `Location: /get` header, and `200 after 1 redirect(s)` with `-L`.
- Step 7 prints increasing times: DNS < TCP connect < TLS done < first byte < total.
- Step 8 prints `2` (HTTP/2) on most modern sites.

**Break it & fix it:**
- Simulate a slow backend with a client timeout:
  ```bash
  curl -m 2 http://localhost:8081/delay/5
  ```
  You get `Operation timed out after 2000 milliseconds`. This is what a proxy does when its timeout is shorter than the backend's response time (you will see a 504 from a proxy in Lab 10).
  Fix: raise the timeout (`curl -m 10 ...`) or, in real life, make the backend faster or raise the proxy timeout carefully.

**Cleanup:** `docker rm -f httpbin`

---

## Lab 8 - TLS and certificates

**Goal:** Create a certificate, serve HTTPS with NGINX, inspect the TLS handshake, and fix common certificate errors.

**Setup:** Create a working folder in your home directory:
```bash
mkdir -p ~/tls-lab/certs && cd ~/tls-lab
```

**Steps:**
1. Create a private CA (certificate authority):
   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
     -keyout certs/ca.key -out certs/ca.crt -subj "/CN=Lab Root CA"
   ```
2. Create a server key and a certificate signing request (CSR), then sign it with the CA, including a SAN:
   ```bash
   openssl req -newkey rsa:2048 -nodes -keyout certs/server.key -out certs/server.csr -subj "/CN=lab.local"
   printf "subjectAltName=DNS:lab.local,DNS:www.lab.local\n" > certs/san.ext
   openssl x509 -req -in certs/server.csr -CA certs/ca.crt -CAkey certs/ca.key -CAcreateserial \
     -days 7 -out certs/server.crt -extfile certs/san.ext
   ```
3. Inspect the certificate:
   ```bash
   openssl x509 -in certs/server.crt -noout -subject -issuer -dates -ext subjectAltName
   ```
4. Write an NGINX config:
   ```bash
   cat > tls.conf <<'EOF'
   server {
       listen 443 ssl;
       server_name lab.local www.lab.local;
       ssl_certificate     /etc/nginx/certs/server.crt;
       ssl_certificate_key /etc/nginx/certs/server.key;
       ssl_protocols TLSv1.2 TLSv1.3;
       location / { return 200 "hello over TLS\n"; }
   }
   EOF
   docker run -d --name tlsweb -p 8443:443 \
     -v "$PWD/tls.conf:/etc/nginx/conf.d/default.conf:ro" \
     -v "$PWD/certs:/etc/nginx/certs:ro" nginx:alpine
   ```
5. Connect without trusting the CA:
   ```bash
   curl https://localhost:8443/
   ```
6. Connect with the right name and the CA file. `--resolve` maps the name to an IP without editing `/etc/hosts`:
   ```bash
   curl --cacert certs/ca.crt --resolve lab.local:8443:127.0.0.1 https://lab.local:8443/
   ```
7. Inspect the handshake:
   ```bash
   openssl s_client -connect 127.0.0.1:8443 -servername lab.local -CAfile certs/ca.crt </dev/null 2>/dev/null \
     | grep -E 'subject=|issuer=|Protocol|Cipher|Verify return code'
   curl -v --cacert certs/ca.crt --resolve lab.local:8443:127.0.0.1 https://lab.local:8443/ 2>&1 | grep -E 'SSL connection|ALPN|subject|expire'
   ```
8. Check if the certificate expires within the next 30 days (a typical monitoring check):
   ```bash
   openssl x509 -in certs/server.crt -noout -checkend $((30*24*3600)) && echo "OK for 30 days" || echo "Expires within 30 days"
   ```

**Expected result:**
- Step 5 fails with `SSL certificate problem: unable to get local issuer certificate` (the client does not trust your lab CA).
- Step 6 prints `hello over TLS`.
- Step 7 shows `Protocol : TLSv1.3`, a cipher such as `TLS_AES_256_GCM_SHA384`, and `Verify return code: 0 (ok)`.
- Step 8 prints `Expires within 30 days` (you signed it for 7 days).

**Break it & fix it:**
1. Wrong hostname:
   ```bash
   curl --cacert certs/ca.crt --resolve api.lab.local:8443:127.0.0.1 https://api.lab.local:8443/
   ```
   Error: `no alternative certificate subject name matches target host name 'api.lab.local'`. The name is not in the SAN list.
   Fix: issue a new certificate with `DNS:api.lab.local` in `san.ext` (repeat step 2), then `docker restart tlsweb`.
2. Force an old protocol:
   ```bash
   curl --cacert certs/ca.crt --resolve lab.local:8443:127.0.0.1 --tls-max 1.1 https://lab.local:8443/
   ```
   It fails because the server only allows TLS 1.2 and 1.3. This is correct and secure behaviour; the fix is to upgrade old clients, not to enable old TLS.

**Cleanup:** `docker rm -f tlsweb; cd ~ && rm -rf ~/tls-lab`

---

## Lab 9 - Docker networking and NAT

**Goal:** Understand Docker bridge networks, container DNS, port publishing (DNAT), and the "app bound to 127.0.0.1" problem.

**Setup:** Docker on Linux gives the most visibility. On Docker Desktop, skip the host `iptables` step.

**Steps:**
1. List Docker networks and inspect the default bridge:
   ```bash
   docker network ls
   docker network inspect bridge --format '{{json .IPAM.Config}}'
   ip -br addr show docker0      # Linux host only
   ```
2. On the **default** bridge, containers cannot find each other by name:
   ```bash
   docker run -d --name a1 nginx:alpine
   docker run --rm nicolaka/netshoot sh -c 'getent hosts a1 || echo "no DNS for a1"'
   ```
3. On a **user-defined** network, Docker provides DNS by container name (embedded DNS server at `127.0.0.11`):
   ```bash
   docker network create appnet --subnet 10.50.0.0/24
   docker run -d --name api --network appnet nginx:alpine
   docker run --rm --network appnet nicolaka/netshoot sh -c 'cat /etc/resolv.conf; dig +short api; curl -s -o /dev/null -w "%{http_code}\n" http://api/'
   ```
4. Publish a port and see the NAT rule (Linux host):
   ```bash
   docker run -d --name pub -p 8080:80 nginx:alpine
   curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/
   sudo iptables -t nat -L DOCKER -n | grep 8080
   ```
5. See outbound NAT (masquerade) for containers:
   ```bash
   sudo iptables -t nat -L POSTROUTING -n | grep -i masq
   docker run --rm nicolaka/netshoot curl -s https://ifconfig.me; echo
   ```

**Expected result:**
- Step 2 prints `no DNS for a1`.
- Step 3 shows `nameserver 127.0.0.11`, an IP from `10.50.0.0/24`, and HTTP `200`.
- Step 4 shows a rule like `DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp dpt:8080 to:172.17.0.x:80`. Published ports are DNAT.
- Step 5 shows a `MASQUERADE` rule for the Docker subnet. The container's public IP is the same as your host's public IP (source NAT).

**Break it & fix it:**
1. Run an app that listens only on the container's localhost:
   ```bash
   docker run -d --name py -p 8000:8000 python:3.12-alpine python -m http.server 8000 --bind 127.0.0.1
   sleep 2; curl -m 3 http://localhost:8000/
   docker exec py sh -c 'wget -qO- http://127.0.0.1:8000/ | head -n 3'
   ```
   From the host, curl fails (`Connection reset by peer` or `Empty reply from server`), but inside the container it works. The port is published, but the app listens on the container's own loopback, which Docker's NAT cannot reach.
2. Fix: bind to all interfaces:
   ```bash
   docker rm -f py
   docker run -d --name py -p 8000:8000 python:3.12-alpine python -m http.server 8000 --bind 0.0.0.0
   sleep 2; curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/
   ```
   Now it returns `200`. **This is one of the most common container networking bugs.**

**Cleanup:** `docker rm -f a1 api pub py; docker network rm appnet`

---

## Lab 10 - Reverse proxy, load balancing, 502 and 504

**Goal:** Put NGINX in front of two backends, watch load balancing, and reproduce the 502 and 504 errors you will see in real incidents.

**Setup:**
```bash
mkdir -p ~/lb-lab && cd ~/lb-lab
docker network create lbnet
docker run -d --name be1 --network lbnet traefik/whoami
docker run -d --name be2 --network lbnet traefik/whoami
cat > lb.conf <<'EOF'
upstream app {
    server be1:80 max_fails=1 fail_timeout=10s;
    server be2:80 max_fails=1 fail_timeout=10s;
}
server {
    listen 80;
    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 3s;
    }
}
EOF
docker run -d --name lb --network lbnet -p 8090:80 -v "$PWD/lb.conf:/etc/nginx/conf.d/default.conf:ro" nginx:alpine
```

**Steps:**
1. Send several requests and watch which backend answers:
   ```bash
   for i in 1 2 3 4 5 6; do curl -s http://localhost:8090/ | grep -i '^Hostname'; done
   ```
2. See the headers the backend received from the proxy:
   ```bash
   curl -s http://localhost:8090/ | grep -iE 'X-Forwarded|X-Real|Host:'
   ```
3. Validate the config and look at the proxy log:
   ```bash
   docker exec lb nginx -t
   docker logs --tail 5 lb
   ```

**Expected result:**
- Step 1 alternates between two hostnames (round robin, the NGINX default).
- Step 2 shows `X-Forwarded-For` with your client IP (the Docker gateway IP) and `X-Forwarded-Proto: http`.
- Step 3 prints `syntax is ok` and `test is successful`.

**Break it & fix it:**
1. **One backend down:** `docker stop be1`, then repeat step 1. All responses now come from `be2`. NGINX marks `be1` as failed (passive health check) and retries the next server. Users see no errors.
2. **All backends down -> 502:**
   ```bash
   docker stop be2
   curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8090/
   docker logs --tail 3 lb
   ```
   You get `502`. The log says something like `connect() failed ... while connecting to upstream` or `no live upstreams` (if the names cannot be resolved, NGINX may report a host-not-found error instead). **502 = the proxy could not get a valid response from the backend.**
   Fix: `docker start be1 be2`, wait 10 seconds, test again.
3. **Slow backend -> 504:** `traefik/whoami` accepts a `wait` query parameter:
   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' "http://localhost:8090/?wait=5s"
   docker logs --tail 3 lb
   ```
   You get `504`, and the log says `upstream timed out`. The backend needed 5 seconds, but `proxy_read_timeout` is 3 seconds. **504 = the backend was too slow.**
   Fix options: make the backend faster (best), or raise `proxy_read_timeout` to a value that fits your real response time, then `docker exec lb nginx -s reload`.

**Cleanup:** `docker rm -f lb be1 be2; docker network rm lbnet; cd ~ && rm -rf ~/lb-lab`

---

## Lab 11 - Firewall rules with iptables

**Goal:** Build a simple stateful host firewall, learn that rule order matters, and read packet counters. Everything runs inside containers so your host is not affected.

**Setup:**
```bash
docker network create fwnet
docker run -d --name fw --network fwnet --cap-add NET_ADMIN nicolaka/netshoot \
  sh -c 'socat TCP-LISTEN:8080,fork,reuseaddr SYSTEM:"echo app" & socat TCP-LISTEN:9090,fork,reuseaddr SYSTEM:"echo admin" & tail -f /dev/null'
docker run -d --name cl --network fwnet nicolaka/netshoot tail -f /dev/null
```
Use two terminals: one for `docker exec -it fw bash` (the server with the firewall) and one for `docker exec -it cl bash` (the client).

**Steps:**
1. In `cl`, check both ports are open:
   ```bash
   nc -vz -w 3 fw 8080; nc -vz -w 3 fw 9090
   ```
2. In `fw`, build a default-deny firewall that allows only port 8080 and replies to existing connections:
   ```bash
   iptables -A INPUT -i lo -j ACCEPT
   iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
   iptables -A INPUT -p icmp -j ACCEPT
   iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
   iptables -P INPUT DROP
   iptables -L INPUT -n -v --line-numbers
   ```
3. In `cl`, test again:
   ```bash
   nc -vz -w 3 fw 8080; nc -vz -w 3 fw 9090; ping -c 2 fw
   ```
4. In `fw`, check counters and see which rule matched:
   ```bash
   iptables -L INPUT -n -v --line-numbers
   ```
5. In `fw`, test outbound statefulness: the server can still make outbound connections (OUTPUT policy is ACCEPT) and the replies come back because of the ESTABLISHED rule:
   ```bash
   nc -vz -w 3 cl 22 ; echo "exit code $?"
   ```
   (Port 22 is closed on `cl`, so you get "refused" quickly. That means the RST reply came back through the firewall.)

**Expected result:**
- Step 1: both ports open.
- Step 3: 8080 succeeds, 9090 **times out** (DROP policy), ping works.
- Step 4: the `--dport 8080` rule and the policy line show increasing counters.
- Step 5: quick "Connection refused", proving the reply was allowed by the conntrack rule.

**Break it & fix it:**
1. **Rule order mistake.** You want to block 8080 for now. Append a DROP rule:
   ```bash
   iptables -A INPUT -p tcp --dport 8080 -j DROP
   ```
   From `cl`, `nc -vz -w 3 fw 8080` still succeeds. The earlier ACCEPT rule matches first, so your new rule is never reached.
   Fix: delete it and **insert** at the top:
   ```bash
   iptables -D INPUT -p tcp --dport 8080 -j DROP
   iptables -I INPUT 1 -p tcp --dport 8080 -j DROP
   ```
   Now 8080 times out from `cl`.
2. **Forgetting the ESTABLISHED rule.** Flush and rebuild without it:
   ```bash
   iptables -F INPUT
   iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
   iptables -P INPUT DROP
   nc -vz -w 3 cl 22 ; echo "exit code $?"
   ```
   Now outbound connections from `fw` hang, because the reply packets are dropped on INPUT. This is exactly why stateless firewalls (like cloud NACLs) need explicit rules for return traffic.
   Fix: `iptables -I INPUT 1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`

**Cleanup:** `docker rm -f fw cl; docker network rm fwnet`

---

## Lab 12 - Kubernetes Services and DNS with kind

**Goal:** Create a local Kubernetes cluster, expose pods with a Service, resolve Service names with cluster DNS, and fix the most common Service bug (selector mismatch).

**Setup:** Install `kubectl` and `kind` (Kubernetes in Docker) from their official documentation. Then:
```bash
kind create cluster --name netlab
kubectl get nodes -o wide
```

**Steps:**
1. Create a deployment with 3 replicas and expose it:
   ```bash
   kubectl create deployment web --image=traefik/whoami --replicas=3
   kubectl expose deployment web --port=80 --target-port=80
   kubectl rollout status deployment web
   kubectl get pods -o wide -l app=web
   kubectl get svc web
   kubectl get endpointslices -l kubernetes.io/service-name=web
   ```
2. Start a debug pod and test the Service:
   ```bash
   kubectl run client --rm -it --image=nicolaka/netshoot -- bash
   ```
   Inside the pod:
   ```bash
   cat /etc/resolv.conf
   dig +short web.default.svc.cluster.local
   for i in 1 2 3 4 5 6; do curl -s http://web/ | grep Hostname; done
   dig +short kubernetes.default.svc.cluster.local
   exit
   ```
3. Look at how the Service is implemented on a node (kind nodes are containers):
   ```bash
   docker exec netlab-control-plane sh -c 'iptables-save -t nat 2>/dev/null | grep -i "default/web" | head'
   ```
   (If your cluster uses a different kube-proxy mode, this may print nothing; that is fine.)

**Expected result:**
- `/etc/resolv.conf` shows a `nameserver` (the cluster DNS Service IP, often `10.96.0.10`), `search default.svc.cluster.local svc.cluster.local cluster.local`, and `options ndots:5`.
- `dig` returns the ClusterIP of `web` (from the Service CIDR, for example `10.96.x.x`), which is different from the pod IPs.
- The curl loop shows different pod hostnames: the Service load balances across pods.
- Step 3 shows `KUBE-SVC-...` and `KUBE-SEP-...` rules that DNAT the ClusterIP to pod IPs.

**Break it & fix it:**
1. Break the selector:
   ```bash
   kubectl patch svc web -p '{"spec":{"selector":{"app":"wrong"}}}'
   kubectl describe svc web | grep -i endpoints
   kubectl run client --rm -it --image=nicolaka/netshoot -- curl -m 3 -sv http://web/
   ```
   `Endpoints:` is empty and curl fails (usually `Connection refused`, because kube-proxy rejects traffic to a Service with no endpoints). DNS still resolves, because the Service exists.
2. Fix:
   ```bash
   kubectl get pods --show-labels -l app=web
   kubectl patch svc web -p '{"spec":{"selector":{"app":"web"}}}'
   kubectl describe svc web | grep -i endpoints
   ```
   Endpoints are back and curl works. **Always check endpoints first when a Service does not work.**

**Cleanup:** `kind delete cluster --name netlab`

---

## Practice tasks

Try each task without looking at the answers. Answers are at the end of this section.

**CIDR and addressing**
1. How many total addresses and usable hosts are in a `/27`?
2. What are the network address, broadcast address and usable range of `172.16.45.200/28`?
3. What subnet mask matches `/21`? What is its block size and in which octet?
4. Which `/20` network contains `10.0.77.10`?
5. You need subnets for 500 hosts each. What is the smallest prefix?
6. Split `192.168.0.0/24` into 8 equal subnets. Write the first three.
7. Is `172.31.255.10` a private address? Is `172.32.0.10`?
8. Do `10.0.0.0/22` and `10.0.3.0/24` overlap?
9. An AWS subnet is `/28`. How many IPs can you use for instances?
10. Shorten the IPv6 address `2001:0db8:0000:0000:0000:0000:0000:0001`.

**Commands and protocols**
11. Write the command to show which process is listening on TCP port 443.
12. Write a `dig` command that asks only Google's resolver for the MX records of a domain and prints short output.
13. Write a `curl` command that prints only the HTTP status code of a URL.
14. Write a `curl` command that sends a request for `app.example.com` to IP `10.0.1.5` on HTTPS without changing DNS or `/etc/hosts`.
15. Write a `tcpdump` command that captures DNS traffic on all interfaces without name resolution.
16. Write an `iptables` rule that blocks all incoming traffic from `203.0.113.0/24` and is checked before any other rule.
17. Which command shows the route your machine would use to reach `10.20.30.40`?
18. A client gets `Connection refused` on port 5432. Name two possible causes.
19. Which ports must be open for HTTP/3?
20. In Kubernetes, what is the full DNS name of Service `api` in namespace `payments`?

<details>
<summary>Answers to practice tasks</summary>

1. `/27` -> 2^5 = 32 total, 30 usable.
2. `/28` block size 16. 200 is in the block starting at 192 (192-207). Network `172.16.45.192`, broadcast `172.16.45.207`, usable `172.16.45.193` - `172.16.45.206` (14 hosts).
3. `255.255.248.0`. Block size 256 - 248 = 8, in the third octet.
4. `/20` block size 16 in the third octet: 0, 16, 32, 48, 64, 80... 77 is in 64-79 -> `10.0.64.0/20` (range `10.0.64.0` - `10.0.79.255`).
5. 2^9 - 2 = 510 >= 500 -> 9 host bits -> `/23`. (In AWS, 507 usable; still enough.)
6. 8 subnets = 3 extra bits -> `/27`, block size 32: `192.168.0.0/27`, `192.168.0.32/27`, `192.168.0.64/27` (then .96, .128, .160, .192, .224).
7. `172.31.255.10` - yes (inside `172.16.0.0/12`, which ends at `172.31.255.255`). `172.32.0.10` - no, it is public.
8. Yes. `10.0.0.0/22` covers `10.0.0.0` - `10.0.3.255`, which includes `10.0.3.0/24`.
9. 16 - 5 reserved by AWS = 11.
10. `2001:db8::1`.
11. `sudo ss -tlnp 'sport = :443'` (or `sudo ss -tlnp | grep ':443 '`, or `sudo lsof -i :443`).
12. `dig @8.8.8.8 example.com MX +short`
13. `curl -s -o /dev/null -w '%{http_code}\n' https://example.com`
14. `curl -v --resolve app.example.com:443:10.0.1.5 https://app.example.com/`
15. `sudo tcpdump -i any -nn port 53`
16. `sudo iptables -I INPUT 1 -s 203.0.113.0/24 -j DROP`
17. `ip route get 10.20.30.40`
18. Nothing is listening on 5432 (database down, wrong port); the database listens only on `127.0.0.1` (for PostgreSQL, `listen_addresses`); a firewall uses REJECT; you are connecting to the wrong host.
19. UDP 443 (QUIC). TCP 443 is usually also open for HTTP/1.1 and HTTP/2 fallback.
20. `api.payments.svc.cluster.local`

</details>

---

## Mini challenges

Try each challenge on your own first. Then open the solution.

### Challenge 1 - Design a VPC address plan

You must design a VPC for an application in 3 availability zones. Each zone needs one public subnet (load balancers, NAT; max 50 IPs) and one private subnet (Kubernetes nodes and pods; up to 4000 IPs). Leave room to grow. Use `10.20.0.0/16`. Write the CIDRs.

<details>
<summary>Solution</summary>

- Private subnets need 4000+ IPs -> `/20` (4096 total; 4091 usable in AWS).
- Public subnets need 50 IPs -> `/26` would work (64), but `/24` is common and leaves room. Use `/24`.

Plan:
```
VPC: 10.20.0.0/16

Private (/20):
  AZ-a 10.20.0.0/20    (10.20.0.0  - 10.20.15.255)
  AZ-b 10.20.16.0/20   (10.20.16.0 - 10.20.31.255)
  AZ-c 10.20.32.0/20   (10.20.32.0 - 10.20.47.255)
  Reserved for future: 10.20.48.0/20 ... 10.20.224.0/20

Public (/24) placed at the top of the range:
  AZ-a 10.20.240.0/24
  AZ-b 10.20.241.0/24
  AZ-c 10.20.242.0/24
```
Check: no subnet overlaps, all are inside `/16`, and private subnets start on multiples of 16 in the third octet. Also confirm `10.20.0.0/16` does not overlap with on-premises or other VPC ranges you might connect later.

</details>

### Challenge 2 - "The website is down"

Users report `https://shop.example.com` is down. From your laptop: `dig shop.example.com +short` returns `203.0.113.50`. `curl -v https://shop.example.com` prints `Trying 203.0.113.50:443...` and then hangs until it times out. Where is the problem, and what do you check next?

<details>
<summary>Solution</summary>

- DNS works (we have an IP), so it is not a DNS resolution problem (unless the IP is wrong - confirm it is the current load balancer IP).
- The hang at `Trying ...:443` with a timeout means the TCP SYN gets no answer. This is Layer 3/4: packets are dropped or the target is not there.
- Next checks:
  1. Is `203.0.113.50` the correct and current IP of the load balancer? (An old record after a migration is common.)
  2. `nc -vz -w 5 203.0.113.50 443` and test from another network to rule out your local network.
  3. Cloud side: security group on the load balancer allows TCP 443 from `0.0.0.0/0`? NACL allows inbound 443 and outbound ephemeral ports? Load balancer is in a public subnet with a route to the internet gateway?
  4. `mtr -T -P 443 203.0.113.50` to see where packets stop.
- If it had said `Connection refused`, the host would be reachable but nothing listening on 443 - a different fix (listener missing or service down).

</details>

### Challenge 3 - Works by IP, not by name, inside a pod

Inside a Kubernetes pod, `curl http://10.96.45.12/` works (this is the ClusterIP of Service `orders`), but `curl http://orders/` fails with `Could not resolve host: orders`. The pod is in namespace `shop`; the Service is in namespace `backend`. Explain and fix.

<details>
<summary>Solution</summary>

- Short names are expanded with the pod's search domains, starting with its own namespace: `orders.shop.svc.cluster.local`. That name does not exist, because the Service lives in `backend`.
- Fix: use `orders.backend` or the full name `orders.backend.svc.cluster.local`.
- If even the full name fails, check: CoreDNS pods are running (`kubectl -n kube-system get pods -l k8s-app=kube-dns`), the pod's `/etc/resolv.conf`, and whether a NetworkPolicy blocks egress to CoreDNS on UDP/TCP 53.

</details>

### Challenge 4 - Random 502 errors

An API behind a cloud L7 load balancer returns about 0.5% HTTP 502 errors, randomly, even at low traffic. The backend logs show no errors for these requests. The load balancer idle timeout is 60 seconds; the backend (Node.js) keep-alive timeout is 5 seconds. Explain and fix.

<details>
<summary>Solution</summary>

- The load balancer keeps idle connections to the backend and reuses them for up to 60 seconds.
- The backend closes idle connections after 5 seconds. Sometimes the load balancer sends a new request on a connection at the same moment the backend closes it. The backend never processes it (so no backend log), and the load balancer returns 502.
- Fix: make the backend's keep-alive idle timeout **longer** than the load balancer's idle timeout (for example 65 seconds; in Node.js also set `headersTimeout` higher than `keepAliveTimeout`). Then the load balancer always closes idle connections first.
- Verify by watching the 502 rate after the change.

</details>

### Challenge 5 - Write a firewall for a web server

Write `iptables` rules for a Linux web server that: allows SSH only from the admin network `10.0.100.0/24`, allows HTTP and HTTPS from anywhere, allows ping, allows all outbound traffic and replies, and drops everything else inbound. Do not lock yourself out.

<details>
<summary>Solution</summary>

```bash
# Allow loopback and replies first
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# SSH only from the admin network (add this BEFORE changing the policy)
sudo iptables -A INPUT -p tcp -s 10.0.100.0/24 --dport 22 -j ACCEPT

# Web traffic
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
# HTTP/3 (QUIC), if the server supports it
sudo iptables -A INPUT -p udp --dport 443 -j ACCEPT

# Ping
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Check and save
sudo iptables -L INPUT -n -v --line-numbers
sudo sh -c 'iptables-save > /etc/iptables/rules.v4'   # requires the iptables-persistent package
```
Safety tip: on a remote server, run a "safety net" first, for example `sudo sh -c 'sleep 300 && iptables -P INPUT ACCEPT && iptables -F INPUT' &`, so the rules are removed automatically after 5 minutes if you lose access. Cancel it when everything works. Do not forget IPv6: use `ip6tables` (or nftables `inet` tables) for the same rules, or IPv6 traffic stays unfiltered.

</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
