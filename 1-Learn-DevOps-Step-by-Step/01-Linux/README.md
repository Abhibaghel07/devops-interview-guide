# Module 01: Linux for DevOps

Linux runs most servers, containers, and cloud machines in the world. Almost every DevOps tool (Docker, Kubernetes, Jenkins, Terraform agents, monitoring agents) runs on Linux. If you understand Linux well, every other DevOps topic becomes easier.

This module takes you from "what is a shell?" to "the server is slow, find out why" level.

---

## What you will learn

| Area | Topics |
|------|--------|
| Basics | What Linux, the kernel, the shell, and distributions are |
| Filesystem | Filesystem hierarchy (`/etc`, `/var`, `/proc`, `/home`, `/opt`, `/tmp`), navigation, file commands |
| Security | Permissions (rwx, chmod, chown, umask), SUID/SGID/sticky bit, ACLs, users, groups, sudo |
| Processes | ps, top, signals, kill, nice, background jobs, zombie and orphan processes |
| Services | systemd units, systemctl, journalctl, writing your own service |
| Packages | apt, yum, dnf, repositories |
| Storage | df, du, mount, /etc/fstab, LVM basics, inodes, deleted-but-open files (`lsof +L1`) |
| Resources | Memory (free vs available, swap, OOM killer), CPU, load average |
| Logs | /var/log, journald, logrotate |
| Text processing | grep, awk, sed, cut, sort, uniq, find, xargs |
| Remote access & automation | SSH and keys, cron, environment variables |
| Internals | Boot process (firmware to systemd) |
| Troubleshooting | top, vmstat, iostat, sar, strace, and real production scenarios |

---

## Prerequisites

- A computer with internet access.
- One free Linux environment (any one is enough):
  - **WSL2** on Windows (`wsl --install -d Ubuntu`)
  - A **VM** (VirtualBox, UTM, Multipass, or Hyper-V) running Ubuntu 24.04 LTS
  - A **Docker container**: `docker run -it --rm ubuntu:24.04 bash`
  - A free-tier cloud VM
- No prior Linux knowledge is required. Basic typing and the idea of "files and folders" is enough.

> Note: Some labs (systemd, mount, LVM) work best in a full VM. Docker containers usually do not run systemd, and WSL2 needs systemd enabled in `/etc/wsl.conf`.

---

## Time estimate

| Path | Time |
|------|------|
| Beginner path (read concepts + all labs + practice) | 20 - 30 hours over 2 - 3 weeks |
| Quick revision path (cheat sheet + interview Q&A) | 3 - 5 hours |

---

## How to use this module

### Beginner path

1. Read [01-Concepts.md](01-Concepts.md) from top to bottom. Type every example command yourself.
2. Do every lab in [02-Labs-and-Practice.md](02-Labs-and-Practice.md). Do the "Break it & fix it" steps; this is where real learning happens.
3. Try the practice tasks without looking anything up first. Then check `man <command>` or the concepts file.
4. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) and keep it open while working.
5. Finally, read [04-Interview-QA.md](04-Interview-QA.md) and practice saying the answers out loud.

### Quick revision path (interview in a few days)

1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) once.
2. Go through [04-Interview-QA.md](04-Interview-QA.md). Cover the answer, say your own answer aloud, then compare.
3. Spend extra time on the troubleshooting scenarios (disk full, high load, OOM, service will not start).
4. Re-read any concept you felt weak on in [01-Concepts.md](01-Concepts.md).

---

## Files in this module

| File | What it contains |
|------|------------------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, from basic to advanced |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | Hands-on labs, practice tasks, and mini challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: commands, flags, troubleshooting flows |
| [04-Interview-QA.md](04-Interview-QA.md) | Interview questions with spoken-style answers, easy to hard |

---

## Tips for learning

- Use `man <command>` and `<command> --help`. Reading manual pages is a real DevOps skill.
- Break things on purpose in a VM. Then fix them. You will remember the fix forever.
- Write down every command you did not know. Review the list weekly.
- Do not run labs on a production server or on your main laptop as root.

---

**Next topic:** [../02-Networking/](../02-Networking/)
