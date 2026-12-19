# Linux Cheat Sheet for DevOps

One-page revision. For explanations see [01-Concepts.md](01-Concepts.md).

## Files and navigation

| Task | Command |
|------|---------|
| Where am I / list all | `pwd`, `ls -lah` |
| Make nested folders | `mkdir -p a/b/c` |
| Copy keeping attributes | `cp -a src dst` |
| Sync folders (local/remote) | `rsync -avz src/ host:/dst/` |
| Follow log (survives rotation) | `tail -F file` |
| Symlink (replace existing) | `ln -sfn target linkname` |
| File details / inode | `stat file`, `ls -li` |
| Permissions of every folder in a path | `namei -l /path/to/file` |
| Discard output | `cmd > /dev/null 2>&1` |

## Filesystem hierarchy

| Path | Purpose |
|------|---------|
| `/etc` | Configuration |
| `/var` | Logs, caches, data (`/var/log`, `/var/lib/docker`) |
| `/proc`, `/sys` | Virtual kernel/process info (no disk space) |
| `/home`, `/root` | User homes |
| `/opt` | Third-party software |
| `/tmp` | Temporary (often cleared on reboot; sticky bit) |
| `/usr/bin`, `/usr/lib` | Installed programs and libraries |
| `/dev` | Devices |
| `/boot` | Kernel, initramfs, GRUB |
| `/run` | Runtime data (tmpfs) |

## Permissions

| Item | Value |
|------|-------|
| r / w / x | 4 / 2 / 1 |
| 755 / 644 / 600 / 700 | scripts+dirs / files / secrets / private dirs |
| SUID / SGID / sticky | 4000 / 2000 / 1000 (`s` / `s` / `t`) |
| Default umask 022 | files 644, dirs 755 |
| umask 027 | files 640, dirs 750 |
| Delete a file needs | write + execute on the **directory** |

```bash
chmod 640 f; chmod u+x,go-w f; chmod -R u=rwX,g=rX,o= dir
chown -R user:group dir
setfacl -m u:alice:r file; getfacl file; setfacl -b file
find / -xdev -perm -4000 -type f 2>/dev/null    # SUID audit
```

## Users and sudo

| Task | Command |
|------|---------|
| Who am I / groups | `id`, `whoami`, `groups` |
| Add user with home | `useradd -m -s /bin/bash user` |
| System user | `useradd --system --shell /usr/sbin/nologin svc` |
| Add to group (append!) | `usermod -aG group user` |
| Lock account | `usermod -L user` / `passwd -l user` |
| Edit sudoers safely | `visudo` / `visudo -f /etc/sudoers.d/file` / `visudo -c` |
| What can I sudo | `sudo -l` |
| Files | `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/sudoers.d/` |

## Processes and signals

| Task | Command |
|------|---------|
| All processes | `ps -ef`, `ps aux` |
| Sort by CPU / memory | `ps -eo pid,user,%cpu,%mem,rss,cmd --sort=-%cpu \| head` |
| Find by name | `pgrep -a name` |
| Tree | `pstree -p` |
| Live view | `top` (P, M, 1, c, k), `htop` |
| Graceful stop / force | `kill PID` (15) / `kill -9 PID` |
| Reload config | `kill -HUP PID` |
| By name | `pkill -f pattern` |
| Priority | `nice -n 10 cmd`, `renice -n 5 -p PID`, `ionice -c3 -p PID` |
| Jobs | `cmd &`, `jobs`, `fg %1`, `bg %1`, Ctrl+Z, `nohup`, `disown` |
| Zombies | `ps -eo pid,ppid,stat,cmd \| awk '$3 ~ /Z/'` (fix the parent) |
| Open files of a process | `lsof -p PID`, `ls -l /proc/PID/fd` |

| State | Meaning |
|-------|---------|
| R | Running / runnable |
| S | Sleeping (interruptible) |
| D | Uninterruptible sleep (I/O), counts in load, cannot be killed |
| T | Stopped |
| Z | Zombie (exited, not reaped) |

| Signal | No. | Note |
|--------|-----|------|
| SIGHUP | 1 | Reload for many daemons |
| SIGINT | 2 | Ctrl+C |
| SIGKILL | 9 | Cannot be caught |
| SIGTERM | 15 | Default, graceful |
| Exit code 128+N | | Killed by signal N (137 = SIGKILL, 143 = SIGTERM) |

## systemd

| Task | Command |
|------|---------|
| Start/stop/restart/reload | `systemctl start\|stop\|restart\|reload svc` |
| Enable at boot + start | `systemctl enable --now svc` |
| Status / is-active / is-enabled | `systemctl status svc` |
| After editing unit files | `systemctl daemon-reload` |
| Override safely | `systemctl edit svc` |
| Show effective unit | `systemctl cat svc`, `systemctl show svc -p MainPID` |
| Failed units | `systemctl --failed` |
| Timers | `systemctl list-timers` |
| Boot time | `systemd-analyze blame` |
| Resource view | `systemd-cgtop` |

```bash
journalctl -u svc -f                 # follow
journalctl -u svc --since "1 hour ago"
journalctl -xeu svc                  # recent with explanations
journalctl -p err -b                 # errors this boot
journalctl -b -1                     # previous boot
journalctl -k                        # kernel
journalctl --vacuum-size=500M
```

Unit file skeleton:
```ini
[Unit]
Description=App
After=network-online.target
Wants=network-online.target
[Service]
User=app
ExecStart=/opt/app/bin/app
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
MemoryMax=512M
[Install]
WantedBy=multi-user.target
```
Unit locations: `/etc/systemd/system/` (yours, wins) > `/usr/lib/systemd/system/` (packages).

## Packages

| Task | apt | dnf |
|------|-----|-----|
| Refresh | `apt update` | `dnf makecache` |
| Install | `apt install -y pkg` | `dnf install -y pkg` |
| Remove | `apt remove pkg` / `apt purge pkg` | `dnf remove pkg` |
| Upgrade | `apt upgrade` | `dnf upgrade` |
| Owner of a file | `dpkg -S /path` | `rpm -qf /path` |
| Files in a package | `dpkg -L pkg` | `rpm -ql pkg` |
| Installed list | `apt list --installed` | `dnf list installed` |
| Hold version | `apt-mark hold pkg` | `dnf versionlock add pkg` |
| Clean cache | `apt clean` | `dnf clean all` |

## Storage

| Task | Command |
|------|---------|
| Space / inodes / type | `df -h`, `df -i`, `df -hT` |
| Biggest folders | `du -xh --max-depth=1 / \| sort -h \| tail` |
| Big files | `find / -xdev -type f -size +500M -exec ls -lh {} +` |
| Block devices | `lsblk -f`, `blkid` |
| Mounts | `findmnt`, `mount \| column -t` |
| Test fstab | `findmnt --verify`, `mount -a` |
| Deleted but open | `lsof +L1` |
| Who uses a mount | `lsof +D /mnt/x`, `fuser -vm /mnt/x` |
| Grow partition (cloud) | `growpart /dev/nvme0n1 1` |
| Grow ext4 / XFS | `resize2fs /dev/X` / `xfs_growfs /mount` |
| LVM view | `pvs`, `vgs`, `lvs` |
| LVM grow + fs | `lvextend -r -L +10G /dev/vg/lv` |

fstab line: `UUID=xxxx  /data  ext4  defaults,nofail  0  2`

## Memory and CPU

| Task | Command |
|------|---------|
| Memory | `free -h` (look at **available**) |
| Details | `cat /proc/meminfo` |
| Swap | `swapon --show`, `vmstat` `si`/`so` |
| OOM evidence | `dmesg -T \| grep -i -E 'oom\|killed process'`, `journalctl -k \| grep -i oom` |
| CPUs | `nproc`, `lscpu` |
| Load | `uptime`, `cat /proc/loadavg` |
| Per CPU | `mpstat -P ALL 1` |
| Per process | `pidstat 1`, `pidstat -r 1`, `pidstat -d 1` |

## Performance tools

| Tool | Look at |
|------|---------|
| `vmstat 1` | `r` (vs CPUs), `b`, `si`/`so`, `us sy id wa st` |
| `iostat -xz 1` | `r_await`/`w_await`, `aqu-sz`, `%util` |
| `sar -u/-r/-q/-d/-n DEV` | History (needs sysstat enabled) |
| `top` | `wa` = I/O wait, `st` = stolen (VM), `sy` = kernel |
| `strace -f -p PID` | What a process is doing / stuck on |
| `strace -c -p PID` | Syscall summary |
| `ss -tulpn` | Listening ports + process |
| `lsof -i :PORT` | Who owns a port |
| `perf top` | Hot functions |

## Text processing

```bash
grep -rn "pattern" dir/            # recursive with line numbers
grep -E "ERROR|WARN" f | grep -v health
grep -c pattern f                  # count
awk -F: '$3>=1000 {print $1}' /etc/passwd
awk '{s+=$10} END {print s}' access.log
cut -d, -f1,3 file.csv
sort -k2 -n f | uniq -c | sort -rn | head
sed -i.bak 's/old/new/g' file
sed -n '100,120p' file
find . -name "*.log" -mtime +7 -delete
find . -type f -print0 | xargs -0 -P4 gzip
```
Top IPs: `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head`

## SSH

```bash
ssh-keygen -t ed25519 -C "comment"
ssh-copy-id user@host
ssh -J bastion user@private-host
ssh -L 8080:localhost:80 user@host
ssh -v user@host                    # debug
sshd -t                              # test server config
```
Permissions: `~/.ssh` 700, `authorized_keys` 600, private key 600, home not group/other-writable.
Hardening: `PermitRootLogin no`, `PasswordAuthentication no`.

## cron

```text
# m  h  dom mon dow  command
*/5  *  *   *   *    /path/job.sh >> /var/log/job.log 2>&1
0    2  *   *   *    daily at 02:00
0    9  *   *   1-5  weekdays 09:00
```
Gotchas: minimal PATH, use absolute paths, escape `%` as `\%`, redirect output, system time zone.

## Environment

```bash
export VAR=value; env | grep VAR; unset VAR
VAR=x cmd                          # one command only
cat /proc/PID/environ | tr '\0' '\n'
```
Login shell: `/etc/profile`, `~/.bash_profile` or `~/.profile`. Interactive: `~/.bashrc`. systemd: `Environment=`, `EnvironmentFile=`.

## Kernel and boot

```bash
uname -r; cat /proc/cmdline
sysctl -a | grep ip_forward; sysctl -w key=value
echo "key=value" > /etc/sysctl.d/99-x.conf; sysctl --system
ulimit -n; cat /proc/PID/limits
stat -fc %T /sys/fs/cgroup         # cgroup2fs = v2
lsns; nsenter -t PID -n ip a
getenforce; restorecon -Rv /path   # SELinux
aa-status                          # AppArmor
```
Boot order: **firmware (UEFI/BIOS) -> GRUB -> kernel + initramfs -> mount root -> systemd (PID 1) -> default target -> services/login**.

## Key facts

- Linux = kernel; distro = kernel + tools + package manager.
- Containers = processes + **namespaces** (isolation) + **cgroups** (limits). They share the host kernel.
- Load average counts R **and D** state tasks. Compare with `nproc`.
- `free` low is normal; watch `available`.
- Exit code 137 = SIGKILL (often OOM). 143 = SIGTERM.
- Docker stop / Kubernetes: SIGTERM, wait grace period (10 s / 30 s), then SIGKILL.
- `rm` on an open file does not free space until the process closes it.
- "No space left" with free space = inodes full (`df -i`).
- XFS cannot be shrunk; ext4 can (offline).
- `limits.conf` does not apply to systemd services; use `LimitNOFILE=`.

## Troubleshooting flows

**Disk full:**
`df -h` -> `df -i` -> `du -xh --max-depth=1 /` -> `find -size +500M` -> `lsof +L1` -> clean (journal vacuum, package cache, docker prune, truncate logs) -> fix root cause (logrotate, bigger disk).

**High load / slow server:**
`uptime` (trend) -> `top` (us/sy/wa/st) -> `vmstat 1` (r, b, si/so) -> CPU-bound? `pidstat`, `perf top` -> I/O-bound? `iostat -xz 1`, `pidstat -d`, D-state processes -> memory? `free -h`, swap, OOM in `dmesg`.

**Service will not start:**
`systemctl status` -> `journalctl -xeu svc` -> exit code (203 = exec path, 217 = user, 226 = namespace) -> config test (`nginx -t`, `sshd -t`) -> port in use (`ss -tulpn`) -> permissions/ownership -> SELinux/AppArmor -> `daemon-reload` done? -> run `ExecStart` by hand as the service user.

**App randomly restarts:**
`systemctl status` / `kubectl describe` -> exit code 137? -> `dmesg -T | grep -i oom` -> memory limit vs usage -> leak or limit too small.

**Cannot SSH:**
Network/firewall/security group (`nc -zv host 22`) -> `sshd` running -> `ssh -v` -> server `auth.log`/`secure` -> key permissions -> disk full / too many processes -> serial console.

**Permission denied:**
`id user` -> `namei -l path` -> `ls -l` / `getfacl` -> mount options (`ro`, `noexec`) -> SELinux (`ausearch -m avc`) / AppArmor.

## 10 things to remember before an interview

1. Say your troubleshooting steps **in order**: check, confirm, isolate, fix, prevent. Do not jump to "reboot".
2. Always SIGTERM before SIGKILL, and explain why (graceful shutdown, data safety).
3. Know `df` vs `du` mismatch (deleted-but-open files, `lsof +L1`) and inode exhaustion (`df -i`).
4. Know load average: R + D states, compare with CPU count, 1/5/15-minute trend.
5. Know free vs available memory, swap, and the OOM killer with exit code 137.
6. Know permissions as numbers (755, 644, 600) and special bits (SUID 4, SGID 2, sticky 1).
7. Know systemd: unit sections, `enable` vs `start`, `daemon-reload`, `journalctl -u`.
8. Connect Linux to containers: namespaces, cgroups, PID 1, signals.
9. Know one-liners for log analysis: `awk | sort | uniq -c | sort -rn | head`.
10. Mention safety: test configs before reload (`sshd -t`, `nginx -t`, `visudo -c`, `findmnt --verify`), keep a second SSH session open, prefer least privilege.

---

**Next:** practise answers in [04-Interview-QA.md](04-Interview-QA.md).
