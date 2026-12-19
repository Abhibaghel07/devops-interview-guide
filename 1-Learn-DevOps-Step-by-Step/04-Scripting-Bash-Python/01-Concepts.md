# 01 - Concepts: Bash and Python for DevOps

Each concept is explained one at a time with the same structure:

- **In simple words** - the idea in 1 to 3 sentences
- **How it works** - the important details
- **Example** - working code you can run
- **Why it matters in DevOps** - how it connects to real work

Bash comes first, then Python. Type the examples yourself.

---

## Part A - Bash

### What is a shell script

**In simple words:** A shell script is a text file that contains commands you would normally type in a terminal. The shell (Bash) reads the file and runs the commands from top to bottom.

**How it works:**
- Bash reads the script line by line and runs each command.
- Each command returns an exit code (0 means success).
- You can run a script with `bash script.sh`, or make it executable with `chmod +x script.sh` and run `./script.sh`.
- Scripts run in a new child process, so variables you set inside them do not change your current shell (unless you use `source script.sh`).

**Example:**
```bash
cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "Hello from $(hostname)"
echo "Today is $(date +%F)"
EOF

chmod +x hello.sh
./hello.sh
```

**Why it matters in DevOps:** Most daily automation (deploy steps, health checks, backups, CI pipeline steps) is a shell script. CI tools like Jenkins, GitHub Actions, and GitLab CI run shell commands for you, so knowing Bash well makes you faster everywhere.

---

### Shebang

**In simple words:** The shebang is the first line of a script, starting with `#!`. It tells the operating system which program should run the file.

**How it works:**
- `#!/bin/bash` uses Bash at a fixed path.
- `#!/usr/bin/env bash` finds `bash` in the user's `PATH`. This is more portable (for example, macOS with a newer Bash in `/usr/local/bin`).
- The shebang is used only when you run the file directly (`./script.sh`). If you run `bash script.sh`, the shebang is ignored.
- `#!/bin/sh` means a POSIX shell, which may not be Bash (on Debian/Ubuntu it is `dash`). Bash features like arrays will fail there.

**Example:**
```bash
#!/usr/bin/env bash
echo "Running with Bash version: ${BASH_VERSION}"
```

**Why it matters in DevOps:** A wrong shebang is a common reason a script "works on my laptop" but fails in a Docker container or CI runner. Alpine images, for example, do not have Bash by default.

---

### Variables

**In simple words:** A variable stores a value under a name so you can reuse it. In Bash, all variables are strings by default.

**How it works:**
- Assign with `name=value`. There must be **no spaces** around `=`.
- Read with `$name` or `${name}`. Braces help when text follows: `${name}_backup`.
- Command substitution stores command output: `today=$(date +%F)`.
- `export NAME=value` makes the variable visible to child processes (environment variable).
- `local name=value` inside a function limits the variable to that function.
- Default values: `${PORT:-8080}` uses 8080 if `PORT` is unset or empty.
- Required values: `${DB_HOST:?DB_HOST is required}` stops the script with an error if empty.
- `readonly` makes a constant.

**Example:**
```bash
#!/usr/bin/env bash
app_name="web-api"
version="1.4.2"
today=$(date +%F)
port="${PORT:-8080}"
readonly LOG_DIR="/tmp/${app_name}-logs"

echo "Deploying ${app_name} version ${version} on ${today}"
echo "Port: ${port}"
echo "Logs go to: ${LOG_DIR}"
```

**Why it matters in DevOps:** Pipelines pass settings (environment name, image tag, region) as environment variables. Default values and required checks make scripts safe to run in many environments.

---

### Quoting

**In simple words:** Quotes control how Bash treats spaces and special characters. Double quotes keep the value as one piece but still expand variables. Single quotes keep everything exactly as written.

**How it works:**
- `"double quotes"`: expands `$var`, `$(cmd)`, and `\`. Prevents word splitting and globbing.
- `'single quotes'`: no expansion at all. Use for literal text, `awk` programs, and regex.
- No quotes: Bash splits the value on spaces and expands `*` into file names. This is usually a bug.
- Rule of thumb: **always quote variables**: `"$file"`, `"$@"`, `"${array[@]}"`.

**Example:**
```bash
#!/usr/bin/env bash
name="World"
echo "Hello $name"     # Hello World
echo 'Hello $name'     # Hello $name

file="my report.txt"
touch "$file"           # creates one file: "my report.txt"
ls -l "$file"           # works
# ls -l $file           # WRONG: looks for "my" and "report.txt"
rm -f "$file"
```

**Why it matters in DevOps:** File names, paths, and secrets may contain spaces or special characters. Unquoted variables have caused real outages, for example `rm -rf $DIR/` with an empty `DIR` turning into `rm -rf /`.

---

### Script arguments: $1, $@, $#

**In simple words:** Arguments are the values you pass after the script name. Bash stores them in special variables.

**How it works:**
- `$0` is the script name.
- `$1`, `$2`, ... are the first, second, ... arguments. Use `${10}` for ten and above.
- `$#` is the number of arguments.
- `"$@"` is all arguments, each kept as a separate word. This is almost always what you want.
- `"$*"` joins all arguments into one string.
- `shift` removes `$1` and moves the others down by one.

**Example:**
```bash
#!/usr/bin/env bash
# usage: ./deploy.sh <env> <version> [extra flags...]
if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <env> <version> [flags...]" >&2
  exit 1
fi

env_name="$1"
version="$2"
shift 2

echo "Script: $0"
echo "Environment: $env_name"
echo "Version: $version"
echo "Remaining flags ($#): $*"
for flag in "$@"; do
  echo "  flag: $flag"
done
```
Run: `./deploy.sh prod 1.2.0 --dry-run "--note=hot fix"`

**Why it matters in DevOps:** Reusable scripts take inputs instead of hard-coded values. The same script can deploy to `dev`, `staging`, and `prod`.

---

### Exit codes

**In simple words:** Every command finishes with a number called the exit code. `0` means success. Any other number (1 to 255) means some kind of failure.

**How it works:**
- `$?` holds the exit code of the last command.
- `exit 0` or `exit 1` sets the exit code of your script.
- `&&` runs the next command only if the previous one succeeded. `||` runs it only if the previous one failed.
- Common codes: `1` general error, `2` misuse of a command, `126` not executable, `127` command not found, `130` stopped with Ctrl+C, `137` killed (often by out-of-memory).

**Example:**
```bash
#!/usr/bin/env bash
grep -q "root" /etc/passwd
echo "grep exit code: $?"      # 0

grep -q "no-such-user-xyz" /etc/passwd
echo "grep exit code: $?"      # 1

mkdir -p /tmp/demo && echo "Directory ready"
false || echo "The previous command failed"

if ! command -v docker >/dev/null 2>&1; then
  echo "docker is not installed" >&2
  exit 127
fi
```

**Why it matters in DevOps:** CI/CD tools decide pass or fail based only on the exit code. A script that prints "ERROR" but exits with 0 will make the pipeline green. Always exit non-zero on failure.

---

### Conditionals: if, test, and case

**In simple words:** Conditionals let a script make decisions, such as "if the file exists, do X, otherwise do Y".

**How it works:**
- `if command; then ... elif ...; else ...; fi` checks the exit code of `command`.
- `[[ ... ]]` is the Bash test command. It is safer than `[ ... ]` (no word splitting, supports `&&`, `||`, `=~` regex, and pattern matching).
- String tests: `==`, `!=`, `-z` (empty), `-n` (not empty).
- Number tests: `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge`, or use `(( a > b ))`.
- File tests: `-f` (file), `-d` (directory), `-e` (exists), `-r` / `-w` / `-x` (permissions), `-s` (not empty).
- `case` matches a value against patterns. It is cleaner than many `elif` lines.

**Example:**
```bash
#!/usr/bin/env bash
env_name="${1:-dev}"
config="/etc/hosts"

if [[ -f "$config" && -r "$config" ]]; then
  echo "$config exists and is readable"
fi

usage=$(df --output=pcent / | tail -1 | tr -dc '0-9')
if (( usage >= 90 )); then
  echo "CRITICAL: disk at ${usage}%"
elif (( usage >= 75 )); then
  echo "WARNING: disk at ${usage}%"
else
  echo "OK: disk at ${usage}%"
fi

case "$env_name" in
  dev|test)  replicas=1 ;;
  staging)   replicas=2 ;;
  prod)      replicas=4 ;;
  *)         echo "Unknown env: $env_name" >&2; exit 1 ;;
esac
echo "Replicas for $env_name: $replicas"

version="v1.4.2"
if [[ "$version" =~ ^v([0-9]+)\.([0-9]+)\.([0-9]+)$ ]]; then
  echo "Major version: ${BASH_REMATCH[1]}"
fi
```

**Why it matters in DevOps:** Scripts must behave differently per environment, check preconditions (is the tool installed, does the file exist), and react to thresholds (disk, CPU, error count).

---

### Loops: for, while, until

**In simple words:** Loops repeat commands. `for` goes over a list, `while` repeats while a condition is true, `until` repeats until a condition becomes true.

**How it works:**
- `for item in list; do ...; done` - loop over words, files, or array items.
- `for ((i=0; i<5; i++)); do ...; done` - C-style counter loop.
- `while condition; do ...; done` - often used for retries and reading files.
- `until condition; do ...; done` - opposite of `while`.
- `break` exits the loop. `continue` skips to the next item.
- Loop over files with a glob (`for f in /var/log/*.log`), never by parsing `ls`.

**Example:**
```bash
#!/usr/bin/env bash
shopt -s nullglob   # if no file matches, the glob becomes empty (not the literal pattern)

for server in web1 web2 db1; do
  echo "Checking $server"
done

for f in /var/log/*.log; do
  echo "$f is $(wc -l < "$f") lines"
done

for ((i=1; i<=3; i++)); do
  echo "Attempt $i"
done

count=0
until (( count >= 3 )); do
  count=$((count + 1))
  echo "until loop count=$count"
done
```

**Why it matters in DevOps:** You often run the same action on many servers, files, or containers, and you often need retry loops while waiting for a service to become healthy.

---

### Functions

**In simple words:** A function is a named block of commands you can call many times. It keeps scripts short and readable.

**How it works:**
- Define with `name() { ...; }`.
- Arguments inside the function are `$1`, `$2`, `$@`, just like a script.
- `return N` sets the function exit code (0 to 255). It does not return data.
- To return data, `echo` it and capture with `result=$(my_func)`.
- Use `local` for variables inside functions so they do not leak into the rest of the script.
- Define functions before you call them.

**Example:**
```bash
#!/usr/bin/env bash
log() {
  local level="$1"; shift
  printf '%s [%s] %s\n' "$(date '+%F %T')" "$level" "$*"
}

is_port_open() {
  local host="$1" port="$2"
  timeout 2 bash -c "</dev/tcp/${host}/${port}" 2>/dev/null
}

to_upper() {
  local text="$1"
  echo "${text^^}"
}

log INFO "Starting checks"
if is_port_open localhost 22; then
  log INFO "Port 22 is open"
else
  log WARN "Port 22 is closed"
fi
name=$(to_upper "prod")
log INFO "Environment: $name"
```

**Why it matters in DevOps:** Real scripts grow fast. Functions like `log`, `retry`, `die`, and `check_dependency` make scripts easier to read, test, and reuse across projects.

---

### Arrays (indexed and associative)

**In simple words:** An array holds a list of values in one variable. An associative array (Bash 4+) holds key-value pairs, like a dictionary.

**How it works:**
- Create: `servers=(web1 web2 db1)`.
- Read one item: `"${servers[0]}"`. All items: `"${servers[@]}"`. Count: `${#servers[@]}`.
- Append: `servers+=(web3)`.
- Associative: `declare -A ports=([web]=80 [db]=5432)`. Keys: `"${!ports[@]}"`.
- Store command output lines into an array: `mapfile -t lines < file`.
- Always quote `"${array[@]}"` so items with spaces stay whole.

**Example:**
```bash
#!/usr/bin/env bash
servers=("web1" "web2" "db 1")
servers+=("cache1")
echo "Number of servers: ${#servers[@]}"
for s in "${servers[@]}"; do
  echo "Server: $s"
done

declare -A ports=([web]=80 [db]=5432 [cache]=6379)
for svc in "${!ports[@]}"; do
  echo "$svc listens on ${ports[$svc]}"
done

mapfile -t users < <(cut -d: -f1 /etc/passwd | head -3)
echo "First users: ${users[*]}"

# Build a command safely with an array
cmd=(curl -s -o /dev/null -w '%{http_code}' --max-time 5)
cmd+=("https://example.com")
echo "HTTP status: $("${cmd[@]}")"
```

**Why it matters in DevOps:** Arrays let you manage lists of hosts, services, or command options safely. Building commands in arrays avoids quoting bugs.

---

### Strict mode: set -euo pipefail

**In simple words:** By default Bash keeps running even after a command fails. Strict mode makes the script stop early on errors, which is much safer.

**How it works:**
- `set -e` (errexit): exit when a command fails. It does not apply inside `if` conditions, or to commands before `&&` / `||`.
- `set -u` (nounset): using an unset variable is an error. Catches typos like `$DIRR`.
- `set -o pipefail`: a pipeline fails if **any** command in it fails, not only the last one.
- `set -x`: print each command before running it (debugging).
- Allow an expected failure with `command || true`.
- Use `${VAR:-}` to safely read a variable that may be unset under `set -u`.

**Example:**
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Without pipefail, this would look successful:"
if ! grep "pattern" /no/such/file | sort; then
  echo "Pipeline failed (pipefail caught the grep error)"
fi

optional="${OPTIONAL_VAR:-default}"
echo "optional=$optional"

rm -f /tmp/maybe-missing || true
echo "Still running"

# echo "$UNDEFINED_VAR"   # would stop the script: unbound variable
```

**Why it matters in DevOps:** Without strict mode, a failed `cd` or `docker build` may be ignored and later steps run on the wrong data, for example deploying an old image. Strict mode is expected in production scripts.

---

### Traps and cleanup

**In simple words:** `trap` runs a command when the script exits or receives a signal. It is used to clean up temp files and to report errors.

**How it works:**
- `trap 'cleanup' EXIT` runs `cleanup` whenever the script ends (success, error, or `exit`).
- `trap '...' ERR` runs when a command fails (works with `set -e`; add `set -E` so functions inherit it).
- `trap '...' INT TERM` handles Ctrl+C and `kill`.
- `$LINENO` and `$BASH_COMMAND` help show where an error happened.
- Use `mktemp` to create safe temporary files and directories.

**Example:**
```bash
#!/usr/bin/env bash
set -Eeuo pipefail

workdir=$(mktemp -d)

cleanup() {
  rm -rf "$workdir"
  echo "Cleaned up $workdir"
}
on_error() {
  echo "ERROR on line $1: command '$2' failed" >&2
}

trap cleanup EXIT
trap 'on_error $LINENO "$BASH_COMMAND"' ERR
trap 'echo "Interrupted"; exit 130' INT TERM

echo "data" > "$workdir/file.txt"
echo "Working in $workdir"
ls /no/such/path   # fails: ERR trap runs, then EXIT trap runs
echo "never printed"
```

**Why it matters in DevOps:** Scripts that crash without cleanup leave temp files, lock files, or half-created resources behind. A trap makes sure locks are released and the failure is logged clearly.

---

### Here-docs and here-strings

**In simple words:** A here-doc lets you write multi-line text directly inside a script and send it to a command as input. A here-string sends one short string.

**How it works:**
- `cat <<EOF ... EOF` - variables inside are expanded.
- `cat <<'EOF' ... EOF` - quoted delimiter, no expansion (exact text).
- `<<-EOF` removes leading **tab** characters (not spaces), so you can indent.
- Here-string: `grep foo <<< "$text"`.
- Common uses: writing config files, running remote commands over SSH, feeding SQL to a client.

**Example:**
```bash
#!/usr/bin/env bash
app="web-api"
port=8080

cat > /tmp/app.conf <<EOF
# generated on $(date +%F)
app_name=${app}
listen_port=${port}
EOF
cat /tmp/app.conf

cat <<'EOF'
This is literal: $app and $(date) are not expanded.
EOF

read -r first rest <<< "alpha beta gamma"
echo "first=$first rest=$rest"
```

**Why it matters in DevOps:** You often generate config files (Nginx, systemd units, Kubernetes YAML) from templates, or run a block of commands on a remote host with `ssh host 'bash -s' <<'EOF'`.

---

### Reading files line by line

**In simple words:** The safe way to process a file one line at a time is `while IFS= read -r line`. Do not use `for line in $(cat file)`.

**How it works:**
- `IFS=` keeps leading and trailing spaces.
- `-r` keeps backslashes as they are.
- `done < file` feeds the file into the loop.
- `|| [[ -n "$line" ]]` also handles a last line without a newline.
- To split fields, set `IFS` for `read`: `while IFS=, read -r name ip; do`.
- `for line in $(cat file)` splits on every space and expands `*`. It is wrong for lines.

**Example:**
```bash
#!/usr/bin/env bash
cat > /tmp/servers.csv <<'EOF'
# name,ip,role
web1,10.0.0.11,web
db1,10.0.0.21,database

web2,10.0.0.12,web
EOF

while IFS=, read -r name ip role || [[ -n "$name" ]]; do
  [[ -z "$name" || "$name" == \#* ]] && continue   # skip empty lines and comments
  echo "Host $name has IP $ip and role $role"
done < /tmp/servers.csv
```

**Why it matters in DevOps:** Inventory files, lists of users, and log files are processed line by line all the time. Doing it correctly avoids bugs with spaces and special characters.

---

### Text tools in scripts: grep, awk, sed

**In simple words:** `grep` finds lines, `awk` works with columns and does math, and `sed` edits text. Together they turn raw logs and command output into useful data.

**How it works:**
- `grep -E` extended regex, `-i` ignore case, `-v` invert, `-c` count, `-q` quiet (only the exit code), `-o` print only the match, `-r` recursive.
- `awk '{print $1}'` prints the first column. `-F:` sets the separator. `NR` is the line number, `NF` the number of fields. `awk` can sum, count, and group with arrays.
- `sed 's/old/new/g'` replaces text. `sed -i` edits a file in place (`sed -i.bak` keeps a backup). `sed -n '5,10p'` prints lines 5 to 10.
- Combine with `sort`, `uniq -c`, `head`, `cut`, `wc -l`, `tr`.

**Example:**
```bash
#!/usr/bin/env bash
cat > /tmp/access.log <<'EOF'
10.0.0.1 - - [10/Oct/2025:13:55:36] "GET /api HTTP/1.1" 200 512
10.0.0.2 - - [10/Oct/2025:13:55:37] "GET /login HTTP/1.1" 500 128
10.0.0.1 - - [10/Oct/2025:13:55:38] "POST /api HTTP/1.1" 201 64
10.0.0.3 - - [10/Oct/2025:13:55:39] "GET /api HTTP/1.1" 500 128
EOF

echo "Server errors (5xx): $(grep -cE '" 5[0-9]{2} ' /tmp/access.log)"

echo "Requests per IP:"
awk '{print $1}' /tmp/access.log | sort | uniq -c | sort -rn

echo "Total bytes sent:"
awk '{sum += $NF} END {print sum}' /tmp/access.log

echo "Status code counts:"
awk '{count[$(NF-1)]++} END {for (c in count) print c, count[c]}' /tmp/access.log

sed 's/10\.0\.0\.[0-9]*/x.x.x.x/' /tmp/access.log | head -2

cp /etc/hosts /tmp/hosts.copy
sed -i.bak 's/localhost/LOCALHOST/' /tmp/hosts.copy
grep -c LOCALHOST /tmp/hosts.copy
```

**Why it matters in DevOps:** During an incident you need answers fast: which IP sends the most traffic, how many 500 errors happened, which line in a config is wrong. These three tools answer such questions in seconds.

---

### Logging in scripts

**In simple words:** Good scripts print clear messages with a timestamp and a level (INFO, WARN, ERROR), and send errors to standard error (stderr).

**How it works:**
- stdout (`1`) is for normal output; stderr (`2`) is for errors and logs. Redirect with `>&2`.
- A `log` function adds a timestamp and level in one place.
- `tee -a file` writes to the screen and a file at the same time.
- `logger -t myscript "message"` sends messages to syslog / journald.
- `exec > >(tee -a "$LOG_FILE") 2>&1` sends all script output to a log file too.

**Example:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_FILE="${LOG_FILE:-/tmp/myscript.log}"

log()  { printf '%s [%-5s] %s\n' "$(date '+%F %T')" "$1" "${*:2}" | tee -a "$LOG_FILE" >&2; }
info() { log INFO "$@"; }
warn() { log WARN "$@"; }
die()  { log ERROR "$@"; exit 1; }

info "Script started (pid $$)"
warn "Disk usage is above 75%"
command -v logger >/dev/null && logger -t myscript "Script ran successfully"
[[ -d /etc ]] || die "/etc is missing"
info "Done"
```

**Why it matters in DevOps:** When a cron job or pipeline fails at 3 AM, logs are the only way to know what happened. Timestamps and levels make logs searchable in tools like ELK, Loki, or CloudWatch.

---

### Cron-friendly scripts

**In simple words:** Cron runs scripts on a schedule, but with a very small environment. A cron-friendly script does not depend on your interactive shell settings.

**How it works:**
- Cron has a minimal `PATH` (often `/usr/bin:/bin`). Set `PATH` in the script or use full paths.
- Cron does not load `~/.bashrc`. Set every variable you need.
- The working directory is usually the home directory. Use absolute paths or `cd "$(dirname "$0")"`.
- Redirect output to a log file, otherwise output is mailed or lost.
- Prevent overlapping runs with `flock`.
- Crontab format: `minute hour day-of-month month day-of-week command`.

**Example:**
```bash
#!/usr/bin/env bash
set -euo pipefail
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
cd "$(dirname "$(readlink -f "$0")")"

LOCK_FILE="/tmp/nightly-job.lock"
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
  echo "$(date '+%F %T') Another run is still active, exiting" >&2
  exit 0
fi

echo "$(date '+%F %T') Nightly job started"
sleep 2
echo "$(date '+%F %T') Nightly job finished"
```
Crontab entry (every day at 02:30):
```text
30 2 * * * /opt/scripts/nightly-job.sh >> /var/log/nightly-job.log 2>&1
```

**Why it matters in DevOps:** Backups, cleanups, certificate checks, and reports are scheduled jobs. Most "it works by hand but not in cron" problems are caused by `PATH`, missing variables, or relative paths.

---

### Idempotent scripts

**In simple words:** An idempotent script gives the same result no matter how many times you run it. Running it a second time does not break anything or create duplicates.

**How it works:**
- Check before you change: "create only if it does not exist".
- Use naturally safe commands: `mkdir -p`, `ln -sfn`, `cp -n`, `useradd` only after `id user` fails.
- Append a line to a file only if it is not already there (`grep -qxF line file || echo line >> file`).
- Write the full desired state to a file instead of appending.
- Make the script safe to re-run after a failure in the middle.

**Example:**
```bash
#!/usr/bin/env bash
set -euo pipefail

app_dir="/tmp/myapp"
conf="$app_dir/app.conf"
line="max_connections=100"

mkdir -p "$app_dir/releases"
touch "$conf"

if ! grep -qxF "$line" "$conf"; then
  echo "$line" >> "$conf"
  echo "Added setting"
else
  echo "Setting already present, nothing to do"
fi

mkdir -p "$app_dir/releases/v2"
ln -sfn "$app_dir/releases/v2" "$app_dir/current"
echo "current -> $(readlink "$app_dir/current")"
```
Run it twice. The second run changes nothing.

**Why it matters in DevOps:** Pipelines and config tools retry steps. Idempotency is the core idea behind Ansible, Terraform, and Kubernetes. Interviewers often ask about it.

---

### Common Bash mistakes: unquoted variables and word splitting

**In simple words:** When a variable is not quoted, Bash splits its value on spaces and expands wildcards. This silently breaks scripts when values contain spaces, are empty, or contain `*`.

**How it works:**
- **Word splitting:** `$var` with spaces becomes several arguments.
- **Globbing:** `$var` containing `*` becomes a list of file names.
- **Empty values:** `[ $var = "x" ]` becomes `[ = "x" ]` and errors out.
- **Dangerous deletes:** `rm -rf $DIR/*` with empty `DIR` deletes `/*`. Use `"${DIR:?}"/*`.
- **Parsing `ls`:** breaks on special names. Use globs or `find -print0`.
- **`cd` without check:** `cd /dir && rm *` or use `set -e`.
- **Spaces around `=`:** `name = value` runs a command called `name`.
- **Useless `cat` and pipes into `while`:** variables set inside `cmd | while` are lost because the loop runs in a subshell. Use `while ...; done < <(cmd)`.
- Use **ShellCheck** (`shellcheck script.sh`) to find these problems automatically.

**Example:**
```bash
#!/usr/bin/env bash
msg="hello     world   *"
echo $msg        # spaces collapsed, * expanded to file names
echo "$msg"      # printed exactly

args="one two"
printf '[%s]\n' $args      # [one] [two]  - split into 2
printf '[%s]\n' "$args"    # [one two]    - kept as 1

DIR=""
# rm -rf "$DIR"/*          # would target /* - never do this
# Safe version: stops if DIR is empty
( rm -rf "${DIR:?DIR is empty}"/* ) 2>/dev/null || echo "Refused: DIR is empty"

count=0
while read -r _; do count=$((count + 1)); done < <(printf 'a\nb\nc\n')
echo "count=$count"   # 3 (with "printf ... | while" it would be 0)
```

**Why it matters in DevOps:** These bugs are silent. Scripts pass tests with simple names, then fail or destroy data in production. Quoting and ShellCheck in CI prevent most of them.

---

## Part B - Python for DevOps

### Why Python for DevOps

**In simple words:** Python is a general-purpose language that is easy to read and has libraries for almost everything: cloud APIs, HTTP, JSON, YAML, SSH, and testing. It is the usual next step when a Bash script becomes too complex.

**How it works:**
- Installed by default on most Linux distributions.
- Rich standard library: `json`, `subprocess`, `pathlib`, `logging`, `argparse`, `shutil`, `csv`.
- Official cloud SDKs: `boto3` (AWS), `azure-*` (Azure), `google-cloud-*` (GCP), `kubernetes` client.
- Real data structures (lists, dicts), real error handling, and real unit tests.
- Many DevOps tools are written in or extended with Python: Ansible, SaltStack, AWS CLI v1, many Lambda functions.

**Example:**
```python
#!/usr/bin/env python3
import json
import platform
import shutil

total, used, free = shutil.disk_usage("/")
report = {
    "host": platform.node(),
    "python": platform.python_version(),
    "disk_used_percent": round(used / total * 100, 1),
}
print(json.dumps(report, indent=2))
```

**Why it matters in DevOps:** When you need to call APIs, parse JSON, handle errors carefully, or write tests, Python is clearer and safer than Bash. Most DevOps job descriptions ask for "Bash and Python".

---

### Virtual environments (venv) and pip

**In simple words:** A virtual environment is a private folder of Python packages for one project. `pip` installs packages into it. This keeps projects from breaking each other.

**How it works:**
- Create: `python3 -m venv .venv`.
- Activate: `source .venv/bin/activate` (Linux/macOS) or `.venv\Scripts\activate` (Windows).
- Install: `pip install requests`. Save versions: `pip freeze > requirements.txt`.
- Reinstall the same versions elsewhere: `pip install -r requirements.txt`.
- Pin versions (`requests==2.32.3`) for repeatable builds in CI and Docker.
- Do not commit `.venv/` to Git; add it to `.gitignore`.
- On many modern Linux systems, `pip install` outside a venv is blocked (PEP 668, "externally managed environment"). Use a venv.

**Example:**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install requests pyyaml boto3 pytest
pip freeze > requirements.txt
python -c "import requests, yaml; print('requests', requests.__version__)"
deactivate
```

**Why it matters in DevOps:** CI runners and Docker images must install the exact same dependencies every time. A pinned `requirements.txt` plus a venv makes builds reproducible.

---

### Data types and structures

**In simple words:** Python has built-in types for text (`str`), numbers (`int`, `float`), true/false (`bool`), and collections (`list`, `dict`, `set`, `tuple`). DevOps data such as JSON maps directly to lists and dicts.

**How it works:**
- `str`: `"web-01"`, f-strings: `f"host={host}"`.
- `int`, `float`: `8080`, `99.5`. Convert with `int("42")`.
- `bool`: `True`, `False`. `None` means "no value".
- `list`: ordered, changeable: `["web1", "web2"]`.
- `dict`: key-value pairs: `{"name": "web1", "port": 80}`. Use `.get(key, default)` for safe access.
- `set`: unique values, fast membership: `{"80", "443"}`.
- `tuple`: fixed, unchangeable list: `("10.0.0.1", 22)`.
- List and dict comprehensions build collections in one line.

**Example:**
```python
servers = [
    {"name": "web1", "env": "prod", "cpu": 72.5},
    {"name": "web2", "env": "prod", "cpu": 91.0},
    {"name": "dev1", "env": "dev", "cpu": 15.2},
]

prod = [s["name"] for s in servers if s["env"] == "prod"]
hot = {s["name"]: s["cpu"] for s in servers if s["cpu"] > 80}
envs = {s["env"] for s in servers}
port = servers[0].get("port", 80)

print(f"Prod servers: {prod}")
print(f"High CPU: {hot}")
print(f"Environments: {sorted(envs)}")
print(f"Default port: {port}")
```

**Why it matters in DevOps:** API responses, Kubernetes objects, and Terraform outputs are JSON, which becomes dicts and lists in Python. Filtering and grouping them is daily work.

---

### Functions

**In simple words:** A function is a named, reusable block of code that takes inputs (parameters) and returns a result.

**How it works:**
- Define with `def name(param, other=default):`.
- Return values with `return`. A function without `return` returns `None`.
- Use keyword arguments for clarity: `check(url, timeout=5)`.
- Type hints (`def f(x: int) -> str:`) document the expected types; tools like `mypy` can check them.
- Docstrings (`"""..."""`) describe what the function does.
- Small, pure functions (same input gives same output) are easy to unit test.

**Example:**
```python
def parse_size(text: str) -> int:
    """Convert sizes like '512M' or '2G' to bytes."""
    units = {"K": 1024, "M": 1024**2, "G": 1024**3}
    text = text.strip().upper()
    if text and text[-1] in units:
        return int(float(text[:-1]) * units[text[-1]])
    return int(text)


def needs_alert(used: int, total: int, threshold: float = 80.0) -> bool:
    return used / total * 100 >= threshold


print(parse_size("512M"))                     # 536870912
print(needs_alert(85, 100))                   # True
print(needs_alert(85, 100, threshold=90))     # False
```

**Why it matters in DevOps:** Functions turn a long script into small testable pieces, which is the main reason Python scripts stay maintainable when they grow.

---

### Error handling: try / except

**In simple words:** When something goes wrong, Python raises an exception. `try` / `except` lets you catch the error and decide what to do, instead of crashing with a long traceback.

**How it works:**
- `try:` code that may fail.
- `except SomeError as e:` handle a specific error. Catch specific errors, not everything.
- `else:` runs if no error happened.
- `finally:` always runs (cleanup).
- `raise` re-raises or raises your own error.
- Exit with a non-zero code on failure: `sys.exit(1)`.
- Common errors: `FileNotFoundError`, `KeyError`, `ValueError`, `PermissionError`, `json.JSONDecodeError`, `subprocess.CalledProcessError`, `requests.RequestException`.

**Example:**
```python
import json
import sys


class ConfigError(Exception):
    """Raised when the configuration is invalid."""


def load_config(path: str) -> dict:
    try:
        with open(path, encoding="utf-8") as f:
            data = json.load(f)
    except FileNotFoundError:
        raise ConfigError(f"Config file not found: {path}")
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in {path}: line {e.lineno}: {e.msg}")
    if "port" not in data:
        raise ConfigError("Missing required key: port")
    return data


try:
    cfg = load_config("/no/such/config.json")
except ConfigError as e:
    print(f"ERROR: {e}", file=sys.stderr)
    sys.exit(1)
finally:
    print("Config check finished")
```

**Why it matters in DevOps:** Automation must fail clearly and safely. A good error message ("Missing required key: port") saves time during incidents, and a non-zero exit code stops the pipeline.

---

### Working with files

**In simple words:** Python reads and writes files with `open()`. The `with` statement closes the file automatically, even on errors.

**How it works:**
- Modes: `"r"` read, `"w"` write (overwrite), `"a"` append, `"rb"` / `"wb"` binary.
- Always set `encoding="utf-8"` for text files.
- Iterate over a file object to read line by line (memory-friendly for big logs).
- `pathlib.Path.read_text()` / `write_text()` for small files.
- For safe updates, write to a temp file and then `os.replace()` it (atomic rename).

**Example:**
```python
from pathlib import Path

log = Path("/tmp/app.log")
log.write_text(
    "INFO start\nERROR db timeout\nINFO retry\nERROR db timeout\n", encoding="utf-8"
)

errors = 0
with log.open(encoding="utf-8") as f:
    for line in f:
        if line.startswith("ERROR"):
            errors += 1
print(f"Errors: {errors}")

with open("/tmp/report.txt", "a", encoding="utf-8") as out:
    out.write(f"errors={errors}\n")
print(Path("/tmp/report.txt").read_text(encoding="utf-8"))
```

**Why it matters in DevOps:** Log analysis, report generation, and config editing all involve files. Reading line by line lets you process multi-gigabyte logs without running out of memory.

---

### JSON and YAML

**In simple words:** JSON and YAML are text formats for structured data. Python's `json` module is built in; YAML needs the `PyYAML` package (`pip install pyyaml`).

**How it works:**
- `json.load(f)` / `json.loads(text)` read JSON into dicts and lists.
- `json.dump(obj, f, indent=2)` / `json.dumps(obj)` write JSON.
- `yaml.safe_load(text)` reads YAML. **Never** use `yaml.load` without a safe loader on untrusted input, because it can run code.
- `yaml.safe_load_all()` reads multi-document YAML (separated by `---`), common in Kubernetes.
- `yaml.safe_dump(obj, sort_keys=False)` writes YAML.

**Example:**
```python
import json
import yaml  # pip install pyyaml

manifest = """
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: web
          image: nginx:1.27
"""

doc = yaml.safe_load(manifest)
containers = doc["spec"]["template"]["spec"]["containers"]
print(f"{doc['kind']} {doc['metadata']['name']} has {doc['spec']['replicas']} replicas")
for c in containers:
    print(f"  container {c['name']} uses image {c['image']}")

doc["spec"]["replicas"] = 5
print(json.dumps(doc["spec"], indent=2)[:80], "...")
print(yaml.safe_dump(doc, sort_keys=False))
```

**Why it matters in DevOps:** Kubernetes manifests, Ansible playbooks, CI pipelines, and Helm values are YAML. Cloud APIs return JSON. Reading, validating, and changing them in code is a core skill.

---

### Running commands with subprocess

**In simple words:** The `subprocess` module runs other programs (like `git`, `docker`, `kubectl`) from Python and lets you read their output and exit code.

**How it works:**
- Use `subprocess.run([...])` with a **list** of arguments (safe, no shell parsing).
- `capture_output=True, text=True` captures stdout and stderr as strings.
- `check=True` raises `CalledProcessError` if the exit code is not 0.
- `timeout=30` stops commands that hang (`TimeoutExpired`).
- Avoid `shell=True` with user input: it allows shell injection. Use it only for fixed strings when you really need pipes.
- `shutil.which("docker")` checks if a tool exists.

**Example:**
```python
import shutil
import subprocess
import sys


def run(cmd: list[str], timeout: int = 30) -> str:
    try:
        result = subprocess.run(
            cmd, capture_output=True, text=True, check=True, timeout=timeout
        )
    except FileNotFoundError:
        sys.exit(f"Command not found: {cmd[0]}")
    except subprocess.CalledProcessError as e:
        sys.exit(f"'{' '.join(cmd)}' failed with code {e.returncode}: {e.stderr.strip()}")
    except subprocess.TimeoutExpired:
        sys.exit(f"'{' '.join(cmd)}' timed out after {timeout}s")
    return result.stdout.strip()


print("Kernel:", run(["uname", "-r"]))
print("Disk:", run(["df", "-h", "/"]).splitlines()[-1])
if shutil.which("git"):
    print("Git:", run(["git", "--version"]))
```

**Why it matters in DevOps:** Many tools only have a CLI. Python can drive them while adding proper error handling, retries, and structured output that Bash makes hard.

---

### os and pathlib

**In simple words:** `os` gives access to the operating system (environment variables, processes, permissions). `pathlib` is the modern, object-based way to work with file paths.

**How it works:**
- `os.environ.get("NAME", "default")` reads environment variables safely. `os.environ["NAME"]` raises `KeyError` if missing.
- `Path("/var/log") / "app.log"` joins paths correctly on any OS.
- `p.exists()`, `p.is_file()`, `p.is_dir()`, `p.stat().st_size`, `p.stat().st_mtime`.
- `p.glob("*.log")`, `p.rglob("*.log")` (recursive).
- `p.mkdir(parents=True, exist_ok=True)` is idempotent, like `mkdir -p`.
- `shutil` copies, moves, archives, and checks disk usage.

**Example:**
```python
import os
import time
from pathlib import Path

env = os.environ.get("APP_ENV", "dev")
base = Path("/tmp") / f"demo-{env}"
base.mkdir(parents=True, exist_ok=True)

for i in range(3):
    (base / f"app-{i}.log").write_text("x" * (i + 1) * 100)

week_ago = time.time() - 7 * 24 * 3600
for p in sorted(base.glob("*.log")):
    st = p.stat()
    old = "old" if st.st_mtime < week_ago else "new"
    print(f"{p.name:12} {st.st_size:6} bytes  {old}")

print("Home:", Path.home(), "| CWD:", Path.cwd())
```

**Why it matters in DevOps:** Cleanup jobs, artifact handling, and config loading all work with paths and environment variables. `pathlib` avoids string bugs such as missing slashes.

---

### Calling REST APIs with requests (timeouts and retries)

**In simple words:** `requests` is the most popular Python library for HTTP. DevOps scripts use it to call health endpoints and APIs of tools like GitHub, Jenkins, Slack, and cloud services.

**How it works:**
- `requests.get(url, params=..., headers=..., timeout=5)`. **Always set a timeout**; the default is to wait forever.
- `r.status_code`, `r.json()`, `r.text`, `r.raise_for_status()` (raises on 4xx/5xx).
- Use a `Session` to reuse connections and share headers (for example an auth token).
- Retries with backoff: mount an `HTTPAdapter` with `urllib3.util.Retry`. Retry only safe cases (connection errors, 429, 502, 503, 504).
- Read tokens from environment variables, never hard-code them.
- Catch `requests.RequestException` (base class for all request errors).

**Example:**
```python
import os
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry


def make_session(retries: int = 3, backoff: float = 0.5) -> requests.Session:
    retry = Retry(
        total=retries,
        backoff_factor=backoff,                 # waits 0.5s, 1s, 2s ...
        status_forcelist=[429, 500, 502, 503, 504],
        allowed_methods=["GET", "HEAD"],
    )
    session = requests.Session()
    session.mount("https://", HTTPAdapter(max_retries=retry))
    session.mount("http://", HTTPAdapter(max_retries=retry))
    token = os.environ.get("API_TOKEN")
    if token:
        session.headers["Authorization"] = f"Bearer {token}"
    return session


session = make_session()
try:
    r = session.get("https://api.github.com/repos/python/cpython", timeout=(3, 10))
    r.raise_for_status()
    data = r.json()
    print(f"{data['full_name']}: {data['stargazers_count']} stars")
except requests.RequestException as e:
    print(f"Request failed: {e}")
```

**Why it matters in DevOps:** Networks fail. Without timeouts a script can hang a pipeline forever; without retries a single network blip fails a deployment. Interviewers often ask how you handle this.

---

### argparse: command-line arguments

**In simple words:** `argparse` turns your script into a real command-line tool with options, defaults, validation, and an automatic `--help` message.

**How it works:**
- `parser.add_argument("name")` - required positional argument.
- `parser.add_argument("--env", choices=["dev", "prod"], default="dev")` - option with allowed values.
- `type=int` converts and validates. `action="store_true"` makes a flag like `--dry-run`.
- `required=True` for mandatory options.
- Subcommands (`tool deploy`, `tool status`) with `add_subparsers()`.
- Bad input prints a usage message and exits with code 2.

**Example:**
```python
#!/usr/bin/env python3
import argparse


def main() -> None:
    parser = argparse.ArgumentParser(description="Deploy an application")
    parser.add_argument("app", help="application name")
    parser.add_argument("--env", choices=["dev", "staging", "prod"], default="dev")
    parser.add_argument("--replicas", type=int, default=2)
    parser.add_argument("--dry-run", action="store_true", help="show what would happen")
    args = parser.parse_args()

    prefix = "[DRY RUN] " if args.dry_run else ""
    print(f"{prefix}Deploying {args.app} to {args.env} with {args.replicas} replicas")


if __name__ == "__main__":
    main()
```
Run: `python3 deploy.py web --env prod --replicas 4 --dry-run` or `python3 deploy.py --help`.

**Why it matters in DevOps:** Teammates and pipelines run your tools. Clear options, `--help`, and `--dry-run` make tools safe and self-documenting.

---

### logging

**In simple words:** The `logging` module is the standard way to write log messages with levels and timestamps. It is better than `print` for anything that runs unattended.

**How it works:**
- Levels: `DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`.
- `logging.basicConfig(level=..., format=...)` sets up logging once at the start.
- `log = logging.getLogger(__name__)` gives a named logger per module.
- `log.exception("msg")` inside `except` logs the full traceback.
- Handlers send logs to the console, files (`RotatingFileHandler`), or syslog.
- Logs go to stderr by default, so stdout stays clean for real output (for example JSON).

**Example:**
```python
import logging
import sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)-8s %(name)s: %(message)s",
    handlers=[logging.StreamHandler(sys.stderr), logging.FileHandler("/tmp/tool.log")],
)
log = logging.getLogger("backup")

log.debug("Not shown at INFO level")
log.info("Backup started for %s", "/etc")
log.warning("Free space is low: %d%%", 12)
try:
    1 / 0
except ZeroDivisionError:
    log.exception("Calculation failed")
```

**Why it matters in DevOps:** Log levels let you switch to `DEBUG` when troubleshooting without changing code. Consistent formats make logs easy to search in central logging systems.

---

### boto3 basics (AWS automation)

**In simple words:** `boto3` is the official AWS SDK for Python. It lets your scripts list, create, change, and delete AWS resources.

**How it works:**
- Install: `pip install boto3`.
- Credentials are found automatically in this order (simplified): environment variables, `~/.aws/credentials` profile, and IAM role (EC2 instance profile, ECS task role, Lambda role). Never hard-code keys.
- `boto3.client("ec2", region_name="us-east-1")` - low-level client, maps 1:1 to AWS API calls, returns dicts.
- `boto3.resource("s3")` - higher-level, object style (no new features are being added to resources; clients are preferred for new code).
- **Paginators** handle results that come in pages: `client.get_paginator("describe_instances")`.
- Errors are `botocore.exceptions.ClientError`; read `e.response["Error"]["Code"]`.
- Use `DryRun=True` on EC2 calls to check permissions without making changes.
- Give the script the least IAM permissions it needs.

**Example:**
```python
import boto3
from botocore.exceptions import ClientError, NoCredentialsError

REGION = "us-east-1"

try:
    ec2 = boto3.client("ec2", region_name=REGION)
    paginator = ec2.get_paginator("describe_instances")
    pages = paginator.paginate(
        Filters=[{"Name": "instance-state-name", "Values": ["running", "stopped"]}]
    )
    for page in pages:
        for reservation in page["Reservations"]:
            for inst in reservation["Instances"]:
                tags = {t["Key"]: t["Value"] for t in inst.get("Tags", [])}
                print(f"{inst['InstanceId']}  {inst['State']['Name']:8}  "
                      f"{inst['InstanceType']:10}  {tags.get('Name', '-')}")

    s3 = boto3.client("s3")
    for bucket in s3.list_buckets()["Buckets"]:
        print("bucket:", bucket["Name"])
except NoCredentialsError:
    print("No AWS credentials found. Run 'aws configure' or set environment variables.")
except ClientError as e:
    print(f"AWS error: {e.response['Error']['Code']} - {e.response['Error']['Message']}")
```

**Why it matters in DevOps:** Cost cleanup (unused volumes, old snapshots), tagging checks, scheduled start/stop of dev servers, and custom reports are common boto3 tasks. Read-only listing is safe on the free tier; always clean up anything you create.

---

### Writing a small CLI tool

**In simple words:** A good DevOps CLI tool combines `argparse`, `logging`, clear functions, error handling, and correct exit codes in one file with a `main()` function.

**How it works:**
- Keep logic in small functions; keep input/output in `main()`.
- `if __name__ == "__main__": sys.exit(main())` lets the file be both run and imported (for tests).
- Return `0` on success, non-zero on failure.
- Support `--verbose` for debug logs and `--json` for machine-readable output.
- Read secrets from environment variables.

**Example:**
```python
#!/usr/bin/env python3
"""portcheck: check if TCP ports are open on hosts."""
import argparse
import json
import logging
import socket
import sys

log = logging.getLogger("portcheck")


def is_open(host: str, port: int, timeout: float = 2.0) -> bool:
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return True
    except OSError:
        return False


def parse_target(text: str) -> tuple[str, int]:
    host, _, port = text.rpartition(":")
    if not host or not port.isdigit():
        raise argparse.ArgumentTypeError(f"expected host:port, got '{text}'")
    return host, int(port)


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("targets", nargs="+", type=parse_target, help="host:port")
    parser.add_argument("--timeout", type=float, default=2.0)
    parser.add_argument("--json", action="store_true", help="print JSON output")
    parser.add_argument("-v", "--verbose", action="store_true")
    args = parser.parse_args(argv)

    logging.basicConfig(level=logging.DEBUG if args.verbose else logging.WARNING,
                        format="%(levelname)s %(message)s")

    results = []
    for host, port in args.targets:
        log.debug("Checking %s:%d", host, port)
        results.append({"host": host, "port": port, "open": is_open(host, port, args.timeout)})

    if args.json:
        print(json.dumps(results, indent=2))
    else:
        for r in results:
            print(f"{r['host']}:{r['port']} {'OPEN' if r['open'] else 'CLOSED'}")
    return 0 if all(r["open"] for r in results) else 1


if __name__ == "__main__":
    sys.exit(main())
```
Run: `python3 portcheck.py example.com:443 localhost:9 --json`

**Why it matters in DevOps:** Small, well-made tools are shared across teams and used inside pipelines. The structure above is what interviewers expect when they ask you to "write a script".

---

### Unit testing with pytest

**In simple words:** `pytest` runs small test functions that check your code gives the expected results. Tests catch bugs before your script touches real servers.

**How it works:**
- Install: `pip install pytest`. Run: `pytest -v`.
- Test files are named `test_*.py`; test functions start with `test_`.
- Use plain `assert` statements.
- `pytest.raises(SomeError)` checks that an error is raised.
- `@pytest.mark.parametrize` runs one test with many inputs.
- Built-in fixtures: `tmp_path` (a temp directory), `monkeypatch` (change env vars or functions), `capsys` (capture output).
- Mock external calls (APIs, AWS, subprocess) so tests are fast and safe. `unittest.mock.patch` or `monkeypatch`.

**Example:**
`sizes.py`
```python
def parse_size(text: str) -> int:
    units = {"K": 1024, "M": 1024**2, "G": 1024**3}
    text = text.strip().upper()
    if not text:
        raise ValueError("empty size")
    if text[-1] in units:
        return int(float(text[:-1]) * units[text[-1]])
    return int(text)
```
`test_sizes.py`
```python
import pytest
from sizes import parse_size


@pytest.mark.parametrize("text, expected", [
    ("100", 100),
    ("1K", 1024),
    ("2m", 2 * 1024**2),
    ("1.5G", int(1.5 * 1024**3)),
])
def test_parse_size(text, expected):
    assert parse_size(text) == expected


def test_parse_size_empty():
    with pytest.raises(ValueError):
        parse_size("   ")


def test_reads_env(monkeypatch):
    import os
    monkeypatch.setenv("APP_ENV", "prod")
    assert os.environ["APP_ENV"] == "prod"


def test_tmp_file(tmp_path):
    f = tmp_path / "conf.txt"
    f.write_text("port=80")
    assert f.read_text() == "port=80"
```
Run: `pytest -v`

**Why it matters in DevOps:** Automation code is production code. Tests in CI stop a broken cleanup script from deleting the wrong resources. For Bash, the similar tools are `shellcheck` (static check) and `bats` (tests).

---

### When to use Bash vs Python

**In simple words:** Use Bash for short glue scripts that mostly run other commands. Use Python when the logic, data, or error handling becomes complex.

**How it works:**

| Choose Bash when... | Choose Python when... |
|---------------------|------------------------|
| The script is short (under ~100 lines) | The script is growing or will be maintained long term |
| It mostly runs CLI tools and pipes | It needs data structures (dicts, nested JSON) |
| It is a CI step, entrypoint, or cron wrapper | It calls REST APIs or cloud SDKs |
| No extra dependencies are allowed | It needs careful error handling and retries |
| Text processing fits `grep/awk/sed` | It needs unit tests, or runs on Windows too |

- A common pattern: a small Bash wrapper (sets up env, calls the tool) plus Python for the real logic.
- Rule of thumb many teams use: if a Bash script needs arrays of dicts, complex parsing, or more than a few functions, rewrite it in Python.

**Example:** The same task in both languages - count lines containing "ERROR".
```bash
grep -c "ERROR" /tmp/app.log
```
```python
from pathlib import Path
print(sum(1 for line in Path("/tmp/app.log").open() if "ERROR" in line))
```
Bash wins for this one-liner. Now imagine you must also group errors by service, send the top 5 to a Slack API with retries, and write tests. Python wins.

**Why it matters in DevOps:** Interviewers ask this to see your judgment. A good answer shows you know both tools and pick the simplest one that is still safe and maintainable.

---

Next: practice everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).

