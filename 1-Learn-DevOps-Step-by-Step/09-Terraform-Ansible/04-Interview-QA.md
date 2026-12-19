# 04 - Interview Questions and Answers: Terraform and Ansible

50 questions, ordered from easy to hard. Questions 43-50 are real-world scenarios.

**How to use this file:** read the question, cover the answer, and say your own answer out loud. Then compare with "Answer (say this)". The answers are written in a spoken, first-person style so you can practise saying them.

Back to [README.md](README.md)

---

### Q1. What is Infrastructure as Code, and why do teams use it?

**Answer (say this):** Infrastructure as Code means I describe servers, networks, databases, and their settings in text files, and a tool creates and updates them for me. I keep those files in Git, so every change has history, a reviewer, and an author. The main benefits are repeatability, because I can build dev, test, and prod the same way; speed, because I do not click through a console; safety, because changes go through pull requests and a plan; and recovery, because if an environment is lost I can rebuild it from code. It also reduces configuration drift, since the code is the single source of truth. In my work I use Terraform for provisioning and Ansible for configuration.

**Key points:**
- Infrastructure described in version-controlled files
- Repeatable, reviewable, auditable, fast
- Supports disaster recovery and consistent environments

**Follow-up:** What are the risks of IaC? A mistake in code can be applied to many resources at once, so you need plan reviews, small state files, and protection like `prevent_destroy`.

---

### Q2. What is the difference between declarative and imperative tools?

**Answer (say this):** With a declarative tool, I describe the end result, for example "I want three servers", and the tool works out the steps by comparing the desired state with the current state. With an imperative tool, I write the exact steps in order, like a shell script that creates a server three times. The big advantage of declarative tools is that I can run them again safely: if three servers already exist, nothing happens. Terraform is declarative. Ansible is a mix: a playbook runs tasks in order, which is procedural, but each module is declarative, because I say `state: present` and the module decides if it needs to act.

**Key points:**
- Declarative = what; imperative = how
- Declarative tools compare desired vs actual state
- Terraform is declarative; Ansible is procedural with declarative modules

**Follow-up:** Is a declarative tool always idempotent? Mostly yes by design, but provisioners, scripts, or badly written providers can break that.

---

### Q3. What is the difference between provisioning and configuration management? When do you use Terraform and when Ansible?

**Answer (say this):** Provisioning means creating the infrastructure itself: VMs, networks, load balancers, DNS records, managed databases. Configuration management means setting up what is inside a server: packages, config files, users, and services. Terraform is best for provisioning because it talks to APIs, builds a dependency graph, and tracks everything in state, so it can also delete what I remove from code. Ansible is best for configuration because it connects over SSH and runs idempotent modules on the operating system. So I usually use both: Terraform creates and tags the servers, and Ansible configures them in a separate pipeline stage. They overlap a little, but I keep clear ownership so they do not fight.

**Key points:**
- Provisioning = create infrastructure; configuration = inside the server
- Terraform: API-driven, stateful, handles deletes
- Ansible: SSH-driven, stateless, great for OS and app setup

**Follow-up:** Can Ansible provision cloud resources? Yes, with cloud collections, but it has no state, so removing a resource from code does not delete it; you must write `state: absent`.

---

### Q4. What is a Terraform provider?

**Answer (say this):** A provider is a plugin that lets Terraform talk to one API, for example AWS, Azure, Kubernetes, vSphere, or a DNS server. Terraform Core does not know anything about specific platforms; it builds the graph and the plan, and the provider does the real create, read, update, and delete calls. I declare providers in the `required_providers` block with a source like `hashicorp/aws` and a version constraint, and `terraform init` downloads them. I configure them in a `provider` block, for example the region, and I can use aliases when I need two regions or two accounts. Credentials should come from the environment, like OIDC or an instance role, never hard-coded.

**Key points:**
- Plugin between Terraform Core and an API
- Declared in `required_providers`, downloaded by `init`
- `alias` for multiple configurations

**Follow-up:** How do you deploy to two AWS regions in one config? Create a second `provider "aws"` with `alias = "us"` and set `provider = aws.us` on those resources (or pass it to a module with `providers`).

---

### Q5. What is the difference between a resource and a data source?

**Answer (say this):** A resource is something Terraform creates and manages for its whole life: it creates it, updates it, and destroys it. A data source only reads information about something that already exists, and Terraform never changes or deletes it. For example, I use a data source to find the latest approved AMI, an existing VPC created by the network team, or the current account ID. Then I use those values in my resources. Data sources help me avoid hard-coded IDs and connect my code to things owned by other teams. One thing I watch out for is a data source like "most recent AMI", because a new image can cause unexpected replacements.

**Key points:**
- `resource` = create and manage; `data` = read only
- Data sources avoid hard-coded IDs
- Dynamic lookups can cause unexpected changes

**Follow-up:** How do you read outputs from another Terraform state? With the `terraform_remote_state` data source, or better, with a normal data source or a parameter store so states are less tightly coupled.

---

### Q6. What is the difference between variables, locals, and outputs?

**Answer (say this):** I think of a Terraform module like a function. Input variables are the parameters: values that come from outside, through tfvars files, environment variables, or the module block. Locals are internal computed values, like a naming prefix or a map of common tags, and they cannot be set from outside. Outputs are the return values: they print after apply and they let a parent module or another configuration read results, like an IP address or an ARN. I add types, descriptions, and validation rules to variables so bad input fails early. I mark secret variables and outputs as sensitive, but I remember that this only hides them in the output, not in state.

**Key points:**
- Variables = inputs; locals = internal values; outputs = return values
- Use `validation` blocks on variables
- `sensitive` hides output only

**Follow-up:** What is the variable precedence order? Defaults, then `TF_VAR_` env vars, then `terraform.tfvars`, then `*.auto.tfvars`, then `-var` and `-var-file` on the command line, where the last one wins.

---

### Q7. What does `terraform init` do?

**Answer (say this):** `terraform init` prepares a working directory. It configures the backend, so Terraform knows where the state is and can migrate it if the backend changed. It downloads the providers that match my version constraints and records the exact versions and checksums in `.terraform.lock.hcl`, or it uses the versions already in that lock file. It also downloads any modules from the registry or Git. Everything goes into the hidden `.terraform` folder. It is safe to run many times. I run it again whenever I add a provider, add or change a module source, or change backend settings. With `-upgrade` it picks newer provider versions within my constraints.

**Key points:**
- Backend setup, provider download, module download
- Creates/uses the dependency lock file
- Safe to re-run; `-upgrade`, `-reconfigure`, `-migrate-state`

**Follow-up:** Should you commit `.terraform.lock.hcl`? Yes, so everyone and every pipeline uses the same provider versions; do not commit the `.terraform` folder.

---

### Q8. What is the difference between `plan` and `apply`, and why do you save the plan?

**Answer (say this):** `terraform plan` refreshes the state from real infrastructure, compares it with my code, and shows what would change, without changing anything. `terraform apply` makes the changes. If I run `apply` without a plan file, it creates a new plan and asks me to confirm. In a pipeline I run `plan -out=tfplan` on the pull request, people review that plan, and after approval I run `apply tfplan`. This guarantees that what is applied is exactly what was reviewed. If the state changed in the meantime, Terraform rejects the stale plan, which is a good safety check. I also treat the plan file as sensitive because it can contain secret values.

**Key points:**
- Plan = preview, apply = execute
- Saved plan = apply exactly what was reviewed
- Stale plans are rejected; plan files can hold secrets

**Follow-up:** How do you read a plan in a script? Use `terraform show -json tfplan` and parse it, for example with OPA/Conftest policies.

---

### Q9. What is Ansible, and what does "agentless" mean?

**Answer (say this):** Ansible is a configuration management and automation tool. I write playbooks in YAML, and Ansible connects to my servers and makes them match the described state. Agentless means I do not install any Ansible software or daemon on the managed nodes. Ansible connects over SSH, or WinRM for Windows, copies a small Python module to the node, runs it, collects the JSON result, and removes the module. The nodes only need SSH and Python. This is simpler to roll out and more secure than running agents, because there is nothing extra to patch and it uses existing SSH keys. The trade-off is that it is a push model and can be slower at very large scale.

**Key points:**
- Control node pushes over SSH/WinRM
- Nodes need SSH + Python, no agent
- Modules copied, executed, removed

**Follow-up:** How do you make Ansible faster? Increase `forks`, enable SSH pipelining and ControlPersist, turn off or cache facts, and use the `free` strategy where order does not matter.

---

### Q10. What is an inventory? What is the difference between static and dynamic inventory?

**Answer (say this):** The inventory is the list of hosts Ansible manages, organised into groups such as web, db, or prod, plus connection settings like `ansible_host` and `ansible_user`. A static inventory is a file I write by hand in INI or YAML format. It is fine for small or stable on-prem environments. A dynamic inventory asks a source of truth every time Ansible runs, for example the AWS API, VMware, or NetBox, using an inventory plugin like `amazon.aws.aws_ec2`. It can create groups from tags, so a server tagged `Role=web` lands in the web group automatically. In the cloud, where IPs change and autoscaling adds hosts, dynamic inventory is the better choice.

**Key points:**
- Hosts + groups + connection variables
- Static = file; dynamic = plugin querying an API
- `keyed_groups` turn tags into groups

**Follow-up:** Where do you put group variables? In `group_vars/<group>.yml` and `host_vars/<host>.yml` next to the inventory or playbook, not inside the inventory file.

---

### Q11. What is the difference between an ad-hoc command and a playbook?

**Answer (say this):** An ad-hoc command runs a single module against a group of hosts from the command line, for example `ansible web -m ansible.builtin.ping` or restarting a service on all web servers. It is great for quick checks, troubleshooting, and one-off actions. A playbook is a YAML file with one or more plays and many ordered tasks, with variables, handlers, conditions, and roles. Playbooks are stored in Git, reviewed, and can be run again and again. My rule is simple: if I will do it more than once, or if it changes production in a meaningful way, I write a playbook. I use ad-hoc commands mainly to test connectivity and inventory.

**Key points:**
- Ad-hoc = one module, one-off, CLI
- Playbook = ordered tasks, reusable, versioned
- Anything repeated belongs in a playbook

**Follow-up:** Which ad-hoc module works without Python on the target? The `raw` module, which is often used to bootstrap Python on new hosts.

---

### Q12. What is idempotency, and why is it important in Ansible?

**Answer (say this):** Idempotency means that running the same automation many times gives the same result as running it once. The first run makes changes, and later runs report "ok" and change nothing if the system is already correct. It is important because I want to run playbooks again safely, for example to fix drift or to add a new server, without breaking existing ones. Most Ansible modules are idempotent because they check the current state first. The `command` and `shell` modules are not, so I avoid them or make them safe with `creates`, `removes`, or `changed_when`. My test is simple: run the playbook twice, and the second run must show `changed=0`.

**Key points:**
- Same result no matter how many runs
- Modules check state before acting
- Test: second run shows `changed=0`

**Follow-up:** How do you test idempotency automatically? Molecule has an idempotence step that runs the role twice and fails if the second run reports changes.

---

### Q13. What are handlers in Ansible?

**Answer (say this):** Handlers are special tasks that run only when another task notifies them, and only if that task actually reported a change. The classic example is restarting or reloading nginx only when its configuration file changed. Handlers run once at the end of the play section, even if several tasks notified them, and they run in the order they are defined, not the order they were notified. If I need the restart to happen earlier, for example before a health check, I use `meta: flush_handlers`. If the play fails after a notification, handlers do not run by default, so I can use `--force-handlers` when needed. I prefer reload over restart when the service supports it.

**Key points:**
- Run only on change, triggered by `notify`
- Run once, at end of section, in definition order
- `flush_handlers`, `force_handlers`

**Follow-up:** Two tasks notify the same handler. How many times does it run? Once.

---

### Q14. What is an Ansible role, and what is its structure?

**Answer (say this):** A role is a standard way to package automation for one job, like installing nginx or hardening SSH, so it can be reused across playbooks and teams. It is similar to a Terraform module. I create one with `ansible-galaxy role init`. The main folders are `tasks` for the main steps, `handlers`, `templates` for Jinja2 files, `files` for static files, `defaults` for low-precedence variables that users can override, `vars` for high-precedence internal constants, and `meta` for dependencies. Each folder has a `main.yml` entry point. I keep roles small and focused, document the variables in a README, pin versions when I share them, and test them with Molecule.

**Key points:**
- Reusable unit: tasks, handlers, templates, files, defaults, vars, meta
- `defaults` = overridable; `vars` = hard to override
- Test with Molecule, share through Galaxy or Git

**Follow-up:** What is the difference between `import_role` and `include_role`? `import_role` is static and processed at parse time; `include_role` is dynamic and evaluated at run time, so it works with loops and runtime conditions.

---

### Q15. What is Terraform state, and why does Terraform need it?

**Answer (say this):** The state file is Terraform's memory. It maps each resource address in my code, like `aws_instance.web`, to the real object ID in the cloud, and it stores the attributes Terraform knows about. Terraform needs it for three reasons. First, to know which real objects it owns, so it can update or delete them. Second, to remember dependencies, so it can destroy things in the right order even after I delete the code. Third, for performance, so it does not have to scan the whole account. On every plan, Terraform refreshes the state from reality and compares it to my code. Because state can contain secrets, I always store it remotely, encrypted, and with restricted access.

**Key points:**
- Maps addresses to real IDs and attributes
- Needed for updates, deletes, ordering, performance
- Can contain secrets; never edit by hand

**Follow-up:** Can Terraform work without state? No. Even CloudFormation and Pulumi keep state; CloudFormation just manages it for you inside the stack.

---

### Q16. How do you set up a remote backend with locking on AWS?

**Answer (say this):** I use the S3 backend. I create a dedicated bucket, usually in a separate bootstrap configuration, with versioning, KMS encryption, Block Public Access, and a bucket policy that only allows the CI roles and a few admins. In the backend block I set the bucket, a key per environment and component, the region, `encrypt = true`, and since Terraform 1.10 `use_lockfile = true`. That gives native S3 locking: Terraform writes a `.tflock` object with a conditional write, so no DynamoDB table is needed. The older DynamoDB locking is deprecated, so when I migrate I enable both for a short time and then remove the DynamoDB setting. I pass environment-specific values through partial configuration with `-backend-config`.

**Key points:**
- S3 bucket: versioning, encryption, no public access, tight IAM
- `use_lockfile = true` (1.10+), DynamoDB deprecated
- Partial configuration with `.tfbackend` files

**Follow-up:** Why can't you use variables in the backend block? The backend is configured before variables are evaluated, so you use `-backend-config` files or wrappers like Terragrunt instead (OpenTofu allows some early evaluation).

---

### Q17. How do you secure Terraform state?

**Answer (say this):** I treat state like a password vault, because it can contain database passwords, private keys, and tokens in plain text. Marking a value as sensitive only hides it in the CLI. So first I store state in a remote backend with encryption at rest using KMS and TLS in transit. Second, I limit access with IAM: only the pipeline role for that environment and a small break-glass group can read it, and I log access with CloudTrail. Third, I enable versioning so I can recover. Fourth, I split state by environment and component to limit the blast radius. And fifth, I try to keep secrets out of state entirely, using managed secrets, ephemeral values, and write-only arguments.

**Key points:**
- Encrypt, restrict, audit, version
- Split state per environment/component
- Reduce secrets in state (managed passwords, ephemeral, write-only)

**Follow-up:** Does OpenTofu do anything different here? Yes, OpenTofu supports client-side state and plan encryption built into the tool.

---

### Q18. What are Terraform modules, and how do you version and share them?

**Answer (say this):** A module is a folder of Terraform files that I can call with a `module` block and different inputs, like a function. Every configuration is a root module, and it can call child modules. I use modules to standardise patterns, for example an S3 bucket that is always encrypted and tagged. I keep modules small, with typed and validated variables, useful outputs, and no provider configuration inside, so the caller passes providers. For sharing, I put them in Git repositories or a private registry and tag releases with semantic versions. Callers pin a version, like `?ref=v1.4.0` for Git or `version = "~> 1.4"` for a registry. I test modules with `terraform test` and lint them in CI.

**Key points:**
- Reusable, input/output contract
- No provider blocks inside shared modules
- Pin versions; semantic versioning; tests

**Follow-up:** How do you upgrade a module used by many teams? Release a new version with a changelog, keep `moved` blocks for refactors, and let teams upgrade through pull requests where they review the plan.

---

### Q19. What is the difference between `count` and `for_each`?

**Answer (say this):** Both create multiple instances of a resource or module. `count` takes a number and creates instances addressed by index, like `[0]`, `[1]`, `[2]`. `for_each` takes a map or a set of strings and creates instances addressed by key, like `["blue"]`. The problem with `count` over a list is that if I remove an item in the middle, every item after it shifts index, so Terraform wants to change or replace resources that I did not touch. With `for_each`, each instance has a stable key, so removing one only destroys that one. I use `count` for on/off switches, like `count = var.enabled ? 1 : 0`, and `for_each` for anything with an identity.

**Key points:**
- `count` = index; `for_each` = key
- Removing list items with `count` shifts indexes
- `for_each` keys must be known at plan time

**Follow-up:** How do you migrate from `count` to `for_each` without downtime? Add `moved` blocks from each `[index]` to the matching `["key"]`, and the plan shows only moves.

---

### Q20. Explain the `lifecycle` meta-arguments.

**Answer (say this):** The lifecycle block changes how Terraform handles a resource. `create_before_destroy` creates the replacement first and then deletes the old one, which reduces downtime, but names must be unique, so I use name prefixes. `prevent_destroy` makes any plan that would destroy the resource fail, which I use on databases and state buckets. `ignore_changes` tells Terraform to ignore changes to certain attributes, for example tags added by another tool or a desired count managed by autoscaling. `replace_triggered_by` forces replacement when another resource or value changes. And `precondition` and `postcondition` let me add custom checks with clear error messages. These give me safety and control without hacks.

**Key points:**
- `create_before_destroy`, `prevent_destroy`, `ignore_changes`
- `replace_triggered_by`, pre/postconditions
- `prevent_destroy` does not help if the block is deleted from code

**Follow-up:** What is a weakness of `prevent_destroy`? If someone removes the whole resource block, the protection is gone too, so also use cloud-side deletion protection and backups.

---

### Q21. When do you need `depends_on`?

**Answer (say this):** Most of the time I do not need it, because Terraform finds dependencies automatically when one resource references an attribute of another. I use `depends_on` only for hidden dependencies that Terraform cannot see from references. A typical example is an EC2 instance whose application reads from S3 at boot: the instance does not reference the IAM policy, but the policy must exist first, otherwise the app fails. I am careful with `depends_on` on modules and data sources, because it makes Terraform defer reading values until apply, so plans show more "known after apply" and can even cause unnecessary changes. If I see many `depends_on`, I take it as a sign that the references should be improved.

**Key points:**
- Implicit dependencies through references are preferred
- `depends_on` for hidden dependencies only
- On modules/data sources it can make plans less precise

**Follow-up:** How do you see the dependency graph? `terraform graph` outputs DOT format you can render with Graphviz.

---

### Q22. Terraform workspaces or separate directories for environments?

**Answer (say this):** CLI workspaces keep one configuration with several state files, and the code reads `terraform.workspace` to change behaviour. They are quick, but all workspaces share the same backend, the same credentials, and the same code, so it is easy to apply to prod while you think you are in dev, and differences between environments are hidden in conditionals. For long-lived environments I prefer separate directories, like `envs/dev` and `envs/prod`, that call the same versioned modules with their own tfvars, backend key, and pipeline credentials. That gives isolation, clear differences, and separate permissions. I use CLI workspaces for short-lived identical copies, like a test environment per feature branch.

**Key points:**
- Workspaces = same code, many states
- Separate dirs = isolation, separate credentials and backends
- HCP Terraform workspaces are a different, richer concept

**Follow-up:** How do you avoid duplication with separate directories? Keep logic in shared modules and keep environment folders thin, or use a tool like Terragrunt or Terramate.

---

### Q23. How do you manage provider versions? What is the lock file?

**Answer (say this):** I set version constraints in `required_providers`, usually with the pessimistic operator, for example `~> 6.0`, which allows minor and patch updates but not the next major version. I also set `required_version` for the Terraform CLI. When I run `terraform init`, Terraform writes the exact chosen versions and their checksums to `.terraform.lock.hcl`. I commit that file, so every developer and pipeline uses exactly the same provider builds. To upgrade, I run `terraform init -upgrade` in a pull request, read the changelog, and review the plan. If people use different operating systems, I run `terraform providers lock` with several platforms so the checksums match everywhere.

**Key points:**
- Constraints in code, exact versions in lock file
- Commit the lock file
- Upgrade deliberately with `init -upgrade`

**Follow-up:** Does the lock file pin module versions? No, only providers; pin modules with `version` or a Git `ref`.

---

### Q24. How do you bring existing infrastructure under Terraform management?

**Answer (say this):** I use import. Since Terraform 1.5 I prefer the `import` block, with `to` set to the resource address and `id` set to the real resource ID. I can run `terraform plan -generate-config-out=generated.tf` to let Terraform write a first version of the configuration, and then I clean it up, remove defaults, and use variables. The plan shows "to import", and the goal is zero other changes. If the plan wants to change something, I either update my code to match reality or confirm the change is intended. Because it is code, the import goes through a normal pull request and review. Since 1.7, I can also use `for_each` in import blocks to import many resources at once.

**Key points:**
- `import` block (1.5+), `for_each` (1.7+)
- `-generate-config-out` for a starting point
- Goal: plan shows only imports, no changes

**Follow-up:** What is the difference from `terraform import` on the CLI? The CLI writes state immediately without a plan or review; the block is planned, reviewed, and repeatable.

---

### Q25. How do you rename or move a resource without destroying it? How do you stop managing one?

**Answer (say this):** To rename a resource, move it into a module, or switch from `count` to `for_each`, I add a `moved` block with `from` and `to` addresses. Then the plan shows "has moved to" instead of destroy and create, so the real object is untouched. To stop managing a resource without deleting it, for example when another team takes it over, I delete the resource block and add a `removed` block with `lifecycle { destroy = false }`. That replaces the old `terraform state rm`. I prefer these blocks to CLI state commands because they appear in the plan, they are reviewed in a pull request, and in shared modules every caller gets the change automatically.

**Key points:**
- `moved` for renames and refactors (1.1+)
- `removed` with `destroy = false` to forget (1.7+)
- Reviewed in plans, unlike `state mv` / `state rm`

**Follow-up:** When can you delete a `moved` block? After every state that uses the code has applied it; in public modules, keep them for a long time.

---

### Q26. What is drift, and how do you detect and handle it?

**Answer (say this):** Drift is when real infrastructure no longer matches the code and state, usually because someone changed something in the console or another tool modified it. Every `terraform plan` refreshes, so drift shows up as unexpected changes. To see only drift, I run `terraform plan -refresh-only`. I schedule a nightly pipeline that runs `plan -detailed-exitcode`; exit code 2 means changes, so it alerts the team. Then I decide: if the code is right, I apply and revert the manual change; if the manual change was right, I update the code. If another system legitimately owns an attribute, I use `ignore_changes`. To prevent drift, I limit console write access in production.

**Key points:**
- `plan -refresh-only`, `-detailed-exitcode`
- Decide: code wins or reality wins
- Prevent with least privilege and "all changes through the pipeline"

**Follow-up:** What does `terraform apply -refresh-only` do? It updates the state to match reality without changing any infrastructure; it replaces the deprecated `terraform refresh`.

---

### Q27. How do you force Terraform to recreate a single resource?

**Answer (say this):** I use the `-replace` option, for example `terraform apply -replace='aws_instance.app["blue"]'`. Terraform plans a destroy and create for just that resource, I review it, and then it applies. This is useful when a VM is broken, or when I want user data to run again on a fresh instance. It replaced the old `terraform taint` command, which marked the resource in state immediately, without showing a plan first. If I want replacement to happen automatically whenever something else changes, like an application version, I use `replace_triggered_by` in the lifecycle block. `-replace` still respects `create_before_destroy` and `prevent_destroy`.

**Key points:**
- `plan/apply -replace=ADDRESS`
- Replaces deprecated `taint`
- `replace_triggered_by` for automatic replacement

**Follow-up:** When would you use `-target`? Only in emergencies or to break a dependency deadlock; it can leave the state inconsistent with the full config, so follow it with a full plan.

---

### Q28. What are dynamic blocks, and when should you avoid them?

**Answer (say this):** A dynamic block generates repeated nested blocks inside a resource from a list or map. A common example is security group ingress rules: instead of writing five `ingress` blocks, I write one `dynamic "ingress"` with `for_each` over a variable, and inside `content` I use `ingress.value.port`. It is very useful inside modules where the caller decides how many nested blocks they need. But I avoid overusing it, because dynamic blocks make code harder to read and harder to review in a plan. If the number of blocks is fixed and small, I just write them out. For security groups specifically, I often prefer separate rule resources with `for_each`, which also gives each rule its own address.

**Key points:**
- Generates nested blocks with `for_each` + `content`
- Good in modules with flexible input
- Do not overuse; readability matters

**Follow-up:** Which functions do you use most? `merge`, `lookup`, `try`, `coalesce`, `cidrsubnet`, `templatefile`, `jsonencode`, `toset`, and `for` expressions.

---

### Q29. Explain Ansible variable precedence.

**Answer (say this):** Ansible can read the same variable from many places, so it has a fixed precedence order with about twenty-two levels. The short version: role defaults are the lowest, then inventory group vars, with `all` lower than specific groups, then host vars, then facts, then play vars and vars files, then role vars, then block and task vars, then `include_vars`, `set_fact` and registered variables, then role parameters, and extra vars on the command line with `-e` always win. In practice, I put overridable defaults in a role's `defaults` folder, environment differences in `group_vars`, single-host exceptions in `host_vars`, and I use `-e` only for one-off overrides. A common bug is putting values in role `vars`, which then cannot be overridden by `group_vars`.

**Key points:**
- Role defaults lowest, extra vars highest
- `group_vars/all` < `group_vars/<group>` < `host_vars`
- Role `vars` beat inventory variables

**Follow-up:** How do you debug which value wins? Use `ansible-inventory --host NAME` for inventory variables and a `debug` task with `var: name` during the play.

---

### Q30. What are Ansible facts, and what are custom facts?

**Answer (say this):** Facts are information Ansible collects about each host at the start of a play using the `setup` module, like the OS family, distribution version, IP addresses, memory, and CPU count. I access them as `ansible_facts['os_family']`. I use them in conditions, for example to use the right package manager, and in templates, for example to set worker processes to the CPU count. Fact gathering takes time, so for large runs I disable it when not needed, use `gather_subset`, or enable fact caching. Custom facts are files I put in `/etc/ansible/facts.d` on the host, in INI or JSON format or as executables that return JSON, and they appear under `ansible_local`.

**Key points:**
- Collected by `setup`, accessed via `ansible_facts`
- `gather_facts: false`, `gather_subset`, fact caching
- Custom facts in `/etc/ansible/facts.d` -> `ansible_local`

**Follow-up:** How do you get a fact from another host? Through `hostvars['db1']['ansible_facts'][...]`, which requires facts for that host to be gathered or cached.

---

### Q31. How do Jinja2 templates work in Ansible?

**Answer (say this):** The `template` module takes a Jinja2 file, usually ending in `.j2`, renders it on the control node with the host's variables and facts, and copies the result to the target. Inside the template I use double curly braces to print values, `{% if %}` and `{% for %}` for logic, and filters like `default`, `join`, `to_nice_yaml`, or `regex_replace`. I put `{{ ansible_managed }}` at the top so people know the file is generated. I combine templates with handlers, so a service reloads only when the rendered file changes, and I use the `validate` option, like `nginx -t -c %s`, so a broken file never replaces a working one. Templates keep one config file correct across many servers and environments.

**Key points:**
- Rendered on control node, then copied
- `{{ }}`, `{% %}`, filters, `ansible_managed`
- Pair with handlers and `validate`

**Follow-up:** What happens if a variable in a template is undefined? The task fails, unless you use the `default` filter or the variable is defined somewhere, which is good because it catches mistakes early.

---

### Q32. How do you manage secrets in Ansible?

**Answer (say this):** The built-in option is Ansible Vault. It encrypts whole files or single values with AES-256, so I can commit them to Git safely. I keep a readable `vars.yml` and an encrypted `vault.yml` in `group_vars`, and I prefix secret names with `vault_`, then map them, like `db_password: "{{ vault_db_password }}"`, so names stay searchable. I use vault IDs to have different passwords for dev and prod, and in CI the password comes from the secret store through a password file or script. I add `no_log: true` to tasks that handle secrets. For larger setups I prefer lookups from a central secret manager like HashiCorp Vault or AWS Secrets Manager, so secrets are rotated in one place.

**Key points:**
- Ansible Vault (files or `encrypt_string`), vault IDs
- `vault_` prefix pattern, `no_log: true`
- External secret managers via lookups

**Follow-up:** How do you rotate the Vault password? Use `ansible-vault rekey` on all encrypted files and update the password in your CI secret store.

---

### Q33. What do `--check` and `--diff` do in Ansible, and what are their limits?

**Answer (say this):** `--check` runs the playbook in dry-run mode: modules that support check mode report what they would change, but nothing is changed. `--diff` shows the exact before-and-after lines for files and templates. Together they are like a Terraform plan for configuration, and I run them in pull request pipelines or before touching production. The limits are important: `command` and `shell` tasks are skipped in check mode, and tasks that depend on earlier changes can fail, for example starting a service whose package was only "installed" in simulation. I handle that with `when: not ansible_check_mode`, or `check_mode: false` for safe read-only commands. I use `diff: false` for tasks with secrets.

**Key points:**
- `--check` = dry run; `--diff` = show file changes
- Commands are skipped; dependent tasks may fail
- `check_mode: false`, `ansible_check_mode`, `diff: false`

**Follow-up:** How do you run check mode on just one server? Add `--limit web1`, which is a good habit before a fleet-wide change.

---

### Q34. How do you do a rolling update with Ansible?

**Answer (say this):** I use the `serial` keyword at the play level so Ansible updates hosts in batches instead of all at once. For example `serial: [1, "25%"]` gives me a canary of one host and then batches of a quarter of the fleet. Each batch runs the full play, including handlers, before the next batch starts. In `pre_tasks` I drain the host from the load balancer with `delegate_to`, in the main tasks I deploy and flush handlers, and in `post_tasks` I run a health check with the `uri` module using retries, and then put the host back. I set `max_fail_percentage: 0` so the rollout stops if any host fails, which protects the rest of the fleet.

**Key points:**
- `serial` for batch size, canary with a list
- Drain, deploy, health check, re-enable
- `max_fail_percentage`, `any_errors_fatal`

**Follow-up:** What is the difference between `serial` and `forks`? `forks` is how many hosts Ansible works on in parallel; `serial` is the batch size of the play, so it controls rollout safety.

---

### Q35. How do you use Terraform and Ansible together?

**Answer (say this):** I give each tool a clear job. Terraform provisions the infrastructure, such as networks, security groups, VMs, load balancers, and DNS, and it tags every VM with its role and environment. Ansible then configures the operating system and the application. To connect them, in the cloud I use Ansible dynamic inventory that groups hosts by those tags, so no files are passed around. On-prem or in small setups, Terraform can render an inventory file with `templatefile`, or the pipeline reads `terraform output -json`. They run as separate pipeline stages. I avoid calling Ansible from a Terraform provisioner because provisioners are not part of the plan and failures leave resources tainted. For immutable setups, Ansible runs inside Packer to bake images.

**Key points:**
- Terraform provisions + tags; Ansible configures
- Connect via dynamic inventory or generated inventory/outputs
- Separate stages; avoid provisioners; Packer for images

**Follow-up:** What if both tools manage the same thing? They will fight and cause drift each run, so define ownership: one resource, one tool.

---

### Q36. Describe a good CI/CD pipeline for Terraform.

**Answer (say this):** On every pull request the pipeline runs `terraform fmt -check`, `init`, and `validate`, then `tflint` for provider-specific mistakes and a security scanner like Checkov or Trivy. Then it runs `plan -out=tfplan`, posts a summary of the plan as a comment, and optionally checks the JSON plan against OPA policies. After review and merge, the apply job downloads that same plan artifact and runs `terraform apply tfplan`, with a manual approval gate for production. Credentials come from OIDC, with a read-only role for plans and a separate write role for applies. I use one concurrency group per state, plus state locking and a lock timeout, and a nightly drift check with `-detailed-exitcode`.

**Key points:**
- fmt, validate, tflint, checkov, plan on PR
- Apply the saved plan after approval
- OIDC roles, concurrency control, drift job

**Follow-up:** What if `main` changed after the plan was made? Terraform rejects a stale saved plan, so you re-plan; many teams also require branches to be up to date before merge, or use tools like Atlantis that lock the directory per PR.

---

### Q37. How does OIDC work for authenticating a CI pipeline to AWS?

**Answer (say this):** With OIDC there are no long-lived access keys stored in the CI system. For each job, the CI platform, for example GitHub Actions, issues a short-lived signed JSON Web Token that describes the job: the repository, branch, or environment. In AWS I create an OIDC identity provider that trusts the CI issuer, and an IAM role whose trust policy only accepts tokens with the right audience and a specific subject, like one repository and the production environment. The job calls `AssumeRoleWithWebIdentity` and receives temporary credentials that expire, usually within an hour. I create separate roles for plan and apply with least privilege. The same idea works with Azure and GCP workload identity federation.

**Key points:**
- Short-lived tokens, no static keys
- Trust policy restricts `aud` and `sub` claims
- Separate least-privilege roles for plan and apply

**Follow-up:** What is a common mistake? A trust policy with a wildcard subject, like `repo:org/*`, which lets any repository or branch assume the production role.

---

### Q38. How do you handle secrets in Terraform?

**Answer (say this):** First, secrets never go into `.tf` files or committed tfvars. I pass them at runtime from the CI secret store as `TF_VAR_` variables, or I read them from a secret manager with a data source. I mark variables and outputs as sensitive, knowing this only hides them in logs. Where possible, I let the platform own the secret, for example RDS with `manage_master_user_password`, so Terraform never sees it. With Terraform 1.10 and later I use ephemeral variables and ephemeral resources, which are never written to plan or state, and with 1.11 and later write-only arguments like `password_wo` where the provider supports them. And I still protect state and plan files with encryption and strict access, and scan the repo with gitleaks.

**Key points:**
- Never in code; inject at runtime or read from a secret manager
- `sensitive` is not encryption
- Ephemeral values (1.10+), write-only arguments (1.11+), managed secrets

**Follow-up:** Does a data source that reads a secret store it in state? Yes, a normal data source result is saved in state; an `ephemeral` resource is not.

---

### Q39. How do you test Terraform code?

**Answer (say this):** I use layers. The fastest layer is static: `terraform fmt`, `validate`, and `tflint`. Next is security and policy scanning with Checkov or Trivy on the code, and OPA or Sentinel on the JSON plan. Then I write `terraform test` files, available since 1.6, with `run` blocks and assertions. I use `command = plan` for fast unit-style tests, `expect_failures` to make sure validation rules work, and mock providers, since 1.7, to test logic without real cloud calls. For important modules I run apply-based tests in a sandbox account, and Terraform cleans up after the test. Finally, the plan review on every pull request is also a test, and I add `check` blocks for ongoing health assertions.

**Key points:**
- Static: fmt, validate, tflint
- Policy: Checkov/Trivy, OPA/Sentinel
- `terraform test` with plan, apply, mocks, `expect_failures`

**Follow-up:** What is Terratest? A Go library for end-to-end tests that applies real infrastructure, checks it (for example with HTTP calls), and destroys it; it is more powerful but slower and more complex.

---

### Q40. Compare Terraform, CloudFormation, Pulumi, and OpenTofu.

**Answer (say this):** Terraform uses HCL, supports thousands of providers across clouds and on-prem, and I manage the state myself or use HCP Terraform. Since version 1.6 it uses the Business Source License. OpenTofu is the open-source fork under the Linux Foundation; it is largely compatible, so migration is usually simple, and it adds features like client-side state encryption. CloudFormation is AWS-only, but AWS manages the state for me, it rolls back automatically on failure, and new AWS services are supported natively. Pulumi lets me write infrastructure in real languages like TypeScript or Python, which helps developer-heavy teams with loops, classes, and unit tests. I choose based on cloud strategy, team skills, licensing, and ecosystem.

**Key points:**
- Terraform: multi-provider HCL, BSL license
- OpenTofu: MPL fork, compatible, state encryption
- CloudFormation: AWS-only, managed state, rollback
- Pulumi: general-purpose languages

**Follow-up:** How would you migrate from Terraform to OpenTofu? Check version compatibility, back up state, run `tofu init` and `tofu plan` on the same code, confirm "no changes", then switch the pipelines.

---

### Q41. Can you use Terraform on bare metal or on-premises? How?

**Answer (say this):** Yes. Terraform works with anything that has an API and a provider. On-prem I have used patterns like the vSphere provider to clone VMs from templates with customised hostname and IP, the MAAS provider to allocate and deploy an operating system on physical servers using PXE and IPMI or Redfish, and the DNS provider to create A records using RFC 2136 dynamic updates with TSIG keys. There are also providers for Proxmox, OpenStack, Nutanix, F5, Infoblox, and NetBox. For state, I use an S3-compatible store like MinIO, or the PostgreSQL or HTTP backend. After provisioning, Ansible configures the OS. On-prem APIs can be slower, so I use timeouts, lower parallelism, and pinned provider versions.

**Key points:**
- vSphere, MAAS, DNS, Proxmox, OpenStack, NetBox providers
- On-prem state: MinIO/S3-compatible, pg, http backends
- Terraform provisions, Ansible configures

**Follow-up:** What if a device has no Terraform provider? Use Ansible modules for it (many network vendors have collections), or call its API with the `http` data source or a small custom provider.

---

### Q42. How do you structure Terraform for a large organisation with many teams?

**Answer (say this):** I split infrastructure into small state files by environment and by component, such as network, shared services, and each application, so the blast radius of a mistake is small and plans are fast. Each team owns its own directories and pipelines, with permissions to match. Shared patterns live in versioned modules in a private registry, maintained by a platform team. Components share data through data sources or a parameter store instead of tight coupling. I enforce standards with policy as code in CI, such as required tags, encryption, and no public buckets. For orchestration across many states, tools like Terragrunt, Terramate, Atlantis, or HCP Terraform help. Every change goes through pull requests with plan review.

**Key points:**
- Many small states: per env and component
- Versioned shared modules, team ownership
- Policy as code, PR workflow, orchestration tools

**Follow-up:** What is wrong with one big state? Slow plans, lock contention between teams, a huge blast radius, and everyone needs wide permissions.

---

### Q43. Scenario: `terraform apply` fails with "Error acquiring the state lock". What do you do?

**Answer (say this):** First, I do not force anything immediately. I read the lock info in the error: who holds it, which operation, and when it started. Then I check whether that operation is really still running, for example another pipeline job or a colleague's apply. If it is running, I wait, or use `-lock-timeout` in pipelines so they wait automatically. If the lock is stale, for example because a CI runner was killed in the middle of an apply, I confirm with the team that nothing is running, then run `terraform force-unlock` with the lock ID. After that, I run a plan to check the state is consistent, because an interrupted apply may have created resources. To prevent this, I add pipeline concurrency groups.

**Key points:**
- Read lock info; confirm nothing is running
- `terraform force-unlock LOCK_ID` only for stale locks
- Re-plan afterwards; prevent with concurrency control

**Follow-up:** Where is the lock with the S3 backend in 1.10+? It is a `<key>.tflock` object next to the state file in the bucket (or an item in DynamoDB if the older method is still used).

---

### Q44. Scenario: Someone deleted a resource manually in the console. What happens, and how do you fix it?

**Answer (say this):** On the next plan, Terraform refreshes, finds that the object no longer exists, and reports that it was deleted outside Terraform. It then plans to create it again, because the code still says it should exist. So my first step is to find out why it was deleted: by mistake, or on purpose. If it was a mistake, I review the plan and apply to recreate it, and restore data from backups if it held data. If it was deleted on purpose, I remove it from the code, or use a `removed` block, so the plan is clean. Then I look at the root cause: tighten console permissions and add drift detection so we find this earlier next time.

**Key points:**
- Refresh detects it; plan wants to recreate
- Recreate (code wins) or remove from code (reality wins)
- Restore data from backups; fix permissions; add drift alerts

**Follow-up:** What if it was recreated by hand with the same name? Then the apply fails with "already exists", and you use an `import` block to adopt the new object.

---

### Q45. Scenario: The plan wants to destroy and recreate the production database. What do you do?

**Answer (say this):** I stop and do not apply. I read the plan line marked "forces replacement" to find which attribute causes it. Common causes are a changed engine setting or identifier, a renamed resource or module without a `moved` block, a change from `count` to `for_each`, a provider upgrade that changed a default, or a dynamic data source like a new snapshot or AMI. Then I fix the root cause: add a `moved` block for refactors, revert or pin the attribute, or use `ignore_changes` if the change should be ignored. I confirm the new plan shows no replacement. Preventively, I keep `prevent_destroy` on databases, enable deletion protection in the cloud, and require plan review in CI.

**Key points:**
- Never apply; find "forces replacement"
- Causes: rename without `moved`, immutable attribute, provider change
- Protections: `prevent_destroy`, deletion protection, backups, reviews

**Follow-up:** What if the change truly requires replacement, like an engine version jump? Plan a migration: snapshot, blue/green or a new instance with data migration, then switch over, instead of letting Terraform replace it in place.

---

### Q46. Scenario: A secret was found in the Terraform state (or committed in a tfvars file). What do you do?

**Answer (say this):** I treat it as a leaked secret. The first step is to rotate it immediately, because I cannot be sure who has read the state, the plan artifacts, or the Git history. Then I check access logs on the state bucket to see who accessed it. If it was committed to Git, I remove it and rewrite history if policy requires it, but rotation is still the real fix. Next, I reduce the exposure: confirm the state is encrypted and access is limited to the pipeline roles. Finally, I change the code so the secret is not stored again, using a platform-managed password, ephemeral values, or write-only arguments, and I add secret scanning in CI.

**Key points:**
- Rotate first; check access logs
- Clean Git history if committed; rotation is the real fix
- Prevent: managed secrets, ephemeral/write-only, secret scanning

**Follow-up:** Can you remove a secret from old state versions? You can delete old object versions in the bucket, but since the secret may already be copied, rotation is still required.

---

### Q47. Scenario: A playbook reports "changed" on every run. How do you fix it?

**Answer (say this):** That means it is not idempotent, and I look at each task that reports changed on the second run. The usual cause is `command` or `shell` tasks, which always report changed. I replace them with real modules, like `apt` instead of `apt-get install`, `lineinfile` instead of `echo >>`, `file` instead of `mkdir`, and `user` instead of `useradd`. If no module exists, I add `creates` or `removes`, or use a check task with `register` and set `changed_when` and `when` correctly. Other causes are templates with changing content, like timestamps, or handlers that restart every time. Then I run the playbook twice and confirm the second run shows `changed=0`, and I add a Molecule idempotence test so it stays fixed.

**Key points:**
- Find tasks changed on second run
- Replace shell with modules; use `creates`, `changed_when`
- Remove timestamps from templates; Molecule idempotence test

**Follow-up:** Why does it matter if it only reports "changed" but works? False "changed" hides real changes, triggers unnecessary handlers and restarts, and breaks compliance reporting.

---

### Q48. Scenario: `terraform apply` fails with "resource already exists". Why, and how do you fix it?

**Answer (say this):** It means Terraform tried to create something that already exists in the real world but is not in its state. Common reasons are: someone created it by hand, a previous apply created it but crashed before saving state, two configurations try to manage the same object, or the state was lost or pointed to the wrong backend key. First I find out which case it is. If the existing object is the one we want, I add an `import` block for it, plan, and make sure the plan shows only the import with no changes. If another state already manages it, I do not import it twice; I decide which configuration owns it and remove it from the other.

**Key points:**
- Object exists but not in this state
- Investigate: manual creation, crash, duplicate ownership, wrong backend
- Fix with `import` block; never manage one object from two states

**Follow-up:** How do you check if the backend points to the right state? Run `terraform state list` and check the backend key and workspace you initialised with.

---

### Q49. Scenario: An Ansible playbook takes two hours on 500 servers. How do you speed it up?

**Answer (say this):** I first measure using the `profile_tasks` callback to see which tasks are slow. Then I apply the common fixes. I increase `forks` from the default of five to something like fifty, depending on the control node. I enable SSH pipelining and ControlPersist to reduce connection overhead. I turn off fact gathering where I do not need facts, or use `gather_subset` and fact caching. I pass lists directly to package modules instead of looping, and I avoid `serial: 1` unless I really need a rolling update. If hosts do not depend on each other, the `free` strategy lets fast hosts finish first. For very large fleets, I also consider async tasks, splitting inventories, or baking more into images.

**Key points:**
- Measure with `profile_tasks`
- `forks`, pipelining, ControlPersist, fact caching
- Package lists instead of loops, `free` strategy, async

**Follow-up:** What does `async` with `poll: 0` do? It starts a long task in the background on each host and moves on; you check later with `async_status`.

---

### Q50. Scenario: The Terraform state file is lost or corrupted. How do you recover?

**Answer (say this):** If the backend has versioning, which it always should, I restore the last good version of the state object in the bucket, then run a plan to see how far it is from reality and fix any differences. If I have a local backup from `terraform state pull`, I can use that too. If there is no usable state at all, I rebuild it with `import` blocks for every resource, using `-generate-config-out` and the existing code to speed it up, and I check that the final plan shows no changes. During recovery I stop all pipelines for that state so nothing applies on a half-correct state. Afterwards, I make sure versioning, deletion protection, and limited delete permissions are on the state bucket.

**Key points:**
- Restore a previous version from the versioned bucket
- Otherwise rebuild with `import` blocks until plan shows no changes
- Freeze pipelines; harden the state bucket afterwards

**Follow-up:** Why not just apply with an empty state? Terraform would try to create everything again, causing "already exists" errors or, worse, duplicate resources and costs.

---

Back to [README.md](README.md) | Revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md)

