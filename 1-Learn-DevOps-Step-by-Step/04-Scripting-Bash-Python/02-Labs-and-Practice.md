# 02 - Labs and Practice

This file has three parts:

1. **12 hands-on labs** with complete, working scripts
2. **Practice tasks** (short exercises to do on your own)
3. **Coding challenges** with solutions hidden in `<details>` blocks

## Before you start

- Use a Linux machine, a VM, WSL, or a container. Some labs need `sudo`. A safe option is a throwaway container:
  ```bash
  docker run -it --rm -v "$PWD":/work -w /work ubuntu:24.04 bash
  apt-get update && apt-get install -y python3 python3-venv curl procps cron
  ```
- Create a working folder: `mkdir -p ~/scripting-labs && cd ~/scripting-labs`
- For Python labs, create a virtual environment once:
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install requests pyyaml boto3 pytest
  ```
- Install ShellCheck if you can (`sudo apt-get install -y shellcheck`) and run it on every Bash script you write.

---

## Lab 1 - Disk usage alert (Bash)

**Goal:** Check every mounted filesystem and alert when usage is above a threshold. Exit with a non-zero code so cron or monitoring can react.

**Steps:**
1. Save the script as `disk_alert.sh`.
2. `chmod +x disk_alert.sh`
3. Run with the default threshold, then with a low threshold to force an alert: `./disk_alert.sh 10`.
4. Check the exit code with `echo $?`.

**Script:**
```bash
#!/usr/bin/env bash
# disk_alert.sh - alert when any filesystem is above a usage threshold
# usage: ./disk_alert.sh [threshold_percent]
set -euo pipefail

THRESHOLD="${1:-80}"
if ! [[ "$THRESHOLD" =~ ^[0-9]+$ ]] || (( THRESHOLD < 1 || THRESHOLD > 100 )); then
  echo "Threshold must be a number between 1 and 100" >&2
  exit 2
fi

log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "${*:2}"; }

alerts=0
# -P gives stable POSIX output; -x skips pseudo filesystems
while read -r fs size used avail pcent mount; do
  usage="${pcent%\%}"
  if (( usage >= THRESHOLD )); then
    log ALERT "$mount ($fs) is at ${usage}% (used $used of $size, avail $avail)"
    alerts=$((alerts + 1))
  else
    log OK "$mount is at ${usage}%"
  fi
done < <(df -P -h -x tmpfs -x devtmpfs -x overlay -x squashfs 2>/dev/null | tail -n +2)

if (( alerts > 0 )); then
  log ALERT "$alerts filesystem(s) above ${THRESHOLD}%"
  exit 1
fi
log OK "All filesystems below ${THRESHOLD}%"
```

**Expected output:**
```text
$ ./disk_alert.sh 10
2025-10-10 14:02:11 [ALERT] / (/dev/sda1) is at 41% (used 12G of 30G, avail 17G)
2025-10-10 14:02:11 [OK] /boot is at 9%
2025-10-10 14:02:11 [ALERT] 1 filesystem(s) above 10%
$ echo $?
1
```
(Inside some containers, the root filesystem is `overlay` and is skipped. Remove `-x overlay` to include it.)

**Make it better:**
- Send the alert to a Slack or Teams webhook with `curl -X POST -H 'Content-type: application/json' --data "{\"text\":\"...\"}" "$WEBHOOK_URL"`.
- Also check inode usage with `df -iP`.
- Allow a different threshold per mount point using an associative array.

---

## Lab 2 - Log parser: top IP addresses and error rate (Bash)

**Goal:** Parse a web server access log and print the top N client IPs, the status code breakdown, and the most requested URLs that returned 5xx errors.

**Steps:**
1. Generate a sample log (below) or use a real `/var/log/nginx/access.log`.
2. Save the script as `top_ips.sh` and run `./top_ips.sh access.log 3`.

**Create sample data:**
```bash
cat > access.log <<'EOF'
192.168.1.10 - - [10/Oct/2025:10:00:01 +0000] "GET /index.html HTTP/1.1" 200 1024 "-" "curl/8.0"
192.168.1.11 - - [10/Oct/2025:10:00:02 +0000] "GET /api/users HTTP/1.1" 500 128 "-" "Mozilla/5.0"
192.168.1.10 - - [10/Oct/2025:10:00:03 +0000] "POST /api/login HTTP/1.1" 200 256 "-" "Mozilla/5.0"
10.0.0.5 - - [10/Oct/2025:10:00:04 +0000] "GET /api/users HTTP/1.1" 502 128 "-" "Mozilla/5.0"
192.168.1.10 - - [10/Oct/2025:10:00:05 +0000] "GET /about HTTP/1.1" 404 64 "-" "curl/8.0"
10.0.0.5 - - [10/Oct/2025:10:00:06 +0000] "GET /index.html HTTP/1.1" 200 1024 "-" "curl/8.0"
172.16.0.9 - - [10/Oct/2025:10:00:07 +0000] "GET /api/orders HTTP/1.1" 503 128 "-" "Mozilla/5.0"
192.168.1.11 - - [10/Oct/2025:10:00:08 +0000] "GET /index.html HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
EOF
```

**Script:**
```bash
#!/usr/bin/env bash
# top_ips.sh - summarize an access log (combined log format)
# usage: ./top_ips.sh <logfile> [top_n]
set -euo pipefail

LOG="${1:?usage: $0 <logfile> [top_n]}"
TOP="${2:-10}"
[[ -r "$LOG" ]] || { echo "Cannot read $LOG" >&2; exit 1; }

total=$(wc -l < "$LOG")
echo "Total requests: $total"
echo

echo "Top $TOP client IPs:"
awk '{print $1}' "$LOG" | sort | uniq -c | sort -rn | head -n "$TOP" \
  | awk '{printf "  %-16s %s requests\n", $2, $1}'
echo

echo "Status codes:"
awk '{print $9}' "$LOG" | sort | uniq -c | sort -rn \
  | awk -v total="$total" '{printf "  %s  %4d  (%.1f%%)\n", $2, $1, $1*100/total}'
echo

errors=$(awk '$9 ~ /^5/ {c++} END {print c+0}' "$LOG")
echo "5xx error rate: $(awk -v e="$errors" -v t="$total" 'BEGIN {printf "%.1f%%", (t ? e*100/t : 0)}')"
echo

echo "URLs with 5xx errors:"
awk '$9 ~ /^5/ {print $7}' "$LOG" | sort | uniq -c | sort -rn \
  | awk '{printf "  %-20s %s\n", $2, $1}'
```

**Expected output:**
```text
Total requests: 8

Top 3 client IPs:
  192.168.1.10     3 requests
  192.168.1.11     2 requests
  10.0.0.5         2 requests

Status codes:
  200     4  (50.0%)
  ...
5xx error rate: 37.5%

URLs with 5xx errors:
  /api/users           2
  /api/orders          1
```
(Lines with the same count may appear in a different order.)

**Make it better:**
- Add a `--since` option to only count lines after a given time.
- Read compressed rotated logs too: `zcat -f access.log*`.
- Rewrite the summary in a single `awk` program for speed on very large logs.

---

## Lab 3 - Service health check with retries (Bash)

**Goal:** Wait until a URL returns HTTP 200, with a configurable number of retries and exponential backoff. This is what you use after a deployment before switching traffic.

**Steps:**
1. Save as `health_check.sh` and make it executable.
2. Start a test server in another terminal: `python3 -m http.server 8000`.
3. Run `./health_check.sh http://localhost:8000/ 5`.
4. Stop the server and run again to see the retries and failure.

**Script:**
```bash
#!/usr/bin/env bash
# health_check.sh - wait for an HTTP endpoint to become healthy
# usage: ./health_check.sh <url> [max_attempts] [initial_delay_seconds]
set -euo pipefail

URL="${1:?usage: $0 <url> [max_attempts] [initial_delay]}"
MAX_ATTEMPTS="${2:-5}"
DELAY="${3:-1}"
TIMEOUT=5

log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "${*:2}" >&2; }

check_once() {
  # prints the HTTP status code; 000 means no connection
  curl -s -o /dev/null -w '%{http_code}' --max-time "$TIMEOUT" "$URL" || true
}

for (( attempt = 1; attempt <= MAX_ATTEMPTS; attempt++ )); do
  code=$(check_once)
  if [[ "$code" == "200" ]]; then
    log INFO "Healthy: $URL returned 200 on attempt $attempt"
    exit 0
  fi
  if (( attempt < MAX_ATTEMPTS )); then
    log WARN "Attempt $attempt/$MAX_ATTEMPTS: got '$code', retrying in ${DELAY}s"
    sleep "$DELAY"
    DELAY=$(( DELAY * 2 ))
  fi
done

log ERROR "Unhealthy: $URL did not return 200 after $MAX_ATTEMPTS attempts (last code: $code)"
exit 1
```

**Expected output:**
```text
$ ./health_check.sh http://localhost:8000/ 5
2025-10-10 14:10:01 [INFO] Healthy: http://localhost:8000/ returned 200 on attempt 1

$ ./health_check.sh http://localhost:8001/ 3
2025-10-10 14:10:05 [WARN] Attempt 1/3: got '000', retrying in 1s
2025-10-10 14:10:06 [WARN] Attempt 2/3: got '000', retrying in 2s
2025-10-10 14:10:08 [ERROR] Unhealthy: http://localhost:8001/ did not return 200 after 3 attempts (last code: 000)
```

**Make it better:**
- Accept a list of URLs and check them all, failing if any one is unhealthy.
- Check that the response body contains a string such as `"status":"UP"` (use `curl -s` and `grep -q`).
- Add a maximum delay cap (for example 30 seconds) and random jitter.

---

## Lab 4 - Backup with rotation (Bash)

**Goal:** Create a timestamped `tar.gz` backup of a directory and keep only the newest N backups.

**Steps:**
1. Create test data: `mkdir -p data && for i in 1 2 3; do echo "file $i" > "data/f$i.txt"; done`
2. Save the script as `backup.sh`.
3. Run it several times: `for i in 1 2 3 4 5 6; do ./backup.sh data backups 3; sleep 1; done`
4. List `backups/`. Only 3 archives remain.

**Script:**
```bash
#!/usr/bin/env bash
# backup.sh - timestamped backup with rotation
# usage: ./backup.sh <source_dir> <backup_dir> [keep]
set -Eeuo pipefail

SRC="${1:?usage: $0 <source_dir> <backup_dir> [keep]}"
DEST="${2:?usage: $0 <source_dir> <backup_dir> [keep]}"
KEEP="${3:-7}"

log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "${*:2}"; }

[[ -d "$SRC" ]] || { log ERROR "Source $SRC is not a directory"; exit 1; }
[[ "$KEEP" =~ ^[1-9][0-9]*$ ]] || { log ERROR "keep must be a positive number"; exit 1; }
mkdir -p "$DEST"

name="$(basename "$(readlink -f "$SRC")")"
stamp="$(date +%Y%m%d-%H%M%S)"
archive="$DEST/${name}-${stamp}.tar.gz"
tmp="${archive}.partial"

trap 'rm -f "$tmp"' EXIT

log INFO "Creating $archive"
tar -czf "$tmp" -C "$(dirname "$(readlink -f "$SRC")")" "$name"
tar -tzf "$tmp" >/dev/null          # verify the archive can be read
mv "$tmp" "$archive"                # only complete archives get the final name
log INFO "Backup size: $(du -h "$archive" | cut -f1)"

# Rotation: newest first, delete everything after the first $KEEP
mapfile -t backups < <(ls -1t "$DEST"/"${name}"-*.tar.gz 2>/dev/null)
if (( ${#backups[@]} > KEEP )); then
  for old in "${backups[@]:KEEP}"; do
    log INFO "Removing old backup $old"
    rm -f -- "$old"
  done
fi
log INFO "Kept ${KEEP} newest backups (found ${#backups[@]} before rotation)"
```
(Using `ls -1t` is acceptable here because we created the file names ourselves and they never contain spaces or newlines.)

**Expected output (last run):**
```text
2025-10-10 14:20:06 [INFO] Creating backups/data-20251010-142006.tar.gz
2025-10-10 14:20:06 [INFO] Backup size: 4.0K
2025-10-10 14:20:06 [INFO] Removing old backup backups/data-20251010-142002.tar.gz
2025-10-10 14:20:06 [INFO] Kept 3 newest backups (found 4 before rotation)
$ ls backups/
data-20251010-142004.tar.gz  data-20251010-142005.tar.gz  data-20251010-142006.tar.gz
```

**Make it better:**
- Upload the archive to S3: `aws s3 cp "$archive" "s3://my-bucket/backups/"`, and use an S3 lifecycle rule for remote rotation.
- Write a checksum file (`sha256sum "$archive" > "$archive.sha256"`).
- Use rotation by age instead of count: `find "$DEST" -name '*.tar.gz' -mtime +7 -delete`.

---

## Lab 5 - Bulk user creation from a CSV (Bash, idempotent)

**Goal:** Create Linux users and groups from a CSV file. Running the script twice must not fail or create duplicates.

**Warning:** This lab changes system users. Run it in a VM or a throwaway container as root, not on your laptop or a shared server.

**Steps:**
1. Create the input file `users.csv` (below).
2. Save the script as `create_users.sh`.
3. Run `sudo ./create_users.sh users.csv`, then run it again and compare the output.
4. Verify: `id alice` and `getent group developers`.
5. Clean up: `for u in alice bob carol; do sudo userdel -r "$u"; done; sudo groupdel developers; sudo groupdel ops`

**Input file:**
```bash
cat > users.csv <<'EOF'
# username,group,shell
alice,developers,/bin/bash
bob,developers,/bin/bash
carol,ops,/bin/bash
bad user,ops,/bin/bash
EOF
```

**Script:**
```bash
#!/usr/bin/env bash
# create_users.sh - idempotent bulk user creation from CSV
# usage: sudo ./create_users.sh users.csv
set -euo pipefail

CSV="${1:?usage: $0 <users.csv>}"
[[ $EUID -eq 0 ]] || { echo "Run as root (sudo)" >&2; exit 1; }
[[ -r "$CSV" ]] || { echo "Cannot read $CSV" >&2; exit 1; }

created=0 skipped=0 failed=0

while IFS=, read -r user group shell || [[ -n "$user" ]]; do
  [[ -z "$user" || "$user" == \#* ]] && continue
  shell="${shell:-/bin/bash}"

  if ! [[ "$user" =~ ^[a-z_][a-z0-9_-]{0,31}$ ]]; then
    echo "INVALID  '$user' is not a valid username, skipping" >&2
    failed=$((failed + 1))
    continue
  fi

  if ! getent group "$group" >/dev/null; then
    groupadd "$group"
    echo "GROUP    created group $group"
  fi

  if id "$user" >/dev/null 2>&1; then
    usermod -aG "$group" "$user"     # make sure group membership is correct
    echo "EXISTS   $user (ensured membership in $group)"
    skipped=$((skipped + 1))
  else
    useradd -m -s "$shell" -G "$group" "$user"
    passwd -e "$user" >/dev/null 2>&1 || true   # force password set at first login
    echo "CREATED  $user in group $group"
    created=$((created + 1))
  fi
done < "$CSV"

echo "Summary: created=$created existing=$skipped invalid=$failed"
(( failed == 0 ))
```

**Expected output:**
```text
# first run
GROUP    created group developers
CREATED  alice in group developers
CREATED  bob in group developers
GROUP    created group ops
CREATED  carol in group ops
INVALID  'bad user' is not a valid username, skipping
Summary: created=3 existing=0 invalid=1

# second run
EXISTS   alice (ensured membership in developers)
EXISTS   bob (ensured membership in developers)
EXISTS   carol (ensured membership in ops)
INVALID  'bad user' is not a valid username, skipping
Summary: created=0 existing=3 invalid=1
```
The script exits with code 1 because of the invalid line, so a pipeline would flag it.

**Make it better:**
- Add an SSH public key column and write it to `~user/.ssh/authorized_keys` with correct permissions (`700` for `.ssh`, `600` for the file).
- Add a `--dry-run` flag that only prints what would change.
- Compare with how Ansible's `user` module does the same thing declaratively.

---

## Lab 6 - Safe release deploy with strict mode, trap, and rollback (Bash)

**Goal:** Practice a real deployment pattern: each release goes into its own folder, a `current` symlink points to the live one, and a failed health check rolls back automatically.

**Steps:**
1. Save as `deploy.sh`.
2. Deploy two versions: `./deploy.sh 1.0.0` then `./deploy.sh 1.1.0`.
3. Simulate a bad release: `FAIL_HEALTH=1 ./deploy.sh 1.2.0`. The script rolls back to 1.1.0.
4. Inspect: `ls -l /tmp/app/current` and `cat /tmp/app/current/VERSION`.

**Script:**
```bash
#!/usr/bin/env bash
# deploy.sh - symlink-based release with health check and automatic rollback
# usage: ./deploy.sh <version>
set -Eeuo pipefail

VERSION="${1:?usage: $0 <version>}"
APP_ROOT="${APP_ROOT:-/tmp/app}"
RELEASES="$APP_ROOT/releases"
CURRENT="$APP_ROOT/current"
KEEP=3

log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "${*:2}" >&2; }
on_error() { log ERROR "Failed at line $1: $2"; }
trap 'on_error $LINENO "$BASH_COMMAND"' ERR

health_check() {
  # Replace with a real check, for example: curl -fsS --max-time 5 http://localhost:8080/health
  [[ -f "$CURRENT/VERSION" ]] && [[ -z "${FAIL_HEALTH:-}" ]]
}

[[ "$VERSION" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]] || { log ERROR "Version must look like 1.2.3"; exit 2; }
mkdir -p "$RELEASES"

previous=""
[[ -L "$CURRENT" ]] && previous="$(readlink -f "$CURRENT")"

target="$RELEASES/$VERSION"
if [[ -d "$target" ]]; then
  log INFO "Release $VERSION already exists, reusing it"
else
  log INFO "Building release $VERSION"
  mkdir -p "$target.tmp"
  echo "$VERSION" > "$target.tmp/VERSION"
  echo "built at $(date -u +%FT%TZ)" > "$target.tmp/BUILD_INFO"
  mv "$target.tmp" "$target"
fi

log INFO "Switching current -> $VERSION"
ln -sfn "$target" "$CURRENT"

if health_check; then
  log INFO "Health check passed, $VERSION is live"
else
  log WARN "Health check failed for $VERSION"
  if [[ -n "$previous" ]]; then
    ln -sfn "$previous" "$CURRENT"
    log WARN "Rolled back to $(basename "$previous")"
  fi
  exit 1
fi

# Keep only the newest $KEEP releases (never delete the live one)
mapfile -t old < <(ls -1dt "$RELEASES"/*/ | sed 's:/$::' | tail -n +"$((KEEP + 1))")
for dir in "${old[@]}"; do
  [[ "$(readlink -f "$dir")" == "$(readlink -f "$CURRENT")" ]] && continue
  log INFO "Removing old release $(basename "$dir")"
  rm -rf -- "$dir"
done
```

**Expected output:**
```text
$ ./deploy.sh 1.1.0
2025-10-10 14:30:01 [INFO] Building release 1.1.0
2025-10-10 14:30:01 [INFO] Switching current -> 1.1.0
2025-10-10 14:30:01 [INFO] Health check passed, 1.1.0 is live

$ FAIL_HEALTH=1 ./deploy.sh 1.2.0
2025-10-10 14:30:10 [INFO] Building release 1.2.0
2025-10-10 14:30:10 [INFO] Switching current -> 1.2.0
2025-10-10 14:30:10 [WARN] Health check failed for 1.2.0
2025-10-10 14:30:10 [WARN] Rolled back to 1.1.0
$ cat /tmp/app/current/VERSION
1.1.0
```

**Make it better:**
- Replace `health_check` with a call to the Lab 3 script.
- Add a `rollback` subcommand that switches to the previous release by hand.
- Use `flock` so two deploys cannot run at the same time.

---

## Lab 7 - Cron-friendly log cleanup with locking and dry run (Bash)

**Goal:** Write a script that is safe to run from cron: fixed `PATH`, absolute paths, a lock to stop overlapping runs, a `--dry-run` mode, and protection against cleaning the wrong directory.

**Steps:**
1. Create test logs with different ages:
   ```bash
   mkdir -p /tmp/myapp-logs && cd /tmp/myapp-logs
   echo "today"   > app.log
   echo "old"     > app-old.log      && touch -d '3 days ago'  app-old.log
   echo "ancient" | gzip > app-ancient.log.gz && touch -d '10 days ago' app-ancient.log.gz
   cd -
   ```
2. Save the script as `log_cleanup.sh` and make it executable.
3. Run `./log_cleanup.sh --dry-run /tmp/myapp-logs`, then without `--dry-run`.
4. Add it to cron with `crontab -e` (example below).

**Script:**
```bash
#!/usr/bin/env bash
# log_cleanup.sh - delete very old compressed logs and compress old logs (cron-safe)
# usage: log_cleanup.sh [--dry-run] <log_dir>
set -euo pipefail
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

COMPRESS_AFTER_DAYS="${COMPRESS_AFTER_DAYS:-1}"
DELETE_AFTER_DAYS="${DELETE_AFTER_DAYS:-7}"

log() { printf '%s [log_cleanup] %s\n' "$(date '+%F %T')" "$*"; }

DRY_RUN=0
if [[ "${1:-}" == "--dry-run" ]]; then
  DRY_RUN=1
  shift
fi
LOG_DIR="${1:?usage: $0 [--dry-run] <log_dir>}"
[[ -d "$LOG_DIR" ]] || { log "ERROR: $LOG_DIR is not a directory"; exit 1; }
LOG_DIR="$(readlink -f "$LOG_DIR")"

case "$LOG_DIR" in
  /|/bin|/boot|/etc|/home|/usr|/var|/root)
    log "ERROR: refusing to clean $LOG_DIR"; exit 2 ;;
esac

# One lock per directory: a slow run is never overlapped by the next cron run
lock_file="/tmp/log_cleanup.$(printf '%s' "$LOG_DIR" | md5sum | cut -c1-8).lock"
exec 9>"$lock_file"
if ! flock -n 9; then
  log "Another cleanup is already running for $LOG_DIR, exiting"
  exit 0
fi

run() {
  if (( DRY_RUN )); then
    log "DRY RUN: $*"
  else
    "$@"
  fi
}

deleted=0 compressed=0

# 1) Delete compressed logs older than DELETE_AFTER_DAYS
while IFS= read -r -d '' f; do
  log "Deleting $f"
  run rm -f -- "$f"
  deleted=$((deleted + 1))
done < <(find "$LOG_DIR" -type f -name '*.gz' -mmin +"$((DELETE_AFTER_DAYS * 1440))" -print0)

# 2) Compress plain logs older than COMPRESS_AFTER_DAYS
while IFS= read -r -d '' f; do
  log "Compressing $f"
  run gzip -9 -- "$f"
  compressed=$((compressed + 1))
done < <(find "$LOG_DIR" -type f -name '*.log' -mmin +"$((COMPRESS_AFTER_DAYS * 1440))" -print0)

log "Done: deleted=$deleted compressed=$compressed dry_run=$DRY_RUN"
```

**Crontab entry (every day at 03:15):**
```text
15 3 * * * /opt/scripts/log_cleanup.sh /var/log/myapp >> /var/log/log_cleanup.log 2>&1
```

**Expected output:**
```text
$ ./log_cleanup.sh --dry-run /tmp/myapp-logs
2025-10-10 14:40:01 [log_cleanup] Deleting /tmp/myapp-logs/app-ancient.log.gz
2025-10-10 14:40:01 [log_cleanup] DRY RUN: rm -f -- /tmp/myapp-logs/app-ancient.log.gz
2025-10-10 14:40:01 [log_cleanup] Compressing /tmp/myapp-logs/app-old.log
2025-10-10 14:40:01 [log_cleanup] DRY RUN: gzip -9 -- /tmp/myapp-logs/app-old.log
2025-10-10 14:40:01 [log_cleanup] Done: deleted=1 compressed=1 dry_run=1

$ ./log_cleanup.sh /tmp/myapp-logs && ls /tmp/myapp-logs
...
app.log  app-old.log.gz
```

**Make it better:**
- Compare your script with `logrotate`, which is the standard tool for this job. Write an equivalent `/etc/logrotate.d/myapp` file.
- Convert the cron job to a systemd timer and see the logs with `journalctl -u`.
- Report the disk space freed (`du -sb` before and after).

---

## Lab 8 - API health checker (Python)

**Goal:** Check many HTTP endpoints in parallel with timeouts and retries, print a table or JSON, and exit with code 1 if any endpoint is unhealthy.

**Steps:**
1. Activate your venv (`source .venv/bin/activate`), with `requests` installed.
2. Start a local server in another terminal: `python3 -m http.server 8000`.
3. Save the script as `api_health.py`.
4. Run: `python3 api_health.py http://localhost:8000/ http://localhost:8000/missing http://localhost:8001/ https://example.com`
5. Try `--json` and `-v`.

**Script:**
```python
#!/usr/bin/env python3
"""api_health.py - check HTTP endpoints with timeouts, retries, and a clear exit code."""
import argparse
import json
import logging
import sys
import time
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

log = logging.getLogger("api_health")


def make_session(retries: int) -> requests.Session:
    retry = Retry(
        total=retries,
        backoff_factor=0.5,
        status_forcelist=[429, 502, 503, 504],
        allowed_methods=["GET", "HEAD"],
        raise_on_status=False,  # return the last response instead of raising
    )
    session = requests.Session()
    adapter = HTTPAdapter(max_retries=retry)
    session.mount("http://", adapter)
    session.mount("https://", adapter)
    session.headers["User-Agent"] = "api-health-checker/1.0"
    return session


def check(session, url: str, timeout: float, expect: int = 200) -> dict:
    start = time.monotonic()
    try:
        response = session.get(url, timeout=timeout)
        status, error = response.status_code, None
    except requests.RequestException as e:
        status, error = None, type(e).__name__
    elapsed_ms = int((time.monotonic() - start) * 1000)
    ok = status == expect
    log.debug("%s -> status=%s error=%s %dms", url, status, error, elapsed_ms)
    return {"url": url, "status": status, "ok": ok, "ms": elapsed_ms, "error": error}


def load_urls(args) -> list[str]:
    urls = list(args.urls)
    if args.file:
        for line in Path(args.file).read_text(encoding="utf-8").splitlines():
            line = line.strip()
            if line and not line.startswith("#"):
                urls.append(line)
    return urls


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("urls", nargs="*", help="URLs to check")
    parser.add_argument("-f", "--file", help="file with one URL per line")
    parser.add_argument("--timeout", type=float, default=5.0, help="seconds per request")
    parser.add_argument("--retries", type=int, default=2)
    parser.add_argument("--expect", type=int, default=200, help="expected status code")
    parser.add_argument("--workers", type=int, default=8)
    parser.add_argument("--json", action="store_true")
    parser.add_argument("-v", "--verbose", action="store_true")
    args = parser.parse_args(argv)

    logging.basicConfig(level=logging.DEBUG if args.verbose else logging.WARNING,
                        format="%(asctime)s %(levelname)s %(message)s")

    urls = load_urls(args)
    if not urls:
        parser.error("give at least one URL or --file")

    def worker(url: str) -> dict:
        with make_session(args.retries) as session:   # one session per task: thread-safe
            return check(session, url, args.timeout, args.expect)

    with ThreadPoolExecutor(max_workers=args.workers) as pool:
        results = list(pool.map(worker, urls))

    if args.json:
        print(json.dumps(results, indent=2))
    else:
        for r in results:
            state = "UP  " if r["ok"] else "DOWN"
            detail = r["status"] if r["status"] is not None else r["error"]
            print(f"{state} {r['url']:<40} {str(detail):<22} {r['ms']:>6} ms")
        down = sum(not r["ok"] for r in results)
        print(f"\n{len(results) - down}/{len(results)} endpoints healthy")

    return 0 if all(r["ok"] for r in results) else 1


if __name__ == "__main__":
    sys.exit(main())
```

**Expected output:**
```text
UP   http://localhost:8000/                   200                         4 ms
DOWN http://localhost:8000/missing            404                         3 ms
DOWN http://localhost:8001/                   ConnectionError          1510 ms
UP   https://example.com                      200                       180 ms

2/4 endpoints healthy
$ echo $?
1
```
(The `ConnectionError` takes longer because of the retries with backoff.)

**Make it better:**
- Read endpoints and expected codes from a YAML file.
- Also check the response body (for example JSON `{"status": "UP"}`) and the TLS certificate expiry date.
- Push the results to a Prometheus Pushgateway or send a Slack message when something is down.

---

## Lab 9 - JSON/YAML config validator (Python)

**Goal:** Validate application config files before deployment: required keys, types, allowed values, and "no secrets in config" rules. Use it as a CI step that fails the pipeline on bad config.

**Steps:**
1. Install PyYAML in your venv: `pip install pyyaml`.
2. Create the sample files (below).
3. Save the script as `config_validator.py`.
4. Run `python3 config_validator.py good.yaml bad.json broken.yaml` and check `echo $?`.

**Sample files:**
```bash
cat > good.yaml <<'EOF'
app_name: web-api
environment: prod
port: 8080
replicas: 3
database:
  host: db.internal
  name: orders
EOF

cat > bad.json <<'EOF'
{
  "app_name": "worker",
  "environment": "production",
  "port": "8080",
  "replicas": 1,
  "database": {"host": "db.internal", "password": "secret123"}
}
EOF

cat > broken.yaml <<'EOF'
app_name: web
environment: [dev
EOF
```

**Script:**
```python
#!/usr/bin/env python3
"""config_validator.py - validate application config files (JSON or YAML)."""
import argparse
import json
import sys
from pathlib import Path

import yaml

REQUIRED = {
    "app_name": str,
    "environment": str,
    "port": int,
    "replicas": int,
    "database": dict,
}
ALLOWED_ENVS = {"dev", "staging", "prod"}
FORBIDDEN_KEYS = {"password", "secret", "token", "api_key"}


def is_int(value) -> bool:
    # bool is a subclass of int in Python, so exclude it explicitly
    return isinstance(value, int) and not isinstance(value, bool)


def load_file(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    if path.suffix == ".json":
        data = json.loads(text)
    elif path.suffix in (".yaml", ".yml"):
        data = yaml.safe_load(text)
    else:
        raise ValueError(f"unsupported file type '{path.suffix}'")
    if not isinstance(data, dict):
        raise ValueError("top level must be a mapping (key: value)")
    return data


def validate(cfg: dict) -> list[str]:
    errors = []
    for key, expected in REQUIRED.items():
        if key not in cfg:
            errors.append(f"missing required key '{key}'")
            continue
        value = cfg[key]
        ok = is_int(value) if expected is int else isinstance(value, expected)
        if not ok:
            errors.append(f"'{key}' must be {expected.__name__}, got {type(value).__name__}")

    env = cfg.get("environment")
    if isinstance(env, str) and env not in ALLOWED_ENVS:
        errors.append(f"'environment' must be one of {', '.join(sorted(ALLOWED_ENVS))}; got '{env}'")

    port = cfg.get("port")
    if is_int(port) and not 1 <= port <= 65535:
        errors.append(f"'port' must be between 1 and 65535; got {port}")

    replicas = cfg.get("replicas")
    if is_int(replicas):
        if replicas < 1:
            errors.append("'replicas' must be at least 1")
        elif env == "prod" and replicas < 2:
            errors.append("'replicas' must be at least 2 in prod")

    db = cfg.get("database")
    if isinstance(db, dict):
        for key in ("host", "name"):
            if not db.get(key):
                errors.append(f"database.{key} is required")
        for key in sorted(FORBIDDEN_KEYS & db.keys()):
            errors.append(f"database.{key} must not be in the config file; use a secret manager")
    return errors


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("files", nargs="+", type=Path)
    args = parser.parse_args(argv)

    failed = 0
    for path in args.files:
        try:
            errors = validate(load_file(path))
        except OSError as e:
            errors = [f"cannot read file: {e.strerror}"]
        except (ValueError, yaml.YAMLError) as e:   # JSONDecodeError is a ValueError
            errors = [f"cannot parse file: {str(e).splitlines()[0]}"]

        if errors:
            failed += 1
            print(f"FAIL  {path}")
            for err in errors:
                print(f"      - {err}")
        else:
            print(f"OK    {path}")

    print(f"\n{len(args.files) - failed}/{len(args.files)} files valid")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(main())
```

**Expected output:**
```text
OK    good.yaml
FAIL  bad.json
      - 'port' must be int, got str
      - 'environment' must be one of dev, prod, staging; got 'production'
      - database.name is required
      - database.password must not be in the config file; use a secret manager
FAIL  broken.yaml
      - cannot parse file: while parsing a flow sequence

1/3 files valid
$ echo $?
1
```

**Make it better:**
- Replace the hand-written rules with a JSON Schema and the `jsonschema` package.
- Add it as a pre-commit hook or a CI job that runs on every pull request.
- Validate every document in a multi-document Kubernetes YAML file with `yaml.safe_load_all`.

---

## Lab 10 - Log analyzer CLI (Python)

**Goal:** Rebuild the Lab 2 log parser in Python with a regular expression, `collections.Counter`, support for `.gz` files, and JSON output. Compare the two versions.

**Steps:**
1. Reuse `access.log` from Lab 2.
2. Save the script as `log_analyzer.py`.
3. Run `python3 log_analyzer.py access.log --top 3` and `python3 log_analyzer.py access.log --json`.
4. Test with a compressed file: `gzip -k access.log && python3 log_analyzer.py access.log.gz`.

**Script:**
```python
#!/usr/bin/env python3
"""log_analyzer.py - summarize web access logs (combined log format)."""
import argparse
import gzip
import json
import re
import sys
from collections import Counter
from typing import Iterable

LINE_RE = re.compile(
    r'^(?P<ip>\S+) \S+ \S+ \[(?P<time>[^\]]+)\] '
    r'"(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" (?P<status>\d{3}) (?P<size>\d+|-)'
)


def open_log(path: str):
    if path.endswith(".gz"):
        return gzip.open(path, "rt", encoding="utf-8", errors="replace")
    return open(path, encoding="utf-8", errors="replace")


def analyze(lines: Iterable[str], top: int = 10) -> dict:
    ips, statuses, error_paths = Counter(), Counter(), Counter()
    total = bad = total_bytes = 0
    for line in lines:
        m = LINE_RE.match(line)
        if not m:
            bad += 1
            continue
        total += 1
        ips[m["ip"]] += 1
        statuses[m["status"]] += 1
        if m["status"].startswith("5"):
            error_paths[m["path"]] += 1
        if m["size"] != "-":
            total_bytes += int(m["size"])
    errors = sum(n for code, n in statuses.items() if code.startswith("5"))
    return {
        "total_requests": total,
        "malformed_lines": bad,
        "total_bytes": total_bytes,
        "error_rate_percent": round(errors * 100 / total, 1) if total else 0.0,
        "top_ips": ips.most_common(top),
        "status_codes": dict(statuses.most_common()),
        "top_error_paths": error_paths.most_common(top),
    }


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("logfile")
    parser.add_argument("--top", type=int, default=10)
    parser.add_argument("--json", action="store_true")
    args = parser.parse_args(argv)

    try:
        with open_log(args.logfile) as f:
            report = analyze(f, args.top)
    except OSError as e:
        print(f"ERROR: cannot read {args.logfile}: {e.strerror}", file=sys.stderr)
        return 1

    if args.json:
        print(json.dumps(report, indent=2))
        return 0

    print(f"Total requests: {report['total_requests']} "
          f"(malformed lines: {report['malformed_lines']})")
    print(f"5xx error rate: {report['error_rate_percent']}%")
    print(f"\nTop {args.top} IPs:")
    for ip, count in report["top_ips"]:
        print(f"  {ip:<16} {count}")
    print("\nStatus codes:")
    for code, count in report["status_codes"].items():
        print(f"  {code}  {count}")
    print("\nPaths with 5xx errors:")
    for path, count in report["top_error_paths"]:
        print(f"  {path:<20} {count}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Expected output:**
```text
$ python3 log_analyzer.py access.log --top 3
Total requests: 8 (malformed lines: 0)
5xx error rate: 37.5%

Top 3 IPs:
  192.168.1.10     3
  192.168.1.11     2
  10.0.0.5         2

Status codes:
  200  4
  500  1
  502  1
  404  1
  503  1

Paths with 5xx errors:
  /api/users           2
  /api/orders          1
```

**Make it better:**
- Add `--status 5xx` and `--since "10/Oct/2025:10:00:05"` filters.
- Add requests per minute (group by the first 17 characters of the time field).
- Measure the speed of the Bash and Python versions on a 1 million line file with `time`.

---

## Lab 11 - AWS waste report with boto3: unattached EBS volumes and stopped instances (Python)

**Goal:** Find resources that cost money but are probably not used: EBS volumes in the `available` state (not attached) and EC2 instances that are stopped (their EBS volumes are still billed). The script is read-only by default; deletion needs an explicit flag.

**Cost and safety notes:**
- Listing resources (`Describe*` calls) is free.
- To create something to find, create one small volume (1 GiB gp3). It costs only a few cents per month, and may be covered by the free tier or credits on a new account. **Delete it when you finish.**
- Use a test account or sandbox, never production, for the `--delete` option.
- Required IAM permissions: `ec2:DescribeVolumes`, `ec2:DescribeInstances`, `ec2:DescribeRegions`, and `ec2:DeleteVolume` (only for `--delete`).

**Steps:**
1. Configure credentials: `aws configure` (or use an IAM role / SSO profile). Check with `aws sts get-caller-identity`.
2. Create a test volume:
   ```bash
   aws ec2 create-volume --region us-east-1 --availability-zone us-east-1a \
     --size 1 --volume-type gp3 \
     --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=lab-unused}]'
   ```
3. Save the script as `aws_waste_report.py` and run `python3 aws_waste_report.py --region us-east-1`.
4. Try a dry-run delete: `python3 aws_waste_report.py --region us-east-1 --delete`.
5. **Cleanup:** `aws ec2 delete-volume --region us-east-1 --volume-id vol-xxxxxxxx` (or run with `--delete --yes`).

**Script:**
```python
#!/usr/bin/env python3
"""aws_waste_report.py - list unattached EBS volumes and stopped EC2 instances."""
import argparse
import re
import sys
from datetime import datetime, timezone

import boto3
from botocore.exceptions import ClientError, NoCredentialsError

STOP_TIME_RE = re.compile(r"\((\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) GMT\)")


def name_tag(tags) -> str:
    return {t["Key"]: t["Value"] for t in tags or []}.get("Name", "-")


def unattached_volumes(ec2) -> list[dict]:
    now = datetime.now(timezone.utc)
    found = []
    paginator = ec2.get_paginator("describe_volumes")
    for page in paginator.paginate(Filters=[{"Name": "status", "Values": ["available"]}]):
        for v in page["Volumes"]:
            found.append({
                "id": v["VolumeId"],
                "size_gib": v["Size"],
                "type": v["VolumeType"],
                "age_days": (now - v["CreateTime"]).days,
                "name": name_tag(v.get("Tags")),
            })
    return found


def stopped_instances(ec2) -> list[dict]:
    now = datetime.now(timezone.utc)
    found = []
    paginator = ec2.get_paginator("describe_instances")
    pages = paginator.paginate(Filters=[{"Name": "instance-state-name", "Values": ["stopped"]}])
    for page in pages:
        for reservation in page["Reservations"]:
            for inst in reservation["Instances"]:
                # Example reason: "User initiated (2025-10-01 10:00:00 GMT)"
                m = STOP_TIME_RE.search(inst.get("StateTransitionReason", ""))
                days = None
                if m:
                    stopped_at = datetime.strptime(m.group(1), "%Y-%m-%d %H:%M:%S")
                    days = (now - stopped_at.replace(tzinfo=timezone.utc)).days
                found.append({
                    "id": inst["InstanceId"],
                    "type": inst["InstanceType"],
                    "stopped_days": days,
                    "name": name_tag(inst.get("Tags")),
                })
    return found


def delete_volumes(ec2, volumes: list[dict], really: bool) -> None:
    for v in volumes:
        try:
            ec2.delete_volume(VolumeId=v["id"], DryRun=not really)
            print(f"  deleted {v['id']}")
        except ClientError as e:
            code = e.response["Error"]["Code"]
            if code == "DryRunOperation":
                print(f"  [dry run] would delete {v['id']} (permission check passed)")
            else:
                print(f"  could not delete {v['id']}: {code}", file=sys.stderr)


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--region", default="us-east-1")
    parser.add_argument("--profile", help="AWS CLI profile name")
    parser.add_argument("--min-age-days", type=int, default=0,
                        help="only report volumes at least this old")
    parser.add_argument("--delete", action="store_true", help="delete reported volumes")
    parser.add_argument("--yes", action="store_true", help="really delete (otherwise dry run)")
    args = parser.parse_args(argv)

    try:
        session = boto3.Session(profile_name=args.profile, region_name=args.region)
        ec2 = session.client("ec2")
        volumes = [v for v in unattached_volumes(ec2) if v["age_days"] >= args.min_age_days]
        instances = stopped_instances(ec2)
    except NoCredentialsError:
        print("ERROR: no AWS credentials found (run 'aws configure')", file=sys.stderr)
        return 2
    except ClientError as e:
        print(f"ERROR: {e.response['Error']['Code']}: {e.response['Error']['Message']}",
              file=sys.stderr)
        return 2

    print(f"Region: {args.region}")
    print(f"\nUnattached EBS volumes: {len(volumes)} "
          f"(total {sum(v['size_gib'] for v in volumes)} GiB)")
    for v in volumes:
        print(f"  {v['id']}  {v['size_gib']:>5} GiB  {v['type']:<4}  "
              f"{v['age_days']:>4} days old  name={v['name']}")

    print(f"\nStopped EC2 instances: {len(instances)}")
    for i in instances:
        days = "unknown" if i["stopped_days"] is None else f"{i['stopped_days']} days"
        print(f"  {i['id']}  {i['type']:<10}  stopped {days:<10}  name={i['name']}")

    if args.delete and volumes:
        print("\nDeleting volumes" + ("" if args.yes else " (DRY RUN, add --yes to delete)"))
        delete_volumes(ec2, volumes, really=args.yes)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Expected output:**
```text
Region: us-east-1

Unattached EBS volumes: 1 (total 1 GiB)
  vol-0a1b2c3d4e5f67890      1 GiB  gp3      0 days old  name=lab-unused

Stopped EC2 instances: 0

Deleting volumes (DRY RUN, add --yes to delete)
  [dry run] would delete vol-0a1b2c3d4e5f67890 (permission check passed)
```

**Make it better:**
- Loop over all regions (`ec2.describe_regions()`), since forgotten resources often hide in other regions.
- Estimate monthly cost (for example, size in GiB multiplied by the gp3 price per GiB-month in your region).
- Also report old snapshots, unused Elastic IPs (`describe_addresses` with no `AssociationId`), and unattached load balancers.
- Run it weekly as a Lambda function on an EventBridge schedule and post the report to a chat channel.
- Write tests with the `moto` library, which fakes AWS in memory.

---

## Lab 12 - Unit tests with pytest for your tools (Python)

**Goal:** Write fast tests for the tools from Labs 8, 9, and 10. Tests must not call the real network.

**Steps:**
1. Put `api_health.py`, `config_validator.py`, and `log_analyzer.py` in the same folder.
2. Save the tests below as `test_tools.py` in that folder.
3. Run `pytest -v`.
4. Break something on purpose (for example change the port range check to `1 <= port <= 1000`) and see the test fail.

**Tests:**
```python
# test_tools.py
import json

import pytest
import requests

import api_health
import config_validator
import log_analyzer

VALID = {
    "app_name": "web",
    "environment": "prod",
    "port": 8080,
    "replicas": 3,
    "database": {"host": "db", "name": "orders"},
}


# ---------- config_validator ----------
def test_valid_config_has_no_errors():
    assert config_validator.validate(VALID) == []


@pytest.mark.parametrize("change, expected", [
    ({"port": 70000}, "between 1 and 65535"),
    ({"port": True}, "'port' must be int"),
    ({"environment": "qa"}, "must be one of"),
    ({"replicas": 1}, "at least 2 in prod"),
    ({"database": {"host": "db", "name": "x", "password": "p"}}, "secret manager"),
])
def test_invalid_configs(change, expected):
    errors = config_validator.validate({**VALID, **change})
    assert any(expected in e for e in errors), errors


def test_missing_key():
    cfg = {k: v for k, v in VALID.items() if k != "port"}
    assert "missing required key 'port'" in config_validator.validate(cfg)


def test_load_yaml_and_json(tmp_path):
    y = tmp_path / "c.yaml"
    y.write_text("app_name: web\nport: 80\n")
    j = tmp_path / "c.json"
    j.write_text(json.dumps({"port": 80}))
    assert config_validator.load_file(y)["port"] == 80
    assert config_validator.load_file(j) == {"port": 80}


def test_main_exit_code(tmp_path, capsys):
    bad = tmp_path / "bad.json"
    bad.write_text("{not json")
    assert config_validator.main([str(bad)]) == 1
    assert "cannot parse file" in capsys.readouterr().out


# ---------- log_analyzer ----------
LINES = [
    '1.1.1.1 - - [10/Oct/2025:10:00:01 +0000] "GET / HTTP/1.1" 200 100 "-" "x"\n',
    '1.1.1.1 - - [10/Oct/2025:10:00:02 +0000] "GET /api HTTP/1.1" 500 10 "-" "x"\n',
    '2.2.2.2 - - [10/Oct/2025:10:00:03 +0000] "GET / HTTP/1.1" 200 - "-" "x"\n',
    "garbage line\n",
]


def test_analyze_counts():
    report = log_analyzer.analyze(LINES, top=1)
    assert report["total_requests"] == 3
    assert report["malformed_lines"] == 1
    assert report["top_ips"] == [("1.1.1.1", 2)]
    assert report["error_rate_percent"] == 33.3
    assert report["total_bytes"] == 110
    assert report["top_error_paths"] == [("/api", 1)]


def test_analyze_empty():
    assert log_analyzer.analyze([])["error_rate_percent"] == 0.0


# ---------- api_health (no real network: fake session) ----------
class FakeResponse:
    def __init__(self, status_code):
        self.status_code = status_code


class FakeSession:
    def __init__(self, status=None, exc=None):
        self.status, self.exc = status, exc

    def __enter__(self):          # main() uses "with make_session(...) as session"
        return self

    def __exit__(self, *exc):
        return False

    def get(self, url, timeout):
        if self.exc:
            raise self.exc
        return FakeResponse(self.status)


def test_check_up():
    result = api_health.check(FakeSession(status=200), "http://x", timeout=1)
    assert result["ok"] is True and result["status"] == 200


def test_check_wrong_status():
    result = api_health.check(FakeSession(status=503), "http://x", timeout=1)
    assert result["ok"] is False and result["status"] == 503


def test_check_connection_error():
    session = FakeSession(exc=requests.ConnectionError("refused"))
    result = api_health.check(session, "http://x", timeout=1)
    assert result["ok"] is False
    assert result["error"] == "ConnectionError"


def test_main_uses_exit_code(monkeypatch):
    monkeypatch.setattr(api_health, "make_session", lambda retries: FakeSession(status=500))
    assert api_health.main(["http://x"]) == 1
```

**Expected output:**
```text
$ pytest -v
test_tools.py::test_valid_config_has_no_errors PASSED
test_tools.py::test_invalid_configs[change0-between 1 and 65535] PASSED
...
test_tools.py::test_main_uses_exit_code PASSED
==================== 15 passed in 0.12s ====================
```

**Make it better:**
- Measure coverage: `pip install pytest-cov && pytest --cov=. --cov-report=term-missing`.
- Run `pytest`, `shellcheck *.sh`, and `ruff check .` in a CI pipeline on every push.
- Test the boto3 script with `moto` (`@mock_aws` decorator) so no real AWS calls are made.
- Write Bash tests with `bats-core` for `disk_alert.sh` and `backup.sh`.

---

## Practice tasks

Do these on your own. Each one takes 10 to 30 minutes. Run ShellCheck on every Bash answer.

**Bash**

1. Write a script that prints the number of arguments, then each argument on its own line with its position (`1: foo`). Test it with an argument that contains spaces.
2. Write a script that takes a directory and prints how many files, directories, and symlinks it contains (use `find -type`).
3. Write `ensure_line.sh <file> <line>` that adds a line to a file only if it is not already present. Run it three times and prove the file has the line once.
4. Write a script that prints the top 5 processes by memory usage with their PID, user, and memory percentage (hint: `ps -eo pid,user,%mem,comm --sort=-%mem`).
5. Write a script that checks whether a list of commands (`git`, `docker`, `kubectl`, `jq`) is installed and prints a clear table of OK / MISSING. Exit with 1 if any is missing.
6. Write a script that reads `hosts.txt` (one host per line, `#` comments allowed) and pings each host once with a 2 second timeout, printing UP or DOWN.
7. Use an associative array to count how many users in `/etc/passwd` use each login shell.
8. Write a script that creates a temporary directory, does some work in it, and always deletes it, even when you press Ctrl+C (use `trap`).
9. Write a script that replaces `version: x.y.z` in a YAML file with a new version passed as an argument, using `sed -i`, and prints the line before and after.
10. Write a script that prints all lines between `BEGIN` and `END` markers in a file (hint: `sed -n '/BEGIN/,/END/p'` or `awk`).
11. Write a crontab line that runs a script every 15 minutes on weekdays between 08:00 and 18:00, and sends all output to a log file.
12. Take any script you wrote earlier, remove `set -euo pipefail`, introduce a typo in a variable name, and observe the difference with and without strict mode.

**Python**

13. Write a Python script that reads environment variables `APP_ENV` and `APP_PORT`, uses defaults if they are missing, validates that the port is a number, and prints a JSON summary.
14. Write a function `human_size(bytes) -> str` that returns values like `1.5 KiB`, `20.0 MiB`. Write 4 pytest cases for it.
15. Write a script that lists all files under a directory larger than N megabytes (argument) using `pathlib.rglob`, sorted by size.
16. Use `subprocess.run` to call `git log --oneline -n 5` in a repository and print the commit messages as a JSON list. Handle the case where the folder is not a Git repository.
17. Call a public JSON API (for example `https://api.github.com/repos/kubernetes/kubernetes`) with a timeout, and print three fields. Handle a timeout and a 404 response gracefully.
18. Write a script that converts a YAML file to JSON and back, and confirms the data is the same after the round trip.
19. With `boto3`, list all S3 buckets and their regions (`get_bucket_location`). Handle the `AccessDenied` error for a bucket.
20. Add `argparse` with `--verbose` and `--dry-run` to one of your earlier Python scripts, and use `logging` instead of `print` for messages.

---

## Coding challenges

Try each challenge for at least 20 minutes before opening the solution.

### Challenge 1 - Generic retry function (Bash)

Write a Bash function `retry <attempts> <initial_delay> <command...>` that runs a command until it succeeds, doubling the delay after each failure, and returns 1 if all attempts fail.

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

retry() {
  local attempts="$1" delay="$2"
  shift 2
  local n=1
  # a command used as a loop condition does not trigger "set -e"
  until "$@"; do
    if (( n >= attempts )); then
      echo "Failed after $n attempts: $*" >&2
      return 1
    fi
    echo "Attempt $n/$attempts failed, retrying in ${delay}s: $*" >&2
    sleep "$delay"
    n=$((n + 1))
    delay=$((delay * 2))
  done
}

retry 3 1 curl -fsS --max-time 3 -o /dev/null https://example.com && echo "example.com is reachable"
retry 3 1 false || echo "Gave up as expected"
```
Key ideas: `"$@"` keeps the command and its arguments exactly as given; `until` stops on the first success; the function returns 1 so the caller can decide what to do.
</details>

### Challenge 2 - Largest files in a directory (Bash)

Print the N largest files under a directory with human-readable sizes. Must work with file names that contain spaces, must not cross into other filesystems, and must not crash on "Permission denied".

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
# largest_files.sh [dir] [n]
set -euo pipefail

dir="${1:-.}"
n="${2:-5}"
[[ -d "$dir" ]] || { echo "Not a directory: $dir" >&2; exit 1; }

{ find "$dir" -xdev -type f -printf '%s\t%p\n' 2>/dev/null || true; } \
  | sort -rn \
  | awk -v n="$n" 'NR <= n' \
  | while IFS=$'\t' read -r size path; do
      printf '%8s  %s\n' "$(numfmt --to=iec "$size")" "$path"
    done
```
Key ideas:
- `-printf '%s\t%p\n'` gives size and path separated by a tab, so spaces in names are safe.
- `find` returns 1 on "Permission denied"; `|| true` stops `pipefail` from failing the script.
- `awk 'NR <= n'` is used instead of `head` because with `pipefail`, `head` closing the pipe early can make `sort` exit with SIGPIPE (code 141) and fail the script.
- Alternative one-liner for interactive use: `du -ah "$dir" 2>/dev/null | sort -rh | head -n 5`.
</details>

### Challenge 3 - TLS certificate expiry checker (Bash)

For each domain passed as an argument, print how many days are left until its TLS certificate expires. Print `WARN` when fewer than `WARN_DAYS` (default 30) remain. Exit 0 if all are fine, 1 if any warning, 2 if any domain could not be checked.

<details>
<summary>Solution</summary>

```bash
#!/usr/bin/env bash
# cert_check.sh domain1 [domain2 ...]   (needs openssl and GNU date)
set -euo pipefail

WARN_DAYS="${WARN_DAYS:-30}"
(( $# > 0 )) || { echo "usage: $0 domain [domain...]" >&2; exit 2; }

status=0
for domain in "$@"; do
  end_date=$(echo | timeout 10 openssl s_client -servername "$domain" -connect "${domain}:443" 2>/dev/null \
               | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2) || true

  if [[ -z "$end_date" ]]; then
    echo "ERROR  $domain: could not read certificate"
    status=2
    continue
  fi

  days=$(( ( $(date -d "$end_date" +%s) - $(date +%s) ) / 86400 ))
  if (( days < WARN_DAYS )); then
    echo "WARN   $domain expires in $days days ($end_date)"
    if (( status < 1 )); then status=1; fi
  else
    echo "OK     $domain expires in $days days"
  fi
done
exit "$status"
```
Example: `./cert_check.sh example.com github.com no-such-host.invalid`
</details>

### Challenge 4 - Compare two .env files (Python)

Write `envdiff.py <file1> <file2>` that reports keys missing in either file and keys whose values differ. Do **not** print values (they may be secrets). Exit 0 if identical, 1 if different, 2 on error.

<details>
<summary>Solution</summary>

```python
#!/usr/bin/env python3
"""envdiff.py - compare the keys and values of two .env files."""
import sys
from pathlib import Path


def parse_env(path: str) -> dict[str, str]:
    result = {}
    for number, raw in enumerate(Path(path).read_text(encoding="utf-8").splitlines(), 1):
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        if line.startswith("export "):
            line = line[len("export "):]
        key, sep, value = line.partition("=")
        if not sep or not key.strip():
            raise ValueError(f"{path}:{number}: expected KEY=VALUE")
        result[key.strip()] = value.strip().strip('"').strip("'")
    return result


def diff(a: dict, b: dict) -> dict[str, list[str]]:
    return {
        "only_in_first": sorted(a.keys() - b.keys()),
        "only_in_second": sorted(b.keys() - a.keys()),
        "different_values": sorted(k for k in a.keys() & b.keys() if a[k] != b[k]),
    }


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("usage: envdiff.py <file1> <file2>", file=sys.stderr)
        return 2
    try:
        first, second = parse_env(argv[0]), parse_env(argv[1])
    except (OSError, ValueError) as e:
        print(f"ERROR: {e}", file=sys.stderr)
        return 2

    result = diff(first, second)
    for key in result["only_in_first"]:
        print(f"MISSING in {argv[1]}: {key}")
    for key in result["only_in_second"]:
        print(f"MISSING in {argv[0]}: {key}")
    for key in result["different_values"]:
        print(f"DIFFERENT value: {key}")
    if not any(result.values()):
        print("Files have the same keys and values")
        return 0
    return 1


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```
Test:
```bash
printf 'DB_HOST=db\nDB_PORT=5432\nDEBUG=false\n' > staging.env
printf 'DB_HOST=prod-db\nDB_PORT=5432\nLOG_LEVEL=info\n' > prod.env
python3 envdiff.py staging.env prod.env
# MISSING in prod.env: DEBUG
# MISSING in staging.env: LOG_LEVEL
# DIFFERENT value: DB_HOST
```
</details>

### Challenge 5 - Find duplicate files (Python)

Find duplicate files under a directory by content and report how much space could be saved. It must be fast for large directories.

<details>
<summary>Solution</summary>

```python
#!/usr/bin/env python3
"""dupes.py - find duplicate files by size first, then by SHA-256 hash."""
import hashlib
import sys
from collections import defaultdict
from pathlib import Path


def sha256(path: Path, chunk_size: int = 1024 * 1024) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as f:
        for block in iter(lambda: f.read(chunk_size), b""):
            digest.update(block)
    return digest.hexdigest()


def find_duplicates(root: str) -> list[list[Path]]:
    by_size: dict[int, list[Path]] = defaultdict(list)
    for p in Path(root).rglob("*"):
        try:
            if p.is_file() and not p.is_symlink():
                by_size[p.stat().st_size].append(p)
        except OSError:
            continue

    by_hash: dict[str, list[Path]] = defaultdict(list)
    for size, paths in by_size.items():
        if size == 0 or len(paths) < 2:      # a unique size cannot have duplicates
            continue
        for p in paths:
            try:
                by_hash[sha256(p)].append(p)
            except OSError:
                continue
    return [sorted(group) for group in by_hash.values() if len(group) > 1]


def main() -> int:
    root = sys.argv[1] if len(sys.argv) > 1 else "."
    groups = find_duplicates(root)
    wasted = 0
    for group in groups:
        size = group[0].stat().st_size
        wasted += size * (len(group) - 1)
        print(f"{len(group)} copies, {size} bytes each:")
        for p in group:
            print(f"   {p}")
    print(f"\n{len(groups)} duplicate groups, {wasted} bytes could be saved")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```
Key ideas: grouping by size first avoids hashing most files; reading in 1 MiB chunks keeps memory low for big files; SHA-256 makes accidental matches practically impossible.
</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).


