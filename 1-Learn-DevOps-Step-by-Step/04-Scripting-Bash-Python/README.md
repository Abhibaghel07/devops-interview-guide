# Scripting for DevOps: Bash and Python

Automation is the heart of DevOps. Almost every DevOps task (deploying, backing up, checking health, cleaning up cloud resources, parsing logs) starts as a small script. This module teaches you how to write safe, readable, and reliable scripts in **Bash** and **Python**, and how to explain them in an interview.

---

## What you will learn

**Bash**
- How a script runs: shebang, permissions, exit codes
- Variables, quoting, and arguments (`$1`, `$@`, `$#`)
- Conditionals, loops, functions, and arrays
- Safe scripting with `set -euo pipefail` and `trap`
- Here-docs, reading files line by line
- Using `grep`, `awk`, and `sed` inside scripts
- Logging, cron-friendly scripts, and idempotent scripts
- Common mistakes: unquoted variables and word splitting

**Python for DevOps**
- Why Python is used in DevOps, and how to set up `venv` and `pip`
- Data types, functions, and error handling (`try` / `except`)
- Working with files, JSON, and YAML
- Running commands with `subprocess`; paths with `os` and `pathlib`
- Calling REST APIs with `requests` (timeouts and retries)
- Building command-line tools with `argparse` and `logging`
- AWS automation basics with `boto3`
- Unit testing with `pytest`
- When to choose Bash and when to choose Python

---

## Prerequisites

- Basic Linux command line (see `../01-Linux/`)
- A Linux or macOS terminal, or WSL on Windows
- Bash 4 or newer (`bash --version`)
- Python 3.10 or newer (`python3 --version`)
- Optional: an AWS account (free tier) for the `boto3` lab

---

## Time estimate

| Path | Time |
|------|------|
| Beginner (full path) | 12 to 16 hours, spread over 1 to 2 weeks |
| Revision (interview prep) | 2 to 3 hours |

---

## How to use this module

### Beginner path
1. Read [01-Concepts.md](01-Concepts.md) slowly. Type every example yourself. Do not copy and paste.
2. Do every lab in [02-Labs-and-Practice.md](02-Labs-and-Practice.md). Then try the "Make it better" extensions.
3. Solve the practice tasks and coding challenges before you open the solutions.
4. Keep [03-Cheat-Sheet.md](03-Cheat-Sheet.md) open while you work.
5. Finish with [04-Interview-QA.md](04-Interview-QA.md). Say the answers out loud.

### Revision path
1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) end to end.
2. Practice [04-Interview-QA.md](04-Interview-QA.md). Cover the answer and try to answer first.
3. Write two or three of the "write a script that..." answers from memory.
4. Go back to [01-Concepts.md](01-Concepts.md) only for the topics where you were unsure.

---

## Files in this module

| File | What it contains |
|------|------------------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, with working examples |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs, practice tasks, and coding challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision sheet |
| [04-Interview-QA.md](04-Interview-QA.md) | Interview questions from easy to hard, with spoken answers |

---

## Navigation

- Previous: [../03-Git/](../03-Git/)
- Next topic: [../05-Docker/](../05-Docker/)
