# 04 - Interview Questions and Answers: Bash and Python for DevOps

Questions go from easy to hard. Questions 34 to 44 are "write a script that..." questions.

How to practice:
- Read the question, cover the answer, and answer out loud first.
- The **Answer (say this)** part is written to be spoken in an interview, in the first person.
- For coding questions, explain your approach before you write code. Interviewers care about your thinking, not only the final script.

---

### Q1. What is a shebang, and why do many people use `#!/usr/bin/env bash`?

**Answer (say this):** The shebang is the first line of a script, starting with `#!`. It tells the kernel which interpreter should run the file when I execute it directly, like `./deploy.sh`. I usually write `#!/usr/bin/env bash` because `env` looks up `bash` in the `PATH`, so the script works even when Bash is installed somewhere other than `/bin/bash`, for example a newer Bash on macOS. I also avoid `#!/bin/sh` when I use Bash features like arrays or `[[`, because on Debian or Alpine `sh` is not Bash and the script would break.

**Key points:**
- Used only when the file is executed directly, not with `bash script.sh`.
- `env` gives portability; a fixed path gives predictability.
- `/bin/sh` may be `dash` or BusyBox, not Bash.

**Follow-up:** What happens if the script has Windows line endings? The shebang becomes `bash\r`, so you get "bad interpreter" errors. Fix it with `dos2unix` or `sed -i 's/\r$//'`.

---

### Q2. What is the difference between single quotes and double quotes in Bash?

**Answer (say this):** Double quotes keep the text as one word but still expand variables, command substitution, and some escapes, so `"Hello $USER"` prints my user name. Single quotes keep everything literally, with no expansion at all, so `'Hello $USER'` prints the dollar sign. In scripts I double-quote every variable to prevent word splitting and globbing, and I use single quotes for fixed strings such as `awk` programs, regular expressions, or JSON that contains dollar signs.

**Key points:**
- `"..."` expands `$var` and `$(cmd)`; `'...'` expands nothing.
- Always double-quote variables: `"$file"`.
- Single quotes are ideal for `awk '{print $1}'`.

**Follow-up:** How do you put a single quote inside single quotes? End the quote, add an escaped quote, and reopen: `'it'\''s'`, or use `$'it\'s'`.

---

### Q3. What is the difference between `$@` and `$*`?

**Answer (say this):** Both represent all the arguments passed to a script or function. The difference shows when they are quoted. `"$@"` expands to each argument as a separate word, keeping spaces inside arguments. `"$*"` joins all arguments into one single string separated by the first character of `IFS`, usually a space. So if I call a script with `"my file.txt"` and `other.txt`, `"$@"` gives two arguments and `"$*"` gives one. When I pass arguments on to another command, I almost always use `"$@"`.

**Key points:**
- `"$@"` = separate words, safe forwarding.
- `"$*"` = one string, useful for log messages.
- Unquoted, both are split on spaces, which is usually a bug.

**Follow-up:** How do you get the number of arguments? With `$#`; for example `(( $# >= 2 )) || usage`.

---

### Q4. What are exit codes, and why are they important in DevOps?

**Answer (say this):** Every command returns a number when it finishes. Zero means success and anything from 1 to 255 means failure. I can read the last exit code with `$?`, or more often I use it directly in `if command; then` or with `&&` and `||`. In DevOps exit codes are the contract between my script and the tool that runs it: Jenkins, GitHub Actions, cron, Kubernetes probes, and systemd all decide success or failure only from the exit code. So my scripts always exit non-zero when something fails, even if they also print an error message.

**Key points:**
- 0 = success; non-zero = failure.
- 127 = command not found; 126 = not executable; 130 = Ctrl+C; 137 = killed (often OOM).
- A script ends with the exit code of its last command unless you call `exit`.

**Follow-up:** How do you get the exit codes of every command in a pipeline? Use the `PIPESTATUS` array, for example `echo "${PIPESTATUS[@]}"` right after the pipeline.

---

### Q5. What is the difference between `[ ]` and `[[ ]]`?

**Answer (say this):** `[` is the classic test command; it is POSIX and works in any shell, but it is a normal command, so unquoted variables get word-split and an empty variable can cause a syntax error. `[[` is a Bash keyword. It does not word-split variables, supports `&&` and `||` inside the brackets, pattern matching with `==`, and regular expressions with `=~`. In Bash scripts I use `[[ ]]` for strings and files and `(( ))` for numbers. I only use `[ ]` when I must write a portable `sh` script.

**Key points:**
- `[[` is safer and more powerful, but Bash-only.
- `=~` regex with captured groups in `BASH_REMATCH`.
- Use `(( a > b ))` for arithmetic comparisons.

**Follow-up:** Why does `[ $x = "yes" ]` fail when `x` is empty? It becomes `[ = "yes" ]`, which is a syntax error: "unary operator expected". Quoting `"$x"` or using `[[` fixes it.

---

### Q6. What is the difference between running a script with `./script.sh` and `source script.sh`?

**Answer (say this):** When I run `./script.sh` or `bash script.sh`, a new child process runs the script, so any variables, `cd` commands, or functions it defines disappear when it ends. When I `source` a script, or use the dot command, it runs inside my current shell, so its variables and functions stay. I use `source` for files that set environment variables or define helper functions, like a `.env` file or a shared `lib.sh`. I run scripts normally for actual tasks, so they cannot accidentally change my shell.

**Key points:**
- Executing needs `chmod +x` and a shebang; `bash script.sh` does not.
- `source` / `.` runs in the current shell.
- An `exit` in a sourced file closes your current shell.

**Follow-up:** How can a script detect it is being sourced? Compare `"${BASH_SOURCE[0]}"` with `"$0"`; if they are different, the file is being sourced.

---

### Q7. What does `set -euo pipefail` do?

**Answer (say this):** It is often called Bash strict mode. `set -e` makes the script exit as soon as a command fails, instead of continuing with bad state. `set -u` makes it an error to use an unset variable, which catches typos and missing inputs. `set -o pipefail` makes a pipeline fail if any command in it fails, not only the last one, so `grep pattern missing-file | sort` is reported as a failure. I put this at the top of every script, and for expected failures I write `command || true` or handle the exit code in an `if`.

**Key points:**
- `-e` exit on error, `-u` unset variables are errors, `pipefail` catches failures inside pipes.
- Use `${VAR:-}` to read optional variables under `-u`.
- Add `-E` so `ERR` traps also work in functions.

**Follow-up:** Is `set -e` enough on its own? No. It is ignored in `if` conditions, in `&&`/`||` lists, and in some subshell and function cases, so you still need explicit checks for important steps.

---

### Q8. Explain stdout, stderr, and what `> file 2>&1` means.

**Answer (say this):** Every process has three standard streams: stdin is file descriptor 0, stdout is 1 for normal output, and stderr is 2 for errors and diagnostic messages. `> file` sends stdout to a file. `2>&1` means "send stderr to wherever stdout currently goes". So `command > file 2>&1` sends both to the file. Order matters: `2>&1 > file` would send stderr to the terminal, because at that moment stdout still pointed to the terminal. In my scripts I write logs and errors to stderr with `>&2`, so stdout stays clean for data another program may read.

**Key points:**
- 0 = stdin, 1 = stdout, 2 = stderr.
- `&> file` is a Bash shortcut for both streams.
- Redirections are processed left to right.

**Follow-up:** How do you hide all output? Use `command > /dev/null 2>&1`, or `&> /dev/null` in Bash.

---

### Q9. How do you read a file line by line in Bash?

**Answer (say this):** I use `while IFS= read -r line; do ... done < file`. `IFS=` keeps leading and trailing spaces, `-r` stops backslashes from being treated as escapes, and redirecting the file into the loop avoids a subshell. I avoid `for line in $(cat file)` because it splits on every space, not every line, and it also expands wildcards. If the last line might not end with a newline, I add `|| [[ -n "$line" ]]` to the condition. For CSV-like data I set `IFS=,` and read several variables at once.

**Key points:**
- `while IFS= read -r line` is the correct pattern.
- `for x in $(cat file)` is a common bug.
- `mapfile -t arr < file` loads all lines into an array.

**Follow-up:** Why do variables set inside `cat file | while read ...` disappear after the loop? The loop runs in a subshell because of the pipe. Use `done < file` or `done < <(command)` instead.

---

### Q10. What is the difference between a shell variable and an environment variable?

**Answer (say this):** A shell variable exists only in the current shell. An environment variable is a shell variable that has been exported, so it is copied to every child process the shell starts. For example `APP_ENV=prod` alone is visible only to my shell, but after `export APP_ENV` a Python script or Docker command I start can read it. I can also set a variable only for one command, like `APP_ENV=prod ./deploy.sh`. In pipelines, configuration and secrets usually arrive as environment variables.

**Key points:**
- `export` makes a variable visible to child processes.
- Children cannot change the parent's environment.
- `env` or `printenv` lists environment variables.

**Follow-up:** How does Python read environment variables? With `os.environ.get("NAME", "default")`, or `os.environ["NAME"]` when the value is required.

---

### Q11. Why is Python popular in DevOps, and what have you used it for?

**Answer (say this):** Python is easy to read, installed on almost every Linux system, and has a huge set of libraries. For DevOps the important ones are `requests` for REST APIs, `boto3` and other cloud SDKs, `PyYAML` and `json` for config files, `subprocess` for driving CLI tools, and `pytest` for testing. I use Python when a task is more than simple glue: for example, calling APIs with retries, validating configuration files in CI, generating reports of unused cloud resources, or writing small internal CLI tools. Many tools like Ansible are also written in Python, so the knowledge transfers.

**Key points:**
- Readable, with real data structures and error handling.
- Official SDKs for AWS, Azure, GCP, and Kubernetes.
- Easy to test and package.

**Follow-up:** Any downsides? You must manage dependencies and Python versions, which is why I use virtual environments, pinned requirements, or a container image.

---

### Q12. What is a Python virtual environment, and why do you use one?

**Answer (say this):** A virtual environment is an isolated folder with its own Python interpreter link and its own installed packages. I create it with `python3 -m venv .venv`, activate it, and install packages with `pip`. It keeps each project's dependencies separate, so upgrading a library for one tool does not break another tool or the system Python that the OS depends on. I save exact versions with `pip freeze > requirements.txt` so CI and Docker builds install the same versions. Newer Linux distributions even block `pip install` into the system Python, so a venv is the normal way.

**Key points:**
- Isolation per project; no `sudo pip install`.
- Pin versions in `requirements.txt` for reproducible builds.
- Do not commit `.venv/` to Git.

**Follow-up:** Do you need a venv inside a Docker image? It is not strictly required because the container is already isolated, but many teams still use one, or install with `pip install --no-cache-dir -r requirements.txt` in a slim base image.

---

### Q13. What is word splitting and globbing, and why should you quote variables?

**Answer (say this):** When a variable is not quoted, Bash does two extra steps after expanding it. Word splitting breaks the value into separate words on spaces, tabs, and newlines. Globbing then treats characters like `*` and `?` as file name patterns. So if `file="my report.txt"`, `rm $file` tries to delete two files, and a value containing `*` can match many files. An empty unquoted variable disappears completely, which can turn `rm -rf $dir/` into `rm -rf /`. Quoting the variable, `"$file"`, prevents both steps, so I quote everything and run ShellCheck to catch what I miss.

**Key points:**
- Unquoted = split + glob.
- Use `"${DIR:?}"` in dangerous commands so an empty value stops the script.
- ShellCheck warning SC2086 flags unquoted variables.

**Follow-up:** When is it OK not to quote? Inside `[[ ]]` and in simple assignments like `a=$b`, word splitting does not happen, but quoting there is still harmless and a good habit.

---

### Q14. What is `trap` used for in Bash?

**Answer (say this):** `trap` registers a command to run when the shell receives a signal or reaches a special event. The most common use is `trap cleanup EXIT`, which runs my cleanup function whenever the script ends, whether it succeeded, failed, or called `exit`. I use it to remove temporary directories, release lock files, or roll back a half-finished change. I also use `trap '...' ERR` with `$LINENO` and `$BASH_COMMAND` to log exactly which line failed, and `trap` on `INT` and `TERM` to handle Ctrl+C or a `kill` from a CI timeout gracefully.

**Key points:**
- `EXIT` trap = guaranteed cleanup.
- `ERR` trap = better error messages (use `set -E` for functions).
- `SIGKILL` (`kill -9`) cannot be trapped.

**Follow-up:** Why use `mktemp` with traps? `mktemp` creates a unique, safe temp path, and the `EXIT` trap guarantees it is deleted, so parallel runs do not collide or leave junk behind.

---

### Q15. What is a here-doc, and what is the difference between `<<EOF` and `<<'EOF'`?

**Answer (say this):** A here-doc lets me send multiple lines of text as standard input to a command directly from the script. I use it to generate config files, systemd units, or to run a block of commands over SSH. With an unquoted delimiter, `<<EOF`, Bash expands variables and command substitutions inside the text, which is good for templates. With a quoted delimiter, `<<'EOF'`, the text is kept exactly, which I need when the content has its own dollar signs, like a script that should run on a remote host and expand variables there.

**Key points:**
- `<<EOF` expands, `<<'EOF'` does not.
- `<<-EOF` strips leading tabs (not spaces).
- `<<<` is a here-string for one line.

**Follow-up:** How do you run a local script on a remote server? `ssh host 'bash -s' < local.sh`, or `ssh host 'bash -s' <<'EOF' ... EOF`.

---

### Q16. How do you debug a Bash script?

**Answer (say this):** First, I run `bash -n script.sh` to check the syntax without running it, and `shellcheck script.sh` to find common bugs like unquoted variables. Then I run it with `bash -x script.sh` or put `set -x` around the suspicious section, which prints every command after expansion, so I can see the real values. I set `PS4='+ ${BASH_SOURCE}:${LINENO}: '` to add file and line numbers to that output. I also add an `ERR` trap that prints the failing line and command, and I check exit codes and `PIPESTATUS` for pipelines.

**Key points:**
- `bash -n` syntax, `shellcheck` lint, `bash -x` trace.
- Custom `PS4` adds line numbers.
- Be careful: `set -x` can print secrets into CI logs.

**Follow-up:** How do you avoid leaking secrets with `set -x`? Turn tracing off around sensitive commands with `set +x`, and use the CI tool's secret masking.

---

### Q17. A script works when you run it by hand but fails in cron. Why?

**Answer (say this):** The usual reason is the environment. Cron starts jobs with a very small environment: a short `PATH` like `/usr/bin:/bin`, no `.bashrc` or `.profile`, a different working directory, and sometimes a different shell. So commands in `/usr/local/bin`, variables I exported in my profile, and relative paths all break. I fix it by setting `PATH` at the top of the script, using absolute paths, setting every needed variable inside the script, and redirecting output to a log file so I can see the error. I also check the cron logs with `grep CRON /var/log/syslog` or `journalctl -u cron`.

**Key points:**
- Minimal `PATH`, no profile, different working directory.
- `%` in a crontab line must be escaped as `\%`.
- Always log output: `>> /var/log/job.log 2>&1`.

**Follow-up:** How do you reproduce the cron environment? Run `env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/sh -c '/path/script.sh'` to start with an almost empty environment.

---

### Q18. What does "idempotent" mean, and how do you make a script idempotent?

**Answer (say this):** An idempotent script produces the same end result no matter how many times I run it. The second run should change nothing and should not fail. To get there, I check the current state before changing it: create a user only if `id user` fails, add a config line only if `grep -qxF` does not find it, and use naturally safe commands like `mkdir -p` and `ln -sfn`. I also prefer writing a complete file over appending to it. This matters because pipelines retry steps and people rerun scripts after a partial failure. It is the same idea that tools like Ansible, Terraform, and Kubernetes are built on.

**Key points:**
- Check, then change only if needed.
- Safe commands: `mkdir -p`, `ln -sfn`, `cp -n`, `useradd` after an `id` check.
- Report "changed" vs "already OK".

**Follow-up:** Is `echo "line" >> file` idempotent? No, it adds a duplicate each run. Use `grep -qxF "line" file || echo "line" >> file`.

---

### Q19. When do you use `grep`, `awk`, or `sed`?

**Answer (say this):** I use `grep` to find or filter lines that match a pattern, for example error lines in a log, or to test if something exists with `grep -q`. I use `awk` when I need columns, conditions on fields, or calculations, like printing the first field, summing bytes, or counting requests per status code. I use `sed` to transform text, mostly search and replace, and to edit config files in place with `sed -i`. They combine well with `sort`, `uniq -c`, and `head`. If the logic grows beyond a few lines of `awk`, I usually move to Python.

**Key points:**
- `grep` = find lines; `awk` = columns and math; `sed` = edit text.
- `grep -E` for extended regex, `-o` only matching part, `-c` count.
- `sed -i.bak` keeps a backup when editing in place.

**Follow-up:** How do you print the second column of a colon-separated file? `awk -F: '{print $2}' file` or `cut -d: -f2 file`.

---

### Q20. Why is a variable set inside `command | while read` empty after the loop?

**Answer (say this):** In Bash every part of a pipeline runs in its own subshell. So the `while` loop runs in a child process, and any variable it changes, like a counter, is lost when the subshell ends. The parent shell still has the old value. To fix it, I avoid the pipe and feed the loop with a redirection: `while read -r line; do ...; done < file` for a file, or process substitution `done < <(command)` for command output. Another option is `shopt -s lastpipe`, which runs the last part of a pipeline in the current shell when job control is off, as in scripts.

**Key points:**
- Pipes create subshells.
- Use `done < <(cmd)` to keep variables.
- Common source of "my counter is always 0" bugs.

**Follow-up:** What is process substitution? `<(cmd)` gives the output of a command as a file path, like `/dev/fd/63`, so commands that need files can read it, for example `diff <(sort a) <(sort b)`.

---

### Q21. How do you stop two copies of the same script from running at the same time?

**Answer (say this):** I use `flock`, which uses a kernel file lock. At the start of the script I open a lock file on a file descriptor, `exec 9>/var/lock/myjob.lock`, and then run `flock -n 9 || exit 0`. If another copy holds the lock, the new copy exits right away. The kernel releases the lock automatically when the process ends, even if it crashes, so there are no stale locks. I prefer this over a "PID file" check, because checking and creating a PID file is not atomic and leaves stale files after a crash.

**Key points:**
- `flock -n` = do not wait; `flock -w 60` = wait up to 60 seconds.
- Kernel releases the lock when the process exits.
- Essential for cron jobs that may run longer than their interval.

**Follow-up:** Can you use it directly in crontab? Yes: `*/5 * * * * flock -n /tmp/job.lock /opt/job.sh`.

---

### Q22. How do you run shell commands from Python safely?

**Answer (say this):** I use `subprocess.run` with the command as a list of arguments, for example `["git", "pull", "--ff-only"]`. A list means no shell is involved, so spaces or special characters in a value cannot inject extra commands. I add `capture_output=True` and `text=True` to get stdout and stderr as strings, `check=True` so a non-zero exit code raises `CalledProcessError`, and a `timeout` so a hanging command cannot block forever. I avoid `shell=True` with any user input because that opens shell injection. If I need a pipe, I either use Python to do the filtering or chain two `subprocess.run` calls.

**Key points:**
- List arguments, no `shell=True` with external input.
- `check=True`, `timeout=...`, `capture_output=True, text=True`.
- Catch `CalledProcessError`, `TimeoutExpired`, `FileNotFoundError`.

**Follow-up:** What if you need to stream long output live? Use `subprocess.Popen` with `stdout=subprocess.PIPE` and read line by line, or just let output go to the terminal without capturing it.

---

### Q23. How do you handle errors in Python automation scripts?

**Answer (say this):** I catch specific exceptions where I can do something useful, such as `FileNotFoundError`, `json.JSONDecodeError`, `requests.RequestException`, or boto3's `ClientError`. I avoid a bare `except:` because it hides real bugs and even catches Ctrl+C. For each error I log a clear message with context, like which file or which resource, and I either retry, skip, or stop. At the top level, `main()` returns a non-zero exit code so the pipeline fails. I use `finally` or context managers (`with`) for cleanup, and I define my own exception class, like `ConfigError`, for domain errors.

**Key points:**
- Specific exceptions, never bare `except:`.
- `logging.exception()` records the traceback.
- Non-zero exit code on failure: `sys.exit(main())`.

**Follow-up:** What is the difference between `except Exception` and a bare `except`? `except Exception` does not catch `KeyboardInterrupt` and `SystemExit`; a bare `except` catches everything, including them.

---

### Q24. What is the difference between `yaml.load` and `yaml.safe_load`?

**Answer (say this):** `yaml.safe_load` only builds simple Python types: dicts, lists, strings, numbers, booleans, and null. `yaml.load` with the full or unsafe loader can construct arbitrary Python objects from special YAML tags, which means a malicious YAML file could run code on my machine. Since DevOps scripts often read YAML from repositories, pull requests, or users, I always use `safe_load`, or `safe_load_all` for multi-document files like Kubernetes manifests. Recent PyYAML versions require a `Loader` argument for `load`, partly to stop people from using it by accident.

**Key points:**
- `safe_load` = data only; `load` = can create objects.
- Use `safe_load_all` for `---` separated documents.
- Similar rule: never `pickle.load` untrusted data.

**Follow-up:** What YAML surprise do you watch for? Unquoted values like `no`, `yes`, or `on` can become booleans in YAML 1.1, and `010` can become a number, so quote strings like country codes and version numbers.

---

### Q25. How do you call a REST API reliably from Python?

**Answer (say this):** I use the `requests` library with a `Session`, so connections and headers like the auth token are reused. I always pass a `timeout`, because the default is to wait forever, which can freeze a pipeline. I add retries with exponential backoff using `HTTPAdapter` and `urllib3`'s `Retry`, but only for temporary problems: connection errors, 429 Too Many Requests, and 502, 503, 504. I retry only idempotent methods like GET by default, so I never create something twice. I call `raise_for_status()`, catch `requests.RequestException`, and read tokens from environment variables.

**Key points:**
- Always `timeout=(connect, read)`.
- Retry with backoff only on transient errors and idempotent methods.
- Respect the `Retry-After` header for 429.

**Follow-up:** Why not retry a 400 or 401? Those are client errors; retrying gives the same result. You need to fix the request or the credentials.

---

### Q26. Why use the `logging` module instead of `print` in Python scripts?

**Answer (say this):** `logging` gives me levels, timestamps, and destinations in one place. I can run the tool at `INFO` normally and switch to `DEBUG` with a `--verbose` flag without changing code. I can send logs to the console, a rotating file, or syslog at the same time, and use a consistent format that central logging tools can parse. Logs go to stderr by default, so stdout stays clean for real output such as JSON that another program reads. `log.exception()` also records the full traceback, which `print` does not.

**Key points:**
- Levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.
- Configure once with `basicConfig`; use `getLogger(__name__)` per module.
- Use lazy formatting: `log.info("host %s", host)`.

**Follow-up:** How would you output logs as JSON? Use a custom `Formatter` or a library like `python-json-logger`, so tools like Elasticsearch or Loki can index fields.

---

### Q27. How do you build a command-line interface for a Python script?

**Answer (say this):** I use `argparse` from the standard library. I define positional arguments for required inputs, options with defaults for settings, `choices` to restrict values such as environment names, `type=int` for validation, and `action="store_true"` for flags like `--dry-run` and `--verbose`. `argparse` creates `--help` automatically and exits with code 2 on bad input. I put everything in a `main(argv=None)` function that returns an exit code, and call `sys.exit(main())` under `if __name__ == "__main__"`, so I can import and test the logic with pytest.

**Key points:**
- `argparse` is built in; `click` and `typer` are popular alternatives.
- Subcommands with `add_subparsers()`.
- Always offer `--dry-run` for destructive tools.

**Follow-up:** Why pass `argv` into `main`? So tests can call `main(["--env", "dev"])` directly without changing `sys.argv`.

---

### Q28. How does boto3 find AWS credentials, and how should you handle them?

**Answer (say this):** boto3 searches a chain of places automatically. Simplified, it checks credentials passed in code, then environment variables like `AWS_ACCESS_KEY_ID`, then the shared credentials and config files with profiles, including SSO, and finally the IAM role of the environment, such as an EC2 instance profile, an ECS task role, a Lambda execution role, or IRSA in EKS. I never hard-code keys in scripts. On AWS compute I rely on IAM roles, locally I use profiles or SSO, and in CI I prefer OIDC federation that gives short-lived credentials. The role gets only the permissions the script needs.

**Key points:**
- Credential chain: code, env vars, config files, IAM role.
- Prefer roles and short-lived credentials.
- Least privilege IAM policy.

**Follow-up:** What is the difference between `boto3.client` and `boto3.resource`? A client is a low-level 1:1 mapping of the AWS API that returns dicts; a resource is a higher-level object interface. AWS is not adding new features to resources, so I prefer clients for new code.

---

### Q29. What is pagination in boto3, and why does it matter?

**Answer (say this):** Most AWS list and describe APIs return results in pages, for example up to 1000 S3 objects per call, with a token to get the next page. If I make a single call, my script silently sees only the first page, so a cleanup or audit script may miss resources. boto3 provides paginators: I call `client.get_paginator("describe_instances")` and loop over `paginator.paginate(...)`, and it handles the tokens for me. I combine it with server-side `Filters` so AWS returns less data, which is faster and cheaper on API rate limits.

**Key points:**
- One call is often not the full result.
- `get_paginator(...).paginate(...)` handles `NextToken`.
- Use `Filters` server-side; JMESPath `search()` for client-side filtering.

**Follow-up:** How do you deal with API throttling? boto3 has built-in retries; you can configure `Config(retries={"max_attempts": 10, "mode": "adaptive"})`.

---

### Q30. How do you unit test a script that calls AWS or an external API?

**Answer (say this):** I separate the logic from the side effects. Pure functions, like parsing or deciding which volumes are unused, are tested directly with pytest and parametrized inputs. For code that calls an API, I replace the real call in tests. For HTTP I use `monkeypatch` or `unittest.mock.patch` to return a fake response, or a library like `responses`. For AWS I use `moto`, which fakes AWS services in memory, so I can create a volume in the test and check that my script finds it, with no real account and no cost. This keeps tests fast, free, and safe to run in CI.

**Key points:**
- Separate logic from I/O; inject the client or session.
- `monkeypatch`, `unittest.mock`, `responses`, `moto`.
- Tests must never touch production resources.

**Follow-up:** How do you test Bash scripts? Use ShellCheck for static checks and `bats-core` for behavior tests that run the script and check output and exit codes.

---

### Q31. When do you choose Bash and when do you choose Python?

**Answer (say this):** I choose Bash for short glue work, where I mostly call other command-line tools: CI steps, container entrypoints, cron wrappers, or a quick log search with `grep` and `awk`. It needs no dependencies and is everywhere. I switch to Python when the script needs real data structures, nested JSON or YAML, API calls with retries, careful error handling, unit tests, or when it grows beyond roughly a hundred lines or several functions. A common combination is a small Bash wrapper that sets up the environment and then runs a Python tool for the logic.

**Key points:**
- Bash: simple, fast to write, CLI glue.
- Python: complex logic, APIs, SDKs, testing, maintainability.
- Choose the simplest tool that is still safe and maintainable.

**Follow-up:** Would you ever use Go instead? Yes, for distributed CLI tools or high-performance agents, because Go builds a single static binary with no runtime dependencies.

---

### Q32. What are the limitations of `set -e`?

**Answer (say this):** `set -e` does not catch every failure. It is ignored for commands in an `if`, `while`, or `until` condition, for any command in a `&&` or `||` list except the last one, and for commands negated with `!`. A failing command inside `$(...)` used in `local var=$(cmd)` is hidden, because `local` itself succeeds. Without `pipefail`, failures in the middle of a pipeline are ignored. And when a function is called as part of an `if` condition, `set -e` is disabled inside the whole function. So I use strict mode as a safety net, but I still check critical commands explicitly.

**Key points:**
- Not active in conditions or `&&`/`||` lists.
- `local x=$(cmd)` hides failures: declare first, then assign.
- Pair it with `pipefail`, `-u`, an `ERR` trap, and explicit checks.

**Follow-up:** How do you fix the `local` problem? Write `local out` on one line and `out=$(cmd)` on the next; then the assignment's exit status is checked.

---

### Q33. How do you handle secrets in scripts?

**Answer (say this):** I never put secrets in the script or commit them to Git. Scripts read secrets at runtime from environment variables injected by the CI system's secret store, from a secret manager like Vault, AWS Secrets Manager, or SSM Parameter Store, or they avoid static secrets completely by using IAM roles. I avoid passing secrets as command-line arguments, because they show up in `ps` output and shell history; I use environment variables, files with `600` permissions, or stdin instead. I turn off `set -x` around secret handling and never print secrets in logs.

**Key points:**
- No secrets in code or Git; use secret managers or CI secrets.
- Command-line arguments are visible in `ps`.
- Mask secrets in logs; run secret scanners like gitleaks in CI.

**Follow-up:** A secret was committed to Git. What do you do? Rotate the secret immediately first, then remove it from history with a tool like `git filter-repo`, because anyone may already have a copy.

---

### Q34. Write a script that checks if a systemd service is running and restarts it if it is not.

**Answer (say this):** I take the service name as an argument and stop early if it is missing. I check the state with `systemctl is-active --quiet`, which returns exit code 0 when the service is running, so I do not need to parse any text. If it is running, I log OK and exit 0. If not, I log a warning, restart it, wait a few seconds, and check again. If it is still down, I print the last journal lines to help debugging and exit 1, so cron or monitoring can alert. I also send messages to syslog with `logger` so there is a history.

```bash
#!/usr/bin/env bash
# ensure_service.sh <service>   (run as root, for example from cron every 5 minutes)
set -euo pipefail

SERVICE="${1:?usage: $0 <service>}"
log() { echo "$(date '+%F %T') [$1] ${*:2}"; logger -t ensure_service "[$1] ${*:2}" || true; }

if systemctl is-active --quiet "$SERVICE"; then
  log OK "$SERVICE is running"
  exit 0
fi

log WARN "$SERVICE is not running, restarting"
systemctl restart "$SERVICE"
sleep 5

if systemctl is-active --quiet "$SERVICE"; then
  log INFO "$SERVICE restarted successfully"
else
  log ERROR "$SERVICE failed to start"
  journalctl -u "$SERVICE" -n 20 --no-pager >&2 || true
  exit 1
fi
```

**Key points:**
- Use exit codes (`is-active --quiet`), not text parsing.
- Verify after restart; show logs on failure.
- Non-zero exit for alerting.

**Follow-up:** Is a cron watchdog the best solution? Usually not; systemd can do it natively with `Restart=on-failure` and `RestartSec=5` in the unit file. The script is still useful for extra checks or alerts.

---

### Q35. Write a script that prints the top 10 IP addresses from a web server access log.

**Answer (say this):** In the common and combined log formats, the client IP is the first field. So I print the first field with `awk`, sort the IPs so identical ones are next to each other, count them with `uniq -c`, sort the counts numerically in reverse, and take the top N. I accept the log file and N as arguments, check that the file is readable, and format the output nicely. I use `awk 'NR<=n'` instead of `head` to avoid a SIGPIPE exit code under `pipefail`. For very big logs, a single `awk` with an associative array is faster.

```bash
#!/usr/bin/env bash
# top_ips.sh <access.log> [n]
set -euo pipefail

LOG="${1:?usage: $0 <access.log> [n]}"
N="${2:-10}"
[[ -r "$LOG" ]] || { echo "Cannot read $LOG" >&2; exit 1; }

awk '{print $1}' "$LOG" \
  | sort \
  | uniq -c \
  | sort -rn \
  | awk -v n="$N" 'NR <= n {printf "%-16s %d\n", $2, $1}'

# Single-pass alternative for huge files:
# awk '{c[$1]++} END {for (ip in c) print c[ip], ip}' "$LOG" | sort -rn | awk -v n="$N" 'NR<=n'
```

**Key points:**
- `sort | uniq -c | sort -rn` is the classic counting pattern.
- `uniq` only merges adjacent lines, so sort first.
- Validate input and arguments.

**Follow-up:** How would you count only requests that returned 5xx? Filter first: `awk '$9 ~ /^5/ {print $1}' "$LOG" | sort | uniq -c | sort -rn`.

---

### Q36. Write a script that safely deletes files older than 7 days from a directory.

**Answer (say this):** I use `find`, because it handles any file name safely and can filter by age with `-mtime`. To be safe, I check that the directory argument exists, refuse dangerous paths like `/`, limit the match to regular files with a name pattern, and stay on one filesystem with `-xdev`. I support a dry-run mode that only prints the files, and I make dry run the default, so someone must pass `--delete` on purpose. Using `-print -delete` logs every file that is removed. Note that `-mtime +7` means "more than 7 full days old".

```bash
#!/usr/bin/env bash
# cleanup_old.sh <dir> [days] [pattern] [--delete]
set -euo pipefail

DIR="${1:?usage: $0 <dir> [days] [pattern] [--delete]}"
DAYS="${2:-7}"
PATTERN="${3:-*.log}"
MODE="${4:---dry-run}"

[[ -d "$DIR" ]] || { echo "Not a directory: $DIR" >&2; exit 1; }
DIR="$(readlink -f "$DIR")"
case "$DIR" in
  /|/etc|/usr|/bin|/home|/root|/var) echo "Refusing to clean $DIR" >&2; exit 2 ;;
esac
[[ "$DAYS" =~ ^[0-9]+$ ]] || { echo "days must be a number" >&2; exit 2; }

if [[ "$MODE" == "--delete" ]]; then
  count=$(find "$DIR" -xdev -type f -name "$PATTERN" -mtime +"$DAYS" -print -delete | tee /dev/stderr | wc -l)
  echo "Deleted $count file(s)"
else
  find "$DIR" -xdev -type f -name "$PATTERN" -mtime +"$DAYS" -print
  echo "Dry run only. Add --delete as the 4th argument to delete."
fi
```

**Key points:**
- Dry run by default; explicit flag to delete.
- Guard against empty or dangerous paths.
- `find -delete` is safe with spaces and newlines in names.

**Follow-up:** How would you schedule it? A daily cron entry or systemd timer, with output redirected to a log file, for example `0 2 * * * /opt/cleanup_old.sh /var/log/app 7 '*.log' --delete >> /var/log/cleanup.log 2>&1`.

---

### Q37. Write a script that alerts when any filesystem is above 80 percent full.

**Answer (say this):** I use `df -P`, the POSIX output format, which guarantees one line per filesystem, so it is easy to parse. I skip the header and pseudo filesystems like `tmpfs`. I read each line with `while read`, strip the percent sign from the usage column with parameter expansion, and compare it as a number with `(( ))`. Each filesystem above the threshold is printed, and I count them. At the end the script exits 1 if anything was above the limit, so cron, Nagios, or a CI job can raise an alert. The threshold is an argument with a default of 80.

```bash
#!/usr/bin/env bash
# disk_check.sh [threshold]
set -euo pipefail

THRESHOLD="${1:-80}"
alerts=0

while read -r fs _size _used _avail pcent mount; do
  usage="${pcent%\%}"
  if (( usage >= THRESHOLD )); then
    echo "ALERT: $mount ($fs) is ${usage}% full"
    alerts=$((alerts + 1))
  fi
done < <(df -P -x tmpfs -x devtmpfs | tail -n +2)

if (( alerts > 0 )); then
  echo "$alerts filesystem(s) above ${THRESHOLD}%"
  exit 1
fi
echo "All filesystems below ${THRESHOLD}%"
```

**Key points:**
- `df -P` for stable parsing; `${pcent%\%}` strips the `%`.
- Process substitution keeps the `alerts` counter in the main shell.
- Exit code drives alerting.

**Follow-up:** What else would you check? Inode usage with `df -iP`, because a disk can be "full" with free space left if it runs out of inodes, often due to millions of small files.

---

### Q38. Write a script that waits for an HTTP endpoint to become healthy, with retries and a timeout.

**Answer (say this):** After a deployment I need to wait until the service answers before I continue. I use `curl` with `-f` so HTTP errors give a non-zero exit code, `-s` for quiet output, and `--max-time` so one request cannot hang. I loop up to a maximum number of attempts, sleep between attempts, and double the sleep each time, which is exponential backoff, with a cap so the delay does not grow too large. If the endpoint becomes healthy, I exit 0. If all attempts fail, I print a clear error and exit 1 so the pipeline stops and can roll back.

```bash
#!/usr/bin/env bash
# wait_for_url.sh <url> [attempts]
set -euo pipefail

URL="${1:?usage: $0 <url> [attempts]}"
ATTEMPTS="${2:-10}"
delay=1
max_delay=30

for (( i = 1; i <= ATTEMPTS; i++ )); do
  if curl -fsS --max-time 5 -o /dev/null "$URL"; then
    echo "Healthy after $i attempt(s): $URL"
    exit 0
  fi
  echo "Attempt $i/$ATTEMPTS failed, sleeping ${delay}s" >&2
  sleep "$delay"
  delay=$(( delay * 2 > max_delay ? max_delay : delay * 2 ))
done

echo "ERROR: $URL not healthy after $ATTEMPTS attempts" >&2
exit 1
```

**Key points:**
- `curl -f` turns HTTP 4xx/5xx into a failure exit code.
- Per-request timeout plus a limited number of attempts.
- Exponential backoff with a cap.

**Follow-up:** How is this done in Kubernetes? With readiness probes and `kubectl rollout status deployment/web --timeout=120s`, which waits for the new pods to be ready.

---

### Q39. Write a script that checks which servers in a file are reachable on SSH port 22, in parallel.

**Answer (say this):** I read host names from a file, skipping comments and empty lines. To test a TCP port without extra tools, I use Bash's built-in `/dev/tcp/host/port` redirection wrapped in `timeout`, so unreachable hosts do not block. To run checks in parallel, I define a function, export it with `export -f`, and feed the hosts to `xargs -P 10`, which runs up to ten checks at the same time. Each check prints UP or DOWN. Finally I sort the output so it is easy to read. This turns a list of 200 hosts from minutes into seconds.

```bash
#!/usr/bin/env bash
# check_ssh.sh <hosts_file> [port] [parallel]
set -euo pipefail

HOSTS="${1:?usage: $0 <hosts_file> [port] [parallel]}"
PORT="${2:-22}"
PARALLEL="${3:-10}"
[[ -r "$HOSTS" ]] || { echo "Cannot read $HOSTS" >&2; exit 1; }

check() {
  local host="$1" port="$2"
  if timeout 3 bash -c "</dev/tcp/${host}/${port}" 2>/dev/null; then
    echo "UP    $host:$port"
  else
    echo "DOWN  $host:$port"
  fi
}
export -f check

grep -Ev '^[[:space:]]*(#|$)' "$HOSTS" \
  | xargs -r -P "$PARALLEL" -I{} bash -c 'check "$1" "$2"' _ {} "$PORT" \
  | sort
```

**Key points:**
- `/dev/tcp` and `timeout` need no extra packages.
- `xargs -P` gives simple parallelism.
- Pass values as arguments to `bash -c`, not by building the command string.

**Follow-up:** How would you run a command on all reachable hosts? Use a tool built for it, like Ansible ad-hoc commands (`ansible all -m shell -a "uptime"`), or `pssh`, rather than a hand-made SSH loop.

---

### Q40. Write a Python script that counts HTTP status codes in an access log.

**Answer (say this):** I read the file line by line, so it works for large files without loading everything into memory. I use a regular expression that matches the request part in quotes followed by the three-digit status code, which is more reliable than splitting on spaces. I count codes with `collections.Counter`, and I count lines that do not match so I know if the format is wrong. At the end I print the codes sorted by count, with percentages. The file name comes from the command line, and I return a non-zero exit code if the file cannot be read.

```python
#!/usr/bin/env python3
"""status_count.py <access.log> - count HTTP status codes."""
import re
import sys
from collections import Counter

STATUS_RE = re.compile(r'"[^"]*" (\d{3}) ')


def count_statuses(lines) -> tuple[Counter, int]:
    counts, bad = Counter(), 0
    for line in lines:
        m = STATUS_RE.search(line)
        if m:
            counts[m.group(1)] += 1
        else:
            bad += 1
    return counts, bad


def main() -> int:
    if len(sys.argv) != 2:
        print("usage: status_count.py <access.log>", file=sys.stderr)
        return 2
    try:
        with open(sys.argv[1], encoding="utf-8", errors="replace") as f:
            counts, bad = count_statuses(f)
    except OSError as e:
        print(f"ERROR: {e}", file=sys.stderr)
        return 1

    total = sum(counts.values())
    for code, n in counts.most_common():
        print(f"{code}  {n:>8}  {n * 100 / total:5.1f}%")
    print(f"total={total} unparsed={bad}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Key points:**
- Stream the file; do not `read()` it all.
- `Counter.most_common()` sorts by count.
- Report unparsed lines instead of silently ignoring them.

**Follow-up:** How would you group by status class (2xx, 4xx, 5xx)? Count `m.group(1)[0] + "xx"` instead of the full code.

---

### Q41. Write a Python function that calls an API with retries and exponential backoff, without using a retry library.

**Answer (say this):** I write a function that takes the URL, the maximum attempts, and a base delay. In a loop I make the request with a timeout. If it succeeds with a status below 500, I return the response, because 4xx errors will not improve with a retry. If I get a connection error, a timeout, a 429, or a 5xx, I wait and try again. The wait doubles each time, with random jitter, so many clients do not retry at the exact same moment, and I respect the `Retry-After` header when the server sends it. After the last attempt I raise an error so the caller can decide what to do.

```python
import random
import time

import requests

RETRY_STATUS = {429, 500, 502, 503, 504}


def get_with_retry(url: str, attempts: int = 5, base_delay: float = 0.5,
                   max_delay: float = 30.0, timeout: float = 5.0) -> requests.Response:
    last_error = None
    for attempt in range(1, attempts + 1):
        try:
            response = requests.get(url, timeout=timeout)
            if response.status_code not in RETRY_STATUS:
                return response
            last_error = f"HTTP {response.status_code}"
            retry_after = response.headers.get("Retry-After", "")
        except (requests.ConnectionError, requests.Timeout) as e:
            last_error = type(e).__name__
            retry_after = ""

        if attempt == attempts:
            break
        delay = min(max_delay, base_delay * 2 ** (attempt - 1))
        delay += random.uniform(0, delay / 2)              # jitter
        if retry_after.isdigit():
            delay = max(delay, float(retry_after))
        print(f"attempt {attempt} failed ({last_error}), retrying in {delay:.1f}s")
        time.sleep(delay)

    raise RuntimeError(f"GET {url} failed after {attempts} attempts: {last_error}")


if __name__ == "__main__":
    r = get_with_retry("https://example.com")
    print(r.status_code)
```

**Key points:**
- Retry only transient errors (network, 429, 5xx).
- Exponential backoff + jitter + a maximum delay.
- Always a timeout; raise after the final attempt.

**Follow-up:** Why is jitter important? Without it, many clients that failed together retry together, creating repeated traffic spikes (a "thundering herd") that keep the service down.

---

### Q42. Write a Python script using boto3 that stops all running EC2 instances tagged `Environment=dev`.

**Answer (say this):** I use an EC2 client and a paginator for `describe_instances`, with two server-side filters: the tag `Environment` equals `dev`, and the state is `running`. That way AWS returns only the instances I need. I collect the instance IDs, print them with their names, and by default do a dry run, so nothing changes unless the user passes `--yes`. When stopping, I call `stop_instances` in batches and handle `ClientError` with a clear message. This kind of script usually runs on a schedule every evening to save cost on dev environments.

```python
#!/usr/bin/env python3
"""stop_dev.py - stop running EC2 instances tagged Environment=dev."""
import argparse
import sys

import boto3
from botocore.exceptions import ClientError


def find_instances(ec2, env: str) -> list[tuple[str, str]]:
    result = []
    paginator = ec2.get_paginator("describe_instances")
    for page in paginator.paginate(Filters=[
        {"Name": "tag:Environment", "Values": [env]},
        {"Name": "instance-state-name", "Values": ["running"]},
    ]):
        for reservation in page["Reservations"]:
            for inst in reservation["Instances"]:
                tags = {t["Key"]: t["Value"] for t in inst.get("Tags", [])}
                result.append((inst["InstanceId"], tags.get("Name", "-")))
    return result


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--region", default="us-east-1")
    parser.add_argument("--env", default="dev")
    parser.add_argument("--yes", action="store_true", help="really stop (default is dry run)")
    args = parser.parse_args()

    ec2 = boto3.client("ec2", region_name=args.region)
    try:
        instances = find_instances(ec2, args.env)
        if not instances:
            print("No running instances found")
            return 0
        for instance_id, name in instances:
            print(f"{'STOP' if args.yes else 'WOULD STOP'}  {instance_id}  {name}")
        if args.yes:
            ids = [i for i, _ in instances]
            for start in range(0, len(ids), 50):
                ec2.stop_instances(InstanceIds=ids[start:start + 50])
            print(f"Stop requested for {len(ids)} instance(s)")
    except ClientError as e:
        print(f"AWS error: {e.response['Error']['Code']}: {e.response['Error']['Message']}",
              file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Key points:**
- Filter on the server side; use paginators.
- Dry run by default; explicit `--yes`.
- IAM needs only `ec2:DescribeInstances` and `ec2:StopInstances`.

**Follow-up:** How would you run it every evening without a server? Package it as a Lambda function triggered by an EventBridge schedule rule, using a Lambda execution role instead of access keys.

---

### Q43. Write a Python script that checks a YAML file contains required keys, including nested keys.

**Answer (say this):** I describe required keys as dotted paths, like `spec.replicas`, which is easy to read and to extend. I load the file with `yaml.safe_load`, never plain `load`. For each path, I walk down the dictionary one part at a time, and if a part is missing or the value is not a dict, I record that path as missing. I print all missing keys at once, so the user can fix everything in one go, and exit 1 if anything is missing. Parse errors and missing files get a clear message and exit 2.

```python
#!/usr/bin/env python3
"""require_keys.py <file.yaml> <dotted.key> [...]"""
import sys

import yaml


def get_path(data, path: str):
    current = data
    for part in path.split("."):
        if not isinstance(current, dict) or part not in current:
            raise KeyError(path)
        current = current[part]
    return current


def missing_keys(data, paths: list[str]) -> list[str]:
    missing = []
    for path in paths:
        try:
            get_path(data, path)
        except KeyError:
            missing.append(path)
    return missing


def main(argv: list[str]) -> int:
    if len(argv) < 2:
        print("usage: require_keys.py <file.yaml> <key> [key ...]", file=sys.stderr)
        return 2
    try:
        with open(argv[0], encoding="utf-8") as f:
            data = yaml.safe_load(f)
    except (OSError, yaml.YAMLError) as e:
        print(f"ERROR: cannot load {argv[0]}: {e}", file=sys.stderr)
        return 2

    missing = missing_keys(data, argv[1:])
    for path in missing:
        print(f"MISSING: {path}")
    if not missing:
        print("All required keys present")
    return 1 if missing else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```
Example: `python3 require_keys.py deploy.yaml metadata.name spec.replicas spec.template.spec.containers`

**Key points:**
- `safe_load` only.
- Report all problems, not only the first.
- Exit codes: 0 OK, 1 invalid, 2 error.

**Follow-up:** How would you validate types and allowed values too? Use JSON Schema with the `jsonschema` package, or a typed model with `pydantic`.

---

### Q44. Write a Bash script that backs up a directory and keeps only the last 5 backups.

**Answer (say this):** I create a compressed `tar` archive with a timestamp in the name, using `-C` so the archive contains a relative path. I first write it with a `.partial` suffix and rename it only after `tar` succeeds, so a failed backup never looks like a good one, and an `EXIT` trap removes the partial file. Then I list existing backups for that name, newest first, and delete everything after the fifth. Because I created the file names myself with no spaces, listing them with `ls -t` is safe here. The script stops on errors thanks to strict mode.

```bash
#!/usr/bin/env bash
# backup_keep5.sh <source_dir> <backup_dir>
set -euo pipefail

SRC="$(readlink -f "${1:?usage: $0 <source_dir> <backup_dir>}")"
DEST="${2:?usage: $0 <source_dir> <backup_dir>}"
KEEP=5

[[ -d "$SRC" ]] || { echo "Source not found: $SRC" >&2; exit 1; }
mkdir -p "$DEST"

name="$(basename "$SRC")"
archive="$DEST/${name}-$(date +%Y%m%d-%H%M%S).tar.gz"
trap 'rm -f "${archive}.partial"' EXIT

tar -czf "${archive}.partial" -C "$(dirname "$SRC")" "$name"
mv "${archive}.partial" "$archive"
echo "Created $archive"

ls -1t "$DEST/${name}"-*.tar.gz | tail -n +"$((KEEP + 1))" | while read -r old; do
  echo "Removing $old"
  rm -f -- "$old"
done
```

**Key points:**
- Timestamped names; write then rename (atomic).
- Rotation with `ls -t | tail -n +6`.
- Strict mode and a cleanup trap.

**Follow-up:** Is a local backup enough? No. Copy it off the server (for example to S3 with versioning or another region) and test restores regularly; an untested backup is not a backup.

---

### Q45. A nightly cron job failed silently for a week. How would you design scripts so this does not happen again?

**Answer (say this):** I would fix it at three levels. First, the script itself: strict mode, an `ERR` trap, clear logs with timestamps, and a non-zero exit code on any failure. Second, output: redirect logs to a file or journald, ideally shipped to central logging, instead of losing them in cron mail. Third, and most important, monitoring that does not depend on the job reporting its own failure. I use a "dead man's switch": the job pings a heartbeat URL or pushes a metric, such as a last-success timestamp to Prometheus, only when it succeeds, and an alert fires if no success arrives within the expected window. That catches crashes, missing cron entries, and hung jobs.

**Key points:**
- Fail loudly: exit codes, `ERR` trap, logs.
- Alert on the absence of success, not only on errors.
- Consider systemd timers (`OnFailure=` hooks, journald logs) or a scheduler with built-in alerting.

**Follow-up:** How would you catch a job that hangs forever? Wrap it with `timeout`, use `flock` to avoid pile-ups, and alert when the last-success timestamp is too old.

---

### Q46. Your deployment script fails halfway. How do you make it safe to run again?

**Answer (say this):** I design every step to be idempotent, so rerunning the whole script is always safe: "create if missing", "update to the desired state", never blind appends or "create" calls that fail when the thing already exists. I build new releases in a separate place, such as a versioned directory or a new image tag, and switch traffic in one atomic step at the end, like `ln -sfn` for a symlink or a Kubernetes rollout. That way a failure before the switch leaves the old version running untouched. I use a lock so two runs cannot overlap, a health check after the switch, and automatic rollback if it fails. For long scripts, I may record completed steps in a state file so a rerun can skip them.

**Key points:**
- Idempotent steps, atomic switch at the end.
- Lock, health check, rollback.
- Prefer declarative tools (Terraform, Ansible, Kubernetes) for complex state.

**Follow-up:** Why is an atomic switch important? It means users see either the old version or the new one, never a half-updated mix of files.

---

### Q47. Your team has 50 scattered scripts. How would you organize them into something maintainable?

**Answer (say this):** I would put them in one Git repository with a clear structure: a `bin/` or package folder per area, a shared library for common functions like logging, retries, and argument checks, and a README per tool. For Python, I would make a proper package with `pyproject.toml`, pinned dependencies, and entry points, so tools install as real commands. I would standardize a template: strict mode, `--help`, `--dry-run`, logging, and exit codes. Then I would add CI that runs ShellCheck, `shfmt`, `ruff`, and `pytest` on every pull request, and require code review. Finally, I would remove duplicates and rewrite the most complex Bash scripts in Python.

**Key points:**
- Version control, shared library, common template.
- Linting and tests in CI; code review.
- Package and version the tools; document them.

**Follow-up:** How do you distribute the tools to servers or pipelines? Publish a container image or a versioned Python package to an internal registry, so everyone runs the same tested version.

---

### Q48. You need to health-check 5,000 endpoints every minute from Python. How do you make it fast?

**Answer (say this):** Checking endpoints is I/O-bound: most of the time is spent waiting for the network, not using the CPU. So the answer is concurrency, not more CPU. Python's Global Interpreter Lock (GIL) does not block I/O waits, so threads work well: a `ThreadPoolExecutor` with, for example, 100 workers and a session per thread is simple and effective. For thousands of endpoints, `asyncio` with an async HTTP client like `aiohttp` or `httpx` scales better, because one thread can handle thousands of open connections with a semaphore to limit concurrency. I would always set strict timeouts, so slow endpoints do not block the cycle. `multiprocessing` is for CPU-heavy work, so it is not the right tool here.

**Key points:**
- I/O-bound means threads or asyncio; CPU-bound means multiprocessing.
- Limit concurrency (pool size or semaphore) and set timeouts.
- Reuse connections; spread load over the minute if needed.

**Follow-up:** Would you build this yourself? For production, I would first consider existing tools such as the Prometheus Blackbox Exporter, which already do this with alerting and dashboards.

---

Back to the module index: [README.md](README.md)



