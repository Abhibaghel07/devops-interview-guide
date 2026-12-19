# Part 6 — Terraform, CloudFormation & IaC (Q126–Q150)

> **How to use this part:** Say the short answer first, then use the detailed part only if the interviewer wants more.
> The interviewer knows Terraform well (it is on their headline), so expect deep follow-ups on state, modules, drift and CI/CD.
> Practise the snippets once out loud so they feel natural. Anything in [brackets] is a detail you must fill in with your real numbers.

---

### Q126. What is Terraform and how does it work internally (core, providers, state, dependency graph)?

**Short answer (say this first, ~20–30 sec):** Terraform is a declarative Infrastructure as Code tool from HashiCorp. I describe the desired end state in HCL, and Terraform compares it with the real world and the state file, then makes only the changes needed. Internally, Terraform Core builds a dependency graph and calls provider plugins, like the AWS provider, which talk to the cloud APIs.

**Detailed explanation (how to explain it to the interviewer):**
- **Terraform Core** is the binary. It reads `.tf` files, reads the state, builds a plan and walks the graph. It knows nothing about AWS itself.
- **Providers** are separate plugins (downloaded during `init`) that Core talks to over gRPC. A provider knows the resource schemas and how to do CRUD calls on an API (AWS, Kubernetes, Helm, Vault, etc.).
- **State** is Terraform's memory: a JSON mapping from resource addresses in code (like `aws_vpc.main`) to real IDs (like `vpc-0abc...`), plus attributes and dependency info.
- **Dependency graph (DAG):** Core sees references like `vpc_id = aws_vpc.main.id` and knows the VPC must be created before the subnet. Resources without dependencies run in parallel (default `-parallelism=10`). On destroy, the graph is walked in reverse.
- **Plan logic:** refresh real state → compare with config → produce create / update in-place / replace / destroy actions.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id   # implicit dependency -> edge in the graph
  cidr_block = "10.0.1.0/24"
}
```

- You can see the graph with `terraform graph | dot -Tsvg > graph.svg`.
- Why declarative matters: I don't write "create VPC, then subnet". I write what I want, and Terraform calculates the order and the diff. This makes runs repeatable and reviewable.

**Likely follow-ups:**
- *What is "ForceNew"?* — Some attributes cannot be changed in place by the API (like a subnet's CIDR), so the provider marks them ForceNew and Terraform must destroy and recreate the resource; the plan shows `-/+`.
- *Is Terraform agentless?* — Yes. It runs from a laptop or CI runner and only calls APIs; nothing is installed on targets.

---

### Q127. Explain the Terraform workflow — init, validate, plan, apply, destroy (and what each actually does).

**Short answer (say this first, ~20–30 sec):** `init` prepares the working directory — downloads providers and modules and configures the backend. `validate` checks syntax and internal consistency. `plan` refreshes state and shows the diff. `apply` executes the plan, and `destroy` removes everything managed by that state. In CI I always apply a saved plan file so what was reviewed is exactly what gets applied.

**Detailed explanation (how to explain it to the interviewer):**
- **`terraform init`**
  - Configures the backend (for example S3) and can migrate state (`-migrate-state`) or reconfigure (`-reconfigure`).
  - Downloads providers into `.terraform/` and writes or checks `.terraform.lock.hcl`.
  - Downloads modules. Safe to run many times. `-upgrade` picks newer allowed versions.
- **`terraform fmt`** — formats code; in CI I use `terraform fmt -check -recursive`.
- **`terraform validate`** — checks syntax, types, required arguments and references. It does not call cloud APIs, so it cannot catch things like an invalid AMI ID.
- **`terraform plan`**
  - Refreshes the state against real infrastructure, compares with config and prints actions: `+` create, `~` update, `-/+` replace, `-` destroy.
  - `-out=tfplan` saves the plan as a binary file. `-detailed-exitcode` returns 0 (no change), 1 (error), 2 (changes).
- **`terraform apply`**
  - Without a plan file it plans again and asks for approval. With `terraform apply tfplan` it applies exactly the saved plan with no prompt; if the state changed in the meantime, it fails as "stale plan", which is a good safety check.
  - Takes the state lock, makes API calls following the graph, writes state after each resource.
- **`terraform destroy`** — same as `terraform apply -destroy`. Shows a destroy plan first.

```bash
terraform init -input=false
terraform fmt -check -recursive
terraform validate
terraform plan -input=false -out=tfplan
terraform show -no-color tfplan > plan.txt   # attach to PR / Jenkins
terraform apply -input=false tfplan
```

**Likely follow-ups:**
- *What if apply fails halfway?* — Terraform writes state after each successful resource, so it is partially applied. I fix the cause and run plan/apply again; Terraform continues from where it stopped.
- *Difference between validate and plan?* — Validate is offline and checks configuration only; plan talks to providers and real infrastructure.

---

### Q128. Terraform state — why it exists, remote backends, locking (DynamoDB vs S3 native `use_lockfile`), security of state.

**Short answer (say this first, ~20–30 sec):** State maps my code to real resource IDs, stores metadata and dependencies, and improves performance. For teams it must be remote, locked and encrypted. On AWS I use an S3 backend with versioning and encryption. Earlier we locked with a DynamoDB table; since Terraform 1.10 the S3 backend supports native locking with `use_lockfile = true`, and DynamoDB locking is now deprecated.

**Detailed explanation (how to explain it to the interviewer):**
- **Why state exists:**
  - Mapping: `aws_instance.web` → `i-0123...`. Without it Terraform cannot know which real object belongs to which block.
  - Metadata: dependencies (needed for correct destroy order even after code is deleted), provider info.
  - Performance: does not need to query every resource for every decision.
- **Remote backend:** shared, durable, single source of truth. Local state on a laptop breaks team work.
- **Locking:** stops two applies writing the same state at the same time.
  - Old way: `dynamodb_table` with a `LockID` key.
  - New way (1.10+, GA in 1.11): `use_lockfile = true` creates a `.tflock` object in S3 using conditional writes. One less resource to manage. During migration you can enable both.

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    kms_key_id   = "alias/tfstate"
    use_lockfile = true   # S3 native locking
  }
}
```

- **Security of state:**
  - State contains secrets in plain text (DB passwords, keys, outputs) even if marked `sensitive`.
  - S3: block public access, SSE-KMS, bucket policy with least privilege, versioning (for recovery), access logging/CloudTrail.
  - Separate state per environment and per component, so blast radius is small and permissions can differ.
  - Never commit `terraform.tfstate` to Git; add it to `.gitignore`.
- If a lock is stuck after a crashed job: confirm nothing is running, then `terraform force-unlock <LOCK_ID>`.

**Likely follow-ups:**
- *How do you migrate from DynamoDB to S3 native locking?* — Add `use_lockfile = true` alongside `dynamodb_table`, run `init -reconfigure`, confirm it works, then remove `dynamodb_table` and later delete the table.
- *Can you read another stack's state?* — Yes with `terraform_remote_state`, but it needs read access to the whole state file, so I prefer SSM parameters for sharing values.

---

### Q129. State operations — terraform state mv/rm/list/show, terraform import vs import blocks, moved blocks.

**Short answer (say this first, ~20–30 sec):** `state list` and `state show` are for inspecting. `state mv` renames or moves a resource address, and `state rm` makes Terraform forget a resource without deleting it. For bringing existing resources under Terraform, I now prefer `import` blocks (Terraform 1.5+) over the `terraform import` command, and for refactoring I prefer `moved` blocks over `state mv`, because they are code — reviewed in a PR and visible in plan.

**Detailed explanation (how to explain it to the interviewer):**
- **Inspect:** `terraform state list`, `terraform state show 'aws_subnet.app["a"]'`.
- **CLI changes (imperative, not reviewed, so take a backup first with `terraform state pull > backup.tfstate`):**
  - `terraform state mv aws_instance.old aws_instance.new`
  - `terraform state rm aws_s3_bucket.legacy` — the bucket still exists in AWS, Terraform just stops managing it.
  - `terraform import aws_s3_bucket.logs my-logs-bucket` — old style, one resource at a time, you must write the code yourself.
- **Import blocks (1.5+):** declarative, go through plan/apply, and Terraform can generate the code.

```hcl
import {
  to = aws_s3_bucket.logs
  id = "my-logs-bucket"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

- **Moved blocks (1.1+):** for renames or moving into a module, without destroy/recreate.

```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
```

- **Removed blocks (1.7+):** declarative version of `state rm`.

```hcl
removed {
  from = aws_s3_bucket.legacy
  lifecycle {
    destroy = false
  }
}
```

- Why code-based is better: it is in Git, shows in plan, works for every environment/workspace that uses the module, and the reviewer sees it.

**Likely follow-ups:**
- *Can import blocks use for_each?* — Yes, from Terraform 1.7 import blocks support `for_each`, so you can import many similar resources at once.
- *When do you keep moved blocks?* — Until all environments and consumers of the module have applied them; for shared modules keep them longer.

---

### Q130. count vs for_each — with an example of why for_each is safer.

**Short answer (say this first, ~20–30 sec):** Both create multiple instances of a resource. `count` indexes them by number, so if I remove an item from the middle of a list, every item after it shifts and Terraform wants to destroy and recreate them. `for_each` uses map or set keys, so each instance has a stable identity. I use `count` mainly as an on/off switch and `for_each` for real collections.

**Detailed explanation (how to explain it to the interviewer):**
- **count problem:** addresses are `aws_iam_user.u[0]`, `u[1]`, `u[2]`.

```hcl
variable "users" {
  default = ["alice", "bob", "carol"]
}

resource "aws_iam_user" "u" {
  count = length(var.users)
  name  = var.users[count.index]
}
```

- If I remove `"bob"`, then `u[1]` becomes carol (rename/replace) and `u[2]` is destroyed. For IAM users, that is just noisy; for databases or subnets, it can be an outage.
- **for_each fix:** addresses are `aws_iam_user.u["alice"]`, `u["bob"]`. Removing bob only touches bob.

```hcl
resource "aws_iam_user" "u" {
  for_each = toset(var.users)
  name     = each.key
}
```

- With a map I can carry more data per item:

```hcl
variable "subnets" {
  type = map(object({ cidr = string, az = string }))
}

resource "aws_subnet" "this" {
  for_each          = var.subnets
  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
  tags              = { Name = each.key }
}
```

- **Good use of count:** conditional creation — `count = var.enable_bastion ? 1 : 0`, then refer to it as `aws_instance.bastion[0]` (or use `one(aws_instance.bastion[*].id)`).
- **Limitations:** `for_each` keys must be known at plan time — you cannot use values that come from resources not yet created (like a generated ID). Keys must be strings, and you cannot use both `count` and `for_each` on one block.
- Moving from count to for_each later needs `moved` blocks (`from = aws_iam_user.u[0]`, `to = aws_iam_user.u["alice"]`) to avoid recreation.

**Likely follow-ups:**
- *Why does for_each need a set and not a list?* — A list can have duplicates and order, which are not stable keys; `toset()` gives unique string keys.
- *Error "for_each value depends on resource attributes that cannot be determined until apply"?* — Use static keys from variables, and put only the unknown values inside `each.value`, not in the keys.

---

### Q131. Variables, locals, outputs — variable types, validation, sensitive, and variable precedence (tfvars, -var, env).

**Short answer (say this first, ~20–30 sec):** Input variables are the parameters of a module, locals are internal computed values to avoid repetition, and outputs expose values to the caller or to other stacks. I always give variables a type and description, add validation for important rules, and mark secrets as sensitive. For precedence, command-line `-var` and `-var-file` win, then `*.auto.tfvars`, then `terraform.tfvars`, then `TF_VAR_` environment variables, then the default.

**Detailed explanation (how to explain it to the interviewer):**
- **Types:** `string`, `number`, `bool`, `list(...)`, `set(...)`, `map(...)`, `object({...})`, `tuple([...])`, and `optional()` attributes inside objects.

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"
  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "environment must be dev, qa or prod."
  }
}

variable "db_password" {
  type      = string
  sensitive = true
}

locals {
  name_prefix = "${var.environment}-payments"
  common_tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID for other stacks"
}
```

- **sensitive = true:** hides the value in plan and output on the CLI. It is still stored in plain text in the state. So it is about logs, not encryption.
- **Precedence (lowest to highest):**
  1. Default in the variable block
  2. `TF_VAR_name` environment variables
  3. `terraform.tfvars`, then `terraform.tfvars.json`
  4. `*.auto.tfvars` / `*.auto.tfvars.json` (alphabetical order)
  5. `-var` and `-var-file` on the command line, in the order given — the last one wins
- **Locals vs variables:** if the caller should not change it, use a local. Too many variables make a module hard to use.
- **Outputs:** used by parent modules (`module.vpc.vpc_id`), by `terraform_remote_state`, and by CI (`terraform output -json`).

**Likely follow-ups:**
- *Can validation refer to other variables?* — Since Terraform 1.9, yes; before that, a validation could only reference its own variable. For cross-resource checks you can also use `precondition` / `postcondition` or `check` blocks.
- *What is `nullable = false`?* — It means passing `null` is not allowed; the default is used or an error is raised.

---

### Q132. Modules — structure, inputs/outputs, versioning/pinning, registry modules, best practices.

**Short answer (say this first, ~20–30 sec):** A module is just a folder of `.tf` files; the root module calls child modules with inputs and reads their outputs. I build small, focused modules like VPC, EKS and RDS, version them with Git tags or a registry, and pin the version in every environment. That way each environment can be upgraded on its own, and the change is tested in dev before prod.

**Detailed explanation (how to explain it to the interviewer):**
- **Standard layout:**

```text
modules/vpc/
  main.tf
  variables.tf
  outputs.tf
  versions.tf      # required_version + required_providers
  README.md
  examples/
  tests/
```

- **Calling a module with pinning:**

```hcl
module "vpc" {
  source = "git::https://bitbucket.example.com/scm/iac/terraform-aws-vpc.git?ref=v2.3.0"

  name       = "prod-core"
  cidr_block = "10.20.0.0/16"
  azs        = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"
  # inputs...
}
```

- `version` works only for registry sources; for Git use `?ref=<tag>`. Never point prod at a moving branch like `main`.
- **Best practices:**
  - One clear purpose per module; avoid a "god module".
  - Do not configure `provider` blocks inside child modules; pass providers from the root. Declare `required_providers` with a minimum version.
  - Typed variables with descriptions and validation; sensible defaults; output IDs/ARNs that callers need.
  - Semantic versioning: breaking change = major version, with a changelog and `moved` blocks where addresses change.
  - Test modules (`terraform test`, examples) and run tflint/checkov in the module pipeline.
  - Do not over-wrap public modules; a thin wrapper that sets company defaults (tags, encryption) is fine.
- **Registry modules** (like `terraform-aws-modules`) save time and are well tested, but review them, pin them, and understand what they create.

**Likely follow-ups:**
- *How do you roll out a module change safely?* — Release a new tag, bump it in dev, run plan and tests, then promote the same version to QA and prod.
- *What is `~> 20.0`?* — Pessimistic constraint: allows 20.x but not 21.0.

---

### Q133. Managing multiple environments — workspaces vs separate directories/state vs Terragrunt; pros and cons.

**Short answer (say this first, ~20–30 sec):** There are three common ways. CLI workspaces use one code folder with several state files — simple, but easy to apply to the wrong environment and hard to give different permissions. Separate directories per environment, each with its own backend and tfvars, calling versioned modules, is the most common and clear approach, and it is what I used. Terragrunt adds DRY backend config and dependencies on top when you have many stacks.

**Detailed explanation (how to explain it to the interviewer):**
- **Workspaces** (`terraform workspace new prod`)
  - Pros: no code duplication, quick for short-lived or identical environments (feature branches, test).
  - Cons: same backend and usually the same credentials for all; current workspace is hidden state, so mistakes happen; environments cannot use different module versions; conditionals like `terraform.workspace == "prod" ? ...` grow messy.
- **Separate directories / separate state**

```text
live/
  dev/network/   (backend key: dev/network.tfstate)
  qa/network/
  prod/network/  (backend key: prod/network.tfstate, prod account role)
modules/
  vpc/ eks/ rds/
```

  - Pros: clear isolation, different AWS accounts and IAM roles per environment, can pin different module versions (promote dev → prod), small blast radius, easy to read in PRs.
  - Cons: some duplication of backend and provider blocks.
- **Terragrunt**
  - Pros: DRY backend generation, `dependency` blocks between stacks, `run-all` across many stacks, inputs inheritance.
  - Cons: another tool to learn and upgrade; extra abstraction for debugging.
- Also split by **component** (network, eks, data) and not only by environment — smaller state means faster plans and less risk.
- In HCP Terraform, "workspaces" mean separate state + variables + permissions, so they are closer to the directory model.

**Likely follow-ups:**
- *When would you use workspaces?* — For temporary, identical copies, like an environment per feature branch that is destroyed after testing.
- *How do you avoid drift between environments?* — Same module versions promoted in order, with only tfvars differing, and a scheduled drift plan.

---

### Q134. Lifecycle meta-arguments — create_before_destroy, prevent_destroy, ignore_changes, replace_triggered_by.

**Short answer (say this first, ~20–30 sec):** The `lifecycle` block changes how Terraform creates, updates and destroys a resource. `create_before_destroy` builds the replacement first to avoid downtime. `prevent_destroy` blocks any plan that would delete a critical resource. `ignore_changes` tells Terraform to ignore attributes that something else manages, and `replace_triggered_by` forces a replace when another resource or value changes.

**Detailed explanation (how to explain it to the interviewer):**

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = var.ami_id
  instance_type = "t3.medium"

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_db_instance" "main" {
  # ...
  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_autoscaling_group" "app" {
  # ...
  desired_capacity = 2
  lifecycle {
    ignore_changes = [desired_capacity]   # autoscaler changes it at runtime
  }
}

resource "aws_instance" "worker" {
  # ...
  lifecycle {
    replace_triggered_by = [aws_launch_template.app.latest_version]
  }
}
```

- **create_before_destroy:** good for launch templates, certificates, security groups. Watch for unique names — use `name_prefix`, otherwise the new one conflicts with the old one.
- **prevent_destroy:** a safety net for RDS, S3 buckets with data, KMS keys. It only works while the block exists in code — if someone deletes the whole resource block, the protection goes with it. So I also use provider-level protection like `deletion_protection = true` on RDS.
- **ignore_changes:** for fields changed outside Terraform — ASG desired count by autoscaling, tags added by other tools, an image tag updated by the CD pipeline. Avoid `ignore_changes = all` except in special cases; it hides real drift.
- **replace_triggered_by (1.2+):** references resources or attributes; when they change, this resource is replaced. Useful when there is no natural ForceNew dependency. For plain values, wrap them in `terraform_data`.
- Related: `precondition` / `postcondition` inside lifecycle to fail early with a clear message.

**Likely follow-ups:**
- *Can lifecycle values be variables?* — No, lifecycle arguments must be literal values because Terraform processes them before evaluating expressions.
- *Does create_before_destroy propagate?* — Yes, it is pushed to dependencies automatically to keep the graph consistent, so you may see it affect related resources.

---

### Q135. Implicit vs explicit dependencies (depends_on) — when to use depends_on.

**Short answer (say this first, ~20–30 sec):** Implicit dependencies come from references — if resource B uses `aws_vpc.a.id`, Terraform knows A comes first. `depends_on` is for hidden dependencies that Terraform cannot see from references, like an IAM policy that must be attached before an application uses the role. I use it rarely, because it makes plans more conservative and can cause values to be "known after apply".

**Detailed explanation (how to explain it to the interviewer):**
- **Implicit (preferred):** any expression reference creates a graph edge. It is precise — Terraform knows exactly which attribute is needed.
- **Explicit (`depends_on`):** a list of resources or modules, no attributes.

```hcl
resource "aws_iam_role_policy_attachment" "s3_read" {
  role       = aws_iam_role.app.name
  policy_arn = aws_iam_policy.s3_read.arn
}

resource "aws_instance" "app" {
  ami                  = var.ami_id
  instance_type        = "t3.small"
  iam_instance_profile = aws_iam_instance_profile.app.name

  # app reads S3 on boot; the instance profile does not reference the attachment
  depends_on = [aws_iam_role_policy_attachment.s3_read]
}
```

- **Typical valid cases:**
  - IAM permissions that must exist before something uses them at runtime.
  - Kubernetes/Helm resources that need the EKS cluster add-ons or CRDs ready first.
  - A NAT gateway or route that must be in place before instances try to download packages at boot.
- **Why use sparingly:**
  - `depends_on` on a **module** makes every resource in that module wait on everything in the dependency — this slows applies and can make data sources inside it read only during apply, giving noisy plans.
  - On data sources it often turns values into "known after apply", causing unnecessary diffs.
- **Better alternatives:** pass an output as an input (creates an implicit edge), or reference an attribute even if you only need ordering.

**Likely follow-ups:**
- *What is the downside of depends_on on a data source?* — Terraform delays reading the data source until apply if the dependency has changes, so dependent resources show as changing in every plan.
- *Can depends_on create cycles?* — Yes; Terraform will report a "Cycle" error and you need to break it, usually by splitting resources or removing an unneeded reference.

---

### Q136. Data sources and terraform_remote_state — sharing outputs between stacks (and SSM parameters alternative).

**Short answer (say this first, ~20–30 sec):** Data sources read existing information without managing it — like the latest AMI, the current account ID, or a VPC by tag. To share values between stacks, `terraform_remote_state` reads another stack's outputs, but it needs read access to that full state file, which includes secrets. So I prefer publishing values to SSM Parameter Store from the producer stack and reading them with a data source in the consumer stack.

**Detailed explanation (how to explain it to the interviewer):**
- **Data source examples:**

```hcl
data "aws_caller_identity" "current" {}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}
```

- **terraform_remote_state:**

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "acme-tfstate-prod"
    key    = "network/terraform.tfstate"
    region = "eu-west-1"
  }
}

# use: data.terraform_remote_state.network.outputs.private_subnet_ids
```

  - Pros: simple, no extra resources.
  - Cons: consumer needs read access to the whole state (secrets inside); tight coupling to the backend layout and to output names.
- **SSM Parameter Store pattern (decoupled):**

```hcl
# producer (network stack)
resource "aws_ssm_parameter" "vpc_id" {
  name  = "/prod/network/vpc_id"
  type  = "String"
  value = aws_vpc.main.id
}

# consumer (eks stack)
data "aws_ssm_parameter" "vpc_id" {
  name = "/prod/network/vpc_id"
}
```

  - Fine-grained IAM per parameter path, usable by non-Terraform tools too (CloudFormation, scripts, Ansible).
- **Other options:** look up by tags (`data "aws_vpc"` with a filter), or `tfe_outputs` in HCP Terraform.
- Data sources are read during plan, so if the object does not exist yet, the plan fails — the producer stack must be applied first.

**Likely follow-ups:**
- *Why not just hardcode IDs?* — They differ per environment and change on rebuild; lookups keep code portable.
- *What happens if a data source returns multiple matches?* — Many AWS data sources error out; you need tighter filters or `most_recent = true` where supported.

---

### Q137. Provisioners (local-exec/remote-exec) — why they are a last resort and what to use instead.

**Short answer (say this first, ~20–30 sec):** Provisioners run scripts on the local machine or on the remote server during create or destroy. HashiCorp itself calls them a last resort, because Terraform cannot track or plan what the script does, they are not idempotent, they need network/SSH access, and failures leave resources tainted. Instead I use user_data or cloud-init, pre-baked AMIs with Packer, Ansible for configuration, or native provider resources.

**Detailed explanation (how to explain it to the interviewer):**
- **Types:** `local-exec` (runs on the Terraform runner), `remote-exec` (SSH/WinRM into the resource), `file` (copy files).

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo ${self.private_ip} >> inventory.txt"
  }
}
```

- **Problems:**
  - Not in state and not in plan — Terraform cannot show a diff for what the script changes.
  - Run only at creation (or at destroy with `when = destroy`); changing the script later does nothing for existing resources.
  - If a creation-time provisioner fails, the resource is marked tainted and recreated on next apply.
  - `remote-exec` needs SSH keys, open ports and bastion access from CI — a security and reliability problem.
  - Hidden dependencies on tools installed on the runner.
- **Better alternatives:**
  - `user_data` / cloud-init for bootstrap.
  - Packer to bake golden AMIs (immutable infrastructure).
  - Ansible (or SSM Run Command / State Manager) for configuration after provisioning.
  - Native resources: for Kubernetes use the `kubernetes` / `helm` providers; for DB schema use migration tools in the app pipeline.
  - `terraform_data` with a `local-exec` if you truly need a script tied to a trigger (replaces `null_resource`).
- **When acceptable:** small glue tasks like calling an API that has no provider, or registering something, with idempotent scripts.

**Likely follow-ups:**
- *What is `terraform_data`?* — A built-in resource (1.4+) that stores values and supports `triggers_replace`; it replaces the `null_resource` from the null provider.
- *What does `on_failure = continue` do?* — It ignores provisioner errors instead of tainting the resource; use carefully because failures become silent.

---

### Q138. Drift — what it is, how to detect (plan -detailed-exitcode, refresh-only) and how to handle it.

**Short answer (say this first, ~20–30 sec):** Drift is when real infrastructure no longer matches the code and state — usually because someone changed it in the console, or another tool changed it. I detect it with a scheduled `terraform plan -detailed-exitcode` in CI, where exit code 2 means changes. Then I decide: either revert it by applying the code, or, if the change was correct, update the code and accept it with a refresh-only apply.

**Detailed explanation (how to explain it to the interviewer):**
- **Causes:** console hotfix during an incident, autoscaling, AWS-managed defaults, another pipeline or tool, a manual delete.
- **Detection:**

```bash
terraform plan -detailed-exitcode -input=false -lock=false
# exit 0 = no diff, 1 = error, 2 = diff (drift or unapplied code)

terraform plan -refresh-only     # show only what changed outside Terraform
```

- A nightly Jenkins job runs this for every stack and sends an alert (Slack/Teams/Jira) when exit code is 2.
- In HCP Terraform there is built-in drift detection; AWS Config can also alert on changes to specific resources.
- **Handling (decide case by case):**
  1. **Unwanted change** → `terraform apply` to bring it back to code.
  2. **Wanted change** (for example an emergency security group fix) → update the code in a PR so plan shows no diff, then apply.
  3. **Attribute owned by another system** → `ignore_changes` for that attribute.
  4. **Resource deleted manually** → plan will show create; apply recreates it, or remove it from code/state if no longer needed.
- `terraform apply -refresh-only` updates the state to match reality without changing infrastructure. `terraform refresh` does the same but is deprecated because it has no review step.
- **Prevention:** least-privilege console access (read-only in prod), break-glass roles with audit, SCPs, and a culture of "every change via PR".

**Likely follow-ups:**
- *Why `-lock=false` in the drift job?* — It is read-only, so it should not block real applies; but never use it with apply.
- *Does refresh-only change resources?* — No, it only updates state (and outputs) to match real infrastructure.

---

### Q139. How does your Terraform CI/CD workflow look (fmt, validate, tflint, checkov, plan on PR, approval, apply saved plan, OIDC/assume role)?

**Short answer (say this first, ~20–30 sec):** On every pull request, the pipeline runs fmt check, validate, tflint and a security scan like Checkov, then a plan, and posts the plan summary to the PR. After review and merge, the pipeline runs plan again, saves the plan file, waits for a manual approval for higher environments, and applies exactly that saved plan. Credentials are short-lived — the runner assumes an IAM role per environment, via OIDC or the instance/pod role, with no static keys.

**Detailed explanation (how to explain it to the interviewer):**
- **Stages:**
  1. `terraform fmt -check -recursive`
  2. `terraform init` + `terraform validate`
  3. `tflint` (provider-specific rules, like invalid instance types, unused declarations)
  4. `checkov -d .` or `trivy config .` (encryption, public S3, open security groups)
  5. `terraform plan -out=tfplan`, `terraform show -json tfplan` for policy checks (OPA/conftest) and Infracost
  6. Approval gate (only for qa/prod), then `terraform apply tfplan`
- **Jenkins example:**

```groovy
stage('Plan') {
  steps {
    sh 'terraform init -input=false'
    sh 'terraform plan -input=false -out=tfplan'
    sh 'terraform show -no-color tfplan > plan.txt'
    archiveArtifacts artifacts: 'plan.txt'
    stash name: 'plan', includes: 'tfplan,.terraform.lock.hcl'
  }
}
stage('Approve') {
  when { branch 'main' }
  steps { input message: 'Apply to prod?' }
}
stage('Apply') {
  when { branch 'main' }
  steps {
    unstash 'plan'
    sh 'terraform init -input=false'
    sh 'terraform apply -input=false tfplan'
  }
}
```

- **Credentials:**
  - GitHub Actions/GitLab: OIDC to `sts:AssumeRoleWithWebIdentity`, trust policy restricted to repo and branch.
  - Jenkins: agent runs with an instance profile or IRSA / EKS Pod Identity, then assumes an environment role (`assume_role` in the provider). Prod role trusts only the prod pipeline.
- **Guardrails:** state locking, one pipeline per stack, concurrency limits, plan output reviewed by a second person, pinned Terraform and provider versions in the agent image.

**Likely follow-ups:**
- *Why apply a saved plan?* — It guarantees the applied changes are exactly what was reviewed; if state changed, the plan is stale and apply fails safely.
- *How do you avoid two pipelines applying at once?* — State locking, plus Jenkins `disableConcurrentBuilds()` or a lockable resource per stack.

---

### Q140. How do you handle secrets in Terraform?

**Short answer (say this first, ~20–30 sec):** First rule: no secrets in code or tfvars in Git. I keep secrets in AWS Secrets Manager, SSM SecureString or Vault, and either let AWS generate and manage them — like RDS `manage_master_user_password` — or read them at runtime. Because anything Terraform reads or creates can land in state, I treat the state as a secret: encrypted S3 with KMS and tight IAM. On newer Terraform I use ephemeral values and write-only arguments so secrets don't get stored in state at all.

**Detailed explanation (how to explain it to the interviewer):**
- **Options, best first:**
  1. **Let the service own the secret:**

```hcl
resource "aws_db_instance" "main" {
  identifier                  = "payments-prod"
  engine                      = "postgres"
  instance_class              = "db.t3.medium"
  allocated_storage           = 50
  username                    = "dbadmin"
  manage_master_user_password = true   # stored and rotated in Secrets Manager
}
```

  2. **Ephemeral + write-only (Terraform 1.10/1.11+):** ephemeral resources and variables are never written to plan or state; write-only arguments (like `password_wo` on supported resources) accept them.

```hcl
ephemeral "random_password" "db" {
  length = 24
}

resource "aws_db_instance" "legacy" {
  # ...
  password_wo         = ephemeral.random_password.db.result
  password_wo_version = 1
}
```

  3. **Read from a secret store** with a data source (Vault, Secrets Manager) — works, but the value ends up in state, so protect state.
  4. **Pass in at runtime** via `TF_VAR_db_password` from Jenkins credentials, with `sensitive = true`.
- **Never:** hardcode in `.tf`, commit `*.tfvars` with secrets, print secrets in outputs, or log `TF_LOG=DEBUG` in shared CI (it can leak).
- **Protect state:** SSE-KMS, bucket policy, versioning, no public access, CloudTrail on reads.
- **Scan:** git-secrets / gitleaks / Checkov secrets checks in the PR pipeline.
- For app secrets in Kubernetes I prefer External Secrets Operator or the Secrets Store CSI driver, so Terraform does not handle them at all.

**Likely follow-ups:**
- *Does `sensitive = true` encrypt anything?* — No, it only hides values in CLI output; the state still has plain text.
- *How do you rotate a password managed by Terraform?* — With write-only arguments, bump `password_wo_version`; with Secrets Manager-managed passwords, rotation happens in AWS without Terraform.

---

### Q141. terraform taint vs -replace; -target — when (not) to use.

**Short answer (say this first, ~20–30 sec):** `terraform taint` marked a resource for recreation in state, but it is deprecated. Now I use `terraform apply -replace=ADDRESS`, which shows the replacement in the plan first and does not modify state in advance. `-target` limits the plan to certain resources — useful only for exceptional situations like recovery or breaking a dependency problem, never as a normal workflow.

**Detailed explanation (how to explain it to the interviewer):**
- **taint (deprecated since 0.15.2):** changed state immediately, so the next plan by anyone would replace the resource — no review, surprising for teammates. `terraform untaint` undoes it.
- **-replace (preferred):**

```bash
terraform plan  -replace='aws_instance.web[0]'
terraform apply -replace='aws_instance.web[0]'
```

  - Use when the resource is "bad" but config has not changed: corrupted instance, a node that did not bootstrap correctly, rotating a key pair.
  - Works with saved plans: `terraform plan -replace=... -out=tfplan`.
- **-target:**

```bash
terraform plan -target=module.vpc -out=tfplan
```

  - Valid uses: recover from an error, bootstrap when a provider needs a resource to exist first (for example, create EKS before the kubernetes provider can connect), or urgent fix of one resource when the rest of the plan has unrelated issues.
  - Why not regularly: the rest of the config is not checked, state and code can drift apart, dependencies are only partly applied. Terraform itself prints a warning that it is for exceptional use.
  - After using `-target`, always run a full plan to confirm everything is in sync.
- Better long-term fix for "I always need -target": split the stack into smaller stacks with separate state.

**Likely follow-ups:**
- *Does -replace work on a module?* — No, it needs a resource instance address; for a whole module you list each resource or use `-target` carefully.
- *What does `-refresh=false` do?* — Skips the refresh step to speed up plans; risky because the plan may be based on stale state.

---

### Q142. Dynamic blocks, conditional expressions, for expressions and common functions (lookup, merge, try, cidrsubnet).

**Short answer (say this first, ~20–30 sec):** Dynamic blocks generate repeated nested blocks, like security group ingress rules, from a list or map. Conditionals use `condition ? a : b`, often with `count` for optional resources. For expressions transform lists and maps, and functions like `merge`, `lookup`, `try` and `cidrsubnet` keep code short and environment-agnostic. I use them, but I keep them readable — too much cleverness makes plans hard to review.

**Detailed explanation (how to explain it to the interviewer):**
- **Dynamic block:**

```hcl
variable "ingress_rules" {
  type = list(object({
    port  = number
    cidrs = list(string)
  }))
}

resource "aws_security_group" "app" {
  name   = "app-sg"
  vpc_id = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidrs
    }
  }
}
```

- **Conditional:**

```hcl
instance_type = var.environment == "prod" ? "m6i.large" : "t3.medium"
count         = var.create_nat ? 1 : 0
```

- **For expressions:**

```hcl
locals {
  private_subnet_ids = [for s in aws_subnet.private : s.id]
  upper_names        = { for k, v in var.subnets : k => upper(v.az) }
  prod_only          = [for u in var.users : u.name if u.env == "prod"]
}
```

- **Common functions:**
  - `merge(local.common_tags, { Name = "app" })` — combine tag maps; later maps win.
  - `lookup(var.instance_sizes, var.environment, "t3.micro")` — map lookup with default.
  - `try(var.config.backup.retention, 7)` — return the first expression that does not error; good for optional nested fields.
  - `cidrsubnet("10.0.0.0/16", 8, 1)` → `"10.0.1.0/24"` — compute subnet CIDRs from the VPC CIDR.
  - Also `coalesce`, `flatten`, `toset`, `zipmap`, `one`, `can`, `jsonencode`, `templatefile`.
- **Subnet example:**

```hcl
resource "aws_subnet" "private" {
  for_each          = toset(var.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, index(var.azs, each.key))
}
```

- **Readability tip:** put complex expressions in `locals` with good names; test them in `terraform console`.

**Likely follow-ups:**
- *Difference between `try` and `can`?* — `try` returns a fallback value; `can` returns true/false and is mostly used in validation conditions.
- *Can a dynamic block be nested?* — Yes, but keep it to one level where possible for readability.

---

### Q143. Provider versioning, the .terraform.lock.hcl file, provider aliases for multi-region / multi-account.

**Short answer (say this first, ~20–30 sec):** I pin Terraform and provider versions with `required_version` and `required_providers` constraints, and commit `.terraform.lock.hcl`, which records the exact provider versions and checksums so every machine and CI run uses the same build. For multi-region or multi-account, I define extra provider blocks with an `alias` — for example a us-east-1 provider for CloudFront certificates, or a provider that assumes a role in another account — and pass them to resources or modules explicitly.

**Detailed explanation (how to explain it to the interviewer):**
- **Version constraints:**

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.80"
    }
  }
}
```

- **Lock file:**
  - Created/updated by `terraform init`; contains exact version and hashes per provider.
  - Commit it, so a new provider release does not silently change behavior.
  - Upgrade intentionally with `terraform init -upgrade` in a PR.
  - Teams on Mac and Linux CI: `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` to add hashes for all platforms.
  - It locks providers only, not modules — modules are pinned with `version` or `?ref=`.
- **Aliases:**

```hcl
provider "aws" {
  region = "eu-west-1"
}

provider "aws" {
  alias  = "use1"
  region = "us-east-1"
}

provider "aws" {
  alias  = "shared"
  region = "eu-west-1"
  assume_role {
    role_arn = "arn:aws:iam::111122223333:role/terraform-deploy"
  }
}

resource "aws_acm_certificate" "cdn" {
  provider          = aws.use1
  domain_name       = "app.example.com"
  validation_method = "DNS"
}

module "dns" {
  source    = "./modules/dns"
  providers = { aws = aws.shared }
}
```

- A child module that needs two providers declares them with `configuration_aliases = [aws.peer]` inside its `required_providers`.
- Terraform does not allow `count` or `for_each` on provider blocks (OpenTofu added this), so for many accounts teams usually use separate stacks per account or a generator like Terragrunt.

**Likely follow-ups:**
- *What happens if you delete the lock file?* — The next `init` picks the newest version allowed by the constraints, which could bring breaking changes — so don't.
- *Why not put provider blocks in modules?* — It makes the module impossible to use with `count`/`for_each` and hard to remove; providers belong in the root.

---

### Q144. A resource was deleted manually or the state got corrupted / lost — how do you recover?

**Short answer (say this first, ~20–30 sec):** If a resource was deleted manually, Terraform's refresh sees it is gone and the plan shows a create — I review it and apply, or restore data first if it was a stateful resource. If state is corrupted or lost, I restore the previous version from S3 versioning; if there is no backup, I rebuild the state by importing resources with import blocks until plan shows no changes. In all cases I first stop all pipelines for that stack.

**Detailed explanation (how to explain it to the interviewer):**
- **Case 1 — resource deleted manually:**
  - `terraform plan` → shows `+ create`. For stateless things (SG, IAM, subnet) just apply.
  - For stateful things (RDS, S3 with data): restore from snapshot/backup first (for RDS, point the code at the snapshot with `snapshot_identifier` or restore and then import), then make the plan clean.
  - Do an RCA: who deleted it and why; add `prevent_destroy`, deletion protection, SCPs, and restricted console access.
- **Case 2 — state corrupted or a bad change:**

```bash
# stop pipelines, then take a copy of what exists
terraform state pull > broken.tfstate

# list and restore an older version from S3
aws s3api list-object-versions --bucket acme-tfstate-prod --prefix network/terraform.tfstate
aws s3api get-object --bucket acme-tfstate-prod --key network/terraform.tfstate \
  --version-id <VERSION_ID> restored.tfstate

terraform state push restored.tfstate   # may need -force if lineage/serial differs
terraform plan                           # verify: should be close to no changes
```

  - The `serial` must be higher than the current one or you need `-force`; use force carefully.
- **Case 3 — state lost, no backup:**
  - Write or keep the code, add `import` blocks for each resource (1.7+ supports `for_each` on imports), run `terraform plan` until it shows only imports and no changes, then apply.
  - Tools like `terraformer` can help generate config for large estates, but output needs cleanup.
- **Case 4 — stuck lock:** `terraform force-unlock <ID>` after confirming no run is active.
- **Prevention:** S3 versioning + MFA delete or object lock policy, KMS, small states per component, backups of critical data, deletion protection.

**Likely follow-ups:**
- *Why not just run apply after losing state?* — Terraform would try to create everything again, causing name conflicts or duplicate resources.
- *What is lineage in state?* — A unique ID of a state's history; Terraform refuses to push a state with a different lineage unless forced, to prevent mixing states.

---

### Q145. Testing and policy as code — terraform test, tflint, checkov/tfsec/Trivy, OPA/Sentinel, Infracost.

**Short answer (say this first, ~20–30 sec):** I test in layers. Static checks first — fmt, validate, tflint for provider rules, and Checkov or Trivy for security misconfigurations. Then `terraform test` (1.6+) for module behavior, with plan-mode tests and mock providers so they are fast. Then policy as code on the plan JSON — OPA with conftest, or Sentinel in HCP Terraform — to enforce company rules, and Infracost to show the cost impact in the pull request.

**Detailed explanation (how to explain it to the interviewer):**
- **tflint:** finds invalid instance types, deprecated syntax, unused variables, naming rules. Uses the AWS ruleset plugin.
- **Security scanners:** Checkov, Trivy (tfsec is now part of Trivy). Catch unencrypted EBS/S3, public buckets, `0.0.0.0/0` on SSH, missing logging. Allow skips with a comment and a reason.
- **terraform test (1.6+):** files `*.tftest.hcl` in `tests/`.

```hcl
# tests/vpc.tftest.hcl
variables {
  name       = "test"
  cidr_block = "10.50.0.0/16"
  azs        = ["eu-west-1a", "eu-west-1b"]
}

run "creates_two_private_subnets" {
  command = plan

  assert {
    condition     = length(aws_subnet.private) == 2
    error_message = "Expected one private subnet per AZ."
  }
}
```

  - `command = apply` creates real resources and destroys them after; `mock_provider` (1.7+) avoids cloud calls.
  - Terratest (Go) is the older option for deeper integration tests.
- **Policy as code:**

```bash
terraform plan -out=tfplan
terraform show -json tfplan > plan.json
conftest test plan.json -p policy/
```

  - OPA/Rego rules like "all resources must have `CostCenter` tag", "no instance types bigger than X in dev", "RDS must be Multi-AZ in prod".
  - Sentinel is the HashiCorp option in HCP Terraform/Enterprise with advisory / soft-mandatory / hard-mandatory levels.
- **Infracost:** comments the monthly cost difference on the PR, so reviewers see "+$400/month" before approving.
- **Built-in checks:** `validation`, `precondition`/`postcondition`, and `check` blocks for continuous assertions.

**Likely follow-ups:**
- *Static scan vs plan-based policy?* — Static scans look at code and can miss computed values; plan-based policy sees the final resolved values, so it is more accurate.
- *How do you avoid blocking teams with false positives?* — Start in advisory mode, tune rules, then make critical ones mandatory.

---

### Q146. Terraform vs CloudFormation (and CDK) — which and why?

**Short answer (say this first, ~20–30 sec):** CloudFormation is AWS-native — no state file to manage, AWS handles rollback, and it integrates with StackSets, Service Catalog and Control Tower. Terraform is multi-cloud and multi-provider — AWS, Kubernetes, Helm, Vault, Datadog in one workflow — with a better plan output, modules and a large ecosystem. CDK lets you write CloudFormation in TypeScript or Python. For a hybrid platform like ours I prefer Terraform, but I use CloudFormation where AWS-native features like StackSets for account baselines make more sense.

**Detailed explanation (how to explain it to the interviewer):**

| Point | Terraform | CloudFormation | CDK |
|---|---|---|---|
| Scope | Any provider | AWS only (plus registry extensions) | AWS (synthesizes CloudFormation) |
| State | You manage it (S3 + lock) | Managed by AWS | Managed by AWS |
| Preview | `plan` (detailed) | Change sets | `cdk diff` |
| Rollback | No automatic rollback; partial apply | Automatic rollback | Same as CFN |
| Language | HCL | YAML/JSON | TypeScript, Python, Java, Go, C# |
| New AWS features | Provider usually fast | Sometimes earlier, sometimes later | Same as CFN |
| Multi-account | Providers / assume role / pipelines | StackSets with Organizations | CDK pipelines, StackSets |

- **When I pick Terraform:** hybrid or multi-cloud, need to manage Kubernetes/Helm/Vault/DNS providers too, team already knows HCL, want reusable modules and policy on plan.
- **When I pick CloudFormation:** org-wide guardrails and baselines (StackSets auto-deploy to new accounts), Control Tower customizations, Service Catalog products, or a team that does not want to own state.
- **When CDK:** developer teams who prefer real programming languages, loops and unit tests, and are fully on AWS. Downside: synthesized templates can be large and harder for ops to review.
- **Honest trade-offs:** Terraform state is a responsibility (security, locking). CloudFormation can be slow, stuck in `UPDATE_ROLLBACK_FAILED`, and has resource limits per stack (500).
- Many companies use **both**: CloudFormation/StackSets for the account baseline, Terraform for workloads and platforms.

**Likely follow-ups:**
- *Can Terraform and CloudFormation manage the same resource?* — They should not; one tool must own each resource, otherwise they fight and cause drift.
- *Can Terraform deploy a CloudFormation stack?* — Yes, with `aws_cloudformation_stack` or `aws_cloudformation_stack_set`, which is useful for AWS-only features.

---

### Q147. CloudFormation basics — template sections, intrinsic functions, change sets, rollback behaviour, drift detection, stack policies.

**Short answer (say this first, ~20–30 sec):** A CloudFormation template has sections like Parameters, Mappings, Conditions, Resources and Outputs — only Resources is required. Intrinsic functions like `Ref`, `GetAtt` and `Sub` connect resources. I always use change sets to preview updates, CloudFormation rolls back automatically on failure, drift detection compares real resources with the template, and stack policies protect critical resources from accidental replace or delete during updates.

**Detailed explanation (how to explain it to the interviewer):**
- **Sections:** `AWSTemplateFormatVersion`, `Description`, `Metadata`, `Parameters`, `Rules`, `Mappings`, `Conditions`, `Transform` (for SAM / macros), `Resources` (required), `Outputs`.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  Env:
    Type: String
    AllowedValues: [dev, prod]
Conditions:
  IsProd: !Equals [!Ref Env, prod]
Resources:
  LogsBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      BucketName: !Sub "${AWS::AccountId}-${Env}-logs"
      VersioningConfiguration:
        Status: !If [IsProd, Enabled, Suspended]
Outputs:
  BucketArn:
    Value: !GetAtt LogsBucket.Arn
    Export:
      Name: !Sub "${Env}-LogsBucketArn"
```

- **Intrinsic functions:** `Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::Join`, `Fn::Select`, `Fn::Split`, `Fn::If`, `Fn::Equals`, `Fn::FindInMap`, `Fn::ImportValue`, `Fn::GetAZs`, `Fn::Cidr`, `Fn::Base64`.
- **Change sets:** like `terraform plan`. Show Add / Modify / Remove and whether a modify needs **Replacement**. Create, review, then execute.

```bash
aws cloudformation create-change-set --stack-name core --change-set-name c1 \
  --template-body file://core.yaml --parameters ParameterKey=Env,ParameterValue=prod
aws cloudformation describe-change-set --stack-name core --change-set-name c1
aws cloudformation execute-change-set --stack-name core --change-set-name c1
```

- **Rollback:**
  - Create fails → rollback and delete created resources (or `--on-failure DO_NOTHING` / `--disable-rollback` to keep them for debugging).
  - Update fails → rollback to the last good state. If rollback itself fails → `UPDATE_ROLLBACK_FAILED`; fix the cause and run `continue-update-rollback`, optionally with `--resources-to-skip`.
  - Rollback triggers can watch CloudWatch alarms during and after an update.
  - `DeletionPolicy` (Retain / Snapshot / Delete / RetainExceptOnCreate) and `UpdateReplacePolicy` protect data.
- **Drift detection:** `detect-stack-drift` shows IN_SYNC / MODIFIED / DELETED per resource, with expected vs actual properties. It only reports; you fix by updating the template or reverting. Not every resource type supports it.
- **Stack policy:** JSON that denies actions like `Update:Replace` or `Update:Delete` on chosen resources during stack updates. Once set, anything not allowed is denied; you can override it temporarily for one update. Termination protection is a separate setting that blocks stack deletion.

**Likely follow-ups:**
- *Ref vs GetAtt?* — `Ref` returns the default value (often the ID or name); `GetAtt` returns a specific attribute like an ARN or DNS name.
- *Can you remove a stack policy?* — No, only replace it; to allow all, set a policy that allows `Update:*` on `*`.

---

### Q148. CloudFormation StackSets — self-managed vs service-managed, auto-deployment, deployment options, troubleshooting.

**Short answer (say this first, ~20–30 sec):** StackSets deploy one template to many accounts and regions from a single admin account. With self-managed permissions I create the admin and execution IAM roles myself. With service-managed permissions it uses AWS Organizations, targets OUs, and supports auto-deployment so every new account in the OU automatically gets the stack — that is ideal for baselines like CloudTrail, Config and IAM roles. Deployment options control concurrency, failure tolerance and region order.

**Detailed explanation (how to explain it to the interviewer):**
- **Self-managed:**
  - `AWSCloudFormationStackSetAdministrationRole` in the admin account, `AWSCloudFormationStackSetExecutionRole` in each target account trusting the admin.
  - Target by account IDs; works without Organizations; no auto-deployment.
- **Service-managed:**
  - Enable trusted access with Organizations; run from the management account or a **delegated administrator** account.
  - Target OUs; AWS creates the needed roles.
  - **Auto-deployment:** new account joins OU → stack instances created; account leaves → stack deleted or retained (`RetainStacksOnAccountRemoval`).
- **Deployment options (operation preferences):**
  - `MaxConcurrentCount` / `MaxConcurrentPercentage` — how many accounts at a time.
  - `FailureToleranceCount` / `FailureTolerancePercentage` — how many failures per region before stopping.
  - `RegionConcurrencyType` — SEQUENTIAL or PARALLEL; `RegionOrder` — for example deploy to a canary region first.
  - Concurrency mode: strict vs soft failure tolerance.

```bash
aws cloudformation create-stack-instances --stack-set-name org-baseline \
  --deployment-targets OrganizationalUnitIds=ou-abcd-11111111 \
  --regions eu-west-1 us-east-1 \
  --operation-preferences RegionConcurrencyType=SEQUENTIAL,MaxConcurrentPercentage=25,FailureToleranceCount=1
```

- **Troubleshooting:**
  - Check stack instance status (`CURRENT`, `OUTDATED`, `INOPERABLE`) and its status reason: `list-stack-instances`, `describe-stack-set-operation`.
  - Go to the target account and region and read the stack events — the real error is there.
  - Common causes: execution role missing or wrong trust (self-managed), SCPs denying actions, opt-in region not enabled, service quotas, a resource name already existing, **global resources like IAM roles deployed in many regions** (name conflict — deploy global resources in one region only).
  - Use Retry / update with the same template after fixing; for `INOPERABLE`, delete the stack instance with retain-stacks and recreate.
  - StackSet drift detection also exists for the whole set.

**Likely follow-ups:**
- *Can you use auto-deployment with self-managed?* — No, auto-deployment is only for service-managed StackSets with Organizations.
- *Does a StackSet deploy to the management account?* — With service-managed permissions, targeting OUs does not include the management account; you handle it separately.

---

### Q149. CloudFormation nested stacks vs cross-stack references (Export/ImportValue) vs custom resources.

**Short answer (say this first, ~20–30 sec):** Nested stacks are for reuse and size — a parent stack includes child templates, and they are deployed and updated together as one unit. Cross-stack references with Export and ImportValue connect independent stacks that have different lifecycles, like a network stack and many app stacks. Custom resources are a different thing — they let CloudFormation call a Lambda function to do something that CloudFormation does not support natively.

**Detailed explanation (how to explain it to the interviewer):**
- **Nested stacks:**

```yaml
Resources:
  Network:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://s3.amazonaws.com/acme-cfn/network.yaml
      Parameters:
        Env: !Ref Env
  App:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://s3.amazonaws.com/acme-cfn/app.yaml
      Parameters:
        VpcId: !GetAtt Network.Outputs.VpcId
```

  - Pros: reusable components (like Terraform modules), get around the per-stack resource limit, one change set for the whole tree.
  - Cons: always updated through the root; a failure in one child rolls back all; harder to debug.
  - `aws cloudformation package` uploads local child templates to S3 and rewrites the URLs.
- **Cross-stack references:**

```yaml
# network stack
Outputs:
  VpcId:
    Value: !Ref Vpc
    Export:
      Name: prod-VpcId
# app stack
VpcId: !ImportValue prod-VpcId
```

  - Pros: independent lifecycles and owners.
  - Cons: export names must be unique per account and region; cannot delete or change an export while another stack imports it — this creates tight coupling. Same region only.
  - Alternative: write values to SSM Parameter Store and use `AWS::SSM::Parameter::Value<String>` parameter types — looser coupling.
- **Custom resources:**

```yaml
LookupAmi:
  Type: Custom::AmiLookup
  Properties:
    ServiceToken: !GetAtt AmiLookupFunction.Arn
    OsName: al2023
```

  - Lambda gets Create/Update/Delete events and must send SUCCESS or FAILED to a pre-signed S3 URL (cfnresponse helper). If it never responds, the stack waits until timeout (default up to 1 hour; you can set `ServiceTimeout`).
  - Must handle Delete properly, otherwise stack deletion gets stuck. Make the code idempotent.
  - Uses: seed data, call a third-party API, cleanup S3 bucket before delete. Registry resource types are a more formal alternative.

**Likely follow-ups:**
- *Export is in use and you need to change it?* — Update consumers to stop importing (hardcode or SSM temporarily), then change the export, then switch consumers back.
- *Why is my stack stuck on a custom resource?* — The Lambda did not send a response (crash, timeout, no network to S3); check its CloudWatch logs and fix the response handling.

---

### Q150. Terraform vs Ansible — provisioning vs configuration management; using them together.

**Short answer (say this first, ~20–30 sec):** Terraform is for provisioning — it creates and manages the lifecycle of infrastructure like VPCs, EKS and RDS, and it keeps state. Ansible is for configuration management — installing packages, editing files, managing services inside servers — and it is agentless over SSH without a state file. They work well together: Terraform builds the servers and outputs an inventory, then Ansible configures them.

**Detailed explanation (how to explain it to the interviewer):**

| Point | Terraform | Ansible |
|---|---|---|
| Main job | Provision infrastructure | Configure OS and apps |
| Style | Declarative, desired state | Procedural tasks, mostly idempotent modules |
| State | State file | No state; checks the target each run |
| Lifecycle | Create, update, destroy, plan | Run playbooks; no built-in destroy/plan (check mode exists) |
| Best for | Cloud APIs, immutable infra | Existing servers, on-prem, patching, app config |

- **Using them together:**

```hcl
resource "local_file" "inventory" {
  filename = "${path.module}/inventory.ini"
  content  = templatefile("${path.module}/inventory.tpl", {
    app_ips = aws_instance.app[*].private_ip
  })
}
```

  - Pipeline: `terraform apply` → generate inventory (or use the `aws_ec2` dynamic inventory plugin by tags) → `ansible-playbook -i inventory site.yml`.
  - Better than `remote-exec` because Ansible has idempotent modules, retries, roles and its own reporting.
- **Modern pattern:**
  - Immutable: Packer + Ansible bake AMIs, Terraform deploys them, no configuration on live servers.
  - Kubernetes: Terraform builds the cluster, Helm/Argo CD deploy apps — less need for Ansible.
  - Ansible still very useful for on-prem servers, OS patching, network devices and middleware.
- Overlap: Ansible can create cloud resources and Terraform can run scripts, but each is weak at the other's job — Ansible has no plan or state for cloud resources, and Terraform has no good way to manage files and services inside a VM.

**Likely follow-ups:**
- *Is Ansible idempotent?* — Most modules are, but `shell` and `command` tasks are not unless you add `creates`, `changed_when` or checks.
- *How do you pass Terraform outputs to Ansible?* — `terraform output -json` into extra vars, a generated inventory file, or a dynamic inventory using tags.

