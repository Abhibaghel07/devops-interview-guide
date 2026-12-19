# Linux Concepts for DevOps

Each concept is explained one at a time, from basic to advanced. Type every example in your own Linux environment.

Format for each concept:
- **In simple words** - a short, plain explanation
- **How it works** - the key mechanics
- **Example** - commands you can run
- **Why it matters in DevOps** - how it connects to other topics

## Table of contents

1. [Foundations](#part-1-foundations)
2. [Filesystem and files](#part-2-filesystem-and-files)
3. [Permissions, users, and security](#part-3-permissions-users-and-security)
4. [Processes](#part-4-processes)
5. [Services and packages](#part-5-services-and-packages)
6. [Storage](#part-6-storage)
7. [Memory and CPU](#part-7-memory-and-cpu)
8. [Logs](#part-8-logs)
9. [Text processing](#part-9-text-processing)
10. [Remote access, scheduling, environment](#part-10-remote-access-scheduling-and-environment)
11. [Boot and kernel features](#part-11-boot-process-and-kernel-features)
12. [Performance troubleshooting](#part-12-performance-troubleshooting)

---

## Part 1: Foundations

### What is Linux

**In simple words:** Linux is a free, open-source operating system. Strictly, "Linux" is only the kernel, but people use the word for the whole system (kernel + tools + package manager).

**How it works:**
- The kernel was first released in 1991 and is released under the GPLv2 license.
- A full "Linux system" = Linux kernel + GNU tools (ls, cp, bash) + init system (systemd) + package manager + applications.
- It is multi-user and multi-tasking: many users and many programs run at the same time.
- "Everything is a file": devices, processes, and settings are shown as files.

**Example:**
```bash
uname -a          # kernel name, version, architecture
cat /etc/os-release   # which distribution and version
```

**Why it matters in DevOps:** Most cloud VMs, all Kubernetes nodes (almost always), and most container images are Linux. Docker containers share the host's Linux kernel, so container behaviour is Linux behaviour.

### The kernel

**In simple words:** The kernel is the core of the operating system. It is like a building manager: programs ask it for resources (memory, CPU time, disk, network), and it decides who gets what.

**How it works:**
- Runs in **kernel space** (full hardware access). Normal programs run in **user space** (limited access).
- Programs talk to the kernel with **system calls** (syscalls), for example `open()`, `read()`, `write()`, `fork()`, `execve()`.
- Main jobs: process scheduling, memory management, device drivers, filesystems, networking, security.
- Can load extra code at runtime as **kernel modules** (`lsmod`, `modprobe`).

**Example:**
```bash
uname -r              # kernel version, e.g. 6.8.0-45-generic
lsmod | head          # loaded kernel modules
sudo dmesg | tail     # kernel messages (hardware, OOM, disk errors)
```

**Why it matters in DevOps:** Containers are built from kernel features (namespaces and cgroups). eBPF-based tools (Cilium, Falco) run inside the kernel. Kernel version can decide whether a feature works (for example, cgroup v2).

### The shell

**In simple words:** The shell is a program that reads your commands and asks the kernel to run them. It is like a translator between you and the operating system.

**How it works:**
- Common shells: `bash` (default on most servers), `sh`/`dash` (minimal, used for scripts), `zsh`.
- The shell expands wildcards (`*.log`), variables (`$HOME`), and handles pipes (`|`) and redirection (`>`, `>>`, `2>`).
- A **terminal** is the window; the **shell** is the program inside it.
- Each command returns an **exit code**: `0` = success, non-zero = failure. Check with `echo $?`.

**Example:**
```bash
echo $SHELL               # your login shell
ls /nope; echo $?         # prints a non-zero exit code (2)
ls /etc > out.txt 2>&1    # stdout and stderr both into out.txt
cat /etc/passwd | wc -l   # pipe output of one command into another
```

**Why it matters in DevOps:** CI/CD pipelines, Dockerfile `RUN` lines, and Kubernetes container commands are all shell commands. Exit codes decide if a pipeline step passes or fails. See the Scripting topic.

### Linux distributions

**In simple words:** A distribution ("distro") is a packaged version of Linux: the kernel plus a chosen set of tools, a package manager, and default settings.

**How it works:**

| Family | Examples | Package format / tool |
|--------|----------|----------------------|
| Debian | Debian, Ubuntu | `.deb` / `apt` |
| Red Hat | RHEL, Rocky Linux, AlmaLinux, Fedora, Amazon Linux 2023 | `.rpm` / `dnf` (older: `yum`) |
| Alpine | Alpine Linux | `.apk` / `apk` (uses musl libc, very small) |
| SUSE | SLES, openSUSE | `.rpm` / `zypper` |

- **LTS** (Long Term Support) releases get security fixes for many years, for example Ubuntu 22.04 and 24.04.

**Example:**
```bash
cat /etc/os-release
```

**Why it matters in DevOps:** You choose base images for containers (`ubuntu`, `debian-slim`, `alpine`, distroless). Commands in scripts and Ansible roles differ by family (`apt` vs `dnf`). Alpine uses musl, which can break some compiled binaries.

### Command structure and getting help

**In simple words:** Most commands follow the pattern `command [options] [arguments]`. Built-in help tells you how to use any command.

**How it works:**
- Short options use one dash (`-l`), long options use two (`--all`). Short options can be combined (`-la`).
- `man <cmd>` opens the manual page. `<cmd> --help` prints short help. `type <cmd>` shows if it is a builtin, alias, or file.
- `which <cmd>` shows the path of the program that will run.

**Example:**
```bash
ls -la /etc
man ls          # press q to quit, /word to search
type cd         # cd is a shell builtin
which python3
```

**Why it matters in DevOps:** You will meet unknown commands on unknown servers every week. Reading help quickly is faster than searching the internet.

---

## Part 2: Filesystem and files

### Filesystem Hierarchy Standard (FHS)

**In simple words:** Linux has one tree of folders starting at `/` (root). Every disk, USB drive, or network share is attached somewhere in this one tree. The FHS defines what goes where.

**How it works:**

| Path | What lives there |
|------|------------------|
| `/` | Root of the whole tree |
| `/etc` | System-wide configuration files (text). Example: `/etc/ssh/sshd_config`, `/etc/fstab` |
| `/var` | Variable data that grows: logs (`/var/log`), caches, spool, databases, Docker data (`/var/lib/docker`) |
| `/proc` | Virtual filesystem made by the kernel. Live info about processes and the kernel. Uses no disk space |
| `/sys` | Virtual filesystem for devices and kernel settings |
| `/home` | Home folders of normal users (`/home/alice`) |
| `/root` | Home folder of the root user |
| `/opt` | Optional, third-party software installed as one bundle |
| `/tmp` | Temporary files. Often cleaned at reboot; may be `tmpfs` (in RAM) |
| `/usr` | Installed programs and libraries (`/usr/bin`, `/usr/lib`) - read-mostly |
| `/bin`, `/sbin` | Essential commands. On modern distros they are symlinks to `/usr/bin`, `/usr/sbin` |
| `/dev` | Device files (`/dev/sda`, `/dev/null`) |
| `/boot` | Kernel and bootloader files |
| `/mnt`, `/media` | Mount points for temporary or removable storage |
| `/run` | Runtime data since last boot (PID files, sockets); a tmpfs |

**Example:**
```bash
ls /
cat /proc/cpuinfo | grep "model name" | head -1
cat /proc/meminfo | head -3
ls /proc/1/           # info about process with PID 1
```

**Why it matters in DevOps:** You need to know where config (`/etc`), logs (`/var/log`), and app data (`/var/lib`) live to troubleshoot. A full `/var` is one of the most common production incidents. Kubernetes and Docker store data under `/var/lib`.

### Absolute and relative paths

**In simple words:** An absolute path starts from `/` and works from anywhere. A relative path starts from where you are now.

**How it works:**
- `.` = current directory, `..` = parent directory, `~` = your home directory, `-` (with `cd`) = previous directory.
- `/etc/nginx/nginx.conf` is absolute. `nginx/nginx.conf` is relative.

**Example:**
```bash
pwd             # print working directory
cd /var/log     # absolute
cd ..           # now in /var
cd -            # back to /var/log
cd ~            # home
```

**Why it matters in DevOps:** Scripts run by cron or systemd do not start in your home folder. Use absolute paths in scripts, cron jobs, and unit files to avoid "file not found" errors.

### Navigation and file commands

**In simple words:** A small set of commands lets you move around, look at files, and change them.

**How it works:**

| Task | Command |
|------|---------|
| List files (long, hidden, human sizes) | `ls -lah` |
| Change directory | `cd /path` |
| Create directory (with parents) | `mkdir -p a/b/c` |
| Create empty file / update time | `touch file` |
| Copy (recursive, keep attributes) | `cp -a src dst` |
| Move or rename | `mv old new` |
| Delete file / folder | `rm file`, `rm -r dir` |
| View file | `cat`, `less`, `head -n 20`, `tail -n 20` |
| Follow a growing log | `tail -f file` (`tail -F` survives log rotation) |
| File type | `file name` |
| Tree view | `tree` (may need install) |

**Example:**
```bash
mkdir -p ~/demo/logs && cd ~/demo
echo "hello" > a.txt
cp a.txt b.txt && mv b.txt logs/
ls -lah logs/
tail -n 5 /var/log/syslog 2>/dev/null || sudo journalctl -n 5
```

**Why it matters in DevOps:** These commands are used in every script, Dockerfile, and incident. `rm -rf` with a wrong variable (for example `rm -rf $DIR/` when `DIR` is empty) can delete the whole system; always quote and check variables.

### Links: hard links and symbolic links

**In simple words:** A symbolic link (symlink) is a shortcut that points to a path. A hard link is a second name for the same file data.

**How it works:**
- Every file's data is described by an **inode**. A filename is just a pointer to an inode.
- Hard link: another name pointing to the same inode. Works only on the same filesystem; cannot link directories. Data is deleted only when the last link is removed.
- Symlink: a small file that contains a path. Can cross filesystems. Breaks ("dangling") if the target is deleted.

**Example:**
```bash
echo data > orig.txt
ln orig.txt hard.txt          # hard link
ln -s orig.txt soft.txt       # symlink
ls -li                        # -i shows inode numbers; hard.txt has same inode
rm orig.txt
cat hard.txt                  # still works
cat soft.txt                  # error: No such file or directory
```

**Why it matters in DevOps:** Release tools often deploy to `/opt/app/releases/v42` and point a symlink `/opt/app/current` to it, so rollback is just changing the symlink. Understanding inodes also explains "disk full but df shows free space" problems.

### Redirection and pipes

**In simple words:** Redirection sends a command's output to a file. A pipe sends one command's output into another command's input.

**How it works:**
- Three standard streams: **stdin (0)**, **stdout (1)**, **stderr (2)**.
- `>` overwrite, `>>` append, `2>` redirect errors, `2>&1` send errors to the same place as output, `&>` both (bash).
- `|` connects stdout of the left to stdin of the right.
- `/dev/null` is a "black hole" that discards anything written to it.
- `tee` writes to a file and to the screen at the same time.

**Example:**
```bash
find / -name "*.conf" 2>/dev/null | head
echo "line" | tee -a app.log
some_command > out.log 2>&1
```

**Why it matters in DevOps:** Log handling in containers relies on stdout/stderr (Docker and Kubernetes collect them). Cron jobs need output redirected or it may be lost. Pipes are the base of all text processing.

---

## Part 3: Permissions, users, and security

### Users and groups

**In simple words:** Every process and every file belongs to a user and a group. Linux uses numbers (UID, GID) internally; names are just labels.

**How it works:**
- `root` has UID 0 and can do almost anything.
- System/service users (for example `www-data`, `nginx`) usually have UIDs below 1000 and no login shell.
- Normal users usually start at UID 1000.
- Files: `/etc/passwd` (users), `/etc/shadow` (password hashes, root-only), `/etc/group` (groups).
- A user has one **primary group** and can have many **supplementary groups**.

**Example:**
```bash
id                      # your UID, GID, groups
sudo useradd -m -s /bin/bash devuser   # -m creates home dir
sudo passwd devuser
sudo groupadd devops
sudo usermod -aG devops devuser        # -a is important: append, do not replace
getent passwd devuser
sudo userdel -r devuser                # -r removes home dir
```

**Why it matters in DevOps:** Run applications as a non-root service user (least privilege). In containers, set `USER` in the Dockerfile; Kubernetes `runAsUser`/`runAsNonRoot` use the same UID idea. Adding a user to the `docker` group effectively gives root access.

### sudo

**In simple words:** `sudo` lets an allowed user run one command as root (or another user), with logging, without sharing the root password.

**How it works:**
- Rules are in `/etc/sudoers` and `/etc/sudoers.d/*`. Always edit with `visudo` (it checks syntax; a broken sudoers file can lock you out).
- On Ubuntu, members of group `sudo` are admins; on RHEL family, group `wheel`.
- `sudo -i` opens a root login shell; `sudo -u postgres psql` runs as another user.
- Usage is logged (journal, `/var/log/auth.log` or `/var/log/secure`).

**Example:**
```bash
sudo -l                                  # what am I allowed to run
sudo visudo -f /etc/sudoers.d/deploy
# Line inside the file:
# deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp
```

**Why it matters in DevOps:** CI/CD deploy users often need limited sudo (only restart one service). Giving `NOPASSWD: ALL` is a security risk. Configuration tools like Ansible use `become` which uses sudo.

### File permissions (rwx)

**In simple words:** Every file has three sets of permissions: for the **owner (u)**, the **group (g)**, and **others (o)**. Each set says whether you can **read (r)**, **write (w)**, or **execute (x)**.

**How it works:**
- `ls -l` shows something like `-rwxr-x--- 1 alice devops 1200 Jan 1 file.sh`.
  - First char: type (`-` file, `d` directory, `l` symlink).
  - Then `rwx` (owner), `r-x` (group), `---` (others).
- Meaning for files: r = read content, w = change content, x = run as program.
- Meaning for directories: r = list names, w = create/delete/rename entries inside, x = enter (`cd`) and access files inside.
- Deleting a file depends on **write permission on the directory**, not on the file.
- Root bypasses most permission checks.

**Example:**
```bash
ls -l /etc/passwd /etc/shadow
# -rw-r--r-- root root /etc/passwd   (everyone can read)
# -rw-r----- root shadow /etc/shadow (only root and group shadow)
```

**Why it matters in DevOps:** "Permission denied" is one of the most common errors in deployments, mounted volumes, and CI agents. SSH refuses keys with loose permissions.

### chmod: numeric and symbolic modes

**In simple words:** `chmod` changes permissions. You can use numbers (fast) or letters (clear).

**How it works:**
- Numbers: r = 4, w = 2, x = 1. Add them for each of owner, group, others.

| Number | Permission | Common use |
|--------|-----------|-----------|
| 755 | rwxr-xr-x | Scripts, directories, binaries |
| 644 | rw-r--r-- | Normal files, config |
| 600 | rw------- | Private keys, secrets |
| 700 | rwx------ | `~/.ssh` directory, private dirs |
| 640 | rw-r----- | Config readable by a service group |
| 777 | rwxrwxrwx | Almost never correct; a security risk |

- Symbolic: `u`,`g`,`o`,`a` (all) + `+`,`-`,`=` + `r`,`w`,`x`.
- `-R` applies recursively. Capital `X` adds execute only to directories (and files already executable).

**Example:**
```bash
chmod 755 deploy.sh
chmod u+x,g-w,o= script.sh     # owner add x, group remove w, others none
chmod 600 ~/.ssh/id_ed25519
chmod -R u=rwX,g=rX,o= /srv/app   # safe recursive: dirs get x, files do not
```

**Why it matters in DevOps:** Docker `COPY` keeps file modes; a script without `x` gives "permission denied" in the container entrypoint. Kubernetes Secret volumes use `defaultMode` (for example `0400`) which is the same octal idea.

### chown and chgrp

**In simple words:** `chown` changes who owns a file (user and/or group). Only root can give files to another user.

**How it works:**
- `chown user file`, `chown user:group file`, `chown :group file` (same as `chgrp group file`).
- `-R` recursive.
- Ownership is stored as UID/GID numbers. If the user does not exist on another system, `ls` shows the number.

**Example:**
```bash
sudo chown -R www-data:www-data /var/www/html
sudo chown :devops report.txt
ls -ln report.txt     # -n shows numeric UID/GID
```

**Why it matters in DevOps:** Docker bind mounts and Kubernetes volumes often have UID mismatches: the container runs as UID 1000 but the host folder is owned by root. Fix with `chown` or Kubernetes `fsGroup`.

### umask

**In simple words:** umask is a "mask" that removes permissions from new files and directories by default.

**How it works:**
- Base permissions: files start at 666, directories at 777. The umask bits are removed.
- umask `022` gives files 644 and directories 755 (common default).
- umask `027` gives files 640 and directories 750 (more secure).
- umask `077` gives files 600 and directories 700 (private).
- Set per shell (`umask 027`), in shell profiles, or in systemd units (`UMask=0027`).

**Example:**
```bash
umask              # show current, e.g. 0022
umask 077
touch secret.txt && mkdir secretdir
ls -ld secret.txt secretdir    # -rw------- and drwx------
```

**Why it matters in DevOps:** If an app creates files other users can read, secrets may leak. Hardening guides (CIS benchmarks) often require umask 027.

### Special permissions: SUID, SGID, sticky bit

**In simple words:** Three extra permission bits change how files run or how shared directories behave.

**How it works:**

| Bit | Number | On a file | On a directory | Shows as |
|-----|--------|-----------|----------------|----------|
| SUID | 4000 | Program runs with the **file owner's** rights (often root) | (no common effect) | `s` in owner x position |
| SGID | 2000 | Program runs with the file's group rights | New files inherit the **directory's group** | `s` in group x position |
| Sticky | 1000 | (no effect on modern Linux) | Users can delete **only their own** files | `t` in others x position |

- Capital `S` or `T` means the special bit is set but the underlying `x` is not.

**Example:**
```bash
ls -l /usr/bin/passwd      # -rwsr-xr-x  (SUID: normal users can update /etc/shadow)
ls -ld /tmp                # drwxrwxrwt  (sticky)
sudo mkdir /srv/shared && sudo chgrp devops /srv/shared
sudo chmod 2775 /srv/shared   # SGID: new files belong to group devops
find / -perm -4000 -type f 2>/dev/null   # audit SUID files
```

**Why it matters in DevOps:** SUID binaries are a classic privilege escalation path; security scans list them. SGID directories make team-shared folders work. The sticky bit is why users cannot delete each other's files in `/tmp`.

### Access Control Lists (ACLs)

**In simple words:** ACLs let you give permissions to extra specific users or groups, beyond the single owner and group.

**How it works:**
- Tools: `getfacl` (read) and `setfacl` (write). Package is usually `acl`.
- `ls -l` shows a `+` at the end of permissions when ACLs exist.
- A **mask** limits the maximum permissions of named users/groups.
- **Default ACLs** on a directory are inherited by new files inside it.

**Example:**
```bash
setfacl -m u:jenkins:rx /srv/app          # give user jenkins read+execute
setfacl -m g:auditors:r /var/log/app.log
setfacl -d -m g:devops:rwx /srv/shared    # default ACL for new files
getfacl /srv/app
setfacl -x u:jenkins /srv/app             # remove one entry
setfacl -b /srv/app                        # remove all ACLs
```

**Why it matters in DevOps:** Useful when a CI agent or monitoring agent needs to read logs owned by another user without changing ownership or opening the file to everyone.

---
## Part 4: Processes

### Processes and PIDs

**In simple words:** A process is a running program. Each one has a unique number called a PID (process ID).

**How it works:**
- New processes are created by **fork** (copy the parent) and then **exec** (replace with a new program).
- Every process has a parent (PPID). PID 1 is the first user-space process (usually `systemd`). It is the ancestor of all others.
- Each process has an owner (UID), state, priority, memory, open files, and environment.
- Information lives in `/proc/<PID>/` (for example `cmdline`, `status`, `fd/`, `environ`).
- Process states shown by `ps`: `R` running, `S` sleeping (interruptible), `D` uninterruptible sleep (usually waiting for disk/NFS I/O), `T` stopped, `Z` zombie.

**Example:**
```bash
ps aux                       # all processes, BSD style
ps -ef                       # all processes, full format (shows PPID)
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu | head
pgrep -a nginx               # find by name
pstree -p | head             # tree view
cat /proc/$$/status | head   # $$ = PID of current shell
```

**Why it matters in DevOps:** In a container, your app is often PID 1. PID 1 has special signal handling and must reap child processes; this is why tools like `tini` or `docker run --init` exist.

### top and htop

**In simple words:** `top` is a live dashboard of CPU, memory, load, and the busiest processes.

**How it works:**
- Header: uptime, load average, task counts, CPU breakdown, memory and swap.
- CPU fields: `us` (user), `sy` (system/kernel), `ni` (niced), `id` (idle), `wa` (waiting for I/O), `hi`/`si` (interrupts), `st` (stolen by hypervisor).
- Keys inside top: `P` sort by CPU, `M` sort by memory, `1` show each CPU, `k` kill, `c` full command, `q` quit.
- `htop` is a friendlier version (may need installing).

**Example:**
```bash
top
top -b -n 1 | head -15      # batch mode, one snapshot (good for scripts)
```

**Why it matters in DevOps:** First tool during "server is slow" incidents. High `wa` points to disk, high `st` points to a noisy neighbour or too-small cloud instance, high `sy` points to kernel work (many syscalls, network).

### Signals and kill

**In simple words:** A signal is a short message sent to a process, like "please stop" or "reload your config". `kill` sends signals.

**How it works:**

| Signal | Number | Default action | Typical use |
|--------|--------|----------------|-------------|
| SIGHUP | 1 | Terminate | Many daemons reload config on it (nginx) |
| SIGINT | 2 | Terminate | Ctrl+C |
| SIGKILL | 9 | Kill (cannot be caught) | Last resort |
| SIGTERM | 15 | Terminate (can be caught) | Polite stop; default of `kill` |
| SIGSTOP | 19 | Stop (cannot be caught) | Pause |
| SIGCONT | 18 | Continue | Resume |
| SIGTSTP | 20 | Stop | Ctrl+Z |

(Numbers shown are for x86/ARM Linux.)

- Always try SIGTERM first so the app can close connections and flush data. SIGKILL gives no chance to clean up.
- A process in `D` state cannot be killed even with SIGKILL until its I/O returns.

**Example:**
```bash
kill 1234            # SIGTERM
kill -HUP 1234       # reload
kill -9 1234         # SIGKILL
pkill -f "python app.py"
killall nginx
kill -l              # list all signals
```

**Why it matters in DevOps:** `docker stop` and Kubernetes pod termination send SIGTERM, wait for a grace period (10 s in Docker, 30 s default `terminationGracePeriodSeconds` in Kubernetes), then send SIGKILL. Apps must handle SIGTERM for graceful shutdown.

### Process priority: nice and renice

**In simple words:** "Niceness" tells the scheduler how polite a process is. A nicer process gives CPU time to others.

**How it works:**
- Nice values range from **-20** (highest priority) to **19** (lowest). Default is 0.
- Only root can lower the nice value (raise priority).
- `ionice` does the same for disk I/O priority.

**Example:**
```bash
nice -n 10 tar czf backup.tgz /data     # start with low priority
renice -n 15 -p 4321                    # change running process
ionice -c3 -p 4321                      # idle I/O class
ps -o pid,ni,cmd -p 4321
```

**Why it matters in DevOps:** Run backups, log compression, and batch jobs with low priority so they do not slow down the main application. In containers, CPU limits (cgroups) are the more common control.

### Background jobs

**In simple words:** You can run a command in the background and keep using your terminal.

**How it works:**
- Add `&` at the end to start in background.
- `Ctrl+Z` pauses (stops) the foreground job. `bg` continues it in the background; `fg` brings it back.
- `jobs` lists jobs of the current shell.
- When you log out, jobs get SIGHUP and may die. Use `nohup`, `disown`, `tmux`/`screen`, or better, a systemd service.

**Example:**
```bash
sleep 300 &
jobs
fg %1          # bring to foreground, then Ctrl+Z
bg %1
nohup ./long_task.sh > task.log 2>&1 &
disown -h %1
```

**Why it matters in DevOps:** Long migrations over SSH should run in `tmux` so a dropped connection does not kill them. Real services should never be started with `nohup`; use systemd so they restart and log properly.

### Zombie and orphan processes

**In simple words:** A zombie is a dead process whose parent has not collected its exit status yet. An orphan is a living process whose parent died.

**How it works:**
- When a child exits, the kernel keeps a small entry (exit code) until the parent calls `wait()`. Until then it is a **zombie** (`Z`, shown as `<defunct>`).
- Zombies use no CPU or memory, only a PID slot. Too many can exhaust the PID limit.
- You **cannot kill a zombie** (it is already dead). Fix the parent: send it SIGCHLD, or restart/kill the parent so the zombie is re-parented to PID 1, which reaps it.
- An **orphan** is adopted by PID 1 (or a "subreaper" process), which will reap it when it exits.

**Example:**
```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'     # list zombies
ps -o ppid= -p <zombie_pid>                   # find the parent
```

**Why it matters in DevOps:** In containers, if your app is PID 1 and spawns children but never reaps them, zombies pile up. Use `tini`, `dumb-init`, `docker run --init`, or Kubernetes `shareProcessNamespace` patterns.

---

## Part 5: Services and packages

### systemd and units

**In simple words:** systemd is the first program started by the kernel (PID 1). It starts and supervises all services, like a manager who starts workers and restarts them if they fail.

**How it works:**
- Everything systemd manages is a **unit**. Types: `.service` (daemon), `.socket`, `.timer` (scheduled job), `.mount`, `.target` (group of units, like a runlevel), `.path`, `.slice` (cgroup resource group).
- Unit files live in:
  - `/usr/lib/systemd/system/` (or `/lib/systemd/system/`) - from packages, do not edit
  - `/etc/systemd/system/` - your units and overrides (these win)
- Dependencies: `Requires=`, `Wants=`, ordering with `After=`/`Before=`.
- Each service runs in its own **cgroup**, so systemd can track all its child processes and limit resources.

**Example:**
```bash
systemctl list-units --type=service --state=running
systemctl cat sshd           # show the unit file (on Ubuntu the unit is ssh)
systemctl get-default        # e.g. multi-user.target or graphical.target
systemd-cgls | head          # cgroup tree
```

**Why it matters in DevOps:** Almost every non-container service on a VM (nginx, Docker daemon, kubelet, node_exporter) is a systemd unit. kubelet and containerd use systemd cgroups.

### systemctl

**In simple words:** `systemctl` is the command to control systemd: start, stop, enable, and check services.

**How it works:**

| Command | Meaning |
|---------|---------|
| `systemctl start nginx` | Start now |
| `systemctl stop nginx` | Stop now |
| `systemctl restart nginx` | Stop then start |
| `systemctl reload nginx` | Reload config without stopping (if supported) |
| `systemctl enable nginx` | Start at boot (creates symlink) |
| `systemctl enable --now nginx` | Enable and start |
| `systemctl disable nginx` | Do not start at boot |
| `systemctl status nginx` | State, PID, recent logs |
| `systemctl is-active nginx` / `is-enabled` | Script-friendly checks |
| `systemctl daemon-reload` | Re-read unit files after editing |
| `systemctl list-units --failed` | Show failed units |
| `systemctl mask nginx` | Block it from being started at all |

**Example:**
```bash
sudo systemctl enable --now nginx
systemctl status nginx --no-pager
sudo systemctl edit nginx     # creates override in /etc/systemd/system/nginx.service.d/
```

**Why it matters in DevOps:** Ansible's `systemd` module, cloud-init, and deploy scripts call these commands. Forgetting `daemon-reload` after changing a unit file is a common mistake. "Enabled" and "active" are different: a service can run now but not start after reboot.

### journalctl

**In simple words:** journald collects logs from all services, the kernel, and boot. `journalctl` reads them.

**How it works:**
- Logs are stored in binary format, in `/run/log/journal` (lost at reboot) or `/var/log/journal` (persistent).
- Useful filters: unit (`-u`), time (`--since`, `--until`), priority (`-p err`), boot (`-b`, `-b -1`), follow (`-f`).
- Size control in `/etc/systemd/journald.conf` (`SystemMaxUse=`) or `journalctl --vacuum-size=500M`.

**Example:**
```bash
journalctl -u nginx --since "1 hour ago"
journalctl -u myapp -f
journalctl -p err -b              # errors since this boot
journalctl -k                     # kernel messages (like dmesg)
journalctl -b -1 -e               # end of previous boot log (why did it crash?)
journalctl --disk-usage
sudo journalctl --vacuum-time=7d
```

**Why it matters in DevOps:** First place to check when a service fails to start. Log shipping agents (Fluent Bit, Vector, Promtail/Alloy) can read the journal and send logs to central systems.

### Writing a systemd service

**In simple words:** You write a small text file that tells systemd how to start your app, as which user, and what to do if it crashes.

**How it works:**
- Three sections: `[Unit]` (description, dependencies), `[Service]` (how to run), `[Install]` (when to start on boot).
- `Type=simple` (default; process stays in foreground), `Type=exec`, `Type=forking` (old-style daemons), `Type=oneshot` (runs and exits), `Type=notify`.
- `Restart=on-failure` with `RestartSec=5` restarts crashed services.
- Hardening options: `NoNewPrivileges=yes`, `ProtectSystem=strict`, `PrivateTmp=yes`, `ReadWritePaths=`.
- Resource limits: `MemoryMax=`, `CPUQuota=`, `LimitNOFILE=`.

**Example:** `/etc/systemd/system/myapp.service`
```ini
[Unit]
Description=My demo web app
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=-/etc/myapp/env
ExecStart=/usr/bin/python3 -m http.server 8080
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
MemoryMax=512M
NoNewPrivileges=yes
ProtectSystem=strict
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
journalctl -u myapp -f
```

**Why it matters in DevOps:** This is how you run apps reliably on VMs without containers. `Restart=` is similar to a Kubernetes restart policy; `MemoryMax=` uses the same cgroup feature as container memory limits.

### systemd timers

**In simple words:** A timer is systemd's version of a cron job. It starts a service unit on a schedule.

**How it works:**
- A `.timer` file starts a `.service` file with the same name.
- `OnCalendar=` uses calendar format (for example `*-*-* 02:00:00` or `daily`).
- `Persistent=true` runs missed jobs after the machine was off.
- Output goes to the journal automatically.

**Example:**
```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily backup

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```
```bash
sudo systemctl enable --now backup.timer
systemctl list-timers
```

**Why it matters in DevOps:** Timers give logging, dependency handling, and resource limits that cron does not. Kubernetes CronJobs are the container-world equivalent.

### Package management (apt, yum, dnf)

**In simple words:** A package manager installs, updates, and removes software, and automatically installs anything it depends on. Like an app store for the command line.

**How it works:**
- Packages come from **repositories** (online servers). Repos are signed with GPG keys so you can trust them.
- Debian/Ubuntu: `apt` (high level) uses `dpkg` (low level). Repo config in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/` (Ubuntu 24.04 uses the `.sources` format).
- RHEL/Rocky/Alma/Fedora/Amazon Linux 2023: `dnf` (modern; `yum` is now an alias to dnf on RHEL 8+) uses `rpm`. Repo config in `/etc/yum.repos.d/*.repo`.

| Task | apt (Debian/Ubuntu) | dnf (RHEL family) |
|------|--------------------|-------------------|
| Refresh index | `apt update` | `dnf makecache` (automatic) |
| Install | `apt install -y nginx` | `dnf install -y nginx` |
| Remove | `apt remove nginx` (`purge` removes config) | `dnf remove nginx` |
| Upgrade all | `apt upgrade` | `dnf upgrade` |
| Search | `apt search nginx` | `dnf search nginx` |
| Info | `apt show nginx` | `dnf info nginx` |
| Which package owns a file | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| List installed | `dpkg -l` or `apt list --installed` | `rpm -qa` or `dnf list installed` |
| Hold a version | `apt-mark hold pkg` | `dnf versionlock add pkg` (plugin) |
| History | `/var/log/apt/history.log` | `dnf history` |

**Example:**
```bash
sudo apt update && sudo apt install -y htop
apt-cache policy nginx       # which versions are available
```

**Why it matters in DevOps:** In Dockerfiles, combine `apt-get update && apt-get install -y --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in one `RUN` to keep images small and avoid stale caches. Pin versions for reproducible builds. Patching is a core security task.

---

## Part 6: Storage

### Disks, partitions, and filesystems

**In simple words:** A disk is split into partitions. Each partition is formatted with a filesystem (like ext4 or XFS), which organises files on it.

**How it works:**
- Device names: `/dev/sda`, `/dev/sdb` (SCSI/SATA), `/dev/nvme0n1` (NVMe; partitions `nvme0n1p1`), `/dev/xvda` (some cloud VMs).
- Partition tables: GPT (modern) or MBR (old). Tools: `fdisk`, `gdisk`, `parted`.
- Common filesystems: **ext4** (Ubuntu default), **XFS** (RHEL default; can grow but **cannot shrink**), **btrfs**, **tmpfs** (in RAM).
- `mkfs.ext4 /dev/sdb1` creates a filesystem.

**Example:**
```bash
lsblk -f                  # disks, partitions, filesystems, mount points
sudo blkid                # UUIDs and types
sudo fdisk -l
```

**Why it matters in DevOps:** Cloud volumes (EBS, Azure Disk, Persistent Disk) appear as block devices that you must partition, format, and mount. Kubernetes PersistentVolumes do the same steps automatically.

### mount and /etc/fstab

**In simple words:** Mounting attaches a filesystem to a folder in the tree. `/etc/fstab` lists what to mount automatically at boot.

**How it works:**
- `mount /dev/sdb1 /data` attaches it; `umount /data` detaches (fails with "target is busy" if files are open; check with `lsof +D /data` or `fuser -vm /data`).
- fstab line format: `device  mountpoint  fstype  options  dump  pass`.
- Use **UUID** instead of `/dev/sdX`, because device names can change between boots.
- Option `nofail` lets boot continue if the disk is missing (important on cloud VMs).
- Always test with `sudo mount -a` (and `findmnt --verify`) before rebooting. A bad fstab can stop the server from booting.

**Example:**
```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
findmnt /data
# /etc/fstab line:
# UUID=3f2c...-a1b2  /data  ext4  defaults,nofail  0  2
sudo findmnt --verify
sudo mount -a
```

**Why it matters in DevOps:** A wrong fstab line is a classic "server does not come back after reboot" incident. On cloud VMs you may then need a serial console or rescue instance to fix it.

### df and du

**In simple words:** `df` shows free space per filesystem. `du` shows how much space folders and files use.

**How it works:**
- `df -h` (human sizes), `df -i` (inode usage), `df -hT` (with type).
- `du -sh *` (summary per item), `du -xh --max-depth=1 /` (stay on one filesystem, one level deep).
- `df` and `du` can disagree: deleted files still held open by a process use space that `df` counts but `du` cannot see.

**Example:**
```bash
df -hT
sudo du -xh --max-depth=1 /var | sort -h | tail
sudo du -sh /var/log/* | sort -h | tail -5
```

**Why it matters in DevOps:** "Disk full" breaks databases, Docker (`/var/lib/docker`), and logging. `docker system df` and `docker system prune` help clean container data.

### Inodes

**In simple words:** An inode is a small record that stores information about a file (owner, permissions, size, timestamps, where the data blocks are). The filename is stored in the directory, not in the inode.

**How it works:**
- Each filesystem has a fixed number of inodes (on ext4, set at format time).
- Millions of tiny files can use all inodes while disk space is still free. Then you get "No space left on device" even though `df -h` shows free space.
- `ls -i` shows inode numbers; `stat file` shows all inode details.

**Example:**
```bash
df -i
stat /etc/hostname
# Find folders with the most files:
sudo find / -xdev -type f | cut -d/ -f2-3 | sort | uniq -c | sort -n | tail
```

**Why it matters in DevOps:** Mail queues, PHP sessions, cache folders, and some CI workspaces create millions of small files. Check `df -i` whenever you see "No space left on device".

### Deleted but open files (lsof +L1)

**In simple words:** If you delete a file while a program still has it open, the space is not freed until the program closes it.

**How it works:**
- `rm` only removes the name (link). The inode and data stay while any process holds an open file descriptor.
- `lsof +L1` lists open files with link count less than 1 (deleted).
- Fix: restart or reload the process, or truncate through `/proc/<PID>/fd/<FD>`.
- Prevention: for logs, truncate (`: > file` or `truncate -s 0 file`) instead of `rm`, or use logrotate with proper reload/`copytruncate`.

**Example:**
```bash
sudo lsof +L1
# nginx 1234 www-data 5w REG ... /var/log/nginx/access.log (deleted)
sudo truncate -s 0 /proc/1234/fd/5     # free space without restart
# or
sudo systemctl reload nginx
```

**Why it matters in DevOps:** Classic interview and real-world question: "df says 100% but du shows much less". The answer is almost always deleted-but-open files (or files hidden under a mount point).

### LVM basics

**In simple words:** LVM (Logical Volume Manager) puts a flexible layer between disks and filesystems, so you can resize volumes and add disks without repartitioning.

**How it works:**
- **PV** (Physical Volume): a disk or partition prepared for LVM (`pvcreate`).
- **VG** (Volume Group): a pool made of one or more PVs (`vgcreate`).
- **LV** (Logical Volume): a "virtual partition" cut from the VG (`lvcreate`); you put a filesystem on it.
- Grow: add a disk (`vgextend`), then `lvextend -r` (the `-r` also resizes the filesystem).
- Snapshots are possible for backups.

**Example:**
```bash
sudo pvcreate /dev/sdb
sudo vgcreate data_vg /dev/sdb
sudo lvcreate -n app_lv -L 5G data_vg
sudo mkfs.ext4 /dev/data_vg/app_lv
sudo mount /dev/data_vg/app_lv /data
# Later: grow by 2G and resize filesystem in one step
sudo lvextend -r -L +2G /dev/data_vg/app_lv
sudo pvs; sudo vgs; sudo lvs
```

**Why it matters in DevOps:** Many on-prem servers and RHEL default installs use LVM. Growing a full `/var` online is a frequent task: extend the cloud disk, `growpart`, `pvresize`, then `lvextend -r`.

---
## Part 7: Memory and CPU

### Memory: free vs available

**In simple words:** Linux uses spare RAM to cache files, so "free" memory is often low. That is normal. The number that matters is "available".

**How it works:**
- `free -h` columns:
  - **total**: installed RAM.
  - **used**: used by processes (and kernel).
  - **free**: completely unused RAM.
  - **buff/cache**: file cache and buffers; can be given back quickly when apps need memory.
  - **available**: estimate of memory that new apps can use without swapping (free + reclaimable cache).
- The kernel follows "unused RAM is wasted RAM".
- Detailed view in `/proc/meminfo`.

**Example:**
```bash
free -h
grep -E 'MemTotal|MemAvailable|Cached|SwapTotal' /proc/meminfo
ps -eo pid,user,rss,cmd --sort=-rss | head    # RSS in KB: real memory used
```

**Why it matters in DevOps:** Alerting on "free" memory gives false alarms. Alert on `MemAvailable` (Prometheus `node_memory_MemAvailable_bytes`). Container memory metrics also include page cache, which confuses people; Kubernetes uses "working set".

### Swap

**In simple words:** Swap is disk space used as slow extra memory when RAM is full.

**How it works:**
- Can be a swap partition or a swap file. Check with `swapon --show`.
- `vm.swappiness` (0-200, default often 60) controls how eagerly the kernel swaps.
- Heavy swapping ("thrashing") makes the system extremely slow. Watch `si`/`so` columns in `vmstat`.

**Example:**
```bash
swapon --show
cat /proc/sys/vm/swappiness
# Create a 1G swap file
sudo fallocate -l 1G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
```

**Why it matters in DevOps:** Kubernetes historically required swap off on nodes; newer versions support swap with the `NodeSwap` feature (limited swap for Burstable pods), but many clusters still disable it. Databases often prefer low swappiness.

### OOM killer

**In simple words:** When the system (or a cgroup/container) runs out of memory, the kernel's Out-Of-Memory killer picks a process and kills it to save the system.

**How it works:**
- Each process has an `oom_score` (0-1000), mostly based on memory use. Highest score is usually killed.
- You can adjust with `/proc/<PID>/oom_score_adj` (-1000 = never kill, +1000 = kill first) or `OOMScoreAdjust=` in systemd.
- Kills are logged in the kernel log: "Out of memory: Killed process ..." or "oom-kill".
- Inside a container with a memory limit, the cgroup OOM killer kills inside that container only. Kubernetes shows `OOMKilled` and exit code **137** (128 + 9 = SIGKILL).

**Example:**
```bash
sudo dmesg -T | grep -i -E 'killed process|out of memory'
journalctl -k | grep -i oom
cat /proc/$(pgrep -o sshd)/oom_score_adj
```

**Why it matters in DevOps:** "My app restarts randomly" is often OOM. Fix by finding the leak, raising the limit, or tuning the app heap (for example JVM `-XX:MaxRAMPercentage`) to fit inside the container limit.

### CPU and load average

**In simple words:** Load average is the average number of tasks that want to run (or are waiting on disk) over 1, 5, and 15 minutes.

**How it works:**
- Shown by `uptime`, `top`, `cat /proc/loadavg`.
- On Linux, load counts tasks in **R** (running or waiting for CPU) **and D** (uninterruptible, usually disk/NFS I/O) states.
- Compare to the number of CPUs (`nproc`). On a 4-CPU machine, load 4 means fully busy; load 8 means tasks are waiting.
- High load with low CPU usage usually means I/O wait (D state), not CPU work.
- Trend: if 1-min > 15-min, load is rising.

**Example:**
```bash
nproc
uptime          # load average: 3.10, 2.05, 1.20  -> rising
mpstat -P ALL 1 3     # per-CPU usage (sysstat package)
ps -eo stat,pid,cmd | awk '$1 ~ /^D/'     # tasks stuck in I/O
```

**Why it matters in DevOps:** Autoscaling and alerting often use CPU, not load. Knowing the difference helps you decide "add CPUs" vs "fix the disk/NFS". In containers, CPU limits cause **throttling** (check `cpu.stat` `nr_throttled` in cgroup v2), which looks like slowness without high CPU.

---

## Part 8: Logs

### Log files in /var/log

**In simple words:** Most services write text logs under `/var/log`. Together with the journal, this is where you look first when something breaks.

**How it works:**

| File | Content |
|------|---------|
| `/var/log/syslog` (Debian/Ubuntu) or `/var/log/messages` (RHEL) | General system log (if rsyslog is installed) |
| `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL) | Logins, sudo, SSH |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Boot-time kernel ring buffer |
| `/var/log/apt/`, `/var/log/dnf.log` | Package installs |
| `/var/log/nginx/`, `/var/log/<app>/` | Application logs |
| `/var/log/wtmp`, `/var/log/btmp` | Login records (read with `last`, `lastb`) |

- Some minimal systems (and many container images) have only the journal and no rsyslog.

**Example:**
```bash
sudo tail -f /var/log/auth.log
sudo grep "Failed password" /var/log/auth.log | tail
last -n 10
```

**Why it matters in DevOps:** Central logging (ELK/OpenSearch, Loki, cloud logging) reads these files or the journal. In containers, apps should log to stdout/stderr instead of files.

### logrotate

**In simple words:** logrotate stops log files from growing forever. It renames old logs, compresses them, and deletes very old ones.

**How it works:**
- Main config `/etc/logrotate.conf`, per-app configs in `/etc/logrotate.d/`.
- Runs daily via a systemd timer (`logrotate.timer`) or cron.
- Key options: `daily`/`weekly`, `rotate 7` (keep 7), `compress`, `delaycompress`, `missingok`, `notifempty`, `maxsize 100M`, `create 0640 user group`.
- After rotating, the app must write to the new file. Either reload it in `postrotate` or use `copytruncate` (copies then empties the file; can lose a few lines).

**Example:** `/etc/logrotate.d/myapp`
```text
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
    sharedscripts
    postrotate
        systemctl reload myapp >/dev/null 2>&1 || true
    endscript
}
```
```bash
sudo logrotate -d /etc/logrotate.d/myapp    # dry run (debug)
sudo logrotate -f /etc/logrotate.d/myapp    # force rotation now
```

**Why it matters in DevOps:** Missing log rotation is a top cause of full disks. Rotating without reloading the app causes the deleted-but-open file problem.

---

## Part 9: Text processing

### grep

**In simple words:** `grep` searches text for lines that match a pattern.

**How it works:**

| Flag | Meaning |
|------|---------|
| `-i` | Ignore case |
| `-v` | Invert (lines that do NOT match) |
| `-r` / `-R` | Recursive in folders |
| `-n` | Show line numbers |
| `-c` | Count matching lines |
| `-l` | Only file names |
| `-E` | Extended regex (`a|b`, `+`, `?`) |
| `-w` | Whole word |
| `-o` | Print only the matched part |
| `-A 3` / `-B 3` / `-C 3` | Lines after / before / around |

**Example:**
```bash
grep -i error /var/log/syslog
grep -rn "listen" /etc/nginx/
grep -E "ERROR|WARN" app.log | grep -v healthcheck
grep -c "HTTP/1.1\" 500" access.log
grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'   # config without comments/blanks
```

**Why it matters in DevOps:** Fast log analysis during incidents. CI checks often use `grep -q` (quiet, only exit code) to test for strings.

### cut, sort, uniq, wc

**In simple words:** Small tools that you chain with pipes: `cut` picks columns, `sort` orders lines, `uniq` removes or counts duplicates, `wc` counts.

**How it works:**
- `cut -d: -f1,7` uses `:` as delimiter, prints fields 1 and 7.
- `sort -n` numeric, `-r` reverse, `-k2` by column 2, `-h` human sizes (1K, 2M), `-u` unique.
- `uniq` only removes **adjacent** duplicates, so always `sort` first. `uniq -c` counts.
- `wc -l` lines, `-w` words, `-c` bytes.

**Example:**
```bash
cut -d: -f1,7 /etc/passwd | head
# Top 10 client IPs in an nginx access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```

**Why it matters in DevOps:** "Which IP is hammering the server?" or "which error appears most?" can be answered in seconds with one pipeline.

### awk

**In simple words:** `awk` is a small language for working with columns of text. It splits each line into fields `$1`, `$2`, and so on.

**How it works:**
- Structure: `awk 'pattern { action }' file`.
- `$0` whole line, `NF` number of fields, `NR` line number, `$NF` last field.
- `-F` sets the field separator (default: spaces/tabs).
- `BEGIN{}` runs before input, `END{}` after.

**Example:**
```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd        # normal users
df -h | awk 'NR>1 && $5+0 > 80 {print $6, $5}'    # filesystems over 80%
awk '{sum += $10} END {print sum/1024/1024 " MB"}' access.log   # total bytes sent
ps aux | awk '{mem += $6} END {print mem/1024 " MB RSS total"}'
```

**Why it matters in DevOps:** Quick reports in scripts and monitoring checks without writing a Python program.

### sed

**In simple words:** `sed` is a stream editor. It changes text line by line, most often find-and-replace.

**How it works:**
- `s/old/new/` replaces first match per line; add `g` for all matches.
- `-i` edits the file in place (`-i.bak` keeps a backup).
- `-n` with `p` prints only selected lines. `d` deletes lines.
- You can use another delimiter, like `s|/old/path|/new/path|`.

**Example:**
```bash
sed 's/http:/https:/g' urls.txt
sudo sed -i.bak 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -n '10,20p' big.log          # print lines 10-20
sed '/^#/d;/^$/d' app.conf       # remove comments and blank lines
```

**Why it matters in DevOps:** Used in Dockerfiles, CI pipelines, and bootstrap scripts to patch config files. For structured data (YAML/JSON), prefer `yq`/`jq` instead of sed.

### find

**In simple words:** `find` searches for files by name, size, age, owner, type, and more.

**How it works:**
- `find <where> <tests> <action>`.
- Tests: `-name "*.log"`, `-iname`, `-type f|d|l`, `-size +100M`, `-mtime +7` (modified more than 7 days ago), `-mmin -10`, `-user`, `-perm`, `-empty`.
- `-xdev` stays on one filesystem. `-maxdepth N` limits depth.
- Actions: `-print` (default), `-delete`, `-exec cmd {} \;` (once per file), `-exec cmd {} +` (many files per command; faster).

**Example:**
```bash
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
find /var/log/myapp -name "*.log.gz" -mtime +30 -delete
find . -type f -name "*.sh" ! -perm -u+x
```

**Why it matters in DevOps:** Cleanup jobs, finding the huge file that filled a disk, and security audits (world-writable files, SUID files).

### xargs

**In simple words:** `xargs` takes a list from input and turns it into arguments for another command.

**How it works:**
- `find ... | xargs rm` runs `rm` with many files at once.
- File names with spaces break simple pipes; use `find -print0 | xargs -0`.
- `-n 1` one item per command, `-P 4` run 4 in parallel, `-I {}` place the item where you want.
- `-r` (GNU) does not run the command if input is empty.

**Example:**
```bash
find /tmp -name "*.tmp" -print0 | xargs -0 -r rm -f
cat hosts.txt | xargs -I {} -P 5 ssh {} "uptime"
docker ps -aq -f status=exited | xargs -r docker rm
```

**Why it matters in DevOps:** Bulk operations across many files, hosts, or containers in one line, often in parallel.

---

## Part 10: Remote access, scheduling, and environment

### SSH and key-based authentication

**In simple words:** SSH gives you a secure, encrypted shell on a remote machine. Keys are safer than passwords: a private key stays with you, the public key goes to the server.

**How it works:**
- Client: `ssh`; server daemon: `sshd` (port 22 by default). Server config `/etc/ssh/sshd_config` (and `sshd_config.d/`).
- Key pair: private key (`~/.ssh/id_ed25519`, never share) and public key (`~/.ssh/id_ed25519.pub`).
- The server stores allowed public keys in `~/.ssh/authorized_keys`.
- Permissions must be strict: `~/.ssh` = 700, `authorized_keys` = 600, private key = 600. Otherwise sshd ignores the key.
- First connection stores the server's host key in `~/.ssh/known_hosts` to detect man-in-the-middle attacks.
- `ssh-agent` holds unlocked keys in memory; `-A` forwards the agent (use carefully).
- `~/.ssh/config` stores shortcuts; `ProxyJump` goes through a bastion host.

**Example:**
```bash
ssh-keygen -t ed25519 -C "laptop-key"
ssh-copy-id user@server
ssh -i ~/.ssh/id_ed25519 user@server
ssh -J bastion.example.com user@10.0.1.20     # jump host
ssh -L 8080:localhost:80 user@server          # local port forward
scp file.txt user@server:/tmp/
rsync -avz ./site/ user@server:/var/www/site/
ssh -v user@server                            # debug connection problems
```
Hardening in `/etc/ssh/sshd_config`:
```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```
```bash
sudo sshd -t && sudo systemctl reload ssh    # test config first (service is sshd on RHEL)
```

**Why it matters in DevOps:** Ansible, Git over SSH, CI deploy steps, and bastion access all use SSH keys. Never lock yourself out: keep one session open while changing sshd config and test with a second session.

### cron

**In simple words:** cron runs commands on a schedule, like an alarm clock for tasks.

**How it works:**
- Edit your jobs: `crontab -e`. List: `crontab -l`. System jobs: `/etc/crontab`, `/etc/cron.d/` (these include a user field), plus `/etc/cron.daily/` etc.
- Format: `minute hour day-of-month month day-of-week command`.

| Expression | Meaning |
|-----------|---------|
| `*/5 * * * *` | Every 5 minutes |
| `0 2 * * *` | Every day at 02:00 |
| `0 9 * * 1-5` | 09:00 Monday to Friday |
| `0 0 1 * *` | First day of each month |
| `@reboot` | Once at startup |

- Cron runs with a **minimal environment** (small PATH, no profile). Use absolute paths and redirect output.
- `%` has special meaning in crontab; escape it as `\%` (common with `date +%F`).
- Times use the system time zone.

**Example:**
```bash
crontab -e
# Add:
# 0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
grep CRON /var/log/syslog         # Ubuntu; RHEL: /var/log/cron
```

**Why it matters in DevOps:** Backups, cleanup, and certificate renewals often run from cron. "It works when I run it, but not from cron" is a classic issue caused by PATH and environment differences. Kubernetes CronJob uses the same five-field syntax.

### Environment variables

**In simple words:** Environment variables are named values that a process and its children can read, like `PATH`, `HOME`, or `DATABASE_URL`.

**How it works:**
- `VAR=value` creates a shell variable. `export VAR=value` makes it an environment variable passed to child processes.
- Children inherit a copy; they cannot change the parent's environment.
- `PATH` is the list of folders searched for commands, separated by `:`.
- Startup files: `/etc/environment`, `/etc/profile`, `/etc/profile.d/*.sh`, `~/.bash_profile` / `~/.profile` (login shells), `~/.bashrc` (interactive non-login shells).
- A running process's environment: `sudo cat /proc/<PID>/environ | tr '\0' '\n'`.
- `sudo` resets most variables by default (`env_reset`); use `sudo -E` or configure `env_keep` if needed.

**Example:**
```bash
echo $PATH
export APP_ENV=staging
env | grep APP_
APP_ENV=test ./run.sh            # set only for one command
unset APP_ENV
export PATH="$HOME/bin:$PATH"
```

**Why it matters in DevOps:** The twelve-factor app model stores config in environment variables. Docker `-e`/`ENV`, Kubernetes `env`/`envFrom` (ConfigMaps, Secrets), and CI variables all become process environment variables. Do not print secrets in logs (`env` in a CI step can leak them).

---
## Part 11: Boot process and kernel features

### The boot process

**In simple words:** Booting is the chain of steps from pressing the power button to getting a login prompt. Each step loads the next one.

**How it works:**
1. **Firmware (UEFI or legacy BIOS)** tests hardware (POST) and finds a boot device.
2. **Bootloader (GRUB2, or systemd-boot)** shows a menu and loads the **kernel** and **initramfs** into memory, passing kernel parameters (from `/proc/cmdline`).
3. **Kernel** initialises CPU, memory, and drivers, then unpacks the **initramfs** (a small temporary root filesystem with drivers needed to find the real disk, for example LVM, RAID, or encryption).
4. The real root filesystem is mounted, and the kernel starts **PID 1 = systemd** (`/sbin/init`).
5. **systemd** reads unit files, mounts filesystems from `/etc/fstab`, starts services in parallel, and reaches the **default target** (`multi-user.target` for servers, `graphical.target` for desktops).
6. A login prompt (getty) or SSH becomes available.

**Example:**
```bash
cat /proc/cmdline
systemctl get-default
systemd-analyze                  # total boot time
systemd-analyze blame | head     # slowest units
systemd-analyze critical-chain
journalctl -b -p warning
```

**Why it matters in DevOps:** When a VM does not boot, you must know which stage failed (GRUB, kernel panic, emergency mode due to fstab, a failed service). Cloud-init runs as systemd units during boot to configure cloud VMs. Rescue options: serial console, `systemd.unit=rescue.target` kernel parameter, or attaching the disk to another VM.

### Kernel parameters (sysctl)

**In simple words:** sysctl lets you read and change kernel settings while the system is running.

**How it works:**
- Settings live under `/proc/sys/` (for example `/proc/sys/net/ipv4/ip_forward` = `net.ipv4.ip_forward`).
- Change at runtime with `sysctl -w`; make permanent with a file in `/etc/sysctl.d/*.conf`, then `sysctl --system`.
- Common ones: `net.ipv4.ip_forward`, `vm.swappiness`, `fs.file-max`, `net.core.somaxconn`, `vm.max_map_count` (Elasticsearch/OpenSearch need 262144).

**Example:**
```bash
sysctl net.ipv4.ip_forward
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-search.conf
sudo sysctl --system
```

**Why it matters in DevOps:** Kubernetes nodes need `net.ipv4.ip_forward=1` and bridge netfilter settings. Tuning connection limits matters for high-traffic load balancers.

### Limits: ulimit and open files

**In simple words:** Linux limits how many resources one process can use, such as the number of open files.

**How it works:**
- `ulimit -n` shows the max open file descriptors (often 1024 by default for shells).
- Soft limit (current) and hard limit (max the user can raise to).
- Set for login sessions in `/etc/security/limits.conf`; for systemd services, use `LimitNOFILE=` in the unit (limits.conf does **not** apply to systemd services).
- Check a running process: `cat /proc/<PID>/limits`.
- Sockets count as files, so busy web servers hit this limit.

**Example:**
```bash
ulimit -n
ulimit -Hn
cat /proc/$(pgrep -o nginx)/limits | grep "open files"
ls /proc/$(pgrep -o nginx)/fd | wc -l
```

**Why it matters in DevOps:** "Too many open files" errors in databases, proxies, and Java apps under load. Container runtimes also set their own default ulimits.

### Namespaces

**In simple words:** Namespaces give a process its own private view of system resources, so it thinks it is alone on the machine. This is the "walls" part of a container.

**How it works:**
- Types: **pid** (own process tree; app sees itself as PID 1), **net** (own network interfaces, IPs, routes), **mnt** (own mount points/filesystem view), **uts** (own hostname), **ipc** (own shared memory), **user** (map container root to a normal host user), **cgroup**, **time**.
- Tools: `unshare` creates namespaces, `nsenter` enters existing ones, `lsns` lists them.

**Example:**
```bash
sudo unshare --pid --fork --mount-proc bash
ps aux        # only shows bash and ps, PID 1 is bash
exit
lsns | head
# Enter a container's network namespace from the host:
# sudo nsenter -t <container_pid> -n ip addr
```

**Why it matters in DevOps:** Docker and Kubernetes containers are just Linux processes in namespaces. Kubernetes pods share a network namespace, which is why containers in one pod talk over `localhost`. See the Docker and Kubernetes topics.

### cgroups (control groups)

**In simple words:** cgroups limit and measure how much CPU, memory, disk I/O, and number of processes a group of processes can use. This is the "resource budget" part of a container.

**How it works:**
- Mounted at `/sys/fs/cgroup`. Modern distros use **cgroup v2** (one unified tree). Check: `stat -fc %T /sys/fs/cgroup` prints `cgroup2fs`.
- Controllers: `cpu` (`cpu.max` = quota and period), `memory` (`memory.max`, `memory.current`), `io`, `pids` (`pids.max`).
- systemd puts every service in its own cgroup (slices: `system.slice`, `user.slice`).
- When a cgroup exceeds `memory.max`, the OOM killer acts inside that cgroup.

**Example:**
```bash
stat -fc %T /sys/fs/cgroup
systemd-cgtop                       # live resource use per cgroup
cat /sys/fs/cgroup/system.slice/ssh.service/memory.current 2>/dev/null
sudo systemd-run --scope -p MemoryMax=100M -p CPUQuota=20% bash   # run a shell with limits
```

**Why it matters in DevOps:** Docker `--memory`/`--cpus` and Kubernetes `resources.limits` are written to cgroup files. CPU throttling and OOMKilled pods are cgroup behaviour. Kubernetes 1.31+ has moved cgroup v1 support into maintenance mode, so cgroup v2 is the standard.

### Security modules: SELinux and AppArmor

**In simple words:** These add a second layer of access control on top of normal permissions. Even root processes can be blocked if the policy says no.

**How it works:**
- **SELinux** (RHEL family): labels on files and processes. Modes: `Enforcing`, `Permissive` (log only), `Disabled`. Check with `getenforce`; denials appear in `/var/log/audit/audit.log` (AVC messages).
- **AppArmor** (Ubuntu, Debian, SUSE): path-based profiles. Check with `sudo aa-status`.
- A common issue: app files copied to a new path get the wrong SELinux label. Fix with `restorecon -Rv /path` or set a context with `semanage fcontext`.

**Example:**
```bash
getenforce                         # RHEL family
ls -Z /var/www/html
sudo ausearch -m avc -ts recent
sudo restorecon -Rv /var/www/html
sudo aa-status                     # Ubuntu
```

**Why it matters in DevOps:** "Permission denied even though chmod is 777" on RHEL is often SELinux. Do not just disable it; fix the label or boolean (`setsebool -P httpd_can_network_connect 1`). Containers use SELinux/AppArmor profiles too.

---

## Part 12: Performance troubleshooting

### The USE method

**In simple words:** A simple checklist: for every resource (CPU, memory, disk, network), check **U**tilization, **S**aturation, and **E**rrors.

**How it works:**

| Resource | Utilization | Saturation | Errors |
|----------|------------|------------|--------|
| CPU | `mpstat`, `top` (us+sy) | load average > CPUs, `vmstat` `r` column | `dmesg` |
| Memory | `free -h` (available) | swapping (`vmstat` `si`/`so`), OOM | `dmesg` OOM messages |
| Disk | `iostat -x` `%util` | `iostat` `aqu-sz`, `r_await`/`w_await` | `dmesg`, `smartctl` |
| Network | `sar -n DEV` | dropped packets, `ss -s` | `ip -s link` errors |

**Example:** the "first 60 seconds" checklist:
```bash
uptime
dmesg -T | tail
vmstat 1 5
mpstat -P ALL 1 3
pidstat 1 3
iostat -xz 1 3
free -h
sar -n DEV 1 3
sar -n TCP,ETCP 1 3
top
```

**Why it matters in DevOps:** A structured method avoids guessing during incidents. The same thinking applies to dashboards in Prometheus/Grafana (see the Monitoring topic).

### vmstat

**In simple words:** `vmstat` shows a one-line summary of processes, memory, swap, I/O, and CPU every few seconds.

**How it works:**
- `vmstat 1 5` prints every 1 second, 5 times. Ignore the first line (average since boot).
- Key columns: `r` (runnable tasks; compare to CPU count), `b` (blocked on I/O), `si`/`so` (swap in/out; should be near 0), `bi`/`bo` (blocks in/out), `us`/`sy`/`id`/`wa`/`st` (CPU %).

**Example:**
```bash
vmstat 1 5
```

**Why it matters in DevOps:** In five seconds you can tell if the problem is CPU (`r` high, `id` low), memory (`si`/`so` non-zero), or disk (`b` and `wa` high).

### iostat

**In simple words:** `iostat` shows how busy each disk is and how long requests wait.

**How it works:**
- Part of the `sysstat` package. Use `iostat -xz 1`.
- Key columns: `r/s`, `w/s` (IOPS), `rkB/s`, `wkB/s` (throughput), `r_await`/`w_await` (ms per request; high = slow), `aqu-sz` (queue length), `%util` (busy time; near 100% on a single HDD means saturated; less meaningful on SSD/NVMe and cloud volumes).
- Use `iotop` or `pidstat -d 1` to find which process does the I/O.

**Example:**
```bash
sudo apt install -y sysstat     # or: sudo dnf install -y sysstat
iostat -xz 1 3
pidstat -d 1 3
```

**Why it matters in DevOps:** Cloud disks have IOPS and throughput limits (for example gp3 baseline 3000 IOPS). Hitting the limit looks like high `await` and high load average.

### sar

**In simple words:** `sar` records system statistics over time so you can look at what happened in the past, for example during last night's outage.

**How it works:**
- Part of `sysstat`. Data collection must be enabled (`systemctl enable --now sysstat`). Data stored in `/var/log/sysstat/` (Debian/Ubuntu) or `/var/log/sa/` (RHEL).
- `sar -u` CPU, `sar -r` memory, `sar -d` disks, `sar -n DEV` network, `sar -q` load/queue.
- `-f` reads a specific day file; `-s`/`-e` set start and end time.

**Example:**
```bash
sar -u 1 3                        # live
sar -q -s 02:00:00 -e 03:00:00    # today's history between 02:00 and 03:00
sar -r -f /var/log/sysstat/sa15   # memory on the 15th (Debian/Ubuntu path)
```

**Why it matters in DevOps:** Useful for post-incident reviews on servers without a full monitoring stack.

### strace

**In simple words:** `strace` shows every system call a process makes, like a live recording of a program's conversation with the kernel.

**How it works:**
- `strace cmd` runs a new program under trace. `strace -p PID` attaches to a running one.
- `-f` follows child processes, `-e trace=open,openat,connect` filters, `-c` gives a summary table, `-T` shows time spent in each call, `-o file` writes to a file.
- It slows the traced process a lot; use carefully in production. `perf` and eBPF tools (`bpftrace`, BCC) have lower overhead.

**Example:**
```bash
strace -e trace=openat ls /etc 2>&1 | head   # which files does ls open?
sudo strace -f -p 1234 -e trace=network      # network calls of a running process
sudo strace -c -p 1234                       # Ctrl+C after a few seconds for a summary
strace -f -e trace=file ./app 2>&1 | grep ENOENT   # missing files/configs
```

**Why it matters in DevOps:** When an app hangs or fails without useful logs, strace shows exactly what it is waiting on (a file, a lock, a slow network connection, DNS).

### Other useful tools

**In simple words:** A few more tools you will meet when troubleshooting.

**How it works:**

| Tool | Use |
|------|-----|
| `lsof -p PID` | Open files and sockets of a process |
| `lsof -i :8080` | Which process uses port 8080 |
| `ss -tulpn` | Listening TCP/UDP ports with process (replaces `netstat`) |
| `pidstat 1` | Per-process CPU, `-r` memory, `-d` disk |
| `dmesg -T` | Kernel log with readable time |
| `perf top` | Hot functions using CPU |
| `iotop` | Per-process disk I/O |
| `uptime`, `w` | Load and logged-in users |
| `timedatectl`, `chronyc tracking` | Time and NTP sync status |

**Example:**
```bash
sudo ss -tulpn | grep :80
sudo lsof -i :5432
```

**Why it matters in DevOps:** "Port already in use", "connection refused", and wrong system time (TLS and token errors) are common deployment failures. See the Networking topic for more on `ss`, `ip`, `dig`, and `curl`.

### Common production troubleshooting flows (summary)

**In simple words:** Most incidents fall into a few patterns. Have a fixed sequence of checks for each one.

**How it works:**

| Symptom | First checks |
|---------|-------------|
| Disk full | `df -h`, `df -i`, `du -xh --max-depth=1 /`, `lsof +L1`, logs, `docker system df`, `journalctl --disk-usage` |
| Server slow / high load | `uptime`, `top`, `vmstat 1`, `iostat -xz 1`, `ps` for D state, `dmesg` |
| App killed / restarting | `systemctl status`, `journalctl -u app`, `dmesg -T \| grep -i oom`, exit code 137 |
| Service will not start | `systemctl status`, `journalctl -xeu app`, config test (`nginx -t`), port in use (`ss -tulpn`), permissions, SELinux |
| Cannot SSH | network/security group, `sshd` running, disk full, permissions on `~/.ssh`, `auth.log`/`secure`, serial console |
| Permission denied | `ls -l`, `namei -l /full/path`, `id user`, ACLs, SELinux/AppArmor, mount options (`noexec`, `ro`) |
| Cron job not running | `crontab -l`, cron logs, PATH, script permissions, `%` escaping, time zone |

**Example:**
```bash
namei -l /var/www/html/index.html   # shows permissions of every folder in the path
```

**Why it matters in DevOps:** On-call engineers are judged on how calmly and systematically they work. Interviewers ask these exact scenarios. Practice them in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).

---

**Next:** practice everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
