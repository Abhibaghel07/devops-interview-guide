# Part 8 — Linux, Networking, SRE/Monitoring & Behavioral (Q176–Q200)

> **How to use this part:** Q176–Q187 are Linux and networking basics — say the short answer, then walk through the commands in the order you would really run them. Q188–Q192 are SRE topics; the interviewer holds a Google Cloud DevOps (SRE) certification, so use the exact terms: SLI, SLO, error budget, toil, blameless postmortem. Q193–Q200 are behavioral — practise the short answers aloud two or three times. Fill every [bracket] with real details, and drop any story that is not true for you.

---

### Q176. Linux boot process (briefly) and systemd — units, systemctl, journalctl, writing a service unit.

**Short answer (say this first, ~20–30 sec):** The boot goes BIOS or UEFI, then the bootloader (GRUB2), then the kernel with initramfs, and then the first process, PID 1, which on modern Linux is systemd. systemd starts everything else as "units" — services, mounts, sockets, timers — in parallel, based on dependencies and targets. I manage them with `systemctl` and read their logs with `journalctl`.

**Detailed explanation (how to explain it to the interviewer):**
I explain it in four steps:
1. **Firmware (BIOS/UEFI)** runs POST and finds the boot device.
2. **GRUB2** loads the kernel and the initramfs (a small temporary root filesystem with drivers).
3. **Kernel** starts, mounts the real root filesystem and starts `/sbin/init`, which is systemd (PID 1).
4. **systemd** reaches the default target, for example `multi-user.target` on servers or `graphical.target` on desktops.

Unit types I use most: `.service`, `.timer`, `.mount`, `.socket`, `.target`. Daily commands:
```bash
systemctl status nginx
systemctl restart nginx
systemctl enable --now nginx        # start now and at boot
systemctl list-units --failed
systemctl daemon-reload             # after editing a unit file
journalctl -u nginx -f              # follow logs of one unit
journalctl -u nginx --since "1 hour ago" -p err
journalctl -b -1                    # logs from the previous boot
systemd-analyze blame               # what slowed the boot
```
A simple custom service unit, `/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/start.sh
Restart=on-failure
RestartSec=5
Environment=APP_ENV=prod

[Install]
WantedBy=multi-user.target
```
Then `systemctl daemon-reload && systemctl enable --now myapp`. `Restart=on-failure` gives basic self-healing, similar in idea to a Kubernetes restart policy.

**Likely follow-ups:**
- *How do you override a unit without editing the vendor file?* Use `systemctl edit myapp`, which creates a drop-in under `/etc/systemd/system/myapp.service.d/override.conf`.
- *How do you replace a cron job with systemd?* Create a `.timer` unit with `OnCalendar=` that triggers a matching `.service`; you get logs in journald and dependency handling.

---

### Q177. A server has high CPU / high load average — how do you troubleshoot? (load average vs cores, top, ps, iowait)

**Short answer (say this first, ~20–30 sec):** First I compare the load average with the number of CPU cores — a load of 8 on an 8-core box is fine, on a 2-core box it is a problem. Then I use `top` to see whether it is real CPU usage (user/system) or iowait, find the top process with `ps`, and decide: fix the process, scale out, or fix the disk bottleneck.

**Detailed explanation (how to explain it to the interviewer):**
Load average (1, 5, 15 minutes) counts processes that are running or waiting for CPU, **plus** processes in uninterruptible sleep (D state, usually waiting for disk or NFS). So high load does not always mean high CPU.

My steps:
```bash
nproc                       # number of cores
uptime                      # load averages
top    # press 1 for per-core view, P to sort by CPU
       # check: us (user), sy (system), wa (iowait), st (steal)
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd --sort=-%cpu | head
vmstat 1 5                  # r = run queue, b = blocked, wa = iowait
iostat -xz 1 3              # %util and await per disk
pidstat -u 1 5              # per-process CPU over time
```
How I read it:
- **High `us`**: application work — check for a hot loop, a traffic spike, or GC pressure (Java). Take a thread dump if needed.
- **High `sy`**: kernel work — too many context switches or syscalls.
- **High `wa`**: CPU is waiting for disk — check `iostat`; on AWS check EBS IOPS/throughput limits or burst credits.
- **High `st`**: noisy neighbour or burstable (T-type) instance out of CPU credits.
- **Many D-state processes**: storage or NFS problem.

Fix depends on cause: restart or roll back a bad release, scale horizontally, move to a bigger instance type, or tune the query. Then I add an alert so we catch it earlier next time.

**Likely follow-ups:**
- *Load is high but CPU is idle — why?* Processes are stuck in D state, usually waiting on disk or a hung NFS mount; check `iostat` and `ps` for state `D`.
- *What is CPU steal?* Time the hypervisor gave to other VMs; on AWS it often means T-instance credits are exhausted.

---

### Q178. Memory troubleshooting — free -m (available vs free, buff/cache), OOM killer, swap, dmesg.

**Short answer (say this first, ~20–30 sec):** In `free -m` I look at the **available** column, not **free**. Linux uses spare RAM for buffers and page cache, so "free" is often low and that is normal. If available memory runs out, the kernel OOM killer kills a process, and I confirm that with `dmesg` or `journalctl -k`.

**Detailed explanation (how to explain it to the interviewer):**
```bash
free -m
#        total  used  free  shared  buff/cache  available
# Mem:   7962   3100  250   10      4600        4500
```
Here free is only 250 MB but available is 4.5 GB, because cache can be released when apps need it. So this server is healthy.

Steps when memory is really a problem:
```bash
ps aux --sort=-%mem | head          # top memory users (RSS)
vmstat 1 5                          # si/so columns = swap in/out
cat /proc/meminfo | head -20
dmesg -T | grep -i -E "oom|killed process"
journalctl -k | grep -i oom
```
- **OOM killer**: when the kernel cannot free memory it picks a process using `oom_score` (mostly based on memory use) and kills it. The log shows "Out of memory: Killed process 1234 (java)".
- **Swap**: helps avoid sudden kills but heavy swapping (high `si/so`) makes everything slow. Kubernetes nodes traditionally run with swap off so that limits and scheduling are predictable.
- **Memory leak**: memory grows steadily over hours or days and never comes down — I confirm with a Grafana graph, then work with developers on a heap dump.

In Kubernetes, a container that crosses its memory limit is killed by the cgroup OOM: `kubectl describe pod` shows `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`. The fix is right-sizing requests and limits, or for Java setting `-XX:MaxRAMPercentage` so the heap fits inside the container limit.

**Likely follow-ups:**
- *What does exit code 137 mean?* 128 + 9, so the process got SIGKILL — usually the OOM killer.
- *How do you protect a critical process from the OOM killer?* Lower its `oom_score_adj` (e.g. -1000), or in Kubernetes give it the Guaranteed QoS class (requests equal to limits).

---

### Q179. Disk is full — df vs du, deleted-but-open files (lsof +L1), inodes (df -i), log rotation, extending an EBS volume online.

**Short answer (say this first, ~20–30 sec):** I run `df -h` to find which filesystem is full, then `du` to find the big directories. If `df` and `du` don't match, a deleted file is still held open by a process — I find it with `lsof +L1` and restart that process. I also check inodes with `df -i`. Long term I fix log rotation, and on AWS I can grow the EBS volume online without downtime.

**Detailed explanation (how to explain it to the interviewer):**
```bash
df -h                                   # which mount is full
du -xh / --max-depth=1 2>/dev/null | sort -h | tail
du -sh /var/log/* | sort -h | tail
df -i                                   # inode usage
lsof +L1                                # deleted files still open
```
- **df vs du**: `df` asks the filesystem how many blocks are used; `du` adds up files it can see. A deleted log file that an app still writes to is invisible to `du` but still uses space. Fix: restart or reload the process, or truncate safely with `: > /proc/<pid>/fd/<fd>`.
- **Inodes**: disk can be "full" with free space if millions of tiny files (sessions, cache) use all the inodes — `df -i` shows 100%.
- **Quick cleanup**: old logs, `journalctl --vacuum-size=500M`, `docker system prune` or `crictl rmi --prune` on nodes, old artifacts in the Jenkins workspace.
- **Log rotation**: `/etc/logrotate.d/myapp` with `daily`, `rotate 7`, `compress`, `missingok`, and `copytruncate` if the app cannot reopen its log file.

**Extending an EBS volume online:**
```bash
aws ec2 modify-volume --volume-id vol-xxxx --size 200
lsblk                                   # see new size
sudo growpart /dev/nvme0n1 1            # grow the partition
sudo resize2fs /dev/nvme0n1p1           # ext4
sudo xfs_growfs -d /                    # xfs (use mount point)
```
No reboot is needed. Take a snapshot first, and remember you can modify a volume only about once every 6 hours.

**Likely follow-ups:**
- *Disk full on a Kubernetes node — what happens?* The kubelet sets DiskPressure, evicts pods and garbage-collects images; fix the root cause and set ephemeral-storage limits.
- *Can you shrink an EBS volume?* No — create a smaller volume and copy the data.

---

### Q180. Linux file permissions — chmod numeric/symbolic, chown, umask, SUID, SGID, sticky bit, ACLs.

**Short answer (say this first, ~20–30 sec):** Every file has an owner, a group, and read/write/execute bits for user, group and others. I change them with `chmod` in numeric form like 755 or symbolic form like `u+x`, and change ownership with `chown`. `umask` sets default permissions for new files. Special bits are SUID, SGID and sticky bit, and when normal bits are not enough I use ACLs with `setfacl`.

**Detailed explanation (how to explain it to the interviewer):**
Numbers: r=4, w=2, x=1. So 7=rwx, 5=r-x, 4=r--, 0=---.
```bash
chmod 755 deploy.sh         # rwxr-xr-x
chmod 640 app.conf          # rw-r-----
chmod 600 ~/.ssh/id_rsa     # SSH refuses keys that are too open
chmod u+x,g-w,o-rwx file    # symbolic form
chmod -R g+rX /opt/app      # capital X = execute only on dirs
chown appuser:appgroup file
chown -R jenkins:jenkins /var/lib/jenkins
```
**umask** removes bits from the default (666 for files, 777 for dirs). With `umask 022`, new files are 644 and new directories 755. With `027`, files are 640 and dirs 750.

**Special bits:**
- **SUID (4xxx)**: the program runs as the file owner. Example: `/usr/bin/passwd` runs as root so it can update `/etc/shadow`. Shows as `s` in the user part: `-rwsr-xr-x`. It is a security risk, so I audit with `find / -perm -4000 -type f`.
- **SGID (2xxx)**: on a directory, new files inherit the directory's group — useful for shared team folders.
- **Sticky bit (1xxx)**: on a directory, only the file owner can delete their files. Example: `/tmp` is `drwxrwxrwt`.

**ACLs** give access to an extra user or group without changing owner:
```bash
setfacl -m u:deployer:rx /opt/app
setfacl -d -m g:devops:rwx /opt/shared   # default ACL for new files
getfacl /opt/app
```
A `+` at the end of `ls -l` output shows an ACL is present.

**Likely follow-ups:**
- *Why does `chmod 777` worry you?* Anyone on the system can modify or replace the file; it breaks least privilege. Fix ownership or groups instead.
- *What does execute mean on a directory?* Permission to enter it (`cd`) and access files inside; read only lets you list names.

---

### Q181. Processes and signals — SIGTERM vs SIGKILL, zombie and orphan processes, nice, background jobs.

**Short answer (say this first, ~20–30 sec):** SIGTERM (15) asks a process to stop so it can clean up; SIGKILL (9) kills it immediately and cannot be caught. I always try SIGTERM first. A zombie is a finished child whose parent has not read its exit status; an orphan is a child whose parent died, and it gets adopted by PID 1. `nice` changes CPU priority, and `&`, `jobs`, `fg`, `bg` and `nohup` manage background jobs.

**Detailed explanation (how to explain it to the interviewer):**
Common signals: SIGHUP (1, often "reload config"), SIGINT (2, Ctrl+C), SIGKILL (9), SIGTERM (15), SIGSTOP/SIGCONT.
```bash
kill <pid>            # SIGTERM by default
kill -9 <pid>         # last resort
kill -HUP <nginx_pid> # reload config
pkill -f "java.*myapp"
```
**Why this matters in Kubernetes:** when a pod is deleted, the kubelet runs the preStop hook, sends SIGTERM to PID 1 in the container, waits `terminationGracePeriodSeconds` (default 30s), then sends SIGKILL. If the app runs under a shell script that does not forward signals, it never sees SIGTERM and gets killed hard — so we use `exec` in entrypoint scripts or a small init like `tini`.

**Zombie (state Z):** the process has exited but the parent has not called `wait()`. It uses no CPU or memory, only a PID slot. You cannot kill a zombie — you fix or restart the parent, then PID 1 reaps it.
```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
```
**Orphan:** parent died while the child is still running; it is re-parented to PID 1 (systemd), which reaps it later. Not harmful by itself.

**Priority:** `nice -n 10 ./backup.sh` starts with lower priority; `renice -n 5 -p <pid>` changes a running process. Range is -20 (highest) to 19 (lowest). For disk, `ionice -c3`.

**Background jobs:** `cmd &`, `jobs`, `fg %1`, `bg %1`, Ctrl+Z to suspend. `nohup cmd &` survives logout; for long work I prefer `tmux` or a proper systemd service.

**Likely follow-ups:**
- *Many zombies are piling up — what do you do?* Find the parent with `ps -o ppid`, fix its child handling or restart it; in containers, use an init process like `tini`.
- *Why avoid `kill -9` first?* The process cannot flush buffers, release locks or close connections, which can corrupt data.

---

### Q182. Networking troubleshooting commands — ss/netstat, curl -v, dig/nslookup, nc, traceroute/mtr, tcpdump, ip route.

**Short answer (say this first, ~20–30 sec):** I go layer by layer. Is the service listening — `ss -tulnp`. Does DNS resolve — `dig`. Can I reach the port — `nc -zv`. Does the application answer correctly — `curl -v`. If not, where does the path break — `ip route`, `traceroute` or `mtr`. And when I need proof, I capture packets with `tcpdump`.

**Detailed explanation (how to explain it to the interviewer):**
```bash
# 1. Is it listening, and on which IP?
ss -tulnp | grep 8080          # 0.0.0.0:8080 vs 127.0.0.1:8080 matters
ss -s                          # socket summary; many TIME_WAIT?

# 2. DNS
dig api.example.com +short
dig @8.8.8.8 api.example.com   # compare with a public resolver
nslookup api.example.com
cat /etc/resolv.conf

# 3. TCP reachability
nc -zv db.internal 5432        # "succeeded" = port open
# timeout -> firewall / SG / NACL drop; "refused" -> host reachable, nothing listening

# 4. Application level
curl -v https://api.example.com/health
curl -vk --resolve api.example.com:443:10.0.1.5 https://api.example.com/
curl -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} total:%{time_total}\n" -o /dev/null -s https://api.example.com

# 5. Path and routing
ip addr; ip route; ip route get 10.0.2.15
traceroute -T -p 443 api.example.com
mtr -rwc 50 api.example.com    # packet loss per hop

# 6. Packet capture
tcpdump -i eth0 -nn host 10.0.2.15 and port 443
tcpdump -i any -nn port 53 -w dns.pcap
```
The key insight I share: **timeout vs connection refused**. Timeout usually means a security group, NACL or firewall is dropping packets. Refused means you reached the host but no process is listening on that port.

On AWS I also check security groups, NACLs (stateless — ephemeral ports 1024–65535 must be allowed for return traffic), route tables, and VPC Flow Logs (ACCEPT/REJECT).

**Likely follow-ups:**
- *`ss` vs `netstat`?* `ss` is the modern, faster replacement from iproute2; `netstat` is from the old net-tools package.
- *curl works by IP but not by name?* It is DNS — check `resolv.conf`, the resolver, and in Kubernetes CoreDNS and the `ndots` setting.

---

### Q183. What happens when you type a URL in the browser and press Enter?

**Short answer (say this first, ~20–30 sec):** The browser parses the URL, resolves the domain to an IP using DNS, opens a TCP connection, does a TLS handshake for HTTPS, and sends an HTTP request. The request usually passes through a CDN and load balancer to a backend server, which returns a response. The browser then renders the HTML and fetches CSS, JS and images, reusing connections where it can.

**Detailed explanation (how to explain it to the interviewer):**
I walk through it in order and add the DevOps view at each step:
1. **URL parsing and HSTS**: the browser checks scheme, host, port and path. If the site is on the HSTS list, it uses HTTPS directly.
2. **DNS resolution**: browser cache, OS cache, `/etc/hosts`, then the recursive resolver, which asks root, then TLD (`.com`), then the authoritative server (for example Route 53). It returns an A/AAAA record with a TTL.
3. **TCP connection**: 3-way handshake (SYN, SYN-ACK, ACK) to port 443. With HTTP/3, QUIC over UDP is used instead.
4. **TLS handshake**: the client and server agree on a cipher, the server presents its certificate, the browser validates the chain and hostname, and they create session keys. TLS 1.3 needs one round trip.
5. **HTTP request**: `GET /path` with Host header, cookies and other headers.
6. **Edge and infrastructure**: CDN (CloudFront) may serve from cache. Otherwise it goes to WAF, then the load balancer (ALB), which picks a healthy target. In Kubernetes: ALB or NGINX Ingress, then a Service, then a Pod. The app may call cache, database or other services.
7. **Response**: status code, headers (Cache-Control, Set-Cookie), body.
8. **Rendering**: browser parses HTML, builds DOM and CSSOM, runs JS, fetches more resources over the same connection (keep-alive, HTTP/2 multiplexing).

Then I say why it matters: each step is a place where things fail — DNS (NXDOMAIN, stale TTL), TCP (security group timeout), TLS (expired certificate), LB (502/503/504), app (500). This question is really a troubleshooting map.

**Likely follow-ups:**
- *Where can caching happen?* Browser cache, DNS caches, CDN edge, reverse proxy, and application cache such as Redis.
- *What changes with HTTP/2?* Multiplexing many requests over one TCP connection, plus header compression; HTTP/3 moves to QUIC to avoid TCP head-of-line blocking.

---

### Q184. TCP vs UDP, the TCP 3-way handshake, and the TLS handshake (TLS 1.3).

**Short answer (say this first, ~20–30 sec):** TCP is connection-oriented and reliable — it guarantees order, retransmits lost packets and controls flow. UDP is connectionless and fast but has no delivery guarantee. TCP opens with SYN, SYN-ACK, ACK. On top of that, TLS 1.3 adds one round trip: the client sends its key share in the first message, the server replies with its key share and certificate, and encrypted data can start right after.

**Detailed explanation (how to explain it to the interviewer):**
| | TCP | UDP |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliability | ACKs, retransmit, ordering | Best effort |
| Overhead | Higher | Lower |
| Examples | HTTP/1.1, HTTP/2, SSH, databases | DNS queries, NTP, streaming, VoIP, QUIC/HTTP/3 |

**TCP 3-way handshake:**
1. Client → SYN (seq=x)
2. Server → SYN-ACK (seq=y, ack=x+1)
3. Client → ACK (ack=y+1)

Closing uses FIN/ACK in both directions; the side that closes first stays in **TIME_WAIT** for a while. A RST means the connection was refused or reset abruptly.

**TLS 1.3 handshake (1-RTT):**
1. **ClientHello**: supported ciphers, a key share (ECDHE), and SNI (the hostname).
2. **ServerHello**: chosen cipher and the server key share. Both sides now derive the session keys. The rest of the server messages are already encrypted: **Certificate**, **CertificateVerify** (proves it owns the private key), **Finished**.
3. Client verifies the certificate chain against trusted CAs, checks the hostname and expiry, sends **Finished**, and application data flows.

Improvements over TLS 1.2: one round trip instead of two, only forward-secret key exchange (no static RSA), weak ciphers removed, and optional 0-RTT resumption (with replay risk, so only for safe requests).

Asymmetric crypto is used only to agree on keys; the actual data is encrypted with fast symmetric ciphers like AES-GCM.

**Likely follow-ups:**
- *What is mTLS?* Both client and server present certificates; service meshes like Istio use it for pod-to-pod encryption and identity.
- *Why does DNS use UDP?* Queries are small and fast; it falls back to TCP for large responses and zone transfers.

---

### Q185. DNS — record types (A, AAAA, CNAME, Alias, MX, TXT, NS, SOA), TTL, recursive vs authoritative resolution.

**Short answer (say this first, ~20–30 sec):** DNS maps names to IPs. A recursive resolver does the work for the client — it asks the root servers, then the TLD servers, then the authoritative server for the domain, and caches the answer for the TTL. The main records are A and AAAA for IPv4 and IPv6, CNAME for aliases, MX for mail, TXT for verification, NS and SOA for the zone itself. In Route 53, an Alias record points to AWS resources like an ALB, even at the zone apex.

**Detailed explanation (how to explain it to the interviewer):**
- **A**: name → IPv4. **AAAA**: name → IPv6.
- **CNAME**: name → another name. Cannot be used at the zone apex (`example.com`) and cannot co-exist with other records for the same name.
- **Alias (Route 53 only)**: like a CNAME but resolved inside Route 53, returns A/AAAA, works at the apex, and queries to AWS targets are free. Used for ALB, CloudFront, S3 websites.
- **MX**: mail servers with priority. **TXT**: SPF, DKIM, domain verification (e.g. ACM DNS validation uses CNAME, others use TXT).
- **NS**: which servers are authoritative for the zone. **SOA**: primary server, admin email, serial number and timers for the zone.
- **PTR**: reverse lookup (IP → name). **SRV**: service + port.

**Resolution flow:**
Client stub resolver → recursive resolver (ISP, 8.8.8.8, or the VPC resolver at the VPC base address + 2) → root → `.com` TLD → authoritative name server for `example.com` → answer. Each level is cached for its TTL.

**TTL in practice:** low TTL (60s) means fast changes but more queries; high TTL (1 day) means fewer queries but slow failover. Before a migration or cutover, I lower the TTL a day or two in advance, then raise it after.

```bash
dig example.com A +short
dig example.com NS
dig +trace example.com        # see the full chain from root
dig @ns-123.awsdns-45.com example.com   # ask authoritative directly
```
In Kubernetes, CoreDNS serves names like `my-svc.my-namespace.svc.cluster.local`.

**Likely follow-ups:**
- *Route 53 routing policies?* Simple, weighted, latency-based, failover, geolocation, geoproximity and multivalue — weighted is useful for canary cutovers.
- *Private hosted zones?* Zones visible only inside associated VPCs, for internal names.

---

### Q186. Load balancing L4 vs L7, and the HTTP status codes DevOps engineers must know (2xx–5xx, especially 401/403/404/429/500/502/503/504).

**Short answer (say this first, ~20–30 sec):** An L4 load balancer works on IP and port — it forwards TCP or UDP without reading the content, so it is very fast; AWS NLB is an example. An L7 load balancer understands HTTP, so it can route by host, path or headers, terminate TLS and add WAF; AWS ALB and NGINX Ingress are examples. For status codes, the important split is 4xx means the client side and 5xx means the server or the path to it.

**Detailed explanation (how to explain it to the interviewer):**
**L4 (NLB):** very high throughput, static IPs / Elastic IPs, preserves client IP, supports TCP/UDP/TLS — good for non-HTTP and extreme performance. **L7 (ALB):** path/host routing, redirects, sticky sessions with cookies, gRPC, auth integration, WAF. In EKS, the AWS Load Balancer Controller creates an ALB for an Ingress and an NLB for a Service of type LoadBalancer.

**Status codes:**
- **2xx**: 200 OK, 201 Created, 204 No Content.
- **3xx**: 301 permanent, 302 temporary redirect, 304 Not Modified.
- **400** Bad Request — malformed request.
- **401** Unauthorized — not authenticated (no or invalid token).
- **403** Forbidden — authenticated but not allowed; also WAF blocks or S3 bucket policy denies.
- **404** Not Found — wrong path, or Ingress rule does not match.
- **429** Too Many Requests — rate limiting; clients should back off.
- **500** Internal Server Error — application bug or unhandled exception.
- **502** Bad Gateway — the LB/proxy got an invalid response or connection reset from the backend: app crashed, pod terminating, wrong port, keep-alive timeout mismatch.
- **503** Service Unavailable — no healthy targets, or app overloaded or in maintenance.
- **504** Gateway Timeout — backend did not answer within the LB/proxy timeout: slow query, blocked downstream call.

**How I troubleshoot 5xx behind an ALB:** first check whether the code comes from the ALB (`HTTPCode_ELB_5XX_Count`) or from targets (`HTTPCode_Target_5XX_Count`). Then check target health, ALB access logs, and app/pod logs.

**Likely follow-ups:**
- *Why 502 only during deployments?* Load balancer target deregistration is slower than pod shutdown; add a preStop sleep longer than the deregistration delay.
- *ALB idle timeout vs app keep-alive?* App keep-alive timeout should be longer than the ALB idle timeout (default 60s), otherwise the app closes connections the ALB still uses, causing 502s.

---

### Q187. Write/explain a shell script you'd use in operations (e.g., health check with retries, or log cleanup) — include the script with `set -euo pipefail`.

**Short answer (say this first, ~20–30 sec):** A script I use often is a post-deployment health check with retries. It calls the health endpoint, retries a fixed number of times with a delay, and exits non-zero if the service never becomes healthy, so the Jenkins pipeline fails and can trigger rollback. I always start with `set -euo pipefail` so errors are not silently ignored.

**Detailed explanation (how to explain it to the interviewer):**
```bash
#!/usr/bin/env bash
set -euo pipefail

URL="${1:?Usage: $0 <health-url> [retries] [delay]}"
RETRIES="${2:-10}"
DELAY="${3:-6}"

log() { echo "[$(date '+%F %T')] $*"; }

for ((i=1; i<=RETRIES; i++)); do
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "$URL" || true)
  if [[ "$code" == "200" ]]; then
    log "Healthy: $URL (attempt $i)"
    exit 0
  fi
  log "Attempt $i/$RETRIES: got HTTP $code, retrying in ${DELAY}s"
  sleep "$DELAY"
done

log "ERROR: $URL not healthy after $RETRIES attempts"
exit 1
```
What I explain line by line:
- **`set -e`**: exit on any failing command. **`-u`**: error on unset variables (avoids `rm -rf $DIR/` with an empty DIR). **`-o pipefail`**: a pipeline fails if any command in it fails, not only the last one.
- `${1:?...}` gives a clear usage error. `|| true` is deliberate: a failed curl should be retried, not end the script.
- `--max-time` makes sure one call cannot hang forever.
- Exit code 0/1 makes it easy to use in Jenkins: `sh './healthcheck.sh https://app/health 12 5'`.

A small log cleanup example:
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_DIR="/var/log/myapp"
[[ -d "$LOG_DIR" ]] || { echo "No $LOG_DIR"; exit 1; }
find "$LOG_DIR" -type f -name "*.log" -mtime +7 -exec gzip -f {} \;
find "$LOG_DIR" -type f -name "*.gz" -mtime +30 -delete
```
Good practice: quote all variables, use `trap 'cleanup' EXIT` for temp files, and check scripts with `shellcheck`.

**Likely follow-ups:**
- *What is a downside of `set -e`?* It does not trigger inside `if` conditions or `||` chains, and can surprise you with commands like `grep` that return 1 for "no match" — handle those explicitly.
- *Bash or Python?* Bash for short glue around CLI tools; Python once there is JSON parsing, API calls or complex logic.

---

### Q188. SLI vs SLO vs SLA and error budgets (with the 99.9% ≈ 43 minutes/month calculation and an error budget policy).

**Short answer (say this first, ~20–30 sec):** An SLI is the measurement — for example, the percentage of requests that succeed in under 300 ms. An SLO is the internal target for that SLI, like 99.9% over 30 days. An SLA is the external contract with customers, with penalties, and it is always looser than the SLO. The error budget is 100% minus the SLO — the amount of failure we are allowed — and it decides whether we push features or focus on reliability.

**Detailed explanation (how to explain it to the interviewer):**
- **SLI** = good events / valid events. Examples: availability (non-5xx / total requests), latency (requests < 300 ms / total), freshness for batch jobs.
- **SLO** = target + time window, for example "99.9% of requests succeed over a rolling 28 or 30 days".
- **SLA** = promise to customers with consequences (credits). If the SLO is 99.9%, the SLA might be 99.5%, so we get warned well before breaking the contract.

**Error budget calculation for 99.9%:**
- 30 days × 24 h × 60 min = 43,200 minutes.
- Budget = 0.1% × 43,200 = **43.2 minutes per month** of full downtime (or the same amount spread as partial errors).
- For request-based SLOs: 10 million requests a month at 99.9% allows 10,000 failed requests.
- For comparison: 99.95% ≈ 21.6 min, 99.99% ≈ 4.3 min a month.

**Error budget policy (agreed with product and engineering leadership in advance):**
- Budget healthy: release normally, experiments allowed.
- Budget more than [50%] consumed early in the window: extra review for risky changes, prioritise reliability tickets.
- Budget exhausted: freeze non-critical feature releases (security and reliability fixes still go out), and the top postmortem action items become the top priority until the budget recovers.
- One incident using more than [20%] of the budget requires a postmortem.

The point is that the budget makes the "speed vs stability" discussion data-driven instead of an argument between dev and ops. 100% is the wrong target — it is impossible and it blocks all change.

**Likely follow-ups:**
- *How do you choose an SLO?* Start from user journeys and current performance; set it slightly below what you achieve today, then tune it with the business — do not copy the SLA.
- *Should dependencies affect your SLO?* Yes, your SLO cannot be higher than the combined availability of your hard dependencies, so design with retries, caching or fallbacks.

---

### Q189. Four golden signals, RED method and USE method — what to monitor.

**Short answer (say this first, ~20–30 sec):** The four golden signals from the Google SRE book are latency, traffic, errors and saturation. RED — rate, errors, duration — is a version of that for request-driven services like microservices. USE — utilization, saturation, errors — is for resources like CPU, memory, disk and network. So I use RED for services, USE for infrastructure, and page on user-facing symptoms.

**Detailed explanation (how to explain it to the interviewer):**
**Four golden signals:**
- **Latency**: time to serve a request. Track percentiles (p50, p95, p99), not averages, and separate successful and failed request latency — a fast 500 can hide a problem.
- **Traffic**: demand, e.g. requests per second, messages per second.
- **Errors**: rate of failed requests — explicit (5xx), implicit (200 with wrong content), or policy (slower than the SLO).
- **Saturation**: how "full" the service is — CPU, memory, thread pools, queue depth, connection pool. Often the leading indicator before failure.

**RED (per microservice):** Rate, Errors, Duration — easy to standardise as one Grafana dashboard template for every service.

**USE (per resource, from Brendan Gregg):** for each of CPU, memory, disk, network: Utilization (% busy), Saturation (queued work — run queue, swap, disk await), Errors (disk errors, NIC drops).

How I structure monitoring in Kubernetes:
- **Users/services**: RED metrics from ingress controller or app instrumentation, synthetic checks.
- **Kubernetes**: pod restarts, CrashLoopBackOff, pending pods, HPA at max replicas, CPU throttling, OOMKilled (kube-state-metrics, cAdvisor).
- **Nodes**: USE via node-exporter — CPU, memory, disk space, inodes, network.
- **Dependencies**: database connections, replication lag, queue lag.
- **CI/CD**: deployment frequency, failure rate, time to restore (DORA metrics).

**Likely follow-ups:**
- *Why percentiles instead of averages?* Averages hide the slow tail; p99 shows what your unhappiest users experience.
- *Saturation example in Kubernetes?* CPU throttling from `container_cpu_cfs_throttled_periods_total`, or HPA stuck at `maxReplicas`.

---

### Q190. Prometheus and Grafana — architecture (pull model, exporters, PromQL, Alertmanager), example PromQL queries, and alerting best practices (burn-rate alerts, symptom-based paging).

**Short answer (say this first, ~20–30 sec):** Prometheus pulls metrics over HTTP from `/metrics` endpoints on a schedule and stores them as time series in its local TSDB. Exporters expose metrics for things that are not instrumented, like node-exporter for Linux. Alert rules are written in PromQL, and Prometheus sends firing alerts to Alertmanager, which groups, deduplicates, silences and routes them to Slack or PagerDuty. Grafana sits on top for dashboards.

**Detailed explanation (how to explain it to the interviewer):**
**Architecture:**
- **Prometheus server**: scrapes targets, stores data, evaluates recording and alerting rules.
- **Service discovery**: in Kubernetes it finds pods and services automatically; with the Prometheus Operator we use `ServiceMonitor`/`PodMonitor` CRDs (kube-prometheus-stack Helm chart).
- **Exporters**: node-exporter, kube-state-metrics, cAdvisor (via kubelet), blackbox-exporter for HTTP/TCP probes, database exporters.
- **Pushgateway**: only for short-lived batch jobs.
- **Long-term storage / HA**: Thanos or Mimir, or Amazon Managed Prometheus.
- Metric types: counter, gauge, histogram, summary. Keep label cardinality low — never put user IDs in labels.

**Example PromQL:**
```promql
# Requests per second per service
sum by (service) (rate(http_requests_total[5m]))

# Error ratio (5xx)
sum(rate(http_requests_total{code=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))

# p99 latency
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Pods restarting
increase(kube_pod_container_status_restarts_total[1h]) > 3

# Disk will fill within 4 hours
predict_linear(node_filesystem_avail_bytes{fstype!="tmpfs"}[6h], 4*3600) < 0
```

**Alerting best practices:**
- **Page on symptoms, not causes**: page on high error rate or latency that users feel; high CPU alone becomes a ticket or a dashboard.
- **Burn-rate alerts on the SLO**: burn rate = actual error rate ÷ allowed error rate. For a 99.9% SLO, page if burn rate > 14.4 over both 1h and 5m (2% of the monthly budget in an hour); page at 6x over 6h and 30m; ticket at 1x over 3 days. Using a long and a short window together gives fast detection and fast reset.
- Every page must be actionable and link to a runbook; use `for:` to avoid flapping; route by severity; use inhibition so one root cause does not send 50 alerts.

```yaml
- alert: HighErrorBurnRate
  expr: |
    (sum(rate(http_requests_total{code=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) > (14.4 * 0.001)
    and
    (sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) > (14.4 * 0.001)
  labels: {severity: page}
  annotations: {runbook_url: "https://wiki/runbooks/high-error-rate"}
```

**Likely follow-ups:**
- *Why `rate()` on counters?* Counters only go up and reset on restart; `rate()` handles resets and gives per-second change.
- *Pull vs push?* Pull makes it easy to see if a target is down (`up == 0`) and keeps control in Prometheus; push suits short-lived jobs.

---

### Q191. Incident management process and blameless postmortems — roles, communication, timeline, action items.

**Short answer (say this first, ~20–30 sec):** In an incident, the first goal is to restore service, not to find the root cause. We declare the incident, set the severity, and assign clear roles — an incident commander, an operations lead, and a communications lead. We mitigate first, usually by rollback or failover, keep regular status updates, and afterwards write a blameless postmortem with a timeline, root cause and action items that have owners and due dates.

**Detailed explanation (how to explain it to the interviewer):**
**Lifecycle:** detect → triage and declare (severity) → mitigate → resolve → postmortem → follow up on actions.

**Roles:**
- **Incident Commander (IC)**: coordinates, makes decisions, does not debug hands-on.
- **Ops/Tech lead**: does the investigation and changes.
- **Communications lead**: status updates to stakeholders and customers at fixed intervals (e.g. every 30 min), even if "no change".
- **Scribe**: records the timeline in the incident channel.

**Practices during the incident:** one dedicated channel or bridge; the question "what changed recently?" first — deployments, config, certificates, infra; mitigation options in order: roll back, fail over, scale up, feature flag off, rate-limit. Write down every action with time.

**Blameless postmortem** (for major incidents or large error budget burn):
- Summary and impact (users affected, duration, SLO/error budget consumed).
- Timeline: detection, response, mitigation, resolution — with times. Measure time to detect and time to mitigate.
- Root cause and contributing factors — use "5 whys", focus on systems and process, not "who".
- What went well, what went badly, where we got lucky.
- Action items: specific, owner, due date, priority — e.g. add an alert, add automated rollback, fix a runbook. Track them like normal tickets.

Blameless means we assume people acted reasonably with the information they had. If a person could make the mistake, the system allowed it — so we fix the system with guardrails. This makes people share honestly.

**Likely follow-ups:**
- *How do you decide severity?* By user and business impact — for example SEV1 = customer-facing outage or data risk, SEV2 = partial degradation, SEV3 = internal or low impact.
- *How do you make sure action items are done?* Track them in Jira with owners, review them in a weekly ops meeting, and link them to the error budget policy.

---

### Q192. What is toil and how have you reduced it?

**Short answer (say this first, ~20–30 sec):** Toil, in SRE terms, is operational work that is manual, repetitive, automatable, reactive, has no lasting value, and grows linearly with the size of the service. Google suggests keeping it under about 50% of an SRE's time.

**Detailed explanation (how to explain it to the interviewer):**
Not all ops work is toil. On-call judgment, design work and postmortems are not toil. Toil is things like manually restarting a pod every morning, copying pipeline code between repos, resizing disks by hand, or approving routine access requests.

How I reduce it:
1. **Measure it**: track tickets and on-call pages by type; find the top repeat items (the "top 5 toil" list).
2. **Prioritise**: frequency × time × risk. Automate the work that is both frequent and error-prone first.
3. **Eliminate before automating**: sometimes the best fix is removing the need — fixing the root cause of a repeat alert, or deleting a noisy alert.
4. **Automate and make it self-service**: shared pipeline libraries, Helm chart templates, scripts behind a Jenkins job so developers do not need to raise a ticket.
5. **Self-healing**: liveness/readiness probes, HPA, Kubernetes restart policies, scheduled cleanup jobs.
6. **Measure again** and share the result.

Examples I can give:
- Infrastructure as Code with Terraform and CloudFormation instead of console clicks, so environments are repeatable.

**Likely follow-ups:**
- *How do you measure toil?* Time tracking or ticket tagging over a few weeks — count hours on repetitive tasks and pages per week, and show the trend after automation.
- *When should you not automate?* When the task is rare, changing quickly, or the automation is riskier than the manual step — document it as a runbook first.

---

### Q193. Tell me about yourself.

**Short answer (say this first, ~20–30 sec):** (Template for a ~90-second spoken answer. Fill the [brackets] with your real details.)

"Hi, I'm [name]. I have [N] years of experience as a DevOps engineer, mainly with [AWS / Azure / GCP], Kubernetes and CI/CD, for [domain, e.g., banking / e-commerce / SaaS] applications.

Currently I'm a [title] at [company], where I [own / work on] [platform, e.g., a hybrid AWS and on-prem Kubernetes platform]. My main responsibilities are [CI/CD for N pipelines / Kubernetes deployments with Helm / on-call and incident response]. One thing I'm proud of: [problem] → [what I built or changed] → [measurable result, e.g., X% less deployment effort].

Before that, at [previous company], I worked on [project, e.g., migrating applications from on-prem to AWS], where I [your part: IaC with Terraform, pipelines, containerisation, production support].

Now I'm looking for a role where I can go deeper into [Kubernetes / platform engineering / reliability], which is why this role interests me."

**Detailed explanation (how to explain it to the interviewer):**
Keep it under 2 minutes.
They invite follow-up questions you are ready for.
- Do not read a CV line by line; do not mention salary or personal details here.
- Use keywords from the job description (e.g., "Kubernetes", "SLOs", "on-call/RCA") — but do not overclaim depth you cannot defend.

**Likely follow-ups:**
- *How did you measure the 40%?* Answer with your real method, e.g. [time per deployment / number of manual steps / effort per new pipeline before vs after].
- *What exactly is in the shared library?* Standard stages for build, image publish, Helm deploy, health check and rollback, with teams passing only parameters.

---

### Q194. Tell me about the biggest production incident you handled.


**Short answer (example; replace with your own story):** "One incident I remember well was on [service name], a [customer-facing payments/banking] microservice on Kubernetes. After a [release / routine deployment], our alerts showed [5xx errors / 502s] rising to about [X%] for [Y minutes]. I was on call. First I checked what had changed and saw that the errors lined up with pod rollouts. To stop the impact, I [rolled back the Helm release with `helm rollback` / paused the rollout], and errors went back to normal within [N minutes]. Then I did the RCA. The root cause was that [pods were removed from the load balancer after they had already started shutting down, and the readiness probe was missing or too loose]. We fixed it by [adding a proper readiness probe, a preStop sleep and graceful SIGTERM handling], and added this as a standard in our shared deployment templates. After that, deployments ran without errors, and we added [an alert on error rate during deployments]."

**Detailed explanation (how to explain it to the interviewer):**
STAR breakdown:
- **Situation**: service, business impact (users, transactions), time.
- **Task**: your role — on-call, incident lead, or the person doing the fix.
- **Action**: mitigate first (rollback), communicate (update stakeholders every [N] minutes), then root cause using logs, `kubectl describe`, events and metrics.
- **Result**: time to restore, permanent fix, prevention (template change, alert, runbook), postmortem.


What the interviewer assesses: calm under pressure, "mitigate first" mindset, technical depth, communication, and learning. Do: say "I" for your actions, give times and impact. Don't: blame people or the company, or invent numbers.

**Likely follow-ups:**
- *Why rollback instead of fixing forward?* Rollback is the fastest known-good state; fix forward only when rollback is impossible, e.g. after a non-reversible database migration.
- *What would you do differently?* E.g. [canary deployment or automatic rollback on error-rate threshold] to catch it before full rollout.

---

### Q195. Tell me about something you automated that had a big impact.

**Short answer (say this first, ~20–30 sec):** (Full spoken answer.)

When I joined, every team had its own pipeline logic — different ways to build, deploy and roll back. That meant a lot of duplicate work, inconsistent deployments, and every fix had to be repeated in many places. I built Jenkins shared libraries that standardise the build, deploy and rollback steps, so teams just call a common function with their parameters. I rolled it out gradually, starting with [one or two teams], took their feedback, and then moved other teams over.

**Detailed explanation (how to explain it to the interviewer):**
STAR breakdown:
- **Task**: standardise without breaking teams' delivery.
- **Action**: identified common stages; built shared library steps (e.g. `[buildApp]`, `[deployWithHelm]`, `[rollbackRelease]`) in Groovy under `vars/`; versioned the library so teams could pin a version; documented usage; migrated in phases; supported teams during migration.

Be ready to explain technically: `@Library('name@version') _`, `vars/*.groovy` with a `call()` method, `src/` for classes, and how you tested library changes [e.g. on a test branch/test job before tagging a release].

What the interviewer assesses: real ownership, engineering thinking, adoption and change management, measurable impact. Do: mention how you got teams to adopt it. Don't: claim you built everything alone if others helped — say "I led" or "I built [part]" honestly.

**Likely follow-ups:**
- *How did you avoid breaking all pipelines with one library change?* Versioned releases and pinning, testing on non-critical pipelines first, and backward-compatible parameters.
- *How did you measure 40%?* Give the real basis, e.g. [time or manual steps per deployment before vs after].

---

### Q196. Tell me about a conflict or disagreement with a teammate or manager.


**Short answer (example; replace with your own story):** "When I was rolling out the shared Jenkins libraries, a senior developer on [team name] did not want to move to the shared pipeline. Their concern was valid — they had [a special build step / custom deployment flow] and were worried the standard library would slow them down or break their releases. Instead of pushing, I set up a short call to understand exactly what they needed. We agreed to [add an optional parameter / extension hook] in the library for their case and to migrate one non-critical service first. I paired with them on that first migration. It worked well, they moved the rest of their services, and their special case became an option other teams also used. What I learned is that most disagreements are about risk, so I listen first and use data and a small pilot instead of arguing."

**Detailed explanation (how to explain it to the interviewer):**
STAR breakdown:
- **Situation**: a real technical disagreement, not a personal fight.
- **Task**: reach a decision that is good for the platform and the team.
- **Action**: listened to understand their concern; brought data; proposed a pilot or compromise; escalated only if needed, and respectfully.
- **Result**: agreement, a better solution, and a good working relationship afterwards.


What the interviewer assesses: maturity, empathy, communication, focus on outcomes. Do: show you can "disagree and commit". Don't: make the other person look bad, say "I have never had a conflict", or describe a fight you "won".

**Likely follow-ups:**
- *What if they still refused?* I would take it to our leads with both options and data, accept the decision, and support it.
- *What if you were wrong?* Say so openly and adopt their approach — the goal is the best outcome, not being right.

---

### Q197. Tell me about a mistake/failure and what you learned.


**Short answer (example; replace with your own story):** "Early on, I made a change to [a shared pipeline step / a Jenkins configuration / a Helm values file] and tested it only on [one pipeline]. When it went live, it broke [the build or deployment for a few other pipelines] because they used [a parameter / an agent label] differently. I noticed it from [failed builds / a team message] within [X minutes], reverted the change immediately, and told the affected teams what happened. Then I fixed it properly. Since then I version the shared library, test changes on a set of representative pipelines first, and roll out gradually so teams can pin the old version. That mistake made the platform much safer."

**Detailed explanation (how to explain it to the interviewer):**
STAR breakdown:
- **Situation/Task**: what you were trying to do.
- **Action (the mistake)**: say it clearly and own it — "I did not test enough", not "the system failed".
- **Recovery**: how fast you detected, how you limited impact, how you communicated.
- **Learning**: the process or technical change you made so it cannot happen again (versioning, staging, peer review, automated checks like `helm lint` or `terraform plan` review).

What the interviewer assesses: honesty, ownership, blameless thinking, learning. Choose a real but limited mistake — not one that caused a major customer outage due to carelessness, and not a fake one like "I work too hard".

Do: keep the impact factual and the learning concrete. Don't: blame others, or pick a story with no learning.

**Likely follow-ups:**
- *How do you test shared library changes now?* [A test branch/test jobs with representative pipelines], then a tagged release, and teams upgrade the version.
- *How did your manager react?* Focus on how you communicated early and what the team improved together.

---

### Q198. Why are you leaving your current company / why this company and role?

**Short answer (say this first, ~20–30 sec):** (Full spoken answer.)

I'm not leaving because of any problem. I'm looking for a role where Kubernetes and cloud platform engineering are the main focus, at a larger scale, with a strong SRE culture — things like SLOs, error budgets and blameless postmortems. I think my experience with CI/CD standardisation, Helm deployments and on-call RCA fits well, and I'll learn a lot from the team."

**Detailed explanation (how to explain it to the interviewer):**
- Formula: positive about current job → what you want next (growth, not escape) → why this company specifically → what you bring.
Mention one real thing from the job description, e.g. [Kubernetes platform, multi-cloud, observability].
- Do: keep it under one minute; sound pulled toward the new role.

**Likely follow-ups:**
- *What do you know about our platform?* Mention what you have researched; if unsure, ask what the stack looks like — that is also a good question for Q200.

---

### Q199. Where do you see yourself in 3–5 years, and how do you keep your skills up to date?

**Short answer (say this first, ~20–30 sec):** (Full spoken answer.)

"In three to five years I see myself as a senior platform or SRE engineer — someone who designs and owns a Kubernetes platform end to end: cluster operations, security, observability and developer self-service. I'd also like to mentor junior engineers and help drive reliability practices like SLOs across teams. To keep my skills current, I practise hands-on in my own lab with [kind or minikube / an AWS free-tier account], I follow the Kubernetes release notes and CNCF projects, and I'm working toward [the CKA certification — say this only if true]. I also learn a lot from real incidents and postmortems at work."

**Detailed explanation (how to explain it to the interviewer):**
- Show ambition that fits the role: deeper technical ownership, not "I want your manager's job in a year".
- Name concrete learning habits — specific is believable:
  - Hands-on labs: building clusters with kubeadm, trying Karpenter, Argo CD, Prometheus Operator.
  - Reading: Kubernetes blog and release notes, CNCF landscape, the Google SRE book and SRE workbook, AWS re:Invent talks.
  - Certifications: only mention ones you hold or are actually preparing for, with a [target date].
- Since the interviewer holds a CKA and Google Cloud DevOps certification, a genuine plan for the CKA shows alignment — but do not claim progress you have not made.
- Do: link growth to the company's needs. Don't: say you plan to start a business or move abroad, or give a vague "learning new technologies".

**Likely follow-ups:**
- *What did you learn recently?* Name one real topic, e.g. [Gateway API / Karpenter / OpenTelemetry], and one thing you tried with it.
- *Management or technical track?* "Technical track for now, with mentoring and technical leadership."

---

### Q200. What questions will you ask the interviewer, and how do you handle the salary discussion (current CTC, expected CTC, notice period)?

**Short answer (say this first, ~20–30 sec):** (Full spoken answer for the salary part.)

I'm flexible on the exact structure depending on the overall package. My notice period is [N] days, and [I can try to get it reduced / I am open to discussing an early release]."

**Detailed explanation (how to explain it to the interviewer):**
1. "What does the Kubernetes platform look like here — managed (EKS/GKE/AKS) or self-managed, and roughly how many clusters?"
2. "How does the team use SLOs and error budgets in practice — do they affect release decisions?"
3. "What does on-call look like for this team, and how do you track toil?"
4. "What would success look like for this role in the first 90 days?"
5. "What is the biggest platform challenge the team is working on this year?"
6. "How are CI/CD and GitOps handled — Jenkins, Argo CD, something else?"

These are technical and peer-level, which suits a Cloud Platform Engineer interviewer.

**Salary handling:**
- A technical interviewer usually does not decide salary; if asked, answer briefly and say HR can discuss details.
- Ask about the breakup: fixed vs variable, joining bonus, and whether a buyout is possible for the notice period.
- If pushed to go lower, say: "I'm open to discussing the overall package, including fixed pay and joining bonus."
- Do not mention other offers unless you really have them.

**Likely follow-ups:**
- *Why such a hike?* "It is in line with the market for a Kubernetes-focused role with my experience, and I bring CI/CD platform ownership and production on-call experience."
- *Can you join earlier?* "I will check with my manager about an early release; [N] days is the maximum."
