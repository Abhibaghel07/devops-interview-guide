# Linux Labs and Practice

Hands-on labs to build real skill. Do them in order. Each lab has a **Goal**, **Setup**, **Steps**, **Expected result**, and where possible a **Break it & fix it** step.

## Lab environment

Use one of these free options:

| Option | How to start | Good for |
|--------|--------------|----------|
| Ubuntu VM (VirtualBox, UTM, Hyper-V, Multipass) | `multipass launch 24.04 --name lab` then `multipass shell lab` | All labs (recommended) |
| WSL2 (Windows) | `wsl --install -d Ubuntu` | Most labs; enable systemd for Labs 4, 5, 11 |
| Docker container | `docker run -it --rm --name lab ubuntu:24.04 bash` | Labs 1, 2, 3, 9 only (no systemd, no loop devices) |

Enable systemd in WSL2: add the following to `/etc/wsl.conf`, then run `wsl --shutdown` from Windows and reopen Ubuntu.
```ini
[boot]
systemd=true
```

Install common tools once (Ubuntu):
```bash
sudo apt update
sudo apt install -y acl lvm2 sysstat stress-ng strace lsof psmisc tree cron logrotate openssh-server
```

> Safety: do not run these labs on a production server. Some labs create loop devices and fill small filesystems on purpose.

## Lab list

| # | Lab | Main skills |
|---|-----|-------------|
| 1 | [Navigating the filesystem](#lab-1-navigating-the-filesystem) | FHS, paths, links, redirection |
| 2 | [Users, groups, and permissions](#lab-2-users-groups-and-permissions) | useradd, chmod, chown, umask, SGID, sticky, ACL, sudo |
| 3 | [Processes, signals, and jobs](#lab-3-processes-signals-and-jobs) | ps, kill, nice, jobs, zombies |
| 4 | [Write and debug a systemd service](#lab-4-write-and-debug-a-systemd-service) | unit files, systemctl, journalctl |
| 5 | [Logs and logrotate](#lab-5-logs-and-logrotate) | journalctl filters, logrotate |
| 6 | [Disk full and deleted-but-open files](#lab-6-disk-full-and-deleted-but-open-files) | df, du, lsof +L1, loop devices |
| 7 | [Inode exhaustion](#lab-7-inode-exhaustion) | df -i, find |
| 8 | [LVM: create and grow a volume](#lab-8-lvm-create-and-grow-a-volume) | pvcreate, vgcreate, lvextend, fstab |
| 9 | [Log analysis with text tools](#lab-9-log-analysis-with-text-tools) | grep, awk, sed, sort, uniq, cut, xargs |
| 10 | [SSH keys and hardening](#lab-10-ssh-keys-and-hardening) | ssh-keygen, authorized_keys, sshd_config |
| 11 | [cron, timers, and environment](#lab-11-cron-timers-and-environment) | crontab, PATH, systemd timers |
| 12 | [Performance and OOM troubleshooting](#lab-12-performance-and-oom-troubleshooting) | top, vmstat, iostat, strace, OOM killer |

---

## Lab 1: Navigating the filesystem

**Goal:** Move around the Linux tree confidently, understand what each top-level folder is for, and use links and redirection.

**Setup:** Any environment (a Docker container is fine).

**Steps:**
1. Look at the root of the tree and your location:
   ```bash
   ls /
   pwd
   cd ~ && pwd
   ```
2. Find where important things live:
   ```bash
   ls /etc | head
   cat /etc/os-release
   ls /var/log
   cat /proc/loadavg
   cat /proc/meminfo | head -3
   ls -l /proc/self          # /proc/self points to the current process
   ```
3. Create a working area and files:
   ```bash
   mkdir -p ~/lab1/{config,logs,releases/v1,releases/v2}
   cd ~/lab1
   echo "version=1" > releases/v1/app.conf
   echo "version=2" > releases/v2/app.conf
   tree . 2>/dev/null || find .
   ```
4. Use a symlink for "current release" (a common deploy pattern):
   ```bash
   ln -sfn releases/v1 current
   cat current/app.conf
   ln -sfn releases/v2 current
   cat current/app.conf
   ls -l current
   ```
5. Compare hard links and symlinks:
   ```bash
   echo "data" > original.txt
   ln original.txt hard.txt
   ln -s original.txt soft.txt
   ls -li original.txt hard.txt soft.txt
   rm original.txt
   cat hard.txt; cat soft.txt
   ```
6. Practise redirection:
   ```bash
   ls /etc /nope > out.txt 2> err.txt
   cat err.txt
   ls /etc /nope > all.txt 2>&1
   wc -l all.txt
   echo "first" | tee logs/app.log
   echo "second" | tee -a logs/app.log
   cat logs/app.log
   ```

**Expected result:**
- `current/app.conf` shows `version=1` and then `version=2` after switching the symlink.
- `hard.txt` and `original.txt` had the same inode number. After deleting `original.txt`, `hard.txt` still works and `soft.txt` fails with "No such file or directory".
- `err.txt` contains the error about `/nope`.

**Break it & fix it:**
- Break: `ln -sfn releases/v3 current` (v3 does not exist), then `cat current/app.conf`.
- Observe: "No such file or directory" - a dangling symlink. `ls -l current` shows the target in red on most terminals.
- Fix: `ln -sfn releases/v2 current`. Lesson: always check the target exists before switching a release symlink (`test -d releases/v3 && ln -sfn ...`).

---

## Lab 2: Users, groups, and permissions

**Goal:** Create users and groups, set permissions numerically and symbolically, use umask, SGID, sticky bit, ACLs, and limited sudo.

**Setup:** Ubuntu VM or WSL2 (a Docker container also works if you run as root and install `sudo` and `acl`).

**Steps:**
1. Create a group and two users:
   ```bash
   sudo groupadd devops
   sudo useradd -m -s /bin/bash -G devops alice
   sudo useradd -m -s /bin/bash bob
   id alice; id bob
   getent group devops
   ```
2. Create a shared folder with SGID so files inherit the group:
   ```bash
   sudo mkdir -p /srv/team
   sudo chown root:devops /srv/team
   sudo chmod 2770 /srv/team
   ls -ld /srv/team            # drwxrws---
   sudo -u alice touch /srv/team/plan.txt
   ls -l /srv/team             # group is devops
   sudo -u bob ls /srv/team    # Permission denied (bob not in devops)
   ```
3. Add bob to the group (note `-a`):
   ```bash
   sudo usermod -aG devops bob
   sudo -u bob ls /srv/team    # works now (new login/sudo session picks up the group)
   ```
4. Practise chmod:
   ```bash
   cd /tmp && echo 'echo hi' > s.sh
   ls -l s.sh
   ./s.sh                      # Permission denied
   chmod u+x s.sh && ./s.sh
   chmod 640 s.sh && ls -l s.sh
   chmod u=rwx,g=rx,o= s.sh && ls -l s.sh   # 750
   ```
5. Test umask:
   ```bash
   umask
   (umask 027; touch u027.txt; mkdir u027dir)
   ls -ld u027.txt u027dir     # -rw-r----- and drwxr-x---
   ```
6. Sticky bit:
   ```bash
   sudo mkdir /srv/drop && sudo chmod 1777 /srv/drop
   sudo -u alice touch /srv/drop/alice.txt
   sudo -u bob rm /srv/drop/alice.txt     # Operation not permitted
   ls -ld /srv/drop                        # drwxrwxrwt
   ```
7. ACLs: give a single user read access without changing owner or group:
   ```bash
   sudo useradd -m -s /bin/bash carol
   sudo -u carol cat /srv/team/plan.txt          # Permission denied
   sudo setfacl -m u:carol:rx /srv/team
   sudo setfacl -m u:carol:r /srv/team/plan.txt
   sudo -u carol cat /srv/team/plan.txt          # works (empty file)
   getfacl /srv/team/plan.txt
   ls -l /srv/team/plan.txt                      # note the + sign
   ```
8. Limited sudo for a deploy user:
   ```bash
   echo 'alice ALL=(root) NOPASSWD: /usr/bin/systemctl status ssh' | sudo tee /etc/sudoers.d/alice
   sudo chmod 440 /etc/sudoers.d/alice
   sudo visudo -c                  # check syntax of all sudoers files
   sudo -u alice sudo -l
   ```
9. Find SUID files (security audit):
   ```bash
   sudo find / -xdev -perm -4000 -type f 2>/dev/null
   ```

**Expected result:** You can explain every permission string you saw. Files in `/srv/team` belong to group `devops`. Bob cannot delete Alice's file in `/srv/drop`. Carol reads the file only via ACL.

**Break it & fix it:**
- Break: `sudo usermod -G devops alice` **without** `-a` after adding alice to another group (for example `sudo usermod -aG adm alice` first). Run `id alice`.
- Observe: `adm` is gone - `-G` without `-a` replaces all supplementary groups.
- Fix: `sudo usermod -aG adm alice`.
- Break 2: `echo 'alice ALL=(ALL) NOPASSWD ALL' | sudo tee /etc/sudoers.d/broken` (missing colon), then `sudo visudo -c`.
- Observe: syntax error reported. Fix: `sudo rm /etc/sudoers.d/broken`. Lesson: always use `visudo` (or `visudo -c`) so you never lock yourself out of sudo.

**Cleanup:**
```bash
sudo userdel -r alice; sudo userdel -r bob; sudo userdel -r carol
sudo groupdel devops; sudo rm -rf /srv/team /srv/drop /etc/sudoers.d/alice
```

---

## Lab 3: Processes, signals, and jobs

**Goal:** Inspect processes, send signals, control jobs, change priority, and create and clean up a zombie.

**Setup:** Any environment.

**Steps:**
1. List and filter processes:
   ```bash
   ps -ef | head
   ps -eo pid,ppid,user,stat,ni,%cpu,%mem,cmd --sort=-%mem | head
   echo "My shell PID is $$"
   ```
2. Background jobs:
   ```bash
   sleep 600 &
   sleep 700 &
   jobs -l
   fg %1          # press Ctrl+Z to stop it
   jobs -l        # shows Stopped
   bg %1
   jobs -l
   ```
3. Signals:
   ```bash
   kill -STOP %2 ; ps -o pid,stat,cmd -p $(jobs -p %2)   # T = stopped
   kill -CONT %2 ; ps -o pid,stat,cmd -p $(jobs -p %2)   # S = sleeping
   kill %1        # SIGTERM
   kill -9 %2     # SIGKILL
   jobs
   ```
4. A process that handles SIGTERM (graceful shutdown):
   ```bash
   cat > graceful.sh <<'EOF'
   #!/bin/bash
   trap 'echo "Got SIGTERM, cleaning up"; exit 0' TERM
   echo "Running as PID $$"
   while true; do sleep 1; done
   EOF
   chmod +x graceful.sh
   ./graceful.sh &
   sleep 1; kill %1      # prints the cleanup message
   ```
5. Priority:
   ```bash
   nice -n 15 sleep 500 &
   ps -o pid,ni,cmd -p $!
   sudo renice -n 5 -p $!
   ps -o pid,ni,cmd -p $!
   kill $!
   ```
6. Create a zombie on purpose:
   ```bash
   bash -c 'sleep 2 & exec sleep 60' &
   sleep 4
   ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
   ```
   The parent replaced itself with `sleep 60` (which never calls `wait()`), so the finished `sleep 2` child stays as a zombie.
7. Try to kill the zombie, then fix it the correct way:
   ```bash
   ZPID=$(ps -eo pid,stat | awk '$2 ~ /Z/ {print $1; exit}')
   kill -9 $ZPID; ps -o pid,stat -p $ZPID     # still there
   PARENT=$(ps -o ppid= -p $ZPID)
   kill $PARENT
   sleep 1; ps -eo pid,stat | awk '$2 ~ /Z/'   # gone
   ```

**Expected result:** You saw states `S`, `T`, `Z`. SIGKILL did not remove the zombie; killing its parent did (PID 1 adopted and reaped it).

**Break it & fix it:**
- Break: run `./graceful.sh &` and then `kill -9 %1`.
- Observe: no cleanup message. SIGKILL cannot be trapped.
- Fix/lesson: always send SIGTERM first and wait. This is exactly what `docker stop` and Kubernetes do before SIGKILL.

---
## Lab 4: Write and debug a systemd service

**Goal:** Run a small web app as a systemd service with its own user, automatic restart, and resource limits. Then debug a broken unit.

**Setup:** Ubuntu VM or WSL2 with systemd enabled. Check with `ps -p 1 -o comm=` (must print `systemd`).

**Steps:**
1. Create a service user and app folder:
   ```bash
   sudo useradd --system --no-create-home --shell /usr/sbin/nologin webdemo
   sudo mkdir -p /opt/webdemo
   echo "<h1>Hello from systemd</h1>" | sudo tee /opt/webdemo/index.html
   sudo chown -R webdemo:webdemo /opt/webdemo
   ```
2. Create an environment file:
   ```bash
   sudo mkdir -p /etc/webdemo
   echo "PORT=8080" | sudo tee /etc/webdemo/env
   ```
3. Write the unit file `/etc/systemd/system/webdemo.service`:
   ```bash
   sudo tee /etc/systemd/system/webdemo.service > /dev/null <<'EOF'
   [Unit]
   Description=Demo web server
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=webdemo
   Group=webdemo
   WorkingDirectory=/opt/webdemo
   EnvironmentFile=/etc/webdemo/env
   ExecStart=/usr/bin/python3 -m http.server ${PORT}
   Restart=on-failure
   RestartSec=3
   MemoryMax=200M
   NoNewPrivileges=yes
   ProtectSystem=strict
   PrivateTmp=yes

   [Install]
   WantedBy=multi-user.target
   EOF
   ```
4. Load, start, and enable it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now webdemo
   systemctl status webdemo --no-pager
   curl -s localhost:8080
   systemctl is-enabled webdemo; systemctl is-active webdemo
   ```
5. Test automatic restart:
   ```bash
   MAINPID=$(systemctl show -p MainPID --value webdemo)
   sudo kill -9 $MAINPID
   sleep 5
   systemctl status webdemo --no-pager | head -5    # new PID, active
   journalctl -u webdemo -n 20 --no-pager
   ```
6. See the cgroup and limits:
   ```bash
   systemctl show webdemo -p MemoryMax -p ControlGroup
   systemd-cgls -u webdemo.service
   ```
7. Add an override without editing the main file:
   ```bash
   sudo systemctl edit webdemo
   # In the editor add:
   # [Service]
   # Environment=PYTHONUNBUFFERED=1
   systemctl cat webdemo
   sudo systemctl restart webdemo
   ```

**Expected result:** `curl` returns the HTML page. After `kill -9` systemd restarts the service with a new PID within about 3 seconds. `systemctl cat` shows the main unit plus the drop-in override.

**Break it & fix it:**
1. Break: change `ExecStart` to `/usr/bin/python4 -m http.server ${PORT}`, then `sudo systemctl daemon-reload && sudo systemctl restart webdemo`.
2. Observe:
   ```bash
   systemctl status webdemo --no-pager
   journalctl -xeu webdemo --no-pager | tail -20
   ```
   You will see an error like `Failed at step EXEC ... No such file or directory` (status=203/EXEC).
3. Fix the path, run `daemon-reload`, restart.
4. Break 2: edit the unit file but **forget** `daemon-reload`, then restart. systemd warns: "The unit file ... changed on disk. Run 'systemctl daemon-reload'". Fix by running it.
5. Break 3: change `PORT` to `80` in `/etc/webdemo/env` and restart. The non-root user cannot bind to port 80 (`Permission denied`). Fix options: use a port above 1024, put a reverse proxy in front, or add `AmbientCapabilities=CAP_NET_BIND_SERVICE` to the unit. Set it back to 8080.

**Cleanup:**
```bash
sudo systemctl disable --now webdemo
sudo rm -rf /etc/systemd/system/webdemo.service /etc/systemd/system/webdemo.service.d /etc/webdemo /opt/webdemo
sudo systemctl daemon-reload
sudo userdel webdemo
```

---

## Lab 5: Logs and logrotate

**Goal:** Filter the journal effectively and configure log rotation for an application log.

**Setup:** Ubuntu VM or WSL2 with systemd.

**Steps:**
1. Explore the journal:
   ```bash
   journalctl --disk-usage
   journalctl -b --no-pager | head
   journalctl -p err -b --no-pager | tail
   journalctl --since "30 min ago" --no-pager | tail
   journalctl -k --no-pager | tail
   journalctl -u ssh --no-pager -n 10       # RHEL: -u sshd
   ```
2. Write your own log messages and find them:
   ```bash
   logger -t labapp -p user.warning "Disk usage is high"
   journalctl -t labapp --no-pager
   journalctl -t labapp -o json-pretty --no-pager | head -30
   ```
3. Create an application log that grows:
   ```bash
   sudo mkdir -p /var/log/labapp
   for i in $(seq 1 5000); do echo "$(date -Is) INFO request id=$i"; done | sudo tee /var/log/labapp/app.log > /dev/null
   ls -lh /var/log/labapp
   ```
4. Add a logrotate config:
   ```bash
   sudo tee /etc/logrotate.d/labapp > /dev/null <<'EOF'
   /var/log/labapp/*.log {
       daily
       rotate 3
       compress
       delaycompress
       missingok
       notifempty
       create 0640 root adm
   }
   EOF
   sudo logrotate -d /etc/logrotate.d/labapp     # dry run, read the output
   ```
5. Force rotation a few times and watch the files:
   ```bash
   for n in 1 2 3 4 5; do
     echo "new line $n" | sudo tee -a /var/log/labapp/app.log > /dev/null
     sudo logrotate -f /etc/logrotate.d/labapp
   done
   ls -l /var/log/labapp
   ```
6. Check how logrotate is scheduled on your system:
   ```bash
   systemctl list-timers | grep -i logrotate || ls /etc/cron.daily/
   ```

**Expected result:** You see `app.log`, `app.log.1` (not compressed because of `delaycompress`), and `app.log.2.gz`, `app.log.3.gz`. Never more than 3 rotated files.

**Break it & fix it:**
- Break: add a typo to the config, for example change `compress` to `compres`, then run `sudo logrotate -d /etc/logrotate.d/labapp`.
- Observe: "unknown option 'compres'" error. A broken file in `/etc/logrotate.d/` can stop rotation for that block, and disks fill up silently.
- Fix: correct the typo and re-run the dry run. Lesson: always run `logrotate -d` after editing.

**Cleanup:** `sudo rm -rf /var/log/labapp /etc/logrotate.d/labapp`

---

## Lab 6: Disk full and deleted-but-open files

**Goal:** Reproduce "disk is full but I cannot find the files" safely on a small test filesystem, and fix it.

**Setup:** Ubuntu VM (loop devices may not work in WSL2 or containers).

**Steps:**
1. Create a small 100 MB filesystem from a file:
   ```bash
   cd ~
   fallocate -l 100M lab6.img
   LOOP=$(sudo losetup -fP --show lab6.img); echo $LOOP
   sudo mkfs.ext4 -q $LOOP
   sudo mkdir -p /mnt/lab6 && sudo mount $LOOP /mnt/lab6
   sudo chown $USER: /mnt/lab6
   df -h /mnt/lab6
   ```
2. Fill it with a "log" file:
   ```bash
   dd if=/dev/zero of=/mnt/lab6/big.log bs=1M count=80 status=none
   df -h /mnt/lab6
   ```
3. Simulate an application that keeps the log open:
   ```bash
   tail -f /mnt/lab6/big.log > /dev/null &
   TAILPID=$!
   ```
4. Delete the file the "wrong" way:
   ```bash
   rm /mnt/lab6/big.log
   ls -la /mnt/lab6
   df -h /mnt/lab6           # still about 80M used
   du -sh /mnt/lab6          # almost nothing
   ```
5. Find the hidden space:
   ```bash
   sudo lsof +L1 | grep lab6
   ls -l /proc/$TAILPID/fd/ | grep deleted
   ```
6. Fix it without restarting the process (truncate through `/proc`):
   ```bash
   FD=$(ls -l /proc/$TAILPID/fd/ | awk '/deleted/ {print $9}')
   : > /proc/$TAILPID/fd/$FD
   df -h /mnt/lab6           # space is back
   ```
7. Other fix: stop the process.
   ```bash
   kill $TAILPID
   ```
8. Find big files and folders in general:
   ```bash
   sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail
   sudo find / -xdev -type f -size +100M -exec ls -lh {} + 2>/dev/null
   ```

**Expected result:** After `rm`, `df` still shows the space used while `du` does not. `lsof +L1` shows the `tail` process with `(deleted)`. Truncating the file descriptor frees the space immediately.

**Break it & fix it:**
- Break: create a file inside `/mnt/lab6`, then `sudo umount /mnt/lab6` while `cd /mnt/lab6` is active in another shell (or while `tail -f` is running).
- Observe: `umount: /mnt/lab6: target is busy`.
- Fix: `sudo lsof +D /mnt/lab6` or `sudo fuser -vm /mnt/lab6` to find the process, stop it or `cd` away, then unmount.

**Cleanup:**
```bash
sudo umount /mnt/lab6; sudo losetup -d $LOOP; rm ~/lab6.img; sudo rmdir /mnt/lab6
```

---

## Lab 7: Inode exhaustion

**Goal:** See "No space left on device" while `df -h` shows free space, and learn how to find the cause.

**Setup:** Ubuntu VM.

**Steps:**
1. Create a small filesystem with very few inodes:
   ```bash
   cd ~
   fallocate -l 50M lab7.img
   LOOP=$(sudo losetup -fP --show lab7.img)
   sudo mkfs.ext4 -q -N 2000 $LOOP
   sudo mkdir -p /mnt/lab7 && sudo mount $LOOP /mnt/lab7
   sudo chown $USER: /mnt/lab7
   df -h /mnt/lab7; df -i /mnt/lab7
   ```
2. Create many tiny files (like a broken cache or session folder):
   ```bash
   mkdir -p /mnt/lab7/cache
   for i in $(seq 1 3000); do touch /mnt/lab7/cache/sess_$i 2>/dev/null || { echo "Failed at file $i"; break; }; done
   ```
3. Check both views:
   ```bash
   df -h /mnt/lab7     # plenty of space
   df -i /mnt/lab7     # IUse% 100%
   echo test > /mnt/lab7/new.txt     # No space left on device
   ```
4. Find which folder has the most files:
   ```bash
   find /mnt/lab7 -xdev -type f | cut -d/ -f1-4 | sort | uniq -c | sort -rn | head
   ```
5. Clean up the small files safely (handles very large counts):
   ```bash
   find /mnt/lab7/cache -type f -name 'sess_*' -delete
   df -i /mnt/lab7
   ```

**Expected result:** File creation fails at around 2,000 files (the exact number depends on how mkfs rounds the inode count) even though `df -h` shows over 40 MB free. After deletion, inode usage drops.

**Break it & fix it:**
- Break: try to delete with `rm /mnt/lab7/cache/*` after creating 200,000 files on a bigger test filesystem.
- Observe: `Argument list too long` (the shell expands too many names).
- Fix: use `find ... -delete` or `find ... -print0 | xargs -0 rm`. Long-term fix: add cleanup (cron/timer, app TTL) or reformat with more inodes (`mkfs.ext4 -i <bytes-per-inode>`), or use XFS, which allocates inodes dynamically.

**Cleanup:**
```bash
sudo umount /mnt/lab7; sudo losetup -d $LOOP; rm ~/lab7.img; sudo rmdir /mnt/lab7
```

---

## Lab 8: LVM: create and grow a volume

**Goal:** Build an LVM stack (PV, VG, LV), mount it persistently with fstab, and grow it online.

**Setup:** Ubuntu VM with `lvm2` installed.

**Steps:**
1. Create two "disks" using loop devices:
   ```bash
   cd ~
   fallocate -l 300M disk1.img; fallocate -l 300M disk2.img
   D1=$(sudo losetup -fP --show disk1.img); D2=$(sudo losetup -fP --show disk2.img)
   echo $D1 $D2
   ```
2. Build the LVM layers:
   ```bash
   sudo pvcreate $D1
   sudo vgcreate labvg $D1
   sudo lvcreate -n datalv -L 200M labvg
   sudo pvs; sudo vgs; sudo lvs
   ```
3. Create a filesystem and mount it:
   ```bash
   sudo mkfs.ext4 -q /dev/labvg/datalv
   sudo mkdir -p /mnt/lab8
   sudo mount /dev/labvg/datalv /mnt/lab8
   df -h /mnt/lab8
   ```
4. Add it to fstab using the UUID, with `nofail`:
   ```bash
   UUID=$(sudo blkid -s UUID -o value /dev/labvg/datalv)
   echo "UUID=$UUID /mnt/lab8 ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
   sudo umount /mnt/lab8
   sudo findmnt --verify
   sudo mount -a && df -h /mnt/lab8
   ```
5. Grow: add the second disk and extend the volume and filesystem online:
   ```bash
   sudo pvcreate $D2
   sudo vgextend labvg $D2
   sudo vgs
   sudo lvextend -r -l +100%FREE /dev/labvg/datalv
   df -h /mnt/lab8
   ```

**Expected result:** The filesystem grows from about 200 MB to about 590 MB without unmounting. `findmnt --verify` reports no errors.

**Break it & fix it:**
- Break: add a wrong line to fstab: `echo "UUID=0000-bad /mnt/broken ext4 defaults 0 2" | sudo tee -a /etc/fstab`.
- Observe: `sudo findmnt --verify` and `sudo mount -a` report the problem. On a real server, without `nofail`, a bad entry like this can drop the system into emergency mode at boot.
- Fix: remove the line (`sudo sed -i '/0000-bad/d' /etc/fstab`) and run `sudo findmnt --verify` again. Lesson: always test fstab before rebooting.

**Cleanup:**
```bash
sudo umount /mnt/lab8
sudo sed -i "\|/mnt/lab8|d" /etc/fstab
sudo lvremove -y labvg/datalv; sudo vgremove -y labvg; sudo pvremove -y $D1 $D2
sudo losetup -d $D1 $D2; rm ~/disk1.img ~/disk2.img; sudo rmdir /mnt/lab8
```

---
## Lab 9: Log analysis with text tools

**Goal:** Answer real incident questions from a web access log using only grep, awk, sed, cut, sort, uniq, and xargs.

**Setup:** Any environment (a Docker container is fine).

**Steps:**
1. Generate a sample access log (nginx "combined"-like format):
   ```bash
   mkdir -p ~/lab9 && cd ~/lab9
   IPS=(10.0.0.5 10.0.0.7 192.168.1.20 203.0.113.9 198.51.100.4)
   PATHS=(/ /login /api/users /api/orders /health /static/app.js)
   CODES=(200 200 200 200 301 404 500 502)
   for i in $(seq 1 2000); do
     ip=${IPS[$((RANDOM % 5))]}; p=${PATHS[$((RANDOM % 6))]}; c=${CODES[$((RANDOM % 8))]}
     printf '%s - - [19/Dec/2026:10:%02d:%02d +0000] "GET %s HTTP/1.1" %s %d "-" "curl/8.5"\n' \
       "$ip" $((RANDOM % 60)) $((RANDOM % 60)) "$p" "$c" $((RANDOM % 5000))
   done > access.log
   head -3 access.log
   ```
2. How many requests in total, and how many errors (5xx)?
   ```bash
   wc -l < access.log
   awk '$9 ~ /^5/' access.log | wc -l
   ```
3. Top client IPs:
   ```bash
   awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
   ```
4. Status code breakdown:
   ```bash
   awk '{print $9}' access.log | sort | uniq -c | sort -rn
   ```
5. Which paths produce the most 500 errors?
   ```bash
   awk '$9 == 500 {print $7}' access.log | sort | uniq -c | sort -rn
   ```
6. Total bytes sent, and requests per minute:
   ```bash
   awk '{sum += $10} END {printf "%.2f MB\n", sum/1024/1024}' access.log
   cut -d: -f2,3 access.log | sort | uniq -c | head
   ```
7. Remove health checks and mask IPs before sharing a log:
   ```bash
   grep -v '/health' access.log | sed -E 's/^([0-9]+\.[0-9]+)\.[0-9]+\.[0-9]+/\1.x.x/' > shared.log
   head -3 shared.log
   ```
8. Use `find` and `xargs` on many files:
   ```bash
   split -l 200 access.log part_
   ls part_* | wc -l
   find . -name 'part_*' -print0 | xargs -0 grep -l ' 502 ' | wc -l
   find . -name 'part_*' -print0 | xargs -0 -P 4 -n 1 gzip
   ls *.gz | head -3
   zcat part_aa.gz | head -2       # or: zgrep ' 500 ' part_*.gz
   ```

**Expected result:** You can answer "who", "what", and "how many" questions in one line each. Your numbers will differ because the data is random.

**Break it & fix it:**
- Break: `awk '{print $1}' access.log | uniq -c | sort -rn | head` (no `sort` before `uniq`).
- Observe: the same IP appears many times with small counts, because `uniq` only merges adjacent lines.
- Fix: always `sort | uniq -c`.
- Break 2: `touch "my file.log"; find . -name '*.log' | xargs ls -l`.
- Observe: errors for `my` and `file.log`. Fix: `find . -name '*.log' -print0 | xargs -0 ls -l`.

**Cleanup:** `rm -rf ~/lab9`

---

## Lab 10: SSH keys and hardening

**Goal:** Set up key-based SSH login, understand the permission rules, and harden sshd safely.

**Setup:** Ubuntu VM with `openssh-server`. We connect to `localhost` as a new user so we do not risk your own access. (On Ubuntu the service is `ssh`; on RHEL family it is `sshd`.)

**Steps:**
1. Make sure the server is running:
   ```bash
   sudo systemctl enable --now ssh
   sudo ss -tlnp | grep ':22'
   ```
2. Create a test user and a key pair for your own user:
   ```bash
   sudo useradd -m -s /bin/bash sshlab
   ssh-keygen -t ed25519 -f ~/.ssh/lab_ed25519 -N "" -C "lab-key"
   ls -l ~/.ssh/lab_ed25519*
   ```
3. Install the public key for `sshlab` (manual version of `ssh-copy-id`):
   ```bash
   sudo mkdir -p /home/sshlab/.ssh
   sudo cp ~/.ssh/lab_ed25519.pub /home/sshlab/.ssh/authorized_keys
   sudo chown -R sshlab:sshlab /home/sshlab/.ssh
   sudo chmod 700 /home/sshlab/.ssh
   sudo chmod 600 /home/sshlab/.ssh/authorized_keys
   ```
4. Log in with the key:
   ```bash
   ssh -i ~/.ssh/lab_ed25519 -o StrictHostKeyChecking=accept-new sshlab@localhost 'whoami; hostname'
   ```
5. Add a client shortcut in `~/.ssh/config`:
   ```bash
   cat >> ~/.ssh/config <<'EOF'
   Host lab
       HostName localhost
       User sshlab
       IdentityFile ~/.ssh/lab_ed25519
   EOF
   chmod 600 ~/.ssh/config
   ssh lab 'uptime'
   ```
6. Harden the server with a drop-in file (keep your current session open):
   ```bash
   sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   MaxAuthTries 3
   EOF
   sudo sshd -t && sudo systemctl reload ssh
   sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|maxauthtries'
   ssh lab 'echo still works'
   ```

**Expected result:** Key login works without a password. `sshd -T` shows the hardened values.

**Break it & fix it:**
1. Break: `sudo chmod 777 /home/sshlab/.ssh` and then `ssh lab 'echo hi'`.
2. Observe: login fails (`Permission denied (publickey)`). Debug both sides:
   ```bash
   ssh -v lab 'echo hi' 2>&1 | tail -5
   sudo journalctl -u ssh -n 20 --no-pager | grep -i -E 'bad ownership|authentication refused'
   ```
   sshd's `StrictModes` refuses keys when the folder or file is writable by others.
3. Fix: `sudo chmod 700 /home/sshlab/.ssh` and test again.
4. Break 2: add a typo line `PermitRootLogn no` to the drop-in, then run `sudo sshd -t`. It reports the bad option. Never reload sshd before `sshd -t` passes, or you may lock yourself out.

**Cleanup:**
```bash
sudo rm /etc/ssh/sshd_config.d/99-hardening.conf && sudo systemctl reload ssh
sudo userdel -r sshlab; rm ~/.ssh/lab_ed25519*
# Also remove the "Host lab" block from ~/.ssh/config
```

---

## Lab 11: cron, timers, and environment

**Goal:** Understand environment variables, schedule jobs with cron and systemd timers, and debug the classic "works by hand, fails in cron" problem.

**Setup:** Ubuntu VM or WSL2 with systemd. Make sure cron is running: `sudo systemctl enable --now cron` (RHEL: `crond`).

**Steps:**
1. Environment variables basics:
   ```bash
   MYVAR=hello; bash -c 'echo "child sees: [$MYVAR]"'     # empty
   export MYVAR; bash -c 'echo "child sees: [$MYVAR]"'    # hello
   GREETING=hi bash -c 'echo $GREETING'                   # only for this command
   echo $PATH | tr ':' '\n'
   ```
2. Create a helper tool in a personal bin folder and a job script that uses it:
   ```bash
   mkdir -p ~/bin ~/lab11
   printf '#!/bin/bash\necho "report at $(date)"\n' > ~/bin/mkreport
   chmod +x ~/bin/mkreport
   export PATH="$HOME/bin:$PATH"
   cat > ~/lab11/job.sh <<'EOF'
   #!/bin/bash
   mkreport >> "$HOME/lab11/report.log"
   EOF
   chmod +x ~/lab11/job.sh
   ~/lab11/job.sh && cat ~/lab11/report.log     # works by hand
   ```
3. Schedule it every minute with cron, capturing errors:
   ```bash
   (crontab -l 2>/dev/null; echo "* * * * * $HOME/lab11/job.sh >> $HOME/lab11/cron.err 2>&1") | crontab -
   crontab -l
   ```
4. Wait about 2 minutes, then check:
   ```bash
   cat ~/lab11/cron.err          # "mkreport: command not found"
   grep CRON /var/log/syslog | tail -3 || journalctl -u cron -n 5 --no-pager
   ```
5. Fix it. Either use an absolute path in the script, or set PATH at the top of the crontab:
   ```bash
   sed -i "s|^mkreport|$HOME/bin/mkreport|" ~/lab11/job.sh
   # Alternative: add a line "PATH=/home/<you>/bin:/usr/bin:/bin" at the top of crontab -e
   ```
   Wait a minute and check `~/lab11/report.log` grows.
6. Do the same with a systemd timer (user-independent, logs to the journal):
   ```bash
   sudo tee /etc/systemd/system/labreport.service > /dev/null <<EOF
   [Unit]
   Description=Lab report job
   [Service]
   Type=oneshot
   User=$USER
   ExecStart=$HOME/lab11/job.sh
   EOF
   sudo tee /etc/systemd/system/labreport.timer > /dev/null <<'EOF'
   [Unit]
   Description=Run lab report every 2 minutes
   [Timer]
   OnCalendar=*:0/2
   Persistent=true
   [Install]
   WantedBy=timers.target
   EOF
   sudo systemctl daemon-reload
   sudo systemctl enable --now labreport.timer
   systemctl list-timers labreport.timer --no-pager
   sudo systemctl start labreport.service      # run once now
   journalctl -u labreport.service -n 5 --no-pager
   ```

**Expected result:** The first cron run fails with "command not found" because cron uses a minimal PATH. After the fix, the report log grows every minute. The timer appears in `list-timers` and its runs appear in the journal.

**Break it & fix it:**
- Break: add a cron line that uses `date +%F`: `* * * * * echo "$(date +%F)" >> $HOME/lab11/date.log`.
- Observe: nothing useful is written, because cron treats `%` as a newline.
- Fix: escape it: `date +\%F`.

**Cleanup:**
```bash
crontab -r
sudo systemctl disable --now labreport.timer
sudo rm /etc/systemd/system/labreport.{service,timer}; sudo systemctl daemon-reload
rm -rf ~/lab11 ~/bin/mkreport
```

---

## Lab 12: Performance and OOM troubleshooting

**Goal:** Create CPU, memory, and disk pressure on purpose, recognise each one with standard tools, and observe the OOM killer and strace.

**Setup:** Ubuntu VM with at least 2 CPUs. Install `stress-ng`, `sysstat`, `strace`.

**Steps:**
1. Baseline:
   ```bash
   nproc; uptime; free -h
   vmstat 1 3
   ```
2. CPU pressure (use a second terminal to observe):
   ```bash
   stress-ng --cpu $(nproc) --timeout 60s &
   ```
   Observe:
   ```bash
   uptime                     # load average rising toward nproc
   vmstat 1 5                 # r column high, us high, id near 0
   top -b -n 1 | head -15     # stress-ng workers at top
   mpstat -P ALL 1 2
   ```
3. Disk I/O pressure:
   ```bash
   stress-ng --hdd 2 --hdd-bytes 512M --timeout 60s --temp-path ~ &
   iostat -xz 1 5             # %util, w_await rising
   vmstat 1 5                 # b and wa columns
   pidstat -d 1 3             # which process writes
   ```
4. Find processes in D state (waiting on I/O) while it runs:
   ```bash
   ps -eo stat,pid,cmd | awk '$1 ~ /^D/'
   ```
5. Trigger the OOM killer safely inside a cgroup with a 100 MB limit:
   ```bash
   sudo systemd-run --scope -p MemoryMax=100M -p MemorySwapMax=0 \
     python3 -c "a = b'x' * (300 * 1024 * 1024); print('allocated')"
   echo "exit code: $?"
   sudo dmesg -T | grep -i -E 'oom|killed process' | tail -3
   ```
6. Look at OOM scores:
   ```bash
   for p in $(pgrep -x 'sshd|systemd'); do
     echo "PID=$p score=$(cat /proc/$p/oom_score) adj=$(cat /proc/$p/oom_score_adj) $(cat /proc/$p/comm)"
   done
   ```
7. Use strace to find why a program fails:
   ```bash
   cat > ~/missing.sh <<'EOF'
   #!/bin/bash
   source /etc/myapp/settings.conf 2>/dev/null || exit 3
   EOF
   chmod +x ~/missing.sh
   ~/missing.sh; echo "exit $?"          # fails silently
   strace -f -e trace=openat ~/missing.sh 2>&1 | grep -E 'myapp|ENOENT' | head
   strace -c ls /usr/bin > /dev/null     # syscall summary
   ```
8. Record history with sar (optional):
   ```bash
   sudo systemctl enable --now sysstat
   sar -u 1 3; sar -r 1 3; sar -q 1 3
   ```

**Expected result:**
- CPU test: load average near the CPU count, `us` high, `id` near zero.
- Disk test: high `wa`, non-zero `b`, high `await`/`%util` in iostat.
- OOM test: the Python process is killed, exit code is `137` (128 + SIGKILL 9), and the kernel log shows an OOM kill in that scope's memory cgroup.
- strace shows `openat(... "/etc/myapp/settings.conf" ...) = -1 ENOENT`.

**Break it & fix it:**
- Break: run the OOM command again with `-p MemoryMax=400M`.
- Observe: it prints `allocated` and exits 0. The "fix" for an OOM is either more memory for the cgroup or less memory use by the app. In Kubernetes, this is the same decision: raise `resources.limits.memory` or fix the app.

**Cleanup:** `rm -f ~/missing.sh; rm -rf ~/tmp-stress-ng-* 2>/dev/null`

---
## Practice tasks

Try these without looking at the answers in other files. Use `man` and `--help`. No answers are given; check your work by running the commands.

1. Show the kernel version, the distribution name and version, and the number of CPUs.
2. Create the folder structure `~/practice/{src,logs,backup}` in one command.
3. Find all files under `/etc` that were modified in the last 2 days.
4. Create a file that only its owner can read and write, and prove it with `ls -l`.
5. Create a directory where all new files automatically belong to the group `qa`.
6. Explain the permission string `drwxr-s--T` and recreate it on a test folder with one `chmod` command.
7. Set umask so new files are `640` and new directories are `750`. Verify.
8. Give user `monitor` read-only access to `/var/log/nginx/access.log` without changing its owner, group, or mode.
9. List the 5 processes using the most memory, showing PID, user, RSS, and command.
10. Start a long `sleep`, stop it with Ctrl+Z, resume it in the background, then end it with SIGTERM.
11. Write a systemd unit that runs a script once at boot (`Type=oneshot`) and stays "active" after it exits (hint: `RemainAfterExit`).
12. Show only error-level journal messages from the previous boot.
13. Find which package installed the file `/usr/bin/ssh` on your distribution.
14. Show disk usage of each top-level folder under `/var`, sorted by size, without crossing into other filesystems.
15. Find all files larger than 200 MB on the root filesystem.
16. Count how many users on the system have `/bin/bash` as their shell.
17. Replace every `localhost` with `127.0.0.1` in a copy of a config file, keeping a backup of the original.
18. Print the 3rd and 7th fields of `/etc/passwd` for users with UID >= 1000.
19. Write a cron entry that runs `/usr/local/bin/cleanup.sh` at 03:30 every Sunday and logs output and errors.
20. Show which process is listening on TCP port 22.
21. Show the soft and hard open-file limits of a running sshd process.
22. Check whether the system uses cgroup v1 or v2.
23. Show the 5 slowest units during the last boot.
24. Make `vm.swappiness=10` permanent across reboots.
25. Show the inode usage of every mounted filesystem and identify the one with the highest percentage.

---

## Mini challenges

Try each challenge first. Then open the solution.

### Challenge 1: Disk alert script

Write a script that prints a warning for every filesystem above 80% usage (space **or** inodes) and exits with code 1 if any are found, otherwise 0. It should ignore `tmpfs` and `overlay`.

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
THRESHOLD=${1:-80}
status=0

while read -r fs pct mount; do
  if [ "${pct%\%}" -gt "$THRESHOLD" ]; then
    echo "WARNING: space $pct on $mount ($fs)"; status=1
  fi
done < <(df -P -x tmpfs -x devtmpfs -x overlay -x squashfs | awk 'NR>1 {print $1, $5, $6}')

while read -r fs pct mount; do
  [ "$pct" = "-" ] && continue
  if [ "${pct%\%}" -gt "$THRESHOLD" ]; then
    echo "WARNING: inodes $pct on $mount ($fs)"; status=1
  fi
done < <(df -P -i -x tmpfs -x devtmpfs -x overlay -x squashfs | awk 'NR>1 {print $1, $5, $6}')

exit $status
```
`df -P` forces one line per filesystem (POSIX format) so long device names do not break parsing. Some filesystems (for example vfat, btrfs) report `-` for inodes, so we skip them.

</details>

### Challenge 2: Top error sources

Given an nginx access log in combined format, print the top 5 client IPs that received HTTP 5xx responses, with counts, in descending order.

<details>
<summary>Solution</summary>

```bash
awk '$9 ~ /^5[0-9][0-9]$/ {print $1}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -5
```
Field 9 is the status code in the combined format. `sort` must come before `uniq -c`.

</details>

### Challenge 3: Safe service for a Node.js or Python app

Create a systemd service for an app in `/opt/api` started with `/opt/api/run.sh`. Requirements: runs as user `api`, restarts on failure after 5 seconds but gives up after 5 failures in 60 seconds, can open 65536 files, limited to 1 GB RAM and 1.5 CPUs, cannot gain new privileges, and reads variables from `/etc/api/env`.

<details>
<summary>Solution</summary>

```ini
# /etc/systemd/system/api.service
[Unit]
Description=API service
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Type=simple
User=api
Group=api
WorkingDirectory=/opt/api
EnvironmentFile=/etc/api/env
ExecStart=/opt/api/run.sh
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
MemoryMax=1G
CPUQuota=150%
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/opt/api/data
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```
```bash
sudo useradd --system --shell /usr/sbin/nologin api
sudo chmod +x /opt/api/run.sh
sudo systemctl daemon-reload && sudo systemctl enable --now api
systemctl status api
```
`StartLimitIntervalSec` and `StartLimitBurst` belong in `[Unit]`. `CPUQuota=150%` means 1.5 CPUs.

</details>

### Challenge 4: Clean old artifacts

A build server keeps artifacts in `/srv/artifacts/<project>/<build>/`. Delete build folders older than 14 days, but always keep the 5 newest builds per project, and handle names with spaces.

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
BASE=/srv/artifacts
KEEP=5
DAYS=14

find "$BASE" -mindepth 1 -maxdepth 1 -type d -print0 | while IFS= read -r -d '' project; do
  # List builds newest first; skip the first $KEEP
  find "$project" -mindepth 1 -maxdepth 1 -type d -printf '%T@\t%p\0' \
    | sort -z -rn \
    | tail -z -n +$((KEEP + 1)) \
    | cut -z -f2- \
    | while IFS= read -r -d '' build; do
        if [ -n "$(find "$build" -maxdepth 0 -mtime +"$DAYS")" ]; then
          echo "Deleting $build"
          rm -rf -- "$build"
        fi
      done
done
```
Null-separated (`-print0`, `-z`, `read -d ''`) processing keeps names with spaces or newlines safe. Test first by replacing `rm -rf` with `echo`.

</details>

### Challenge 5: Who is eating the disk right now?

The root filesystem is at 98% and rising. Write the sequence of commands you would run, in order, to find the cause and free space safely without rebooting.

<details>
<summary>Solution</summary>

```bash
# 1. Confirm which filesystem and whether it is space or inodes
df -hT /; df -i /

# 2. Find the biggest folders on this filesystem only
sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail
sudo du -xh --max-depth=1 /var 2>/dev/null | sort -h | tail

# 3. Find big and recently growing files
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null
sudo find /var -xdev -type f -mmin -30 -size +50M -exec ls -lh {} + 2>/dev/null

# 4. Check deleted-but-open files (df vs du mismatch)
sudo lsof +L1

# 5. Common quick wins
sudo journalctl --disk-usage && sudo journalctl --vacuum-size=500M
sudo apt-get clean             # or: sudo dnf clean all
docker system df && docker system prune   # only if you understand what it removes

# 6. Free a huge active log safely (do not rm it)
sudo truncate -s 0 /var/log/app/huge.log
# or for a deleted-but-open file:
sudo truncate -s 0 /proc/<PID>/fd/<FD>

# 7. Find the root cause: which process writes so much?
sudo pidstat -d 1 5
```
Then fix the root cause: add logrotate, lower the log level, move data to a separate volume, or grow the disk (`growpart`, `pvresize`, `lvextend -r`, or `resize2fs`/`xfs_growfs`).

</details>

---

**Next:** revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
