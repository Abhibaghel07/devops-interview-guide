# 03 - Cheat Sheet: Bash and Python for DevOps

One-page revision. Read it the day before an interview.

---

## Bash syntax

| Task | Syntax |
|------|--------|
| Shebang | `#!/usr/bin/env bash` |
| Strict mode | `set -euo pipefail` (add `-E` to make ERR traps work in functions) |
| Debug | `set -x` / `bash -x script.sh` / `bash -n script.sh` (syntax check only) |
| Variable | `name="value"` (no spaces around `=`) |
| Use variable | `"$name"` or `"${name}"` - always quote |
| Command output | `now=$(date +%F)` |
| Arithmetic | `$(( a + b ))`, `(( count++ ))` |
| Default value | `${PORT:-8080}` |
| Required value | `${DB_HOST:?DB_HOST is required}` |
| String length | `${#name}` |
| Remove suffix / prefix | `${file%.log}` / `${path##*/}` (basename) |
| Replace | `${text//old/new}` |
| Upper / lower | `${name^^}` / `${name,,}` |
| Substring | `${name:0:3}` |
| If | `if [[ -f "$f" ]]; then ...; elif ...; else ...; fi` |
| Case | `case "$x" in a\|b) ... ;; *) ... ;; esac` |
| For list | `for s in "${servers[@]}"; do ...; done` |
| For counter | `for ((i=0; i<5; i++)); do ...; done` |
| While read | `while IFS= read -r line; do ...; done < file` |
| Function | `name() { local x="$1"; ...; return 0; }` |
| Array | `arr=(a b c)`, `"${arr[@]}"`, `${#arr[@]}`, `arr+=(d)` |
| Assoc. array | `declare -A m=([k]=v)`, `"${!m[@]}"` (keys), `"${m[k]}"` |
| File to array | `mapfile -t lines < file` |
| Here-doc | `cat <<'EOF' > file ... EOF` (quoted = no expansion) |
| Here-string | `grep x <<< "$text"` |
| Process substitution | `diff <(sort a) <(sort b)` |
| Trap | `trap cleanup EXIT`, `trap 'echo err $LINENO' ERR` |
| Redirect | `> out`, `>> append`, `2> err`, `&> both`, `2>&1`, `>&2` (to stderr) |
| Lock | `exec 9>/tmp/x.lock; flock -n 9 \|\| exit 0` |
| Temp files | `tmp=$(mktemp)`, `dir=$(mktemp -d)` |

## Special variables

| Variable | Meaning |
|----------|---------|
| `$0` | Script name |
| `$1` .. `$9`, `${10}` | Positional arguments |
| `$#` | Number of arguments |
| `"$@"` | All arguments, each as a separate word (use this) |
| `"$*"` | All arguments joined into one string |
| `$?` | Exit code of the last command |
| `$$` | PID of the current script |
| `$!` | PID of the last background job |
| `$_` | Last argument of the previous command |
| `$LINENO` | Current line number |
| `$BASH_COMMAND` | Command currently running (useful in traps) |
| `${PIPESTATUS[@]}` | Array of exit codes from the last pipeline |
| `$RANDOM` | Random number 0 to 32767 |
| `$EUID` | Effective user ID (0 = root) |
| `$IFS` | Field separator for word splitting and `read` |

## Test operators (`[[ ... ]]`)

| Files | Strings | Numbers (`[[ ]]`) | Numbers (`(( ))`) |
|-------|---------|-------------------|-------------------|
| `-e` exists | `-z` empty | `-eq` equal | `==` |
| `-f` regular file | `-n` not empty | `-ne` not equal | `!=` |
| `-d` directory | `==` equal / glob match | `-lt` less than | `<` |
| `-L` symlink | `!=` not equal | `-le` less or equal | `<=` |
| `-r` `-w` `-x` permissions | `=~` regex (`BASH_REMATCH`) | `-gt` greater than | `>` |
| `-s` size > 0 | `<` `>` sort order | `-ge` greater or equal | `>=` |
| `a -nt b` newer than | | | |

Combine: `[[ -f "$f" && -r "$f" ]]`, `[[ -z "$x" || "$x" == "none" ]]`, negate with `!`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Misuse / bad arguments |
| 126 | Found but not executable |
| 127 | Command not found |
| 128+N | Killed by signal N (130 = Ctrl+C, 137 = SIGKILL / OOM, 143 = SIGTERM) |

## Text tools one-liners

```bash
grep -rniE 'error|fail' /var/log/app/          # recursive, line numbers, ignore case
grep -c ' 500 ' access.log                     # count matching lines
grep -v '^#' conf | grep -v '^$'               # drop comments and empty lines
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head   # top IPs
awk -F: '$3 >= 1000 {print $1}' /etc/passwd    # normal users
awk '{s+=$NF} END {print s}' file              # sum last column
sed -i.bak 's/^port=.*/port=8080/' app.conf    # in-place replace with backup
sed -n '10,20p' file                           # print lines 10-20
cut -d, -f2 file.csv | sort -u                 # unique values in column 2
find /var/log -name '*.log' -mtime +7 -delete  # delete logs older than 7 days
find . -type f -print0 | xargs -0 grep -l TODO # safe with spaces in names
journalctl -u nginx --since "1 hour ago" -p err
```

## Script template (Bash)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
readonly SCRIPT_NAME="$(basename "$0")"
log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "${*:2}" >&2; }
die() { log ERROR "$*"; exit 1; }
cleanup() { rm -rf "${TMP_DIR:-}"; }
trap cleanup EXIT
trap 'log ERROR "line $LINENO: $BASH_COMMAND"' ERR

usage() { echo "usage: $SCRIPT_NAME <env>" >&2; exit 2; }
(( $# == 1 )) || usage
command -v curl >/dev/null || die "curl is required"
TMP_DIR="$(mktemp -d)"
log INFO "Running for $1"
```

---

## Python snippets for common DevOps tasks

**Virtual environment**
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip freeze > requirements.txt
```

**Script skeleton**
```python
#!/usr/bin/env python3
import argparse, logging, sys
log = logging.getLogger(__name__)

def main(argv=None) -> int:
    p = argparse.ArgumentParser(description="My tool")
    p.add_argument("target")
    p.add_argument("--dry-run", action="store_true")
    p.add_argument("-v", "--verbose", action="store_true")
    args = p.parse_args(argv)
    logging.basicConfig(level=logging.DEBUG if args.verbose else logging.INFO,
                        format="%(asctime)s %(levelname)s %(message)s")
    log.info("Working on %s", args.target)
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

**Environment variables and paths**
```python
import os
from pathlib import Path
env = os.environ.get("APP_ENV", "dev")
token = os.environ["API_TOKEN"]                  # KeyError if missing (fail fast)
logs = sorted(Path("/var/log").glob("*.log"))
Path("/tmp/out").mkdir(parents=True, exist_ok=True)
```

**Run a command**
```python
import subprocess
r = subprocess.run(["kubectl", "get", "pods", "-o", "json"],
                   capture_output=True, text=True, check=True, timeout=60)
```

**JSON and YAML**
```python
import json, yaml
data = json.loads(r.stdout)
cfg = yaml.safe_load(open("config.yaml", encoding="utf-8"))
docs = list(yaml.safe_load_all(open("k8s.yaml", encoding="utf-8")))
json.dump(cfg, open("config.json", "w"), indent=2)
```

**HTTP with timeout and retries**
```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
s = requests.Session()
s.mount("https://", HTTPAdapter(max_retries=Retry(total=3, backoff_factor=0.5,
                                                  status_forcelist=[429, 502, 503, 504])))
r = s.get("https://api.example.com/health", timeout=(3, 10))
r.raise_for_status()
```

**Error handling**
```python
try:
    ...
except (FileNotFoundError, PermissionError) as e:
    log.error("Cannot read config: %s", e); sys.exit(1)
except requests.RequestException as e:
    log.error("API call failed: %s", e); sys.exit(1)
```

**boto3**
```python
import boto3
from botocore.exceptions import ClientError
ec2 = boto3.client("ec2", region_name="us-east-1")
for page in ec2.get_paginator("describe_volumes").paginate(
        Filters=[{"Name": "status", "Values": ["available"]}]):
    for v in page["Volumes"]:
        print(v["VolumeId"], v["Size"])
```

**Counting and grouping**
```python
from collections import Counter, defaultdict
top_ips = Counter(line.split()[0] for line in open("access.log")).most_common(5)
by_env = defaultdict(list)
```

**pytest**
```python
import pytest
@pytest.mark.parametrize("value, expected", [("1K", 1024), ("1M", 1048576)])
def test_parse(value, expected):
    assert parse_size(value) == expected
def test_bad():
    with pytest.raises(ValueError):
        parse_size("")
```

---

## Bash vs Python - quick decision

| Bash | Python |
|------|--------|
| Glue for CLI tools, short (< ~100 lines) | Complex logic, long-lived tools |
| CI steps, container entrypoints, cron wrappers | REST APIs, cloud SDKs (boto3) |
| Text streams: grep / awk / sed | Nested JSON/YAML, data structures |
| No dependencies | Unit tests, retries, structured errors |

---

## 10 things to remember before an interview

1. **Always quote variables** (`"$var"`, `"$@"`). Unquoted variables cause word splitting and globbing bugs.
2. **Start every Bash script with** `#!/usr/bin/env bash` and `set -euo pipefail`, and know what each flag does and its limits.
3. **Exit codes are the contract** with CI/CD and cron: 0 = success, non-zero = failure. Never hide a failure.
4. **Use `trap ... EXIT`** for cleanup of temp files and locks.
5. **Read files with** `while IFS= read -r line; do ...; done < file`, never `for line in $(cat file)`.
6. **Make scripts idempotent**: check before change, `mkdir -p`, `ln -sfn`, "add line only if missing".
7. **Cron has a minimal environment**: set `PATH`, use absolute paths, redirect output, use `flock` to stop overlapping runs.
8. **In Python, always set a timeout** on network calls, retry only on safe errors with backoff, and catch specific exceptions.
9. **Use `subprocess.run([...], check=True)` with a list**, not `shell=True` with user input. Use `yaml.safe_load`, never plain `yaml.load`.
10. **Never hard-code secrets**: read them from environment variables, a secret manager, or IAM roles. Run ShellCheck and pytest in CI.
