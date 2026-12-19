# Linux Interview Questions and Answers

Questions go from easy to hard. The last part contains real troubleshooting scenarios.

How to use:
- Read the question. Cover the answer and say your own answer out loud.
- Then read **Answer (say this)** aloud. It is written to sound natural in an interview.
- Learn the **Key points**; interviewers often ask for exact commands or numbers.
- Prepare for the **Follow-up**.

| Section | Questions |
|---------|-----------|
| Basics | Q1 - Q10 |
| Users, processes, signals | Q11 - Q17 |
| Services, packages, storage, memory | Q18 - Q30 |
| Text processing, SSH, cron, boot, internals | Q31 - Q39 |
| Troubleshooting scenarios | Q40 - Q50 |

---

### Q1. What is Linux, and what is the difference between the kernel and a distribution?

**Answer (say this):** Linux, strictly speaking, is the kernel: the core program that manages CPU, memory, devices, filesystems, and networking, and that other programs talk to through system calls. When people say "Linux" they usually mean a full operating system, which is a distribution. A distribution packages the kernel together with GNU tools, an init system like systemd, a package manager, and default configuration. Examples are Ubuntu and Debian, which use apt and .deb packages, and RHEL, Rocky, and Amazon Linux, which use dnf and RPM. In DevOps I care about this because containers share the host kernel, while the distribution mainly affects base images, package commands, and default paths.

**Key points:**
- Kernel = core; distro = kernel + userland + package manager.
- Families: Debian (apt/dpkg), Red Hat (dnf/rpm), Alpine (apk, musl libc).
- `uname -r` shows kernel version; `cat /etc/os-release` shows distro.

**Follow-up:** Why can an Ubuntu container run on a RHEL host? Because containers share the host kernel and only bring their own userland files; the system call interface is the same Linux kernel API.

---

### Q2. What is a shell, and how is bash different from sh?

**Answer (say this):** A shell is a command interpreter. It reads what I type or what is in a script, expands variables and wildcards, sets up pipes and redirection, and then asks the kernel to run programs. Bash is the most common interactive shell on servers. `sh` is the POSIX shell standard; on Debian and Ubuntu `/bin/sh` is actually dash, which is smaller and faster but does not support bash features like arrays, `[[ ]]`, or `{1..10}`. So if a script uses bash features, I make sure its shebang is `#!/usr/bin/env bash` or `#!/bin/bash`, not `#!/bin/sh`. This matters in Docker images too, because Alpine uses BusyBox `sh` and may not have bash at all.

**Key points:**
- Exit code `0` = success; check with `echo $?`.
- `set -euo pipefail` makes bash scripts fail fast.
- Dockerfile `RUN` uses `/bin/sh -c` by default.

**Follow-up:** How do you check which shell you are in? `echo $0` shows the current shell, and `echo $SHELL` shows the login shell.

---

### Q3. Explain the Linux filesystem hierarchy. What are /etc, /var, /proc, /opt, and /tmp used for?

**Answer (say this):** Linux has one directory tree starting at root, and every disk is mounted somewhere inside it. `/etc` holds system-wide configuration, for example SSH, fstab, and service configs. `/var` holds variable data that grows over time, like logs in `/var/log`, package caches, and application data in `/var/lib`, including Docker's data. `/proc` is a virtual filesystem created by the kernel; it shows live information about processes and the system and uses no disk space. `/opt` is for third-party software installed as a self-contained bundle. `/tmp` is for temporary files, has the sticky bit set, and is often cleared at reboot or even stored in RAM. Knowing this layout tells me where to look during an incident.

**Key points:**
- `/home` user homes, `/root` root's home, `/usr` programs, `/dev` devices, `/boot` kernel.
- `/var` filling up is a very common incident.
- `/proc/<PID>/` has `cmdline`, `status`, `fd/`, `environ`.

**Follow-up:** Why put `/var` on a separate partition? So runaway logs or data cannot fill the root filesystem and break the whole system.

---

### Q4. What is /proc, and what can you find there?

**Answer (say this):** `/proc` is a pseudo-filesystem that the kernel generates on the fly. Nothing in it is stored on disk; when I read a file there, the kernel produces the content at that moment. Each running process has a folder named after its PID, with its command line, environment, memory status, limits, and open file descriptors. There are also system-wide files like `/proc/meminfo`, `/proc/cpuinfo`, `/proc/loadavg`, and `/proc/cmdline` for the kernel boot parameters. Under `/proc/sys` I can read and change kernel parameters, which is what `sysctl` uses. Many tools like `ps`, `top`, and `free` simply read from `/proc`.

**Key points:**
- `/proc/<PID>/fd` shows open files; useful for deleted-but-open files.
- `/proc/<PID>/limits` shows ulimits of a running process.
- `/proc/sys/net/ipv4/ip_forward` equals `sysctl net.ipv4.ip_forward`.

**Follow-up:** What is `/sys`? It is another virtual filesystem (sysfs) that exposes devices, drivers, and kernel objects; cgroups are mounted under `/sys/fs/cgroup`.

---

### Q5. What is the difference between a hard link and a soft link?

**Answer (say this):** A file's data and metadata are described by an inode, and a filename is just a directory entry pointing to that inode. A hard link is another name pointing to the same inode, so both names are equal; the data is removed only when the last link is deleted. Hard links cannot cross filesystems and normally cannot point to directories. A soft link, or symbolic link, is a separate small file that stores a path to the target. It can point across filesystems and to directories, but if the target is deleted or moved, the symlink breaks. In deployments I often use a symlink like `/opt/app/current` pointing to a release folder, so rollback is just switching the link.

**Key points:**
- `ln file hard`, `ln -s target link`.
- `ls -li` shows inode numbers; hard links share them.
- `ln -sfn` replaces an existing symlink to a directory; for a fully atomic switch, create a temp link and `mv -T tmp current`.

**Follow-up:** What happens to a hard link if you edit the original file? Both names show the change, because they point to the same inode and data.

---

### Q6. Explain Linux file permissions. What do 755 and 644 mean?

**Answer (say this):** Every file has an owner, a group, and three permission sets: for the owner, the group, and everyone else. Each set has read, write, and execute, which are worth 4, 2, and 1. So 755 means the owner has read, write, and execute, which is 7, and group and others have read and execute, which is 5. That is typical for scripts and directories. 644 means the owner can read and write and everyone else can only read, which is typical for normal files and configs. On directories the meaning changes: read lists names, write lets you create or delete entries, and execute lets you enter and access files inside. For private keys I use 600.

**Key points:**
- `ls -l` shows `-rwxr-xr-x`; first char is type.
- Deleting a file depends on write permission on the **directory**.
- 777 is almost never the right answer.

**Follow-up:** Can a user delete a file they cannot write to? Yes, if they have write and execute permission on the directory and the sticky bit is not set.

---

### Q7. How do numeric and symbolic chmod differ, and when would you use each?

**Answer (say this):** Numeric mode sets all permissions at once with octal digits, like `chmod 640 file`, which replaces whatever was there. Symbolic mode changes specific bits relative to the current state, like `chmod u+x script.sh` or `chmod go-w file`, using `u`, `g`, `o`, `a` with plus, minus, or equals. I use numeric when I want an exact, known result, for example on secrets or in automation. I use symbolic when I only want to add or remove one thing without touching the rest. For recursive changes I like `chmod -R u=rwX,g=rX,o= dir`, because capital X adds execute only to directories and files that are already executable, so I do not make every file executable by mistake.

**Key points:**
- Numeric replaces; symbolic modifies.
- Capital `X` = execute only for directories (or already-executable files).
- Ownership changes use `chown user:group`, not chmod.

**Follow-up:** What does `chmod 4755` do? It sets SUID plus 755, so the program runs with the file owner's privileges.

---

### Q8. What is umask?

**Answer (say this):** umask is a mask that removes permission bits from newly created files and directories. New files start from 666 and directories from 777, and the umask bits are taken away. With the common default umask of 022, files become 644 and directories 755. With 027, files become 640 and directories 750, so others get nothing, which many hardening standards prefer. I can set it per shell with the `umask` command, in profile files for users, or with `UMask=` in a systemd unit for a service. It is important because if a service creates files with a loose umask, secrets or logs may be readable by every user on the server.

**Key points:**
- `umask` shows the current value; `umask 077` gives 600/700.
- It is a mask (bits removed), not a subtraction in every case, but for common values subtraction gives the right answer.
- Files never get execute by default, even with umask 000.

**Follow-up:** Where would you set umask for a service? In its systemd unit with `UMask=0027`, because shell profiles are not read by systemd services.

---

### Q9. What are SUID, SGID, and the sticky bit?

**Answer (say this):** These are special permission bits. SUID, value 4000, on an executable makes it run with the file owner's privileges instead of the caller's. The classic example is `passwd`, which is owned by root so normal users can update their password hash. SGID, value 2000, on an executable runs it with the file's group; on a directory, which is the more common use, new files inherit the directory's group, which is great for shared team folders. The sticky bit, value 1000, on a directory means users can delete only their own files, even if the directory is world-writable; that is why `/tmp` is `1777`. From a security view, I audit SUID files regularly because they are a common privilege escalation path.

**Key points:**
- Shown as `s` (owner/group x position) and `t` (others x position).
- Capital `S`/`T` = special bit set but no execute bit.
- Audit: `find / -xdev -perm -4000 -type f`.

**Follow-up:** Does SUID work on shell scripts? No, Linux ignores SUID on interpreted scripts for security reasons; it only works on binaries.

---

### Q10. What are ACLs, and when would you use them?

**Answer (say this):** Normal permissions only allow one owner and one group. ACLs, or access control lists, let me add permissions for extra named users or groups on the same file or directory. I use `setfacl -m u:jenkins:r file` to give one user read access, and `getfacl` to view them. When ACLs exist, `ls -l` shows a plus sign after the permissions. I can also set default ACLs on a directory with `setfacl -d`, so new files inside inherit them. A typical use case is giving a monitoring or CI agent read access to application logs without changing the owner, without adding it to the app's group, and without opening the files to everyone. There is also an ACL mask that limits the maximum effective permissions.

**Key points:**
- `setfacl -m`, `setfacl -x`, `setfacl -b`, `getfacl`.
- `+` in `ls -l` output means ACLs exist.
- `cp` without `-a`/`--preserve` may drop ACLs; check backups and copies.

**Follow-up:** Why does an ACL entry sometimes not take effect? The ACL mask can limit it; `getfacl` shows `#effective:` when the mask reduces permissions, and `chmod` on the group bits changes the mask.

---
### Q11. How do you create a user, add them to a group, and give them sudo access?

**Answer (say this):** I create the user with `useradd -m -s /bin/bash username`, where `-m` creates the home directory, and set a password with `passwd` if they need one, though for servers I prefer SSH keys. To add them to a group I use `usermod -aG groupname username`. The `-a` is very important: without it, `-G` replaces all their supplementary groups. For admin rights, on Ubuntu I add them to the `sudo` group and on RHEL to `wheel`. But I prefer least privilege, so for a deploy user I create a file in `/etc/sudoers.d/` with `visudo -f`, allowing only specific commands, for example restarting one service. `visudo` checks the syntax so I do not break sudo for everyone.

**Key points:**
- `id user`, `getent passwd user`, `getent group grp`.
- System accounts: `useradd --system --shell /usr/sbin/nologin svc`.
- Group changes apply at the next login (`newgrp` or re-login).

**Follow-up:** Why is adding a user to the `docker` group risky? Anyone who can talk to the Docker socket can start a privileged container that mounts the host root filesystem, which is effectively root access.

---

### Q12. What is a process, and what is special about PID 1?

**Answer (say this):** A process is a running instance of a program, with its own PID, memory, open files, environment, owner, and state. New processes are created by fork, which copies the parent, and exec, which loads a new program into it. PID 1 is the first user-space process the kernel starts, normally systemd on a host. It is special in three ways: it adopts orphaned processes, it is expected to reap zombies by calling wait, and the kernel does not apply default signal actions to it, so SIGTERM is ignored unless PID 1 installs a handler. That last part matters for containers, because the app often runs as PID 1. If it does not handle SIGTERM, `docker stop` waits for the timeout and then kills it.

**Key points:**
- `ps -ef` shows PPID; `pstree -p` shows the tree.
- In containers, use `tini`/`docker run --init` or handle signals in the app.
- Use exec form in Dockerfile `CMD ["app"]` so the app is PID 1, not a shell.

**Follow-up:** What is the difference between a process and a thread? Threads belong to one process and share its memory and file descriptors; processes have separate memory spaces.

---

### Q13. How do you see what processes are running and which ones use the most resources?

**Answer (say this):** For a snapshot I use `ps aux` or `ps -ef`; `ps -ef` also shows the parent PID. To find the heaviest processes I sort, for example `ps -eo pid,user,%cpu,%mem,rss,cmd --sort=-%cpu | head`, and the same with `--sort=-rss` for memory. For a live view I use `top` or `htop`, where I press P to sort by CPU, M for memory, and 1 to see each core. To find a specific process, `pgrep -a name` is quicker than grepping ps output. And for per-process trends over a few seconds, `pidstat 1` from sysstat is very useful, with `-r` for memory and `-d` for disk I/O.

**Key points:**
- RSS = real memory in RAM (KB in ps); VSZ = virtual size, often misleading.
- `top -b -n 1` for scripts.
- Process states: R, S, D, T, Z.

**Follow-up:** Why can `%CPU` in top be above 100%? Because it is per core; a multi-threaded process using four cores fully can show 400%.

---

### Q14. What is the difference between SIGTERM and SIGKILL?

**Answer (say this):** SIGTERM, signal 15, is a polite request to stop. The process can catch it, finish current requests, close connections, flush data, and exit cleanly. It is the default signal of the `kill` command. SIGKILL, signal 9, cannot be caught or ignored; the kernel stops the process immediately, so there is no cleanup, which can leave corrupted files, stale lock files, or lost in-flight requests. I always send SIGTERM first, wait, and only use SIGKILL if the process does not exit. Docker and Kubernetes follow the same pattern: SIGTERM, then a grace period, 10 seconds in Docker and 30 seconds by default in Kubernetes, then SIGKILL. SIGHUP, signal 1, is often used to reload configuration.

**Key points:**
- Exit code 143 = 128 + 15 (SIGTERM); 137 = 128 + 9 (SIGKILL).
- `kill -l` lists signals; `trap` handles them in bash.
- A process in D state cannot be killed until its I/O completes.

**Follow-up:** What if `kill -9` does not work? The process is probably in uninterruptible sleep (D state) waiting on I/O such as a hung NFS mount, or it is a zombie; you need to fix the I/O or the parent, not send more signals.

---

### Q15. What are zombie and orphan processes, and how do you handle them?

**Answer (say this):** A zombie is a process that has already finished, but its parent has not yet read its exit status with wait. The kernel keeps a small entry in the process table, shown as state Z or `<defunct>`. It uses no CPU or memory, only a PID, but thousands of them can exhaust the PID limit. You cannot kill a zombie because it is already dead. I find its parent with `ps -o ppid= -p <pid>`, and then either get the parent to reap it, for example with SIGCHLD, or restart the parent; the zombies are then adopted by PID 1 and reaped. An orphan is the opposite: a still-running process whose parent died. It is adopted by PID 1 or a subreaper, so it is usually harmless.

**Key points:**
- Find: `ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'`.
- Root cause is a bug in the parent program.
- In containers, use an init like `tini` to reap zombies.

**Follow-up:** Why do zombies appear often in containers? Because the app runs as PID 1 and usually does not implement reaping of child processes it spawns.

---

### Q16. How do nice and renice work?

**Answer (say this):** Nice values control CPU scheduling priority for normal processes. The range is from minus 20, which is the highest priority, to 19, which is the lowest, and the default is 0. A higher nice value means the process is "nicer" and gets less CPU time when there is competition. I start low-priority work like backups or compression with `nice -n 10 command`, and I change a running process with `renice -n 15 -p PID`. Only root can lower the nice value to raise priority. For disk-heavy jobs I also use `ionice -c3`, the idle class, so they only use disk when nobody else needs it. In containers, cgroup CPU limits and shares are the more common control.

**Key points:**
- Range -20 to 19; default 0.
- `ps -o pid,ni,cmd` shows niceness; `top` shows NI column.
- Nice only matters when the CPU is contended.

**Follow-up:** Does nice limit a process to a percentage of CPU? No, it only changes relative priority; for a hard limit you use cgroups, for example `CPUQuota=` in systemd or CPU limits in Kubernetes.

---

### Q17. How do you run a command in the background and keep it running after you log out?

**Answer (say this):** Adding an ampersand at the end, like `./task.sh &`, runs it in the background of the current shell, and I can manage it with `jobs`, `fg`, `bg`, and Ctrl+Z. But when I log out, the shell sends SIGHUP to its jobs and they may die. To survive logout I can use `nohup ./task.sh > task.log 2>&1 &`, or `disown` an existing job. For interactive long work, like a database migration over SSH, I prefer `tmux` or `screen`, because I can reattach after a network drop. For anything that is a real service, though, I do not use nohup at all; I create a systemd service or timer so it gets restarts, logging, and resource limits.

**Key points:**
- `nohup` ignores SIGHUP; output goes to `nohup.out` if not redirected.
- `tmux new -s work`, detach Ctrl+B D, `tmux attach -t work`.
- `systemd-run --unit=job ./task.sh` runs a transient unit.

**Follow-up:** What is the difference between `nohup` and `disown`? `nohup` starts a new command immune to SIGHUP, while `disown` removes an already-running job from the shell's job table so the shell does not send it SIGHUP.

---

### Q18. What is systemd, and what is the difference between `systemctl start` and `systemctl enable`?

**Answer (say this):** systemd is the init system and service manager on almost all modern distributions. It runs as PID 1, starts services in parallel based on dependencies, supervises and restarts them, puts each one in its own cgroup, and collects their logs in the journal. Everything it manages is a unit, such as services, timers, mounts, sockets, and targets. `systemctl start` starts a service right now, but it will not start after a reboot. `systemctl enable` creates the symlinks so the service starts at boot, but does not start it now. I usually use `systemctl enable --now` to do both. A common mistake is a service that works today but is missing after the next reboot because it was never enabled.

**Key points:**
- `is-active` vs `is-enabled`.
- `daemon-reload` after editing unit files.
- `mask` prevents a unit from being started at all.

**Follow-up:** What is a target? A target is a group of units used as a synchronisation point, like `multi-user.target` for a normal server boot; it replaced the old runlevels.

---

### Q19. How would you write a systemd service for an application?

**Answer (say this):** I create a unit file in `/etc/systemd/system/myapp.service` with three sections. In `[Unit]` I add a description and ordering, for example `After=network-online.target` and `Wants=network-online.target`. In `[Service]` I set `User` and `Group` to a dedicated non-root account, the `WorkingDirectory`, an `EnvironmentFile` for configuration, the `ExecStart` with an absolute path, and `Restart=on-failure` with `RestartSec`. I usually add limits such as `LimitNOFILE` and `MemoryMax`, and hardening like `NoNewPrivileges=yes` and `ProtectSystem=strict`. In `[Install]` I put `WantedBy=multi-user.target`. Then I run `systemctl daemon-reload`, `systemctl enable --now myapp`, and verify with `systemctl status` and `journalctl -u myapp -f`.

**Key points:**
- `Type=simple` for foreground apps; `forking` only for old daemons that background themselves.
- Never edit files in `/usr/lib/systemd/system`; use `systemctl edit` for overrides.
- `ExecStart` needs an absolute path (or exit status 203/EXEC).

**Follow-up:** How do you stop systemd restarting a crash-looping service forever? Use `StartLimitIntervalSec` and `StartLimitBurst` in the `[Unit]` section; after the limit it stays failed.

---

### Q20. How do you read logs with journalctl?

**Answer (say this):** journalctl reads the systemd journal, which collects logs from services, the kernel, and the boot process. For a specific service I use `journalctl -u nginx`, add `-f` to follow live, and `--since "1 hour ago"` or `--until` to limit time. `-p err` filters by priority, `-b` shows the current boot and `-b -1` the previous boot, which is very useful after a crash or unexpected reboot. `-k` shows only kernel messages, similar to dmesg. When a service fails, `journalctl -xeu service` jumps to the end with extra explanation. For disk usage I check `journalctl --disk-usage` and clean with `--vacuum-size` or `--vacuum-time`, and I set a permanent limit with `SystemMaxUse` in `journald.conf`.

**Key points:**
- Persistent logs need `/var/log/journal` (or `Storage=persistent`).
- `-o json` for machine-readable output; `-t tag` filters by identifier.
- `--no-pager` in scripts.

**Follow-up:** Why can `journalctl -b -1` show nothing? Because the journal is volatile (stored in `/run`) on that system, so logs from previous boots were lost; enable persistent storage.

---

### Q21. Compare apt and dnf/yum. How do you find which package owns a file?

**Answer (say this):** apt is the high-level package manager on Debian and Ubuntu, built on dpkg and .deb packages. dnf is the modern package manager for RHEL, Rocky, Alma, Fedora, and Amazon Linux 2023, built on rpm; on RHEL 8 and later, `yum` is just a compatibility alias for dnf. The ideas are the same: repositories, GPG-signed packages, and automatic dependency resolution. With apt I must run `apt update` to refresh the index before installing; dnf refreshes metadata automatically. To find which package owns a file, I use `dpkg -S /path/to/file` on Debian systems, and `rpm -qf /path/to/file` on RPM systems. For files that are not installed yet, `dnf provides` or `apt-file search` help.

**Key points:**
- Install: `apt install -y pkg` / `dnf install -y pkg`.
- Pin versions: `apt-mark hold`, `dnf versionlock`.
- In Dockerfiles: `apt-get update && apt-get install -y --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in one RUN.

**Follow-up:** Why combine `apt-get update` and `install` in the same Dockerfile layer? Otherwise the cached update layer can become stale, and installs may fail or get old package versions.

---
### Q22. What is the difference between df and du?

**Answer (say this):** `df` reports usage at the filesystem level: total size, used, and available space for each mounted filesystem, based on the filesystem's own accounting. `du` walks through directories and adds up the sizes of the files it can see. Normally they roughly agree, but they can differ a lot. The most common reason is a file that was deleted while a process still has it open: `df` still counts the space, but `du` cannot see the file because it has no name anymore. Other reasons are files hidden under a mount point, and reserved blocks for root on ext4. I use `df -h` first to find the full filesystem, then `du -xh --max-depth=1` to drill down, staying on one filesystem with `-x`.

**Key points:**
- `df -i` for inodes.
- `lsof +L1` finds deleted-but-open files.
- ext4 reserves 5% for root by default (`tune2fs -m`).

**Follow-up:** How do you see files hidden under a mount point? Bind-mount the parent filesystem somewhere else, for example `mount --bind / /mnt/root`, and run `du` on `/mnt/root/<mountpoint>`.

---

### Q23. What is an inode, and what happens when you run out of inodes?

**Answer (say this):** An inode is a data structure that stores everything about a file except its name: owner, permissions, size, timestamps, link count, and pointers to the data blocks. Directory entries map names to inode numbers. On filesystems like ext4, the number of inodes is fixed when the filesystem is created. If an application creates millions of tiny files, for example session files, cache entries, or mail queue files, it can use all inodes while there is still plenty of free space. Then any new file creation fails with "No space left on device", which confuses people because `df -h` looks fine. I confirm with `df -i`, find the folder with the most files, and clean up with `find -delete`.

**Key points:**
- `ls -i`, `stat file` show inode info.
- XFS allocates inodes dynamically, so this is rarer there.
- `rm *` may fail with "Argument list too long"; use `find ... -delete`.

**Follow-up:** Can you add more inodes to an existing ext4 filesystem? Not directly; you must recreate the filesystem with a higher inode count (`mkfs.ext4 -N` or a smaller `-i`), or grow the filesystem, which adds inodes proportionally.

---

### Q24. How do mount and /etc/fstab work, and what are the risks?

**Answer (say this):** Mounting attaches a filesystem on a device to a directory in the single Linux tree, for example `mount /dev/nvme1n1 /data`. That is temporary; to make it permanent I add a line to `/etc/fstab` with six fields: the device, the mount point, the filesystem type, options, the dump flag, and the fsck order. I always use the UUID instead of a device name, because names like `/dev/sdb` can change between reboots, especially in the cloud. The big risk is that a wrong fstab entry can stop the server from booting and drop it into emergency mode. So I add the `nofail` option for non-critical data disks, and I always test with `findmnt --verify` and `mount -a` before rebooting.

**Key points:**
- `blkid` / `lsblk -f` give UUIDs.
- Options: `defaults`, `noatime`, `nofail`, `ro`, `noexec`.
- "target is busy" on umount: `lsof +D`, `fuser -vm`.

**Follow-up:** How do you fix a server that will not boot because of fstab? Use the cloud serial console or a rescue instance, mount the root disk, comment out the bad line, and boot again.

---

### Q25. Explain LVM. How would you extend a full logical volume?

**Answer (say this):** LVM adds a flexible layer between disks and filesystems. Physical volumes are disks or partitions initialised for LVM. They are pooled into a volume group, and from that pool I create logical volumes, which behave like partitions that I can resize. To extend a full volume, I first check if the volume group has free space with `vgs`. If not, I add a new disk with `pvcreate` and `vgextend`, or, in the cloud, I grow the existing disk and run `growpart` and `pvresize`. Then I run `lvextend -r -L +10G /dev/vg/lv`. The `-r` flag resizes the filesystem too, calling `resize2fs` for ext4 or `xfs_growfs` for XFS. All of this works online, without unmounting.

**Key points:**
- PV -> VG -> LV -> filesystem.
- Commands: `pvs`, `vgs`, `lvs`, `lvextend -r`.
- XFS can grow but cannot shrink.

**Follow-up:** How do you extend a disk that is not using LVM? Grow the cloud volume, run `growpart /dev/xvda 1`, then `resize2fs /dev/xvda1` for ext4 or `xfs_growfs /` for XFS.

---

### Q26. What is the difference between "free" and "available" memory?

**Answer (say this):** Linux uses spare RAM for the page cache, which keeps recently used file data in memory to make disk access faster. So on a healthy server the "free" column in `free -h` is often small, and that is normal; unused RAM is wasted RAM. The cache can be reclaimed quickly when applications need memory. The "available" column is the kernel's estimate of how much memory new applications can use without swapping, which is roughly free memory plus reclaimable cache. That is the number I watch and alert on, for example `MemAvailable` in `/proc/meminfo` or `node_memory_MemAvailable_bytes` in Prometheus. If available is low and swap activity is high, then I have real memory pressure.

**Key points:**
- `free -h`, `cat /proc/meminfo`.
- `buff/cache` is mostly reclaimable.
- Dropping caches (`echo 3 > /proc/sys/vm/drop_caches`) is almost never a real fix.

**Follow-up:** Which process uses the most memory? `ps -eo pid,rss,cmd --sort=-rss | head`; RSS is resident memory, but shared libraries are counted in each process, so totals can exceed RAM.

---

### Q27. What is swap, and should production servers use it?

**Answer (say this):** Swap is disk space used as an overflow for RAM. When memory is under pressure, the kernel moves rarely used memory pages to swap. It can prevent an immediate OOM kill, but disk is far slower than RAM, so heavy swapping, called thrashing, makes the whole system very slow. `vm.swappiness` controls how eagerly the kernel swaps; lower values prefer to keep application memory in RAM. Whether to use it depends on the workload. For general servers, a small swap gives a safety buffer. For latency-sensitive databases, low swappiness is common. Kubernetes nodes historically required swap to be disabled; newer Kubernetes versions support swap in a limited way, but many clusters still run without it to keep memory limits predictable.

**Key points:**
- `swapon --show`, `free -h`, `vmstat 1` (`si`/`so`).
- `sysctl vm.swappiness` (default usually 60).
- Swap file: `fallocate`, `chmod 600`, `mkswap`, `swapon`, plus fstab.

**Follow-up:** How do you know swapping is hurting performance right now? Non-zero and sustained `si`/`so` in `vmstat 1`, plus high I/O wait and slow response times.

---

### Q28. What is the OOM killer, and how do you investigate an OOM event?

**Answer (say this):** The OOM killer is the kernel's last-resort mechanism when it cannot find memory for an allocation. It calculates an `oom_score` for each process, mostly based on memory usage adjusted by `oom_score_adj`, and kills the highest one to keep the system alive. With cgroups, the same happens inside a container or service that hits its memory limit, and only processes in that cgroup are considered. To investigate, I check `dmesg -T` or `journalctl -k` for "Out of memory" or "oom-kill" messages, which show the killed process and memory details. In Kubernetes I look for `OOMKilled` and exit code 137. Then I decide whether the limit is too low or the app has a leak or an unbounded cache.

**Key points:**
- `/proc/<PID>/oom_score`, `oom_score_adj` (-1000 to 1000).
- systemd: `OOMScoreAdjust=`, `MemoryMax=`.
- JVM in containers: size heap with `-XX:MaxRAMPercentage`.

**Follow-up:** How do you protect a critical process like sshd from the OOM killer? Set a negative `oom_score_adj`, for example via `OOMScoreAdjust=-900` in its systemd unit; -1000 disables killing completely but should be used carefully.

---

### Q29. What is load average, and how do you interpret it?

**Answer (say this):** Load average is the average number of tasks that are either running or waiting to run on the CPU, plus, on Linux, tasks in uninterruptible sleep, which usually means waiting for disk or NFS I/O. It is shown as three numbers for 1, 5, and 15 minutes in `uptime` or `top`. I always compare it with the number of CPUs from `nproc`. On an 8-core server a load of 8 means fully used; 16 means tasks are queuing. The three numbers also show the trend: if the 1-minute value is much higher than the 15-minute value, the problem is starting now. Importantly, high load does not always mean high CPU; if CPU idle is high, I check I/O wait and D-state processes.

**Key points:**
- Counts R and D states.
- `cat /proc/loadavg`, `vmstat 1` (`r` and `b` columns).
- On VMs check `st` (steal) time too.

**Follow-up:** Is load 4 on a 4-core machine bad? Not by itself; it means fully busy with no queue, so I would check latency and trends before deciding.

---

### Q30. How does logrotate work, and what is the difference between `create` and `copytruncate`?

**Answer (say this):** logrotate runs daily, usually from a systemd timer or cron, and reads `/etc/logrotate.conf` plus files in `/etc/logrotate.d/`. For each log it can rotate by time or size, keep a number of old copies, compress them, and run scripts after rotation. With the default `create` method, it renames the current log to `app.log.1` and creates a new empty file. But the application still has the old file open, so I must tell it to reopen logs, usually with a reload or signal in `postrotate`. With `copytruncate`, logrotate copies the file and then truncates the original, so the app keeps writing to the same file without a reload. The downside is that a few lines written between copy and truncate can be lost.

**Key points:**
- Common options: `daily`, `rotate 7`, `compress`, `delaycompress`, `missingok`, `notifempty`, `maxsize`.
- Test: `logrotate -d` (dry run), `logrotate -f` (force).
- Forgetting the reload leads to deleted-but-open logs filling the disk.

**Follow-up:** Why use `delaycompress`? It leaves the most recent rotated file uncompressed, which helps if the app is still writing to it for a short time after rotation.

---

### Q31. How would you find the top 10 IP addresses in a web server access log?

**Answer (say this):** In the common and combined log formats the client IP is the first field, so I would use `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10`. awk prints the first column, the first sort groups identical IPs together, `uniq -c` counts each group, the second sort orders by count numerically in reverse, and head shows the top ten. The first sort is required because uniq only merges adjacent lines. I can extend the same pattern easily, for example only counting 5xx responses with `awk '$9 ~ /^5/ {print $1}'`, or counting paths with `$7`. If the log is behind a load balancer, I would check the `X-Forwarded-For` field instead, because the first field may be the proxy's IP.

**Key points:**
- `sort | uniq -c | sort -rn | head` is the classic pattern.
- Field numbers: `$1` IP, `$7` path, `$9` status, `$10` bytes in combined format.
- For gzipped logs use `zcat` or `zgrep`.

**Follow-up:** How would you count requests per minute? Extract the timestamp to the minute, for example `cut -d: -f2,3 access.log | sort | uniq -c`.

---
### Q32. How do you use find and xargs safely, for example to delete old files?

**Answer (say this):** To delete log files older than seven days, I would first preview with `find /var/log/myapp -type f -name "*.log" -mtime +7 -print`, check the list, and then replace `-print` with `-delete`. If I need another command, I use `-exec cmd {} +`, which passes many files at once, or pipe into xargs. The safe way with xargs is `find ... -print0 | xargs -0 -r cmd`, because null separators handle file names with spaces or newlines, and `-r` stops xargs from running the command when there is no input. I also add `-xdev` when searching from root, so find does not cross into other filesystems like network mounts. xargs with `-P` can run jobs in parallel, which is useful for compressing many files.

**Key points:**
- `-mtime +7` = modified more than 7 days ago.
- `-exec ... \;` runs once per file (slow); `-exec ... +` batches.
- Always quote patterns: `-name "*.log"`.

**Follow-up:** Why not `rm $(find ...)`? It breaks on spaces in names and can hit "Argument list too long" with many files.

---

### Q33. How does SSH key-based authentication work, and what are common reasons it fails?

**Answer (say this):** I generate a key pair with `ssh-keygen -t ed25519`. The private key stays on my machine, and the public key goes into `~/.ssh/authorized_keys` of the user on the server, for example with `ssh-copy-id`. When I connect, the server checks that my public key is authorised and asks the client to prove it has the matching private key by signing data; the private key never leaves my machine. The most common failures are wrong permissions, because sshd's StrictModes rejects keys if the home directory, `.ssh` folder, or `authorized_keys` is writable by others; the wrong user or key; and `PubkeyAuthentication` disabled. I debug with `ssh -v` on the client and the auth log or `journalctl -u ssh` on the server.

**Key points:**
- `~/.ssh` 700, `authorized_keys` 600, private key 600.
- Harden: `PermitRootLogin no`, `PasswordAuthentication no`; test with `sshd -t`.
- `known_hosts` protects against man-in-the-middle; a changed host key gives a loud warning.

**Follow-up:** What is a bastion or jump host, and how do you use it? It is a hardened entry server for a private network; I connect through it with `ssh -J bastion user@private-host` or `ProxyJump` in `~/.ssh/config`.

---

### Q34. Explain the cron syntax. Why might a script work manually but fail in cron?

**Answer (say this):** A crontab line has five time fields, minute, hour, day of month, month, and day of week, followed by the command. For example, `0 2 * * *` runs daily at 2 AM and `*/5 * * * *` runs every five minutes. When a script works by hand but not in cron, it is almost always the environment. Cron runs with a minimal PATH, usually just `/usr/bin:/bin`, it does not load my `.bashrc` or profile, and it starts in the home directory. So commands are not found or relative paths break. Other causes are a missing execute bit, the percent sign, which cron treats as a newline unless escaped, and time zone differences. I fix it with absolute paths, by setting PATH in the crontab, and by redirecting output to a log.

**Key points:**
- `crontab -e`, `crontab -l`; system jobs in `/etc/cron.d/` include a user field.
- Logs: `/var/log/syslog` (Ubuntu) or `/var/log/cron` (RHEL), or `journalctl -u cron`.
- Always add `>> /var/log/job.log 2>&1`.

**Follow-up:** Why might you choose a systemd timer instead of cron? Timers log to the journal automatically, support dependencies and resource limits, and can catch up missed runs with `Persistent=true`.

---

### Q35. How do environment variables work, and what is the difference between .bashrc and .bash_profile?

**Answer (say this):** Environment variables are key-value pairs that a process passes to its children. If I set `VAR=value` it is only a shell variable; `export VAR` makes it part of the environment for child processes. Children get a copy and cannot change the parent's environment. `.bash_profile`, or `.profile`, is read by login shells, for example when I SSH into a server. `.bashrc` is read by interactive non-login shells, like a new terminal tab. Usually `.bash_profile` sources `.bashrc` so both behave the same. For services, none of these files are read, so in systemd I use `Environment=` or `EnvironmentFile=`. In containers and Kubernetes, configuration is passed as environment variables, which follows the twelve-factor app approach.

**Key points:**
- `export`, `env`, `printenv`, `unset`.
- Running process: `cat /proc/<PID>/environ | tr '\0' '\n'`.
- `sudo` resets the environment by default; `sudo -E` keeps it if allowed.

**Follow-up:** Is it safe to keep secrets in environment variables? It is common but not perfect: they can leak through logs, crash dumps, or `/proc`, so I prefer a secret manager or mounted files with strict permissions for sensitive values.

---

### Q36. Describe the Linux boot process.

**Answer (say this):** First, the firmware, UEFI on modern machines or legacy BIOS, runs hardware checks and finds a boot loader. The boot loader, usually GRUB2, loads the kernel and the initramfs into memory and passes kernel parameters. The kernel initialises CPU, memory, and drivers, then uses the initramfs, which is a small temporary root filesystem containing the drivers and tools needed to find the real root disk, for example for LVM or encryption. After the real root is mounted, the kernel starts PID 1, which is systemd. systemd mounts filesystems from fstab, starts services in parallel according to dependencies, and reaches the default target, usually `multi-user.target` on servers. Then login prompts and SSH become available.

**Key points:**
- `systemd-analyze blame` / `critical-chain` for slow boots.
- `cat /proc/cmdline` shows kernel parameters.
- Rescue: `systemd.unit=rescue.target` or `emergency.target` on the kernel command line.

**Follow-up:** What is the initramfs for? It contains early user-space tools and drivers so the kernel can mount the real root filesystem when it is on LVM, RAID, encrypted disks, or needs special storage drivers.

---

### Q37. How do namespaces and cgroups relate to containers?

**Answer (say this):** A container is not a virtual machine; it is a normal Linux process with two kernel features applied. Namespaces provide isolation, so the process has its own view of the system: its own process tree with the PID namespace, its own network interfaces and IPs with the network namespace, its own mounts, hostname, IPC, and user mappings. Cgroups provide resource control and accounting: they limit how much CPU, memory, I/O, and how many processes the group can use. When I set `--memory` or `--cpus` in Docker, or resource limits in Kubernetes, the runtime writes those values into cgroup files. Modern systems use cgroup v2. Because all containers share the host kernel, a kernel vulnerability can affect every container on that host.

**Key points:**
- Namespaces: pid, net, mnt, uts, ipc, user, cgroup, time.
- cgroup v2 check: `stat -fc %T /sys/fs/cgroup` returns `cgroup2fs`.
- Tools: `lsns`, `nsenter`, `unshare`, `systemd-cgtop`.

**Follow-up:** How can you debug a container's network from the host? Find the container's PID and use `nsenter -t <PID> -n` to run host tools like `ip` or `ss` inside its network namespace.

---

### Q38. What is strace, and when would you use it?

**Answer (say this):** strace traces the system calls a process makes, so I can see exactly what the program asks the kernel to do: which files it opens, which network connections it makes, what it reads and writes, and which calls fail with which error. I use it when an application fails or hangs without useful logs. For example, `strace -f -e trace=openat ./app` quickly shows a missing configuration file with ENOENT, or a permission problem with EACCES. I can attach to a running process with `strace -p PID` to see if it is stuck on a read, a lock, or a network connect. `strace -c` gives a summary of syscall counts and time. I am careful in production because strace adds significant overhead.

**Key points:**
- `-f` follow children, `-e trace=network|file`, `-T` time per call, `-o file`.
- Common errors: ENOENT (missing), EACCES (permission), ECONNREFUSED, ETIMEDOUT.
- Lower-overhead alternatives: `perf`, eBPF tools like `bpftrace`.

**Follow-up:** How do you use strace for a process inside a container? Run strace from the host against the container's host PID (needs root), or run a debug container that shares the target's PID namespace with the needed capabilities.

---

### Q39. An application logs "Too many open files". What does it mean and how do you fix it?

**Answer (say this):** It means the process reached its limit of open file descriptors, and on Linux sockets count as files too, so busy web servers and databases hit this under load. First I check the actual limit of the running process with `cat /proc/<PID>/limits` and the current count with `ls /proc/<PID>/fd | wc -l`. If the limit is simply too low, like the default 1024, I raise it in the right place: for a systemd service with `LimitNOFILE=65536` in the unit, then daemon-reload and restart; for login sessions in `/etc/security/limits.conf`; and for containers with the runtime's ulimit settings. But I also check for a descriptor leak: if the count keeps growing without traffic increasing, the app is not closing files or connections.

**Key points:**
- `ulimit -n` (soft), `ulimit -Hn` (hard).
- `limits.conf` does not apply to systemd services.
- System-wide max: `sysctl fs.file-max`; check `/proc/sys/fs/file-nr`.

**Follow-up:** How do you see what files are open? `lsof -p <PID>` lists them, and grouping by type or path shows whether they are sockets, log files, or something leaking.

---
## Troubleshooting scenarios

### Q40. Scenario: You get an alert that the root filesystem is 100% full. What do you do?

**Answer (say this):** First I confirm with `df -h` which filesystem is full, and I also run `df -i`, because inode exhaustion gives the same error. Then I find what is using the space with `du -xh --max-depth=1 /` and drill down, usually into `/var/log`, `/var/lib/docker`, or `/tmp`. I look for large or fast-growing files with `find / -xdev -size +500M`. I also run `lsof +L1` to catch deleted files still held open. For quick relief I use safe actions: truncate a huge active log instead of deleting it, vacuum the journal, clean the package cache, or prune unused Docker images if I understand the impact. After the system is stable, I fix the root cause, such as missing logrotate or a debug log level, and adjust monitoring.

**Key points:**
- Never `rm` an active log; use `truncate -s 0 file`.
- `journalctl --vacuum-size=500M`, `apt clean`/`dnf clean all`, `docker system df`.
- Alert earlier, for example at 80% and on growth rate.

**Follow-up:** Why do some services fail completely when the disk is full? Databases, journald, and many apps cannot write data, PID files, or temp files, so they crash or go read-only; SSH logins can fail too.

---

### Q41. Scenario: df shows the disk 95% full, but du only finds 40% used. Why?

**Answer (say this):** The most common reason is a file that was deleted while a process still has it open. Deleting only removes the name; the space is released when the last file descriptor is closed. du cannot see the file because it has no name, but df still counts the blocks. I confirm with `lsof +L1`, which lists open files with a link count of zero, and look for "(deleted)". To fix it, I either restart or reload the process that holds the file, or, if I cannot restart, I truncate it through `/proc/<PID>/fd/<FD>`. The usual cause is someone running `rm` on a big log, or logrotate without a proper reload. A second possible cause is data hidden under a mount point, which I can check with a bind mount.

**Key points:**
- `lsof +L1` or `ls -l /proc/*/fd 2>/dev/null | grep deleted`.
- Fix: `systemctl reload app` or `: > /proc/<PID>/fd/<FD>`.
- Also check ext4 reserved blocks (5% by default).

**Follow-up:** How do you prevent this? Use logrotate with `postrotate` reload or `copytruncate`, and train the team to truncate, not delete, active logs.

---

### Q42. Scenario: An application fails with "No space left on device", but df -h shows 30% free. What is wrong?

**Answer (say this):** If there is free space but writes fail, I immediately check inodes with `df -i`. Very likely the filesystem has used all its inodes because something created a huge number of small files, like session files, cache entries, a mail queue, or temporary files from a buggy job. I find the directory with the most files using something like `find /var -xdev -type f | cut -d/ -f2-4 | sort | uniq -c | sort -rn | head`. Then I clean up with `find ... -delete`, because `rm *` will fail with "Argument list too long". Other less common causes are a full quota for that user, or the error coming from a different filesystem, like `/tmp` being a small tmpfs. Long term, I add cleanup for those files.

**Key points:**
- `df -i` shows IUse%.
- Check quotas (`quota -u user`) and which mount the app writes to.
- XFS allocates inodes dynamically; ext4 has a fixed count.

**Follow-up:** Could a Docker host show this? Yes, overlay layers with many small files can exhaust inodes on `/var/lib/docker`; `docker system prune` and a dedicated volume help.

---

### Q43. Scenario: Users report the server is very slow. How do you troubleshoot?

**Answer (say this):** I follow a structured approach instead of guessing. I run `uptime` to see the load average and its trend, and compare it with `nproc`. Then `top` to see CPU breakdown: high user time points to application work, high system time to kernel or syscall work, high iowait to disk, and high steal to the hypervisor. `vmstat 1` shows the run queue, blocked processes, and swap activity. If disk looks involved, `iostat -xz 1` shows latency and utilisation per device, and `pidstat -d` shows which process does the I/O. I check `free -h` and `dmesg -T` for OOM or hardware errors. Once I know which resource is saturated, I find the process responsible and then fix or scale.

**Key points:**
- USE method: utilization, saturation, errors for CPU, memory, disk, network.
- Ignore the first line of `vmstat`/`iostat` (since boot).
- Check recent changes: deploys, cron jobs, traffic spikes.

**Follow-up:** What if all local metrics look fine? The slowness may be external, like a slow database, DNS, or network latency, so I check application logs, connection times with `curl -w`, and dependencies.

---

### Q44. Scenario: Load average is 30 on an 8-core server, but CPU usage is only 10%. What is happening?

**Answer (say this):** On Linux, load average counts not only runnable tasks but also tasks in uninterruptible sleep, the D state, which normally means they are waiting for I/O. So high load with low CPU usage points to I/O problems, not CPU. I check `top` for high iowait, then list D-state processes with `ps -eo stat,pid,cmd | awk '$1 ~ /^D/'`. Next I run `iostat -xz 1` to see if a disk has high await and utilisation, for example a cloud volume hitting its IOPS limit. A very common cause is a hung NFS or network storage mount, where processes block forever on it. I check `dmesg` for storage errors and `mount` for network filesystems, and fix the storage issue or the mount.

**Key points:**
- Load = R + D states.
- D-state processes cannot be killed until I/O returns.
- Cloud disks: check IOPS/throughput limits and burst credits.

**Follow-up:** How do you find what a D-state process is waiting on? `cat /proc/<PID>/stack` (as root) or `cat /proc/<PID>/wchan` shows the kernel function it is blocked in, like an NFS or block I/O wait.

---

### Q45. Scenario: An application keeps restarting, and you see exit code 137. How do you investigate?

**Answer (say this):** Exit code 137 means 128 plus 9, so the process was killed by SIGKILL. The most common cause is the OOM killer. On a host I check `dmesg -T | grep -i -E "oom|killed process"` or `journalctl -k` to confirm and see the memory numbers. In Kubernetes, `kubectl describe pod` shows the last state as `OOMKilled`. Then I compare the memory limit with real usage over time in monitoring. If usage grows steadily until the kill, it is likely a memory leak; if it spikes, maybe a large request or batch job. Fixes are to raise the limit if it is simply too small, tune the runtime, for example the JVM heap to fit inside the container limit, or fix the leak.

**Key points:**
- 137 = SIGKILL (often OOM); 143 = SIGTERM.
- 137 without an OOM message can be a manual `kill -9` or a failed liveness probe followed by SIGKILL.
- systemd: `systemctl status` shows `status=9/KILL` and "oom-kill" in the result.

**Follow-up:** What is the difference between a container OOM and a node OOM? A container OOM happens when the cgroup hits its own limit; a node OOM happens when the whole host runs out of memory and the kernel may kill any process, including system ones.

---

### Q46. Scenario: After a deployment, a systemd service fails to start. Walk me through your debugging.

**Answer (say this):** I start with `systemctl status myapp` to see the state, the exit code, and the last log lines. Then `journalctl -xeu myapp` for the full error. The exit status often points straight to the cause: 203/EXEC means the ExecStart path is wrong or not executable, 217/USER means the user does not exist, and 200/CHDIR means the working directory is missing. If the app starts and dies, I look at its own errors: a bad config, which I test with the app's check command like `nginx -t`, a port already in use, which I check with `ss -tulpn`, or permission problems on files and folders. I confirm `daemon-reload` was run if the unit changed, and if needed I run the ExecStart command by hand as the service user.

**Key points:**
- `systemctl cat myapp` shows the effective unit plus overrides.
- `sudo -u svcuser /path/to/cmd` reproduces it outside systemd.
- On RHEL, check SELinux denials with `ausearch -m avc -ts recent`.

**Follow-up:** How would you roll back quickly? Switch the release symlink or redeploy the previous artifact, restart the service, verify health, and then debug the failed version offline.

---

### Q47. Scenario: You cannot SSH into a production server. What do you check?

**Answer (say this):** I first find out how it fails. With `ssh -v` I can see if it is a timeout, connection refused, or an authentication failure. A timeout usually means network: the security group, firewall, routing, or the server is down, so I test with `nc -zv host 22` and check the cloud console for instance health. Connection refused means the host is reachable but sshd is not listening, maybe crashed or a bad config after a change. Authentication failures point to keys, the wrong user, or file permissions. If I cannot get in at all, I use the cloud serial console or a session manager agent. On the server I check `systemctl status ssh`, the auth log, disk space, because a full disk can break logins, and memory or process limits.

**Key points:**
- Timeout = network; refused = no listener; denied = auth.
- Always test `sshd -t` and keep one session open when changing sshd config.
- Alternative access: serial console, AWS SSM Session Manager, out-of-band management.

**Follow-up:** What if the server is up but extremely overloaded? SSH may time out during key exchange; the console or monitoring helps identify the runaway process, and as a last resort a controlled reboot may be needed after capturing evidence.

---

### Q48. Scenario: A server did not come back after a reboot. How do you approach it?

**Answer (say this):** I get console access first, through the cloud serial console, the hypervisor console, or out-of-band management, because I need to see which boot stage failed. If it stops at GRUB or shows a kernel panic, it could be a bad kernel update, so I boot the previous kernel from the GRUB menu. If it drops into emergency mode, the most common cause is a bad `/etc/fstab` entry, like a wrong UUID or a detached disk without `nofail`; I fix or comment out the line and continue the boot. If the system boots but the app is not running, the service probably was not enabled. Afterwards I use `journalctl -b -1` to read the previous boot's logs and find the root cause.

**Key points:**
- Check with `systemctl --failed` and `journalctl -b -p err`.
- Prevent: `findmnt --verify`, `nofail`, test reboots in staging, keep old kernels.
- If no console: detach the root volume, attach to a rescue VM, and fix files there.

**Follow-up:** How do you get to a root shell if the system will not boot normally? Add `systemd.unit=rescue.target` or `emergency.target` to the kernel command line in GRUB, or use `init=/bin/bash` as a last resort.

---

### Q49. Scenario: A script fails with "Permission denied" even though its permissions are 755. What could be the cause?

**Answer (say this):** I check a few layers. First, every directory in the path must allow execute for that user, so I run `namei -l /full/path/script.sh`. Second, the filesystem may be mounted with `noexec`, which is common for `/tmp` and some data volumes; `findmnt -T /path` shows the options. Third, the shebang may point to an interpreter that does not exist or is not executable, or the file may have Windows line endings, which gives a confusing "bad interpreter" error. Fourth, on RHEL-family systems SELinux may block it even with correct permissions, so I check `ausearch -m avc -ts recent` and fix labels with `restorecon`. On Ubuntu I check AppArmor. Finally, in containers, the user ID may differ from what I expect.

**Key points:**
- `namei -l`, `findmnt -T`, `getenforce`, `ls -Z`.
- `file script.sh` shows "with CRLF line terminators"; fix with `dos2unix` or `sed -i 's/\r$//'`.
- Do not "fix" it with 777 or by disabling SELinux.

**Follow-up:** How do you run a script on a `noexec` mount without changing the mount? Call the interpreter directly, like `bash script.sh`, although the better fix is to place executables on a proper filesystem.

---

### Q50. Scenario: A process appears to be hung and is not responding. How do you investigate before restarting it?

**Answer (say this):** Before I restart, I try to capture evidence so the problem does not just come back. I check its state with `ps -o pid,stat,wchan:30,cmd -p PID`. If it is in D state, it is waiting on I/O, so I look at disks and network mounts. If it is sleeping, I attach `strace -p PID` to see which system call it is blocked in, for example a `connect` to an unreachable database, a `futex` lock, or a `read` on a socket. `lsof -p PID` shows its open files and connections. For Java I take a thread dump with `jcmd PID Thread.print`, and for other runtimes I use their equivalent. I also check CPU with `top -H -p PID` for a busy loop. Then I restart and create a follow-up to fix the root cause.

**Key points:**
- `strace -f -p PID -T` shows where time is spent.
- `cat /proc/PID/stack` (root) for kernel-side waits.
- Capture logs, thread dumps, and metrics before restarting.

**Follow-up:** What if strace shows a `futex` wait forever? That usually means a thread is waiting on a lock, possibly a deadlock, so an application-level thread dump is needed to see which threads hold which locks.

---

**Back to module index:** [README.md](README.md) | **Next topic:** [../02-Networking/](../02-Networking/)
