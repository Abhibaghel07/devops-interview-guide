# 03 - Cheat Sheet: Terraform and Ansible

One-page revision. For explanations, see [01-Concepts.md](01-Concepts.md).

Back to [README.md](README.md)

---

## Terraform core commands

| Command | What it does |
|---------|--------------|
| `terraform init` | Download providers/modules, configure backend, create/read lock file |
| `terraform init -upgrade` | Upgrade providers within constraints, update lock file |
| `terraform init -migrate-state` | Copy state to a new backend |
| `terraform init -reconfigure` | Change backend settings without migrating |
| `terraform init -backend-config=prod.s3.tfbackend` | Partial backend configuration |
| `terraform fmt -recursive` / `fmt -check` | Format code / fail if not formatted (CI) |
| `terraform validate` | Check syntax and types (no real API calls) |
| `terraform plan` | Refresh + show changes (changes nothing) |
| `terraform plan -out=tfplan` | Save the plan for exact apply |
| `terraform plan -detailed-exitcode` | Exit 0 = no changes, 1 = error, 2 = changes (drift checks) |
| `terraform plan -refresh-only` | Show only changes made outside Terraform |
| `terraform plan -generate-config-out=gen.tf` | Write config for `import` blocks |
| `terraform apply` / `apply tfplan` | Apply with prompt / apply saved plan |
| `terraform apply -refresh-only` | Accept real values into state (no infra change) |
| `terraform apply -replace=ADDR` | Force re-create one resource (replaces `taint`) |
| `terraform apply -target=ADDR` | Apply only one resource (emergency only) |
| `terraform destroy` | Destroy everything in state (`apply -destroy`) |
| `terraform output [-json\|-raw NAME]` | Show outputs |
| `terraform console` | Try expressions and functions |
| `terraform graph` | Dependency graph (DOT format) |
| `terraform test` | Run `.tftest.hcl` tests |
| `terraform providers lock -platform=linux_amd64 ...` | Add checksums for more platforms |
| `terraform workspace list/new/select/delete` | CLI workspaces |
| `terraform force-unlock LOCK_ID` | Remove a stuck lock (only if nothing is running) |
| `terraform show [tfplan]` / `show -json tfplan` | Read state or plan (JSON for policy tools) |

Useful flags: `-input=false`, `-auto-approve`, `-var k=v`, `-var-file=f.tfvars`, `-lock-timeout=5m`, `-parallelism=N`, `-chdir=DIR`.

Useful env vars: `TF_VAR_name`, `TF_LOG=DEBUG`, `TF_LOG_PATH=tf.log`, `TF_IN_AUTOMATION=1`, `TF_CLI_ARGS_plan="-lock-timeout=5m"`, `TF_PLUGIN_CACHE_DIR`.

---

## Terraform state commands

| Command | Use | Modern alternative |
|---------|-----|--------------------|
| `terraform state list` | List addresses | - |
| `terraform state show ADDR` | Attributes of one resource | - |
| `terraform state pull > backup.tfstate` | Back up state | - |
| `terraform state push FILE` | Overwrite remote state (danger) | Restore a version in the bucket |
| `terraform state mv OLD NEW` | Rename/move address | `moved` block |
| `terraform state rm ADDR` | Forget without destroying | `removed` block, `destroy = false` |
| `terraform import ADDR ID` | Adopt existing resource | `import` block (1.5+) |
| `terraform state replace-provider OLD NEW` | Change provider source | - |
| `terraform taint ADDR` (deprecated) | Mark for replacement | `-replace=ADDR` |
| `terraform refresh` (deprecated) | Update state from reality | `apply -refresh-only` |

---

## Terraform blocks at a glance (summary, not runnable code)

```text
terraform { required_version, required_providers, backend, cloud }
provider "aws" { region = "eu-west-1"  alias = "us" }
resource "TYPE" "NAME" { ... }          # TYPE.NAME
data "TYPE" "NAME" { ... }              # data.TYPE.NAME
variable "x" { type, default, validation, sensitive, ephemeral, nullable }
locals { y = "..." }                    # local.y
output "z" { value, sensitive, description }
module "m" { source, version, ... }     # module.m.OUTPUT
import { to = ADDR  id = "real-id" }    # 1.5+ (for_each 1.7+)
moved { from = OLD  to = NEW }          # 1.1+
removed { from = ADDR  lifecycle { destroy = false } }  # 1.7+
check "name" { assert { ... } }         # 1.5+, warnings only
ephemeral "TYPE" "NAME" { ... }         # 1.10+, never stored in state
```

---

## Meta-arguments table

| Meta-argument | Works on | Purpose | Example |
|---------------|----------|---------|---------|
| `count` | resource, data, module | N copies, indexed `[0]` | `count = var.on ? 1 : 0` |
| `for_each` | resource, data, module | Copies keyed by name `["k"]` | `for_each = toset(var.names)` |
| `depends_on` | resource, data, module, output | Hidden dependency | `depends_on = [aws_iam_role_policy.x]` |
| `provider` | resource, data | Use aliased provider | `provider = aws.us` |
| `providers` | module | Pass providers to child | `providers = { aws = aws.us }` |
| `lifecycle.create_before_destroy` | resource | New one first, then delete old | less downtime |
| `lifecycle.prevent_destroy` | resource | Error if plan destroys it | databases, state bucket |
| `lifecycle.ignore_changes` | resource | Ignore outside changes | `ignore_changes = [tags]` |
| `lifecycle.replace_triggered_by` | resource | Replace when another thing changes | `[terraform_data.version]` |
| `lifecycle.precondition` / `postcondition` | resource, data, output | Custom checks with messages | `condition = ...` |

**count vs for_each:** use `count` for on/off or identical copies; use `for_each` for anything with an identity. Removing an item from a `count` list shifts indexes and causes replacements.

**Plan symbols:** `+` create, `-` destroy, `~` update in place, `-/+` replace (destroy then create), `+/-` replace (create before destroy), `<=` read data source.

---

## State and backend checklist

- Remote backend (S3, azurerm, gcs, HCP Terraform), never local for teams.
- S3: `encrypt = true`, `use_lockfile = true` (1.10+), bucket versioning, Block Public Access, KMS, tight IAM.
- DynamoDB locking (`dynamodb_table`) is deprecated for S3; migrate to `use_lockfile`.
- One state per environment and component (small blast radius).
- `sensitive = true` hides output only; the value is still in state.
- Commit `.terraform.lock.hcl`; never commit `*.tfstate`, `.terraform/`, secret `.tfvars`, plan files.

---

## Terraform CI/CD flow

```text
PR opened:  fmt -check -> init -> validate -> tflint -> checkov/trivy -> plan -out=tfplan -> comment plan
Merge:      approval (prod) -> init -> apply tfplan (saved plan) -> notify
Nightly:    plan -detailed-exitcode -> exit 2 = drift alert
Auth:       OIDC -> short-lived role (read-only for plan, write for apply)
Safety:     one concurrency group per state + state locking + -lock-timeout
```

---

## Ansible commands

| Command | What it does |
|---------|--------------|
| `ansible --version` | Version, config file in use, Python |
| `ansible-config dump --only-changed` | Show changed settings |
| `ansible-inventory -i INV --graph` / `--list` / `--host H` | Inspect inventory and vars |
| `ansible all -m ansible.builtin.ping` | Test connectivity + Python |
| `ansible web -a "uptime"` | Ad-hoc command (default `command` module) |
| `ansible web -b -m ansible.builtin.apt -a "name=nginx state=present"` | Ad-hoc with sudo |
| `ansible web -m ansible.builtin.setup -a "filter=ansible_os*"` | Show facts |
| `ansible-playbook site.yml` | Run playbook |
| `--syntax-check` / `--list-hosts` / `--list-tasks` / `--list-tags` | Check without running |
| `--check --diff` | Dry run with file diffs |
| `--limit web1` / `--tags config` / `--skip-tags slow` | Narrow hosts or tasks |
| `-e key=value` / `-e @vars.yml` | Extra vars (highest precedence) |
| `--start-at-task "NAME"` / `--step` | Resume / confirm each task |
| `-v` to `-vvvv` | More verbose output (`-vvvv` for SSH debug) |
| `--ask-vault-pass` / `--vault-password-file F` / `--vault-id prod@F` | Vault passwords |
| `ansible-vault create/edit/view/encrypt/decrypt/rekey FILE` | Manage encrypted files |
| `ansible-vault encrypt_string 'secret' --name var_name` | Encrypt one value |
| `ansible-galaxy role init roles/NAME` | New role skeleton |
| `ansible-galaxy install -r requirements.yml` | Install roles + collections |
| `ansible-galaxy collection install community.general` | Install a collection |
| `ansible-doc MODULE` / `ansible-doc -l` | Module docs |
| `ansible-lint` / `molecule test` | Lint / test roles |

---

## Key Ansible modules

| Job | Module (FQCN) |
|-----|---------------|
| Packages | `ansible.builtin.package`, `apt`, `dnf` |
| Services | `ansible.builtin.service`, `systemd_service` |
| Files | `ansible.builtin.copy`, `template`, `file`, `lineinfile`, `blockinfile`, `stat`, `fetch` |
| Downloads | `ansible.builtin.get_url`, `unarchive`, `git` |
| Users | `ansible.builtin.user`, `group`, `ansible.posix.authorized_key` |
| Commands | `ansible.builtin.command`, `shell`, `raw`, `script` |
| Checks | `ansible.builtin.uri`, `wait_for`, `assert`, `debug` |
| Flow | `include_tasks`, `import_tasks`, `include_role`, `import_role`, `set_fact`, `meta` |
| System | `ansible.builtin.reboot`, `cron`, `hostname`, `ansible.posix.sysctl`, `ansible.posix.firewalld`, `community.general.ufw` |
| Containers | `community.docker.docker_container`, `kubernetes.core.k8s` |

**Idempotency helpers for command/shell:** `creates:`, `removes:`, `changed_when:`, `failed_when:`.

---

## Ansible play keywords

```yaml
- name: Example play
  hosts: web               # pattern: web, web:&prod, web:!web3
  become: true             # sudo
  gather_facts: true
  serial: [1, "50%"]       # rolling batches
  max_fail_percentage: 0   # stop on any failure
  any_errors_fatal: false
  vars: {}
  vars_files: []
  pre_tasks: []            # handlers flushed after this section
  roles: []
  tasks: []
  post_tasks: []
  handlers: []             # run once at end of section, in definition order
```

Task keywords: `name`, `when`, `loop`, `register`, `notify`, `tags`, `become`, `delegate_to`, `run_once`, `throttle`, `no_log`, `ignore_errors`, `changed_when`, `failed_when`, `retries`/`delay`/`until`, `check_mode`, `diff`, `block`/`rescue`/`always`.

---

## Variable precedence (simplified, low to high)

```text
role defaults < inventory group_vars/all < group_vars/<group> < host_vars/<host>
< facts < play vars / vars_files < role vars < block vars < task vars
< include_vars < set_fact / register < role params < extra vars (-e)  [wins]
```

---

## Role structure

```text
roles/NAME/
  defaults/main.yml   # low-precedence defaults (override these)
  vars/main.yml       # high-precedence constants
  tasks/main.yml
  handlers/main.yml
  templates/*.j2
  files/
  meta/main.yml       # dependencies, galaxy info
```

---

## Terraform vs Ansible

| Topic | Terraform | Ansible |
|-------|-----------|---------|
| Main job | Provisioning (create infra) | Configuration management (inside servers) |
| Style | Declarative | Procedural playbooks, declarative modules |
| Language | HCL | YAML + Jinja2 |
| State | State file (required) | No state; checks live system each run |
| Agent | No agent (API calls) | No agent (SSH/WinRM) |
| Preview | `terraform plan` | `--check --diff` |
| Reuse | Modules (Registry) | Roles and collections (Galaxy) |
| Secrets | Secret managers, ephemeral values, protect state | Ansible Vault, lookups, `no_log` |
| Drift | `plan` / `-refresh-only` | Re-run playbook (it enforces state) |
| Deletion | Remove from code -> destroyed | Must write `state: absent` explicitly |
| Ordering | Dependency graph (parallel) | Top to bottom, task by task |
| Best for | Cloud, network, DNS, K8s objects, on-prem VMs | OS packages, files, services, app deploys, patching |

---

## Quick comparisons

| Tool | One-line summary |
|------|------------------|
| Terraform | HCL, multi-provider, you manage state, BSL license |
| OpenTofu | Open-source (MPL) fork of Terraform, compatible, state encryption |
| CloudFormation | AWS-only, AWS manages state, automatic rollback |
| Pulumi | Real programming languages, multi-cloud, state in Pulumi Cloud or self-managed |
| Ansible | Agentless push config management over SSH |
| Chef / Puppet | Agent-based pull config management (Ruby DSL / Puppet DSL) |
| Packer | Builds machine images (often with Ansible inside) |

---

## 10 things to remember before an interview

1. **Plan, review, apply the saved plan.** In CI: fmt, validate, tflint, checkov, `plan -out`, approval, `apply tfplan`. Authenticate with OIDC, not static keys.
2. **State is Terraform's memory.** Remote backend, locking, encryption, versioning, least-privilege access. Secrets in state are plain text; `sensitive` only hides output.
3. **S3 locking in 1.10+ is `use_lockfile = true`.** DynamoDB locking is deprecated.
4. **Prefer config-driven state changes:** `import`, `moved`, `removed` blocks are reviewed in plans; CLI `state mv/rm` and `import` are not.
5. **`for_each` over `count`** for things with identity. Use `moved` blocks to switch without destroying.
6. **Protect critical resources** with `prevent_destroy`, read every `-/+` in a plan, and look for `# forces replacement`.
7. **Drift:** `plan -refresh-only`, `-detailed-exitcode` exit 2 in a nightly job; decide whether code or reality wins; use `ignore_changes` if another system owns a field.
8. **Ansible is agentless and idempotent.** Use real modules, not shell; second run must show `changed=0`; handlers for restarts.
9. **Know variable precedence:** role defaults lowest, extra vars highest; put overridable values in `defaults/`. Secrets in Ansible Vault with `no_log`.
10. **Terraform + Ansible together:** Terraform provisions and tags; Ansible configures through dynamic inventory or generated inventory; separate pipeline stages; avoid provisioners. Rolling updates with `serial` and `max_fail_percentage`.

Back to [README.md](README.md)
