# 01 - Concepts: Infrastructure as Code with Terraform and Ansible

Read this file one concept at a time. Each concept has the same four parts:

- **In simple words** - the idea in 1-3 sentences, often with an analogy
- **How it works** - the important details
- **Example** - real HCL or YAML you can copy
- **Why it matters / how it connects** - where this shows up in real work and interviews

Order: general IaC ideas first, then Terraform, then Ansible, then using them together.

Back to [README.md](README.md)

---

## Table of contents

**Part A - IaC foundations**
- What is Infrastructure as Code
- Declarative vs imperative
- Provisioning vs configuration management
- Mutable vs immutable infrastructure

**Part B - Terraform**
- What is Terraform and how it is built
- HCL basics and file layout
- Providers
- Resources
- Data sources
- Input variables
- Locals
- Outputs
- The core workflow: init, plan, apply, destroy
- Dependency graph and depends_on
- State: why Terraform needs it
- Remote backends
- S3 backend and state locking (use_lockfile)
- State security
- State commands
- Modules
- count vs for_each
- lifecycle meta-arguments
- Workspaces vs separate directories
- Import blocks
- moved blocks
- removed blocks
- Drift detection
- Forcing replacement with -replace
- Expressions, functions, and dynamic blocks
- Provider versions and the lock file
- Terraform in CI/CD
- OIDC for cloud credentials in CI
- Secrets handling in Terraform
- Testing with terraform test
- Terraform vs CloudFormation vs Pulumi vs OpenTofu
- Terraform on bare metal and on-premises

**Part C - Ansible**
- What is Ansible and the agentless architecture
- ansible.cfg and the control node
- Static inventory
- Dynamic inventory
- Ad-hoc commands
- Playbooks, plays, and tasks
- Modules and collections (FQCN)
- Idempotency
- Variables and variable precedence
- Facts
- Registered variables and conditionals
- Loops
- Handlers
- Templates (Jinja2)
- Roles
- Ansible Galaxy and collections
- Ansible Vault
- Check mode and diff mode
- Rolling updates with serial
- Error handling: block, rescue, always
- Tags and limits

**Part D - Using them together**
- Terraform and Ansible together
- Passing data from Terraform to Ansible
- Image baking with Packer (immutable pattern)

---

# Part A - IaC foundations

### What is Infrastructure as Code (IaC)

**In simple words:** IaC means you describe your servers, networks, databases, and settings in text files, and a tool builds them for you. It is like a recipe: anyone with the recipe can cook the same dish again, the same way, every time.

**How it works:**
- You write files (HCL for Terraform, YAML for Ansible) that describe what you want.
- You store the files in Git, so every change has history, review, and an author.
- A tool reads the files and calls APIs (cloud APIs, SSH, hypervisor APIs) to make reality match the files.
- The same files can build dev, test, and production environments that look alike.
- Changes go through pull requests and CI pipelines, like application code.

**Example:** A very small Terraform file that creates a file on your laptop. This is "infrastructure" in the smallest form.

```hcl
resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Infrastructure as Code\n"
}
```

**Why it matters / how it connects:** Manual clicking in a console is slow, error-prone, and not repeatable. IaC gives you speed, consistency, review, audit history, and disaster recovery (rebuild from code). Every later concept in this file is a tool feature that supports this idea.

---

### Declarative vs imperative

**In simple words:** Declarative means you describe the **end result** ("I want 3 servers"). Imperative means you describe the **steps** ("create a server, then another, then another"). Declarative is like telling a taxi driver the address; imperative is like giving turn-by-turn directions.

**How it works:**
- Declarative tools compare the desired state with the current state and work out the steps themselves. Terraform is declarative.
- Imperative tools run your steps in order. A Bash script is imperative.
- If you run a declarative config twice, the second run does nothing because the result already exists.
- If you run a naive imperative script twice, it may create 6 servers instead of 3.
- Ansible is a mix: playbooks are ordered steps (procedural), but each module is declarative (`state: present`).

**Example:** Declarative (Terraform) vs imperative (shell).

```hcl
# Declarative: "there should be 3 files"
resource "local_file" "server" {
  count    = 3
  filename = "${path.module}/server-${count.index}.txt"
  content  = "server ${count.index}\n"
}
```

```bash
# Imperative: "run these steps"
for i in 0 1 2; do
  echo "server $i" > "server-$i.txt"
done
```

**Why it matters / how it connects:** Declarative tools are easier to run again and again safely. This leads to the idea of **idempotency** (see the Ansible part) and **drift detection** (Terraform compares desired vs real).

---

### Provisioning vs configuration management

**In simple words:** Provisioning means **creating** the infrastructure: VMs, networks, load balancers, databases. Configuration management means **setting up what is inside** a server: packages, files, users, services. Provisioning builds the house; configuration management furnishes the rooms.

**How it works:**
- Provisioning tools: Terraform, OpenTofu, CloudFormation, Pulumi, ARM/Bicep.
- Configuration management tools: Ansible, Chef, Puppet, Salt.
- Provisioning talks mostly to cloud or hypervisor APIs.
- Configuration management talks mostly to the operating system (over SSH or WinRM).
- The tools overlap a little (Ansible can create cloud resources; Terraform can run scripts), but each is strongest in its own area.

**Example:** Terraform creates a VM; Ansible installs nginx on it.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
  tags = {
    Role = "web"
  }
}
```

```yaml
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
```

**Why it matters / how it connects:** A very common interview question is "Terraform or Ansible?" The best answer is "both, for different jobs". See Part D.

---

### Mutable vs immutable infrastructure

**In simple words:** Mutable means you change servers in place (patch them, update packages). Immutable means you never change a running server; you build a new one and throw away the old one. Mutable is repairing a car while driving; immutable is swapping to a new car.

**How it works:**
- Mutable: Ansible logs in and updates packages on existing servers. Servers can slowly become different from each other ("configuration drift", "snowflake servers").
- Immutable: you bake a new machine image (for example with Packer) or a new container image, then Terraform or an autoscaling group replaces old instances.
- Containers and Kubernetes push teams towards immutable infrastructure.
- Many teams use both: immutable for app servers, mutable for long-lived systems like databases or bare-metal hosts.

**Example:** Terraform replaces instances when the image changes, which is the immutable pattern.

```hcl
resource "aws_instance" "app" {
  ami           = var.app_ami_id # a new AMI ID means a new instance
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

**Why it matters / how it connects:** Interviewers like to ask how you patch servers. A strong answer mentions both approaches and when to use each.

---

# Part B - Terraform

### What is Terraform and how it is built

**In simple words:** Terraform is a declarative tool from HashiCorp that creates and manages infrastructure from `.tf` files. It is like a universal remote control: one tool, many devices (AWS, Azure, GCP, Kubernetes, vSphere, DNS, GitHub, and more).

**How it works:**
- **Terraform Core** is a single binary. It reads your config, builds a dependency graph, compares it with the state, and makes a plan.
- **Providers** are plugins. Each provider knows how to talk to one API (for example the AWS API).
- **State** is a file that maps your config to real objects (resource IDs).
- Terraform Core talks to providers over RPC. Providers are downloaded during `terraform init`.
- Since version 1.6, Terraform uses the Business Source License (BSL). OpenTofu is the open-source (MPL 2.0) fork.

**Example:** The smallest full project.

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "readme" {
  filename = "${path.module}/README.txt"
  content  = "Managed by Terraform\n"
}
```

**Why it matters / how it connects:** Knowing "Core + providers + state" lets you explain almost any Terraform behaviour in an interview.

---

### HCL basics and file layout

**In simple words:** HCL (HashiCorp Configuration Language) is the language of `.tf` files. It is made of **blocks** with **labels** and **arguments**. Think of a block as a form: the block type is the form name, and the arguments are the fields you fill in.

**How it works:**
- Block syntax: `block_type "label1" "label2" { argument = value }`.
- Terraform loads **all** `.tf` files in a directory together. File names do not matter to Terraform, only to humans.
- Common layout: `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf` (or `versions.tf`), `terraform.tfvars`.
- Types: `string`, `number`, `bool`, `list(...)`, `set(...)`, `map(...)`, `object({...})`, `tuple([...])`.
- Comments: `#` or `//` for one line, `/* ... */` for many lines.
- A directory of `.tf` files is called a **module**. The directory where you run Terraform is the **root module**.

**Example:**

```hcl
# versions.tf
terraform {
  required_version = ">= 1.10"
}

# variables.tf
variable "environment" {
  type    = string
  default = "dev"
}

# main.tf
locals {
  name_prefix = "app-${var.environment}"
}
```

**Why it matters / how it connects:** Every later concept (variables, modules, meta-arguments) is just another block or argument in HCL.

---

### Providers

**In simple words:** A provider is a plugin that teaches Terraform how to talk to one platform. It is like a language translator between Terraform and an API.

**How it works:**
- You declare which providers you need in `required_providers`, with a **source** (`namespace/name`) and a **version constraint**.
- `terraform init` downloads providers from the Terraform Registry (or a mirror) into `.terraform/`.
- A `provider` block configures it: region, credentials source, endpoint, default tags.
- You can have several configurations of the same provider using `alias` (for example two AWS regions).
- Credentials should come from the environment (env vars, profiles, OIDC, instance roles), not from hard-coded values.

**Example:** Two AWS regions with an alias.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
  default_tags {
    tags = {
      ManagedBy = "terraform"
    }
  }
}

provider "aws" {
  alias  = "us"
  region = "us-east-1"
}

resource "aws_s3_bucket" "replica" {
  provider = aws.us
  bucket   = "example-replica-bucket-12345"
}
```

**Why it matters / how it connects:** Providers decide what Terraform can manage. This is why Terraform works for cloud, on-prem, SaaS, and even bare metal. Provider versions are pinned with the lock file (covered later).

---

### Resources

**In simple words:** A resource block describes one real object that Terraform creates and manages, such as a VM, a bucket, or a DNS record. If the provider is a translator, the resource is the sentence you want translated.

**How it works:**
- Syntax: `resource "<TYPE>" "<LOCAL_NAME>" { ... }`. The type starts with the provider name (`aws_`, `docker_`, `local_`).
- The **address** of a resource is `TYPE.NAME`, for example `aws_instance.web`.
- Arguments are inputs you set. Attributes are outputs the provider returns (like `id` or `arn`).
- You refer to another resource with `TYPE.NAME.ATTRIBUTE`. This also creates an automatic dependency.
- Changes are shown as: `+` create, `~` update in place, `-/+` destroy and re-create (replace), `-` destroy.
- Some argument changes can be done in place; others force replacement (the plan says `# forces replacement`).

**Example:** Docker image and container (works locally, no cloud needed).

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name         = "nginx:1.27-alpine"
  keep_locally = true
}

resource "docker_container" "web" {
  name  = "tf-web"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }
}
```

**Why it matters / how it connects:** Resources are the core of Terraform. Meta-arguments like `count`, `for_each`, `lifecycle`, `depends_on`, and `provider` can be added to any resource.

---

### Data sources

**In simple words:** A data source **reads** information that already exists; it does not create anything. It is like looking something up in a phone book instead of adding a new entry.

**How it works:**
- Syntax: `data "<TYPE>" "<NAME>" { ... }`, used as `data.TYPE.NAME.ATTRIBUTE`.
- Data sources are read during `plan` (or during `apply` if they depend on values not known yet).
- Use them to find the latest AMI, an existing VPC, the current account ID, or outputs of another state (`terraform_remote_state`).
- They let you connect Terraform code to things created by other teams or by hand.

**Example:** Find the latest Ubuntu 24.04 AMI and the current AWS account.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

data "aws_caller_identity" "current" {}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  tags = {
    Owner = data.aws_caller_identity.current.account_id
  }
}
```

**Why it matters / how it connects:** Data sources avoid hard-coded IDs. Be careful: `most_recent = true` means a new AMI can appear and cause a replacement on the next plan. Pin versions or use `lifecycle { ignore_changes = [ami] }` when needed.

---

### Input variables

**In simple words:** Variables are the inputs of your Terraform code, like function parameters. The same code can build dev and prod just by changing the inputs.

**How it works:**
- Declare with `variable "name" { type, default, description, validation, sensitive, nullable }`.
- Use with `var.name`.
- Ways to set values (later ones win): default value, environment variables `TF_VAR_name`, `terraform.tfvars`, `terraform.tfvars.json`, `*.auto.tfvars` (alphabetical order), then `-var-file` and `-var` on the command line (in the order given).
- If no value is set and there is no default, Terraform asks for it interactively (or fails in CI with `-input=false`).
- `validation` blocks give friendly errors early.
- `sensitive = true` hides the value in plan output, but it is **still stored in state**.
- Terraform 1.10+ supports `ephemeral = true` on variables: the value is not saved in plan or state (only usable in places that accept ephemeral values).

**Example:**

```hcl
variable "environment" {
  description = "Deployment environment name"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be dev, test, or prod."
  }
}

variable "instance_count" {
  type    = number
  default = 1
}

variable "db_password" {
  type      = string
  sensitive = true
}
```

```hcl
# prod.tfvars
environment    = "prod"
instance_count = 3
```

```bash
terraform plan -var-file=prod.tfvars
export TF_VAR_db_password='use-a-secret-manager-in-real-life'
```

**Why it matters / how it connects:** Variables make code reusable and are the "inputs" of modules. Interviewers often ask about variable precedence and about why `sensitive` does not protect the state file.

---

### Locals

**In simple words:** Locals are named values computed inside your code, like local variables in a program. They help you avoid repeating the same expression many times.

**How it works:**
- Declared in a `locals { }` block (plural), used with `local.name` (singular).
- Can combine variables, resource attributes, and functions.
- Cannot be set from outside (unlike variables).
- Good for naming conventions and common tags.

**Example:**

```hcl
locals {
  name_prefix = "shop-${var.environment}"
  common_tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
    Project     = "shop"
  }
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs-12345"
  tags   = local.common_tags
}
```

**Why it matters / how it connects:** Locals keep code DRY (Don't Repeat Yourself). A common interview question: "What is the difference between a variable and a local?" Answer: variables are inputs from outside; locals are internal computed values.

---

### Outputs

**In simple words:** Outputs are the return values of your Terraform code, like the return value of a function. They print useful information after `apply` and let other code read results.

**How it works:**
- Declared with `output "name" { value = ... }`.
- Shown after `terraform apply`, and with `terraform output` or `terraform output -json`.
- In a child module, outputs are how the parent module reads values (`module.NAME.OUTPUT`).
- Other configurations can read them with the `terraform_remote_state` data source.
- `sensitive = true` hides the value in CLI output, but it is still in state.
- `precondition` blocks can check a value before it is exported.

**Example:**

```hcl
output "web_url" {
  description = "URL of the web container"
  value       = "http://localhost:${docker_container.web.ports[0].external}"
}

output "container_id" {
  value = docker_container.web.id
}
```

```bash
terraform output web_url
terraform output -raw web_url
terraform output -json > outputs.json
```

**Why it matters / how it connects:** Outputs connect modules together, and they are the easiest way to pass data (like IP addresses) from Terraform to Ansible.

---

### The core workflow: init, plan, apply, destroy

**In simple words:** Terraform work is a loop: prepare (`init`), preview (`plan`), do it (`apply`), and clean up (`destroy`) when you no longer need it. It is like a builder who first gets tools, then shows you the drawing, then builds.

**How it works:**
- `terraform init` - downloads providers and modules, configures the backend, creates or checks `.terraform.lock.hcl`. Safe to run many times.
- `terraform fmt` - formats code. `terraform validate` - checks syntax and types (no API calls to real infrastructure).
- `terraform plan` - refreshes state from real infrastructure, compares with config, and shows the changes. It changes nothing.
- `terraform plan -out=tfplan` - saves the plan to a file, so you can apply **exactly** what was reviewed.
- `terraform apply` - creates a plan and asks "yes"; `terraform apply tfplan` applies a saved plan without asking.
- `terraform destroy` - destroys everything in the state (same as `terraform apply -destroy`).
- Useful flags: `-target=ADDRESS` (emergency use only), `-var`, `-var-file`, `-input=false`, `-auto-approve`, `-parallelism=N` (default 10), `-lock-timeout=5m`.
- Exit codes for `plan -detailed-exitcode`: `0` no changes, `1` error, `2` changes present. Very useful in drift checks.

**Example:**

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan          # human-readable review
terraform show -json tfplan    # machine-readable, for policy tools
terraform apply tfplan
terraform destroy
```

**Why it matters / how it connects:** "Plan, review, apply the saved plan" is the safe workflow used in CI/CD. Interviewers often ask what `init` does and why you save the plan.

---

### Dependency graph and depends_on

**In simple words:** Terraform builds a graph of which resources need which other resources, then creates them in the right order and in parallel where possible. It is like a cooking plan: you must boil water before you add pasta, but you can chop vegetables at the same time.

**How it works:**
- **Implicit dependency:** when resource B uses an attribute of resource A (`aws_instance.web.id`), Terraform knows A must come first. This is the preferred way.
- **Explicit dependency:** `depends_on = [A]` is used only when there is a hidden dependency that Terraform cannot see from references (for example an IAM policy that must exist before an app starts using it).
- Destroy happens in reverse order.
- `depends_on` on a module or a data source can make plans less precise (values become "known after apply"), so use it carefully.
- `terraform graph | dot -Tpng > graph.png` draws the graph (needs Graphviz).

**Example:**

```hcl
resource "aws_iam_role_policy" "app_s3" {
  name   = "app-s3"
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.app_s3.json
}

resource "aws_instance" "app" {
  ami                  = data.aws_ami.ubuntu.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.app.name

  # The app reads S3 at boot. No attribute links the instance to the policy,
  # so we tell Terraform about the hidden dependency.
  depends_on = [aws_iam_role_policy.app_s3]
}
```

**Why it matters / how it connects:** Good references make `depends_on` almost never needed. Overusing it is a code smell that interviewers notice.

---

### State: why Terraform needs it

**In simple words:** The state file is Terraform's memory. It records which real object belongs to which resource block in your code. Without it, Terraform would not know that `aws_instance.web` is the instance `i-0abc123`.

**How it works:**
- Stored by default in `terraform.tfstate` (JSON) in the working directory. A backup is kept in `terraform.tfstate.backup`.
- It maps resource addresses to real IDs and stores all known attributes.
- It stores dependency information so Terraform can destroy in the right order even after you delete code.
- It improves performance: Terraform does not have to discover everything from scratch.
- On every plan, Terraform **refreshes**: it reads the real objects and updates its view of them, then compares to config.
- State can contain **secrets in plain text** (database passwords, private keys, tokens).
- Never edit state by hand. Use `terraform state` commands or `import`, `moved`, `removed` blocks.

**Example:** Part of a state file (simplified).

```json
{
  "version": 4,
  "terraform_version": "1.10.5",
  "resources": [
    {
      "mode": "managed",
      "type": "docker_container",
      "name": "web",
      "provider": "provider[\"registry.terraform.io/kreuzwerker/docker\"]",
      "instances": [
        { "attributes": { "id": "4f1c2d...", "name": "tf-web" } }
      ]
    }
  ]
}
```

**Why it matters / how it connects:** Most real Terraform problems are state problems: lost state, locked state, wrong state, secrets in state, or state out of sync with reality (drift). The next concepts all deal with state.

---

### Remote backends

**In simple words:** A backend decides **where** the state file lives. A remote backend keeps it in a shared, safe place (like S3, Azure Blob, GCS, or HCP Terraform) instead of on one laptop. It is like moving a shared document from your desktop to a shared drive.

**How it works:**
- The default backend is `local` (a file on disk).
- Remote backends give: team sharing, locking (one apply at a time), encryption, versioning, and no lost laptops.
- Common backends: `s3`, `azurerm`, `gcs`, `remote`/`cloud` (HCP Terraform), `http`, `pg`, `kubernetes`, `consul`.
- The `backend` block cannot use variables. Use **partial configuration** to pass values at init: `terraform init -backend-config=prod.s3.tfbackend`.
- Changing the backend: run `terraform init -migrate-state` to copy state to the new place.
- Use `terraform init -reconfigure` to change backend settings without migrating.

**Example:** Partial configuration.

```hcl
# backend.tf
terraform {
  backend "s3" {}
}
```

```hcl
# prod.s3.tfbackend
bucket       = "example-tfstate-prod-12345"
key          = "network/terraform.tfstate"
region       = "eu-west-1"
encrypt      = true
use_lockfile = true
```

```bash
terraform init -backend-config=prod.s3.tfbackend
```

**Why it matters / how it connects:** Every team project must use a remote backend with locking. This is a basic interview expectation.

---

### S3 backend and state locking (use_lockfile)

**In simple words:** State locking stops two people (or two pipelines) from changing the same state at the same time. It is like a "do not disturb" sign on a hotel room door.

**How it works:**
- Terraform takes a lock before any operation that can write state (`plan`, `apply`, `destroy`, `import`, `state` commands) and releases it at the end.
- **Terraform 1.10+**: the S3 backend supports **native S3 locking** with `use_lockfile = true`. Terraform writes a lock object `<key>.tflock` next to the state using S3 conditional writes. No DynamoDB table is needed.
- The older method was a DynamoDB table (`dynamodb_table = "..."`). It still works but is **deprecated** and will be removed in a future version.
- During migration you can enable both (`use_lockfile = true` and `dynamodb_table`) and remove DynamoDB later.
- The S3 bucket should have **versioning** (to recover old state), **encryption** (SSE-S3 or SSE-KMS), **Block Public Access**, and a tight bucket policy.
- The IAM role needs `s3:GetObject`, `s3:PutObject`, `s3:ListBucket`, and `s3:DeleteObject` on the `.tflock` object.
- If a lock is stuck (pipeline killed), first make sure nothing is running, then run `terraform force-unlock LOCK_ID`.

**Example:**

```hcl
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    bucket       = "example-tfstate-12345"
    key          = "apps/web/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    kms_key_id   = "alias/terraform-state"
    use_lockfile = true
  }
}
```

The bucket itself (usually created once in a separate "bootstrap" config):

```hcl
resource "aws_s3_bucket" "state" {
  bucket = "example-tfstate-12345"
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Why it matters / how it connects:** "How do you lock state in S3?" is a very common question. Saying "since 1.10, `use_lockfile`; DynamoDB is deprecated" shows you are current.

---

### State security

**In simple words:** The state file can contain passwords and keys in plain text, so you must protect it like a password vault. Anyone who can read the state can read your secrets.

**How it works:**
- `sensitive = true` hides values from CLI output only. The value is still in the state file.
- Protect state with: encryption at rest (KMS), encryption in transit (HTTPS), strict IAM (only CI role and a few admins), bucket versioning, access logging (CloudTrail data events).
- Never commit `*.tfstate` or `*.tfstate.backup` to Git. Add them to `.gitignore`.
- Split state per environment and per component, so access can be limited (prod state readable only by prod pipeline).
- Reduce secrets in state: let the cloud generate and store secrets (for example `manage_master_user_password = true` on RDS stores the password in Secrets Manager), use ephemeral values (1.10+) and write-only arguments (1.11+) where providers support them.
- OpenTofu has built-in client-side state encryption; Terraform relies on the backend's encryption.

**Example:**

```gitignore
# .gitignore for Terraform
.terraform/
*.tfstate
*.tfstate.*
crash.log
*.tfplan
tfplan
*.auto.tfvars
secrets.tfvars
# Do commit .terraform.lock.hcl
```

```hcl
resource "aws_db_instance" "main" {
  identifier                  = "app-db"
  engine                      = "postgres"
  instance_class              = "db.t4g.micro"
  allocated_storage           = 20
  username                    = "appadmin"
  manage_master_user_password = true # password lives in Secrets Manager
  skip_final_snapshot         = true
}
```

**Why it matters / how it connects:** "There is a secret in my state, what do I do?" is a classic scenario question. See 04-Interview-QA.md.

---

### State commands

**In simple words:** `terraform state` commands let you inspect and carefully repair the state without editing JSON by hand. They are surgery tools: powerful, rarely needed, and must be used with care.

**How it works:**
- `terraform state list` - list all resource addresses in state.
- `terraform state show ADDRESS` - show attributes of one resource.
- `terraform state mv OLD NEW` - rename or move an address (prefer `moved` blocks now).
- `terraform state rm ADDRESS` - forget a resource without destroying it (prefer `removed` blocks now).
- `terraform state pull > backup.tfstate` - download current state; `terraform state push` - upload (dangerous).
- `terraform state replace-provider OLD NEW` - change provider source (for example when moving to OpenTofu registry or a fork).
- `terraform show` - show the whole state in readable form.
- Always back up state (`state pull`) before surgery.

**Example:**

```bash
terraform state list
terraform state show docker_container.web
terraform state pull > backup-$(date +%Y%m%d).tfstate
terraform state mv docker_container.web docker_container.frontend
terraform state rm docker_container.frontend
```

**Why it matters / how it connects:** CLI state commands change state immediately and are not reviewed in a pull request. Modern Terraform prefers **config-driven** changes (`import`, `moved`, `removed` blocks) that show up in `plan` and in code review.

---

### Modules

**In simple words:** A module is a reusable package of Terraform code, like a function you can call many times with different inputs. Every directory with `.tf` files is a module.

**How it works:**
- The **root module** is where you run Terraform. **Child modules** are called with a `module` block.
- Inputs are the child's `variable` blocks; outputs are the child's `output` blocks.
- Sources: local path (`./modules/web`), Terraform Registry (`terraform-aws-modules/vpc/aws`), Git (`git::https://...?ref=v1.2.0`), S3, HTTP.
- Always pin versions: `version = "~> 5.0"` for registry modules, `?ref=v1.2.0` (tag) for Git.
- After adding or changing a module source, run `terraform init` (or `terraform get`).
- Resource addresses inside a module look like `module.web.docker_container.this`.
- Good modules: small, focused, documented, with sensible defaults, no hard-coded provider config (the root passes providers).
- `count`, `for_each`, `depends_on`, and `providers` work on module blocks.

**Example:** A local module and two calls.

```hcl
# modules/web/variables.tf
variable "name" {
  type = string
}

variable "external_port" {
  type = number
}

# modules/web/main.tf
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

resource "docker_container" "this" {
  name  = var.name
  image = "nginx:1.27-alpine"
  ports {
    internal = 80
    external = var.external_port
  }
}

# modules/web/outputs.tf
output "url" {
  value = "http://localhost:${var.external_port}"
}
```

```hcl
# root main.tf
module "web_blue" {
  source        = "./modules/web"
  name          = "web-blue"
  external_port = 8081
}

module "web_green" {
  source        = "./modules/web"
  name          = "web-green"
  external_port = 8082
}

output "urls" {
  value = [module.web_blue.url, module.web_green.url]
}
```

**Why it matters / how it connects:** Modules are how teams standardise infrastructure ("every S3 bucket is encrypted"). Interviewers ask how you version, test, and share modules.

---

### count vs for_each

**In simple words:** Both create many copies of a resource. `count` makes a numbered list (0, 1, 2). `for_each` makes a named map ("blue", "green"). With `count`, removing one item in the middle renumbers the others; with `for_each`, every item keeps its own name.

**How it works:**
- `count = N` - addresses are `res[0]`, `res[1]`... Use `count.index` inside.
- `for_each = set or map` - addresses are `res["key"]`. Use `each.key` and `each.value` inside.
- `for_each` needs a map or a set of strings. Convert a list with `toset(var.list)`.
- Keys for `for_each` must be known at plan time (not values that are "known after apply").
- Problem with `count` and a list: removing the first element shifts all indexes, so Terraform destroys and re-creates (or changes) the wrong resources.
- Use `count` for "on/off" switches (`count = var.enabled ? 1 : 0`) or truly identical copies.
- Use `for_each` for anything with an identity (users, buckets, subnets).
- You cannot use both on the same block.

**Example:**

```hcl
variable "users" {
  type    = list(string)
  default = ["alice", "bob", "carol"]
}

# Risky: removing "alice" renumbers bob and carol
resource "local_file" "user_count" {
  count    = length(var.users)
  filename = "${path.module}/count-${var.users[count.index]}.txt"
  content  = var.users[count.index]
}

# Stable: each file keyed by user name
resource "local_file" "user_each" {
  for_each = toset(var.users)
  filename = "${path.module}/each-${each.key}.txt"
  content  = each.value
}

# Map with extra data
variable "buckets" {
  type = map(object({ versioning = bool }))
  default = {
    logs   = { versioning = false }
    backup = { versioning = true }
  }
}

# Optional resource (on/off switch)
variable "create_debug_file" {
  type    = bool
  default = false
}

resource "local_file" "debug" {
  count    = var.create_debug_file ? 1 : 0
  filename = "${path.module}/debug.txt"
  content  = "debug enabled\n"
}
```

**Why it matters / how it connects:** This is one of the most asked Terraform questions. You can move from `count` to `for_each` without destroying anything by using `moved` blocks.

---

### lifecycle meta-arguments

**In simple words:** The `lifecycle` block changes **how** Terraform creates, updates, and destroys a resource. It is like special handling instructions on a parcel: "fragile", "do not open", "replace before removing".

**How it works:**
- `create_before_destroy = true` - when replacement is needed, create the new one first, then destroy the old one. Reduces downtime. Names must be unique, so use `name_prefix` or random suffixes.
- `prevent_destroy = true` - Terraform errors out if a plan would destroy this resource. Protects databases and state buckets. (It does not stop deletion if you remove the whole block from code.)
- `ignore_changes = [attr, ...]` or `all` - ignore changes made outside Terraform to these attributes (for example tags added by another system, or `desired_count` changed by autoscaling).
- `replace_triggered_by = [ref]` - replace this resource when another resource or attribute changes.
- `precondition` and `postcondition` blocks - custom checks with a clear error message.

**Example:**

```hcl
resource "aws_db_instance" "main" {
  identifier                  = "app-db"
  engine                      = "postgres"
  instance_class              = "db.t4g.micro"
  allocated_storage           = 20
  username                    = "appadmin"
  manage_master_user_password = true

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [tags["LastBackupCheck"]]
  }
}

resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = var.app_ami_id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true

    precondition {
      condition     = startswith(var.instance_type, "t3.") || startswith(var.instance_type, "t4g.")
      error_message = "Only t3 or t4g instance types are allowed."
    }
  }
}

resource "terraform_data" "app_version" {
  input = var.app_version
}

resource "aws_instance" "app" {
  ami           = var.app_ami_id
  instance_type = "t3.micro"

  lifecycle {
    replace_triggered_by = [terraform_data.app_version]
  }
}
```

**Why it matters / how it connects:** `prevent_destroy` and `create_before_destroy` come up in the scenario "the plan wants to destroy my database". `ignore_changes` is the usual answer to "another tool keeps changing this attribute".

---

### Workspaces vs separate directories

**In simple words:** Both are ways to have several environments (dev, test, prod). Workspaces keep **one code folder with several state files**. Separate directories keep **one folder (and one state) per environment**. Workspaces are like several save slots in one game; separate directories are like separate games.

**How it works:**
- CLI workspaces: `terraform workspace new dev`, `terraform workspace select prod`, `terraform workspace list`. The current name is `terraform.workspace`.
- With S3, non-default workspace state is stored under `env:/<workspace>/<key>` (prefix configurable with `workspace_key_prefix`).
- Workspaces share the **same backend, same code, same credentials**. Easy to run `apply` in the wrong workspace by mistake.
- Separate directories (for example `envs/dev`, `envs/prod`) each call shared modules with their own `.tfvars`, backend, and credentials. Differences are visible in code. Access can be separated.
- Common recommendation: separate directories (or separate HCP Terraform workspaces / Terragrunt units) for environments with different risk; CLI workspaces for short-lived, identical copies (feature branch environments, testing).
- Note: HCP Terraform "workspaces" are a different, richer concept (each has its own variables, permissions, and runs).

**Example:**

```text
infra/
  modules/
    network/
    app/
  envs/
    dev/
      main.tf          # module "app" { source = "../../modules/app" ... }
      backend.tf       # key = "dev/app.tfstate"
      dev.tfvars
    prod/
      main.tf
      backend.tf       # key = "prod/app.tfstate", different bucket/role
      prod.tfvars
```

```hcl
# Using CLI workspaces (good for short-lived copies)
resource "local_file" "env" {
  filename = "${path.module}/env-${terraform.workspace}.txt"
  content  = "This is ${terraform.workspace}\n"
}
```

**Why it matters / how it connects:** A good interview answer explains the trade-off: workspaces are simple but share everything; separate directories give isolation and clear differences at the cost of some duplication.

---

### Import blocks

**In simple words:** Import brings an existing real resource (created by hand or by another tool) under Terraform management without re-creating it. It is like adding an existing house to your property records.

**How it works:**
- Terraform 1.5+ has the `import` block: `to` (the address in your code) and `id` (the provider-specific ID).
- Import is **planned**: you see it in `terraform plan`, it is reviewed in a pull request, then `apply` writes it to state.
- `terraform plan -generate-config-out=generated.tf` can write the resource configuration for you. Review and clean it up before committing.
- Terraform 1.7+ supports `for_each` inside import blocks to import many resources.
- The older CLI command `terraform import ADDRESS ID` still works but changes state immediately without a plan.
- After import, the plan should show **no changes**. If it shows changes, update the code to match reality (or accept the change on purpose).
- After a successful apply you can delete the import block (keeping it is harmless).

**Example:**

```hcl
import {
  to = aws_s3_bucket.legacy_logs
  id = "legacy-logs-bucket-12345"
}

resource "aws_s3_bucket" "legacy_logs" {
  bucket = "legacy-logs-bucket-12345"
}
```

```hcl
# Import several buckets (Terraform 1.7+)
locals {
  existing_buckets = {
    logs   = "legacy-logs-bucket-12345"
    assets = "legacy-assets-bucket-12345"
  }
}

import {
  for_each = local.existing_buckets
  to       = aws_s3_bucket.legacy[each.key]
  id       = each.value
}

resource "aws_s3_bucket" "legacy" {
  for_each = local.existing_buckets
  bucket   = each.value
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

**Why it matters / how it connects:** Many companies have "ClickOps" resources. Import is how you adopt them safely. It is also the fix when a resource exists but is missing from state ("already exists" errors).

---

### moved blocks

**In simple words:** A `moved` block tells Terraform "this resource got a new name in the code, it is the same real object, do not destroy it". It is like a change-of-address form at the post office.

**How it works:**
- Syntax: `moved { from = OLD_ADDRESS  to = NEW_ADDRESS }` (Terraform 1.1+).
- Use when you rename a resource, move it into a module, or switch from `count` to `for_each`.
- Without it, Terraform would plan **destroy old + create new**, which can delete data.
- The plan shows `has moved to`. It is reviewed in code, unlike `terraform state mv`.
- Keep moved blocks for a while (especially in shared modules) so all users of the module get the move. Remove later when everyone has applied.

**Example:**

```hcl
# Rename
moved {
  from = docker_container.web
  to   = docker_container.frontend
}

# Move into a module
moved {
  from = aws_s3_bucket.logs
  to   = module.logging.aws_s3_bucket.this
}

# count -> for_each
moved {
  from = local_file.user_count[0]
  to   = local_file.user_each["alice"]
}
```

**Why it matters / how it connects:** Refactoring safely is a senior skill. "How do you rename a resource without destroying it?" - answer: `moved` block.

---

### removed blocks

**In simple words:** A `removed` block tells Terraform "stop managing this resource, but do not delete the real thing" (or, if you want, delete it). It is like removing an item from your inventory list while the item stays in the warehouse.

**How it works:**
- Terraform 1.7+.
- `from` is the resource or module address. The resource block must be deleted from code.
- `lifecycle { destroy = false }` - forget it (keep the real object). This replaces `terraform state rm`.
- `lifecycle { destroy = true }` - destroy it (same as just deleting the block, but explicit).
- Useful when handing a resource over to another team's state, or when splitting a large state.

**Example:**

```hcl
removed {
  from = aws_s3_bucket.old_reports

  lifecycle {
    destroy = false
  }
}
```

**Why it matters / how it connects:** Together, `import`, `moved`, and `removed` let you change state through code review instead of risky CLI commands. This is the modern answer to "how do you split a big state file?": `removed` (destroy = false) in the old config and `import` in the new config.

---

### Drift detection

**In simple words:** Drift is when real infrastructure is different from what Terraform expects, usually because someone changed it by hand. Drift detection is finding those differences. It is like checking a building against its blueprint.

**How it works:**
- `terraform plan` always refreshes, so normal plans show drift as unexpected changes.
- `terraform plan -refresh-only` shows **only** what changed outside Terraform, without proposing config changes.
- `terraform apply -refresh-only` accepts the real values into state (it does not change infrastructure). This replaces the deprecated `terraform refresh`.
- Schedule a nightly CI job: `terraform plan -detailed-exitcode`; exit code `2` means drift or pending changes, so send an alert.
- Fixing drift: either **revert** reality by running `apply` (code wins), or **update the code** to match reality (reality wins), or `ignore_changes` if another system owns that attribute.
- Prevent drift: least-privilege console access, read-only humans in prod, policies (SCPs), and "all changes through the pipeline".
- HCP Terraform and other platforms have built-in drift detection.

**Example:**

```bash
terraform plan -refresh-only
terraform plan -detailed-exitcode -input=false -lock=false
echo $?   # 0 = no changes, 1 = error, 2 = changes/drift
```

```yaml
# Nightly drift check (GitHub Actions)
name: drift-check
on:
  schedule:
    - cron: "0 2 * * *"
permissions:
  id-token: write
  contents: read
jobs:
  drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/terraform-readonly
          aws-region: eu-west-1
      - run: terraform init -input=false
      - name: Plan with detailed exit code
        run: |
          set +e
          terraform plan -detailed-exitcode -input=false -lock=false
          code=$?
          if [ "$code" -eq 2 ]; then echo "Drift detected"; exit 1; fi
          exit $code
```

**Why it matters / how it connects:** "Someone changed a security group in the console. What happens?" is a classic question. Answer: the next plan shows drift; decide whether code or reality is correct.

---

### Forcing replacement with -replace

**In simple words:** `-replace` tells Terraform to destroy and re-create one resource even if the code did not change. It is like "turn it off and build a fresh one".

**How it works:**
- `terraform plan -replace=ADDRESS` and `terraform apply -replace=ADDRESS`.
- Use it for a broken VM, a corrupted instance, or to re-run `user_data`.
- It replaces the deprecated `terraform taint` command. The difference: `-replace` is visible in the plan first, while `taint` changed state immediately.
- It respects `create_before_destroy` and `prevent_destroy`.
- For automatic replacement when something else changes, use `lifecycle { replace_triggered_by = [...] }`.

**Example:**

```bash
terraform plan  -replace='docker_container.web'
terraform apply -replace='aws_instance.app["blue"]'
```

**Why it matters / how it connects:** Interviewers ask "what replaced taint?" and "how do you recreate one server?".

---

### Expressions, functions, and dynamic blocks

**In simple words:** Expressions and functions let you compute values (join strings, merge maps, loop over lists). Dynamic blocks generate repeated **nested blocks** (like many `ingress` rules) from a list. They are the "programming" part of HCL.

**How it works:**
- Conditionals: `condition ? true_value : false_value`.
- `for` expressions: `[for s in var.list : upper(s)]` and `{ for k, v in var.map : k => v if v.enabled }`.
- Splat: `aws_instance.web[*].id`.
- Common functions: `length`, `lookup`, `merge`, `concat`, `flatten`, `toset`, `tomap`, `try`, `coalesce`, `format`, `join`, `split`, `replace`, `cidrsubnet`, `file`, `templatefile`, `jsonencode`, `yamldecode`, `base64encode`, `contains`, `keys`, `values`, `zipmap`.
- Test functions interactively with `terraform console`.
- `dynamic "BLOCK_NAME" { for_each = ...  content { ... } }` - the iterator is named after the block (`ingress.value`) unless you set `iterator`.
- Do not overuse dynamic blocks; they make code harder to read.
- Provider-defined functions (1.8+): `provider::NAME::FUNCTION(...)`.

**Example:**

```hcl
variable "ingress_rules" {
  type = list(object({
    port        = number
    cidr_blocks = list(string)
    description = string
  }))
  default = [
    { port = 80, cidr_blocks = ["0.0.0.0/0"], description = "HTTP" },
    { port = 443, cidr_blocks = ["0.0.0.0/0"], description = "HTTPS" },
  ]
}

resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      description = ingress.value.description
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr_blocks
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

locals {
  subnet_cidrs = [for i in range(3) : cidrsubnet("10.0.0.0/16", 8, i)]
  # ["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24"]

  user_data = templatefile("${path.module}/user_data.sh.tftpl", {
    app_port = 8080
  })

  instance_size = var.environment == "prod" ? "t3.large" : "t3.micro"
}
```

**Why it matters / how it connects:** Functions let modules stay flexible. Expect questions like "how do you create many ingress rules?" (dynamic block) and "how do you split a CIDR?" (`cidrsubnet`).

---

### Provider versions and the lock file

**In simple words:** Version constraints say which provider versions are allowed. The lock file (`.terraform.lock.hcl`) records the **exact** version and checksums that were chosen, so everyone and every pipeline uses the same one. It is like `package-lock.json` in Node.js.

**How it works:**
- `required_version` pins the Terraform CLI version range.
- `required_providers` pins provider ranges. Operators: `=`, `!=`, `>`, `>=`, `<`, `<=`, `~>`.
- `~> 5.0` means `>= 5.0, < 6.0`. `~> 5.40.0` means `>= 5.40.0, < 5.41.0`.
- `terraform init` creates or reads `.terraform.lock.hcl`. **Commit it to Git.**
- `terraform init -upgrade` upgrades providers within the constraints and updates the lock file.
- `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64` adds checksums for several operating systems (useful when developers and CI use different OSes).
- The lock file tracks providers only, not modules. Pin modules with `version` or Git `ref`.
- Upgrade providers on purpose (for example a Renovate or Dependabot pull request), read the changelog, and check the plan.

**Example:**

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}
```

```bash
terraform init -upgrade
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
git add .terraform.lock.hcl
```

**Why it matters / how it connects:** "It works on my machine but CI shows different changes" is often a provider version problem. Committing the lock file prevents it.

---

### Terraform in CI/CD

**In simple words:** In a team, nobody runs `terraform apply` from a laptop. A pipeline checks the code, shows the plan in the pull request, and after approval applies the **same** plan. It is like a bank: two people check a large transfer before it goes out.

**How it works:**
- On every pull request:
  1. `terraform fmt -check -recursive` - formatting.
  2. `terraform init -input=false` and `terraform validate` - syntax and types.
  3. `tflint` - linting (deprecated syntax, invalid instance types, naming rules).
  4. `checkov`, `trivy config`, or similar - security and compliance scanning (open security groups, unencrypted buckets).
  5. `terraform plan -out=tfplan` - post the plan summary as a PR comment.
  6. Optional: policy as code on the JSON plan (OPA/Conftest, Sentinel in HCP Terraform).
- After merge (or on approval):
  7. `terraform apply tfplan` - apply the **saved** plan, so what was reviewed is exactly what runs. If the state changed since the plan, Terraform refuses the stale plan, and you plan again.
- Use one pipeline concurrency group per state, so two applies never run at the same time (locking is the second safety net).
- Use `-input=false` everywhere in CI. Use `-lock-timeout=5m` to wait briefly for locks.
- Protect production with manual approval (environments with required reviewers).
- Tools that do this pattern: Atlantis, HCP Terraform, Spacelift, env0, Terramate, or plain GitHub Actions / GitLab CI / Jenkins.
- Treat the saved plan file as sensitive: it can contain secrets.

**Example:** GitHub Actions (plan on PR, apply saved plan on main).

```yaml
name: terraform
on:
  pull_request:
    paths: ["infra/**"]
  push:
    branches: [main]
    paths: ["infra/**"]

permissions:
  id-token: write      # for OIDC
  contents: read
  pull-requests: write # to comment the plan

concurrency:
  group: terraform-prod
  cancel-in-progress: false

defaults:
  run:
    working-directory: infra/envs/prod

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.10.5
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/terraform-plan
          aws-region: eu-west-1
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate
      - uses: terraform-linters/setup-tflint@v4
      - run: tflint --init && tflint
      - name: Checkov
        run: pipx run checkov -d . --quiet
      - run: terraform plan -input=false -lock-timeout=5m -out=tfplan
      - uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: infra/envs/prod/tfplan
          retention-days: 5

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: plan
    runs-on: ubuntu-latest
    environment: production   # requires manual approval
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.10.5
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/terraform-apply
          aws-region: eu-west-1
      - uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: infra/envs/prod
      - run: terraform init -input=false
      - run: terraform apply -input=false tfplan
```

**Why it matters / how it connects:** This is the most common "describe your Terraform workflow" interview question. Mention: lint, scan, plan on PR, review, apply the saved plan, approval for prod, OIDC credentials, locking.

---

### OIDC for cloud credentials in CI

**In simple words:** OIDC (OpenID Connect) lets your CI system get short-lived cloud credentials without storing any long-lived access keys. The CI system shows a signed ID card (a token), and the cloud gives it a temporary pass that expires in about an hour.

**How it works:**
- The CI provider (GitHub Actions, GitLab CI, Azure DevOps, and others) issues a signed JWT for each job.
- In the cloud, you create an **OIDC identity provider** that trusts the CI issuer (for GitHub: `token.actions.githubusercontent.com`).
- You create an IAM role whose **trust policy** only allows tokens with the right `aud` and `sub` claims (for example only the `main` branch of one repository, or one deployment environment).
- The job calls `AssumeRoleWithWebIdentity` (the `configure-aws-credentials` action does it) and gets temporary keys.
- Use separate roles: a read-only role for `plan` on PRs and a write role for `apply` on the protected branch.
- Azure (workload identity federation) and GCP (workload identity federation) work the same way.

**Example:** Terraform that creates the AWS side for GitHub Actions.

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:example-org/infra:environment:production"]
    }
  }
}

resource "aws_iam_role" "terraform_apply" {
  name               = "terraform-apply"
  assume_role_policy = data.aws_iam_policy_document.github_trust.json
}
```

**Why it matters / how it connects:** Leaked static keys in CI are a top cause of cloud breaches. "How does your pipeline authenticate to AWS?" - the best answer is OIDC with least-privilege roles.

---

### Secrets handling in Terraform

**In simple words:** Terraform often needs secrets (DB passwords, API tokens). The goal is: never in Git, as little as possible in state, and always from a secure source. Treat secrets like cash: keep them in a safe, not in your pocket notes.

**How it works:**
- **Never** hard-code secrets in `.tf` or commit secret `.tfvars` files.
- Pass secrets at run time: `TF_VAR_name` env vars from the CI secret store, or read them with data sources from **AWS Secrets Manager / SSM Parameter Store / HashiCorp Vault / Azure Key Vault**.
- Mark variables and outputs `sensitive = true` to hide them in logs. Remember: still stored in state.
- Best: let the platform create and own the secret (RDS `manage_master_user_password`, generated passwords stored directly in Secrets Manager), so Terraform never needs to know it.
- **Ephemeral values (Terraform 1.10+):** `ephemeral = true` on variables and outputs, and `ephemeral` resources (for example reading a secret) are never written to plan or state.
- **Write-only arguments (Terraform 1.11+):** arguments like `password_wo` (with `password_wo_version`) accept an ephemeral value and are not stored in state, when the provider supports them.
- Protect the state and plan files anyway (encryption, IAM, versioning).
- Scan code for secrets in CI (gitleaks, trufflehog) and use pre-commit hooks.

**Example:**

```hcl
# Read an existing secret (the value WILL be stored in state)
data "aws_secretsmanager_secret_version" "api" {
  secret_id = "prod/app/api-key"
}

# Ephemeral resource + write-only argument (not stored in state)
ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/app/db-password"
}

resource "aws_db_instance" "main" {
  identifier          = "app-db"
  engine              = "postgres"
  instance_class      = "db.t4g.micro"
  allocated_storage   = 20
  username            = "appadmin"
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = 1 # increase this number to push a new password
  skip_final_snapshot = true
}
```

**Why it matters / how it connects:** Interviewers check whether you know that `sensitive` does not encrypt state. Knowing ephemeral values and write-only arguments shows current knowledge.

---

### Testing with terraform test

**In simple words:** `terraform test` runs automatic tests for your Terraform modules, written in HCL. It is like unit tests for infrastructure: "if I give these inputs, I expect these results".

**How it works:**
- Terraform 1.6+. Test files end with `.tftest.hcl` and live in the module root or a `tests/` folder.
- Each file has one or more `run` blocks. Each `run` has `command = plan` or `command = apply` (default), optional `variables`, and `assert` blocks.
- `command = apply` creates real resources and **destroys them at the end** of the test file.
- `expect_failures` checks that validation rules fail when they should.
- Terraform 1.7+ supports `mock_provider` and `override_resource` so you can test without real cloud calls.
- Other test layers: `validate` and `tflint` (static), `checkov` (security), `terraform plan` in CI (integration), Terratest (Go) for end-to-end tests, variable `validation` and `check` blocks for runtime assertions.

**Example:**

```hcl
# main.tf (module under test)
variable "name" {
  type = string
  validation {
    condition     = length(var.name) >= 3
    error_message = "name must be at least 3 characters."
  }
}

resource "local_file" "this" {
  filename = "${path.module}/out/${var.name}.txt"
  content  = "hello ${var.name}\n"
}
```

```hcl
# tests/basic.tftest.hcl
variables {
  name = "demo"
}

run "plan_has_correct_filename" {
  command = plan

  assert {
    condition     = local_file.this.filename == "./out/demo.txt"
    error_message = "Unexpected file name."
  }
}

run "short_name_is_rejected" {
  command = plan
  variables {
    name = "ab"
  }
  expect_failures = [var.name]
}

run "apply_writes_content" {
  assert {
    condition     = local_file.this.content == "hello demo\n"
    error_message = "Unexpected content."
  }
}
```

```bash
terraform init
terraform test
```

**Why it matters / how it connects:** "How do you test Terraform?" is a common senior question. A layered answer (static checks, policy scans, `terraform test`, plan review) is the strongest.

---

### Terraform vs CloudFormation vs Pulumi vs OpenTofu

**In simple words:** All four are provisioning tools. Terraform and OpenTofu use HCL and work with many clouds. CloudFormation is AWS-only and managed by AWS. Pulumi uses normal programming languages.

**How it works:**

| Feature | Terraform | OpenTofu | CloudFormation | Pulumi |
|---------|-----------|----------|----------------|--------|
| Language | HCL | HCL (compatible) | YAML/JSON (CDK for code) | TypeScript, Python, Go, C#, Java, YAML |
| Clouds | Multi-cloud + SaaS + on-prem | Same providers | AWS only | Multi-cloud |
| State | You manage (backend) or HCP Terraform | You manage, built-in state encryption | Managed by AWS (stacks) | Pulumi Cloud or self-managed backend |
| License | BSL 1.1 (since 1.6) | MPL 2.0 (open source, Linux Foundation) | AWS service | Apache 2.0 (engine) |
| Rollback | No automatic rollback | No automatic rollback | Automatic rollback on failure | No automatic rollback |
| Drift | `plan` / `-refresh-only` | Same | Drift detection feature | `pulumi refresh` / preview |
| Best for | Multi-cloud, big ecosystem | Teams that need open source | AWS-only shops wanting no state management | Developers who want loops, classes, unit tests in a real language |

- OpenTofu forked from Terraform 1.5. It is mostly compatible; migration is usually `tofu init` on the same code. It adds features like client-side state encryption and early variable evaluation in backend blocks.
- AWS CDK and CDK for Terraform generate CloudFormation or Terraform JSON from real code.

**Example:** The same S3 bucket in CloudFormation YAML and in Terraform.

```yaml
# CloudFormation
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  LogsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: example-logs-bucket-12345
```

```hcl
# Terraform / OpenTofu
resource "aws_s3_bucket" "logs" {
  bucket = "example-logs-bucket-12345"
}
```

**Why it matters / how it connects:** Interviewers want a balanced answer with trade-offs, not "Terraform is best". Know the license change and OpenTofu.

---

### Terraform on bare metal and on-premises

**In simple words:** Terraform is not only for public cloud. Any system with an API can have a provider: VMware vSphere, Proxmox, OpenStack, bare-metal provisioners like MAAS, DNS servers, load balancers, and network devices. If it has an API, Terraform can usually manage it.

**How it works:**
- **vSphere** (`hashicorp/vsphere`): create VMs from templates, folders, resource pools, port groups.
- **MAAS** (`canonical/maas`): Metal as a Service; allocate and deploy OS images onto physical servers using PXE boot and IPMI/Redfish power control.
- **Other on-prem providers:** Proxmox (`bpg/proxmox`), OpenStack, Nutanix, Libvirt, F5 BIG-IP, Infoblox, NetBox, Kubernetes, Helm, Vault, PowerDNS.
- **DNS** (`hashicorp/dns`): create records on servers that support RFC 2136 dynamic updates (BIND, Windows DNS with secure updates disabled, and others) using TSIG keys.
- Terraform creates the machine and DNS record; Ansible then configures the OS (this split is very common on-prem).
- State backend on-prem: S3-compatible storage (MinIO, Ceph RGW with `use_path_style` and custom `endpoints`), PostgreSQL (`pg` backend), Consul, or GitLab-managed state (`http` backend).
- Watch out: on-prem APIs are often slower and less "idempotent"; use timeouts, lower `-parallelism`, and pin provider versions.

**Example:** vSphere VM from a template plus a DNS record.

```hcl
terraform {
  required_providers {
    vsphere = {
      source  = "hashicorp/vsphere"
      version = "~> 2.10"
    }
    dns = {
      source  = "hashicorp/dns"
      version = "~> 3.4"
    }
  }
}

provider "vsphere" {
  vsphere_server = var.vsphere_server
  user           = var.vsphere_user
  password       = var.vsphere_password
}

provider "dns" {
  update {
    server        = "10.0.0.53"
    key_name      = "terraform."
    key_algorithm = "hmac-sha256"
    key_secret    = var.tsig_secret
  }
}

data "vsphere_datacenter" "dc" {
  name = "dc1"
}

data "vsphere_datastore" "ds" {
  name          = "datastore1"
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_compute_cluster" "cluster" {
  name          = "cluster1"
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_network" "net" {
  name          = "VM Network"
  datacenter_id = data.vsphere_datacenter.dc.id
}

data "vsphere_virtual_machine" "template" {
  name          = "ubuntu-24.04-template"
  datacenter_id = data.vsphere_datacenter.dc.id
}

resource "vsphere_virtual_machine" "web" {
  name             = "web01"
  resource_pool_id = data.vsphere_compute_cluster.cluster.resource_pool_id
  datastore_id     = data.vsphere_datastore.ds.id
  num_cpus         = 2
  memory           = 4096
  guest_id         = data.vsphere_virtual_machine.template.guest_id

  network_interface {
    network_id = data.vsphere_network.net.id
  }

  disk {
    label = "disk0"
    size  = data.vsphere_virtual_machine.template.disks[0].size
  }

  clone {
    template_uuid = data.vsphere_virtual_machine.template.id
    customize {
      linux_options {
        host_name = "web01"
        domain    = "lab.example.internal"
      }
      network_interface {
        ipv4_address = "10.0.10.21"
        ipv4_netmask = 24
      }
      ipv4_gateway = "10.0.10.1"
    }
  }
}

resource "dns_a_record_set" "web" {
  zone      = "lab.example.internal."
  name      = "web01"
  addresses = ["10.0.10.21"]
  ttl       = 300
}
```

MAAS (physical server) example:

```hcl
terraform {
  required_providers {
    maas = {
      source  = "canonical/maas"
      version = "~> 2.4"
    }
  }
}

provider "maas" {
  api_url = "http://maas.lab.example.internal:5240/MAAS"
  api_key = var.maas_api_key
}

resource "maas_instance" "db" {
  allocate_params {
    hostname = "db01"
  }
  deploy_params {
    distro_series = "noble"
  }
}
```

**Why it matters / how it connects:** Many companies still run data centres. Showing you can use the same IaC workflow on-prem (and know the DNS/MAAS/vSphere providers) is a strong point in interviews.

---

# Part C - Ansible

### What is Ansible and the agentless architecture

**In simple words:** Ansible is a tool that connects to your servers (usually over SSH) and makes them match the configuration you describe in YAML. It is **agentless**: you do not install any special software on the servers. It is like a remote helper who logs in, does the work, and leaves.

**How it works:**
- **Control node:** the machine where Ansible is installed (Linux, macOS, or WSL on Windows). Needs Python.
- **Managed nodes:** the servers. They need SSH and Python (for most modules). Windows hosts use WinRM or SSH and PowerShell.
- For each task, Ansible copies a small module (Python code) to the node over SSH, runs it, gets JSON back, and deletes it.
- **Push model:** the control node pushes changes. (Puppet and Chef traditionally use a pull model with agents. `ansible-pull` exists for pull mode.)
- Connection plugins: `ssh` (default), `local`, `winrm`, `psrp`, `community.docker.docker`, `kubernetes.core.kubectl`, `network_cli` for network devices.
- Parallelism is controlled by `forks` (default 5).
- `ansible` (the community package) = `ansible-core` (engine + `ansible.builtin`) + many collections.

**Example:** Architecture in text form.

```text
 Control node (ansible-core, inventory, playbooks)
      |  SSH (port 22), forks = 5 in parallel
      +-------------------+-------------------+
      v                   v                   v
   web1 (python3)      web2 (python3)      db1 (python3)
   module runs, returns JSON, temp files removed
```

**Why it matters / how it connects:** "Agentless" is the first thing interviewers expect you to say. Benefits: nothing to install or patch on nodes, uses existing SSH security. Trade-offs: needs SSH access and can be slower at very large scale.

---

### ansible.cfg and the control node

**In simple words:** `ansible.cfg` is the settings file for Ansible: where the inventory is, which user to log in as, how many hosts at once. It is like the preferences menu of an app.

**How it works:**
- Ansible looks for config in this order (first found wins): `ANSIBLE_CONFIG` env var, `./ansible.cfg` (current directory), `~/.ansible.cfg`, `/etc/ansible/ansible.cfg`.
- Ansible ignores `ansible.cfg` in a world-writable current directory for security.
- Common settings: `inventory`, `remote_user`, `forks`, `host_key_checking`, `roles_path`, `collections_path`, `stdout_callback`, `pipelining`.
- `ansible-config dump --only-changed` shows what you changed.
- `pipelining = True` makes runs faster (fewer SSH operations); requires `requiretty` to be disabled in sudoers.

**Example:**

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
forks = 20
host_key_checking = True
roles_path = ./roles
stdout_callback = default
callback_result_format = yaml
interpreter_python = auto_silent

[ssh_connection]
pipelining = True
```

**Why it matters / how it connects:** Many "it works for me but not in CI" problems are caused by a different `ansible.cfg` being loaded. `ansible --version` shows which config file is used.

---

### Static inventory

**In simple words:** The inventory is the list of servers Ansible manages, put into groups. A static inventory is a file you write by hand. It is like a phone book of your servers.

**How it works:**
- Formats: INI or YAML.
- Hosts can be in many groups. Groups can contain groups (`:children` in INI, `children:` in YAML).
- Two built-in groups: `all` and `ungrouped`.
- Host variables: `ansible_host`, `ansible_user`, `ansible_port`, `ansible_connection`, `ansible_python_interpreter`, `ansible_become`.
- Put variables in `group_vars/<group>.yml` and `host_vars/<host>.yml` next to the inventory or playbook, not inside the inventory file.
- Check with `ansible-inventory -i inventory.ini --graph` or `--list`.
- Host patterns: `web`, `web:db` (union), `web:&prod` (intersection), `web:!web3` (exclude), `web[0:1]`.

**Example:**

```ini
# inventory.ini
[web]
web1 ansible_host=10.0.10.21
web2 ansible_host=10.0.10.22

[db]
db1 ansible_host=10.0.10.31

[prod:children]
web
db

[all:vars]
ansible_user=ubuntu
```

```yaml
# inventory.yml (same thing in YAML)
all:
  vars:
    ansible_user: ubuntu
  children:
    prod:
      children:
        web:
          hosts:
            web1:
              ansible_host: 10.0.10.21
            web2:
              ansible_host: 10.0.10.22
        db:
          hosts:
            db1:
              ansible_host: 10.0.10.31
```

**Why it matters / how it connects:** Groups are how you target the right servers and assign the right variables. Good grouping (by role, by environment, by location) keeps playbooks simple.

---

### Dynamic inventory

**In simple words:** A dynamic inventory asks a system (AWS, Azure, VMware, NetBox) for the current list of servers every time Ansible runs. It is like a live contact list that updates itself, instead of a printed phone book.

**How it works:**
- Uses **inventory plugins** (modern way), configured with a YAML file. Old-style executable scripts still work but are legacy.
- The YAML file name must end with what the plugin expects, for example `*.aws_ec2.yml` for `amazon.aws.aws_ec2`.
- `keyed_groups` create groups from tags or attributes (for example tag `Role=web` becomes group `role_web`).
- `filters` limit which hosts are included; `compose` sets variables like `ansible_host`.
- Other plugins: `azure.azcollection.azure_rm`, `google.cloud.gcp_compute`, `community.vmware.vmware_vm_inventory`, `netbox.netbox.nb_inventory`, `kubernetes.core.k8s`, `constructed`.
- Enable plugins with `enable_plugins` in `ansible.cfg` if needed.

**Example:**

```yaml
# inventory/prod.aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - eu-west-1
filters:
  instance-state-name: running
  tag:Environment: prod
keyed_groups:
  - key: tags.Role
    prefix: role
hostnames:
  - private-ip-address
compose:
  ansible_host: private_ip_address
```

```bash
ansible-galaxy collection install amazon.aws
ansible-inventory -i inventory/prod.aws_ec2.yml --graph
ansible-playbook -i inventory/prod.aws_ec2.yml site.yml --limit role_web
```

**Why it matters / how it connects:** In the cloud, IPs change and autoscaling adds servers. Dynamic inventory plus tags set by Terraform is the cleanest way to connect Terraform and Ansible.

---

### Ad-hoc commands

**In simple words:** An ad-hoc command runs one Ansible module on many servers from the command line, without writing a playbook. It is like a quick one-line text message instead of a full letter.

**How it works:**
- Syntax: `ansible <pattern> -i <inventory> -m <module> -a "<arguments>" [options]`.
- Default module is `ansible.builtin.command`.
- `-b` (become) runs with sudo. `-K` asks for the sudo password. `-u` sets the user. `-f` sets forks. `--limit` narrows hosts.
- Good for quick checks and one-time actions: ping, uptime, restart a service, copy a file, gather facts.
- For anything you repeat, write a playbook (it is reviewable and versioned).

**Example:**

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible web -i inventory.ini -a "uptime"
ansible web -i inventory.ini -b -m ansible.builtin.apt -a "name=nginx state=present update_cache=true"
ansible web -i inventory.ini -b -m ansible.builtin.service -a "name=nginx state=restarted"
ansible db1 -i inventory.ini -m ansible.builtin.setup -a "filter=ansible_distribution*"
ansible all -i inventory.ini -m ansible.builtin.raw -a "apt-get install -y python3" -b
```

**Why it matters / how it connects:** Ad-hoc commands are the fastest way to test connectivity and inventory. The `raw` module is useful for bootstrapping hosts that do not have Python yet.

---

### Playbooks, plays, and tasks

**In simple words:** A playbook is a YAML file with one or more **plays**. Each play maps a group of hosts to a list of **tasks**. Each task calls one module. It is like a script for a theatre play: who is on stage (hosts) and what they do (tasks).

**How it works:**
- Structure: playbook -> plays -> tasks (plus handlers, vars, roles).
- Tasks run **in order**, one task on all hosts (in parallel by `forks`), then the next task (default `linear` strategy).
- If a task fails on a host, that host stops; other hosts continue (unless `any_errors_fatal` or `max_fail_percentage` stops the play).
- `become: true` uses privilege escalation (sudo by default).
- `gather_facts: true` (default) runs the `setup` module first.
- Every task should have a `name`; it appears in the output.
- Run with `ansible-playbook -i inventory site.yml`. Check syntax with `--syntax-check`. Lint with `ansible-lint`.
- Output status per task: `ok` (already correct), `changed`, `failed`, `skipped`, `unreachable`. The final **PLAY RECAP** sums them.

**Example:**

```yaml
# site.yml
- name: Configure web servers
  hosts: web
  become: true
  vars:
    nginx_port: 80
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Ensure nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

- name: Configure database servers
  hosts: db
  become: true
  tasks:
    - name: Install PostgreSQL
      ansible.builtin.apt:
        name: postgresql
        state: present
        update_cache: true
```

**Why it matters / how it connects:** Playbooks are the main unit of Ansible work. Interviewers often ask you to write a small one on a whiteboard (install a package, copy a config, restart on change).

---

### Modules and collections (FQCN)

**In simple words:** A module is a small program that does one job, like install a package or copy a file. Modules are grouped into **collections**. FQCN (Fully Qualified Collection Name) is the full name of a module, like `ansible.builtin.copy`.

**How it works:**
- Key `ansible.builtin` modules: `package`, `apt`, `dnf`, `service`, `systemd_service`, `copy`, `template`, `file`, `lineinfile`, `blockinfile`, `user`, `group`, `command`, `shell`, `raw`, `script`, `get_url`, `unarchive`, `git`, `uri`, `stat`, `debug`, `assert`, `set_fact`, `include_tasks`, `import_tasks`, `include_role`, `wait_for`, `reboot`, `cron`.
- Popular collections: `community.general`, `ansible.posix` (`authorized_key`, `sysctl`, `firewalld`), `community.docker`, `kubernetes.core`, `amazon.aws`, `community.mysql`, `community.postgresql`.
- Always use FQCN in playbooks; it avoids name clashes and `ansible-lint` requires it.
- Read docs offline: `ansible-doc ansible.builtin.copy`, list: `ansible-doc -l`.
- Prefer a specific module over `command`/`shell`. Specific modules are idempotent; shell commands are not (unless you add `creates`, `removes`, or `changed_when`).

**Example:**

```yaml
- name: Create app user
  ansible.builtin.user:
    name: app
    shell: /bin/bash
    create_home: true

- name: Add authorized key
  ansible.posix.authorized_key:
    user: app
    key: "{{ lookup('ansible.builtin.file', 'files/app.pub') }}"

- name: Set a kernel parameter
  ansible.posix.sysctl:
    name: vm.swappiness
    value: "10"
    state: present
    reload: true
```

**Why it matters / how it connects:** Knowing the right module is the difference between a clean idempotent playbook and a fragile shell script in YAML.

---

### Idempotency

**In simple words:** Idempotent means running the same thing many times gives the same result as running it once. The first run changes things; the second run reports "ok" and changes nothing. It is like pressing a lift button: pressing it five times does not call five lifts.

**How it works:**
- Most modules check current state first and act only if needed (`state: present` installs only if missing).
- `command` and `shell` always report `changed` and always run, because Ansible cannot know what they do.
- Make command tasks idempotent with:
  - `creates: /path` or `removes: /path` (skip if the file exists / does not exist),
  - `changed_when:` (decide what counts as a change),
  - `failed_when:` (decide what counts as failure),
  - a check task first (`stat`, `register`) plus `when:`.
- Test idempotency: run the playbook twice; the second run should show `changed=0`. Molecule does this automatically ("idempotence" step).
- Avoid `lineinfile` with weak regex, `get_url` to `/tmp` without checksum, and `shell: echo >> file` (appends every run).

**Example:**

```yaml
# Not idempotent: appends a line every run
- name: Bad - add line
  ansible.builtin.shell: echo "vm.swappiness=10" >> /etc/sysctl.conf

# Idempotent: ensures the line exists exactly once
- name: Good - ensure line
  ansible.builtin.lineinfile:
    path: /etc/sysctl.conf
    regexp: '^vm\.swappiness='
    line: "vm.swappiness=10"

# Command made idempotent with creates
- name: Initialise application database once
  ansible.builtin.command: /opt/app/bin/init-db
  args:
    creates: /opt/app/.db_initialised

# Read-only command never reports changed
- name: Check app version
  ansible.builtin.command: /opt/app/bin/app --version
  register: app_version
  changed_when: false
```

**Why it matters / how it connects:** Idempotency is the most important Ansible concept for interviews. A non-idempotent playbook is not safe to run again, which breaks the whole point of configuration management.

---

### Variables and variable precedence

**In simple words:** Variables let one playbook work for many servers and environments. Because a variable can be set in many places, Ansible has a fixed **precedence** order to decide which value wins. Think of it like rules in a family: a general house rule (role default) is overridden by a parent's rule, and the most specific, latest instruction (extra vars) always wins.

**How it works:**
- Variables can be set in: role defaults, inventory, `group_vars`, `host_vars`, facts, play `vars`, `vars_files`, role `vars`, block/task `vars`, `include_vars`, `set_fact`, `register`, role params, and extra vars (`-e`).
- Simplified precedence, **lowest to highest** (22 levels in the official docs):
  1. Role `defaults/main.yml` (lowest - meant to be overridden)
  2. Inventory `group_vars/all`, then `group_vars/<group>`
  3. Inventory `host_vars/<host>`
  4. Host facts
  5. Play `vars`, `vars_prompt`, `vars_files`
  6. Role `vars/main.yml`
  7. Block `vars`, then task `vars`
  8. `include_vars`
  9. `set_fact` and registered variables
  10. Role and include parameters
  11. Extra vars `-e` (highest - always wins)
- Rule of thumb: put **defaults** in role `defaults/`, put **environment differences** in `group_vars/`, use **host_vars** for single-host exceptions, use `-e` only for one-off overrides.
- Child groups override parent groups; for groups at the same level, alphabetical order decides (or `ansible_group_priority`).
- Use `ansible-inventory --host web1` or the `debug` module to see the final value.
- Variables are rendered with Jinja2: `"{{ var_name }}"`. Values starting with `{{` must be quoted in YAML.

**Example:**

```text
project/
  inventory.ini
  group_vars/
    all.yml        # nginx_port: 80
    web.yml        # nginx_worker_processes: 4
  host_vars/
    web1.yml       # nginx_port: 8080 (only web1)
  roles/nginx/defaults/main.yml   # nginx_port: 80, nginx_worker_processes: auto
  site.yml
```

```yaml
- name: Show the final value
  hosts: web
  tasks:
    - name: Print nginx_port
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} uses port {{ nginx_port }}"
```

```bash
ansible-playbook -i inventory.ini site.yml -e nginx_port=9090   # wins everywhere
```

**Why it matters / how it connects:** "Why is my variable not taking effect?" is almost always a precedence problem. Common trap: putting a value in role `vars/` (high priority) and then wondering why `group_vars` cannot override it.

---

### Facts

**In simple words:** Facts are information Ansible collects about each server at the start of a play: OS, IP addresses, memory, CPUs, disks. It is like a doctor checking your height and weight before treatment.

**How it works:**
- Collected by the `setup` module when `gather_facts: true` (default).
- Access with `ansible_facts['distribution']` (preferred) or the older injected names like `ansible_distribution`.
- Turn off with `gather_facts: false` to speed up plays that do not need facts. Use `gather_subset` to collect only some.
- **Custom (local) facts:** put `.fact` files (INI/JSON, or executable scripts returning JSON) in `/etc/ansible/facts.d/` on the node; they appear under `ansible_local`.
- **Fact caching** (`fact_caching = jsonfile` or `redis`) reuses facts between runs and allows `gathering = smart`.
- `hostvars['db1']['ansible_facts']['default_ipv4']['address']` reads facts of another host.

**Example:**

```yaml
- name: Use facts
  hosts: all
  gather_facts: true
  tasks:
    - name: Install packages with the right package manager
      ansible.builtin.package:
        name: htop
        state: present
      become: true

    - name: Only on Debian family
      ansible.builtin.debug:
        msg: "Debian-like host with {{ ansible_facts['memtotal_mb'] }} MB RAM"
      when: ansible_facts['os_family'] == "Debian"
```

**Why it matters / how it connects:** Facts make playbooks portable across distributions and let templates use real values (like the server IP or CPU count).

---

### Registered variables and conditionals

**In simple words:** `register` saves the result of a task into a variable. `when` runs a task only if a condition is true. Together they let a playbook make decisions, like "if the file is missing, create it".

**How it works:**
- `register: result` stores `rc`, `stdout`, `stdout_lines`, `stderr`, `changed`, `failed`, and module-specific keys.
- `when:` takes a raw Jinja2 expression (no `{{ }}` needed).
- Tests: `is defined`, `is undefined`, `is succeeded`, `is failed`, `is changed`, `is skipped`.
- `assert` module checks conditions and fails with a clear message.

**Example:**

```yaml
- name: Check if config exists
  ansible.builtin.stat:
    path: /etc/myapp/config.yml
  register: cfg

- name: Create default config
  ansible.builtin.copy:
    src: files/default-config.yml
    dest: /etc/myapp/config.yml
    mode: "0644"
  when: not cfg.stat.exists

- name: Make sure we run on a supported OS
  ansible.builtin.assert:
    that:
      - ansible_facts['distribution'] in ['Ubuntu', 'Debian']
    fail_msg: "Unsupported OS"
```

**Why it matters / how it connects:** This is how you build safe, idempotent logic around things that have no dedicated module.

---

### Loops

**In simple words:** Loops repeat one task for many items, like installing many packages or creating many users.

**How it works:**
- `loop:` is the modern keyword (older `with_items`, `with_dict` still work).
- The current item is `item` (rename with `loop_control: { loop_var: user }`).
- `loop_control: { label: "{{ item.name }}" }` keeps the output short.
- For packages, pass a list directly to `name:` instead of looping. It is faster (one transaction).
- Loop over dicts with `dict2items`.

**Example:**

```yaml
- name: Install packages in one transaction (better than a loop)
  ansible.builtin.apt:
    name: [git, curl, htop]
    state: present

- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    append: true
  loop:
    - { name: deploy, groups: "sudo" }
    - { name: monitor, groups: "adm" }
  loop_control:
    label: "{{ item.name }}"
```

**Why it matters / how it connects:** Loops plus variables keep playbooks short. Knowing that package modules accept a list is a small detail that shows experience.

---

### Handlers

**In simple words:** A handler is a task that runs **only when notified** by another task that made a change. The classic case: restart nginx only if its config file changed. It is like a doorbell: it rings only when someone presses it.

**How it works:**
- Tasks use `notify: <handler name>` (or a `listen` topic).
- Handlers run **once**, at the **end of the play** (after all tasks), even if notified many times.
- They run in the order they are **defined** in the `handlers` section, not the order they were notified.
- If a task reports `ok` (no change), the handler is not notified.
- `ansible.builtin.meta: flush_handlers` runs pending handlers immediately (useful before a health check).
- If the play fails after notification, handlers do not run by default; use `--force-handlers` or `force_handlers: true`.
- Prefer `reloaded` over `restarted` when the service supports it, and validate config first (`validate:` option on `template`/`copy`).

**Example:**

```yaml
- name: Configure nginx
  hosts: web
  become: true
  tasks:
    - name: Deploy nginx config
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: "0644"
        validate: nginx -t -c %s
      notify: Reload nginx

    - name: Deploy site config
      ansible.builtin.template:
        src: templates/site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: "0644"
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

**Why it matters / how it connects:** Handlers prevent needless restarts (less downtime) and are a favourite interview topic ("two tasks notify the same handler; how many times does it run?" - once).

---

### Templates (Jinja2)

**In simple words:** A template is a config file with placeholders. Ansible fills in the placeholders with variables and facts for each host, then copies the result to the server. It is like a form letter: same text, different name and address for each person.

**How it works:**
- Template files usually end with `.j2` and live in `templates/`.
- The `ansible.builtin.template` module renders on the control node and copies the result.
- Jinja2 syntax: `{{ variable }}` prints, `{% if %}`, `{% for %}` for logic, `{# comment #}`.
- Filters change values: `default('x')`, `upper`, `join(',')`, `to_nice_yaml`, `to_json`, `int`, `bool`, `regex_replace`, `b64encode`, `ipaddr` (from `ansible.utils`).
- Add `{{ ansible_managed }}` at the top so people know not to edit by hand.
- Use `validate:` to test the rendered file before it replaces the real one.

**Example:**

```jinja
{# templates/site.conf.j2 #}
# {{ ansible_managed }}
upstream app_backend {
{% for host in groups['app'] %}
    server {{ hostvars[host]['ansible_facts']['default_ipv4']['address'] }}:{{ app_port | default(8080) }};
{% endfor %}
}

server {
    listen {{ nginx_port }};
    server_name {{ server_name | default(inventory_hostname) }};

    location / {
        proxy_pass http://app_backend;
    }
{% if enable_status_page | default(false) %}
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
{% endif %}
}
```

```yaml
- name: Render site config
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/conf.d/site.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx
```

**Why it matters / how it connects:** Templates plus handlers is the most common real Ansible pattern. Note: the loop over `groups['app']` needs facts from app hosts, so gather facts for them first (or use fact caching).

---

### Roles

**In simple words:** A role is a standard folder structure that packages tasks, handlers, templates, files, and variables for one job (for example "nginx" or "postgresql"). It is the Ansible version of a Terraform module: reusable and shareable.

**How it works:**
- Create a skeleton with `ansible-galaxy role init roles/nginx`.
- Standard folders (each uses `main.yml` as the entry point):
  - `tasks/` - main list of tasks
  - `handlers/` - handlers
  - `templates/` - Jinja2 templates (found automatically by `template` in the role)
  - `files/` - static files for `copy`
  - `defaults/` - default variables (lowest precedence, meant to be overridden)
  - `vars/` - role variables (high precedence, for internal constants)
  - `meta/` - dependencies and Galaxy info
  - `tests/`, `README.md`
- Use roles with `roles:` in a play, or dynamically with `include_role` / statically with `import_role` in tasks.
- `roles:` run before `tasks:` in a play (after `pre_tasks`).
- Test roles with **Molecule** (create a container, converge, check idempotence, verify, destroy).

**Example:**

```text
roles/nginx/
  defaults/main.yml
  handlers/main.yml
  tasks/main.yml
  templates/site.conf.j2
  meta/main.yml
```

```yaml
# roles/nginx/defaults/main.yml
nginx_port: 80
nginx_site_name: default
```

```yaml
# roles/nginx/tasks/main.yml
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Deploy site
  ansible.builtin.template:
    src: site.conf.j2
    dest: "/etc/nginx/conf.d/{{ nginx_site_name }}.conf"
    mode: "0644"
  notify: Reload nginx

- name: Start nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

```yaml
# roles/nginx/handlers/main.yml
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

```yaml
# site.yml
- name: Web tier
  hosts: web
  become: true
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
```

**Why it matters / how it connects:** Roles make Ansible code reusable and testable across teams. Interviewers ask about the folder structure and the difference between `defaults` and `vars`.

---

### Ansible Galaxy and collections

**In simple words:** Ansible Galaxy is a public hub where people share roles and collections. A collection is a bundle of modules, plugins, and roles. It is like an app store for Ansible content.

**How it works:**
- Install a role: `ansible-galaxy role install geerlingguy.docker`.
- Install a collection: `ansible-galaxy collection install community.general`.
- Pin everything in `requirements.yml` and install with `ansible-galaxy install -r requirements.yml` (installs roles and collections).
- Pin versions for repeatable builds. Review third-party content before using it in production (it runs as root on your servers).
- Companies often host a private Automation Hub or Git repositories for internal roles/collections.
- Execution Environments (container images built with `ansible-builder`) bundle ansible-core, collections, and Python dependencies for consistent runs in CI or AWX/Automation Controller.

**Example:**

```yaml
# requirements.yml
collections:
  - name: community.general
    version: ">=9.0.0,<11.0.0"
  - name: community.docker
    version: ">=3.10.0"
  - name: ansible.posix
roles:
  - name: geerlingguy.docker
    version: "7.4.1"
  - name: internal_base
    src: git+https://git.example.com/infra/ansible-role-base.git
    version: v1.3.0
```

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection list
```

**Why it matters / how it connects:** Reusing well-tested community content saves time, but pinning and reviewing is the professional way to do it (same idea as Terraform module pinning).

---

### Ansible Vault

**In simple words:** Ansible Vault encrypts secrets (passwords, keys) so you can safely store them in Git. Only people or pipelines with the Vault password can decrypt them. It is like a locked box inside your repository.

**How it works:**
- Encrypts with AES-256. Encrypted files are text, so Git can store them.
- Commands: `ansible-vault create`, `edit`, `view`, `encrypt`, `decrypt`, `rekey`, `encrypt_string`.
- Provide the password at run time: `--ask-vault-pass`, `--vault-password-file file` (or a script that prints the password, for example from a secret manager), or `ANSIBLE_VAULT_PASSWORD_FILE`.
- **Vault IDs** let you use different passwords per environment: `--vault-id dev@prompt --vault-id prod@/path/to/script`.
- Pattern: keep `vars.yml` readable and `vault.yml` encrypted with `vault_` prefixed names, then map: `db_password: "{{ vault_db_password }}"`. This keeps variable names searchable.
- Add `no_log: true` to tasks that handle secrets so they are not printed in logs.
- Alternatives at runtime: lookups from HashiCorp Vault (`community.hashi_vault.hashi_vault`), AWS Secrets Manager (`amazon.aws.aws_secret`), or CyberArk.

**Example:**

```bash
ansible-vault create group_vars/prod/vault.yml
ansible-vault encrypt_string 'S3cr3t!' --name 'vault_db_password'
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-id prod@~/.vault_pass_prod.txt
```

```yaml
# group_vars/prod/vars.yml (plain text)
db_user: app
db_password: "{{ vault_db_password }}"
```

```yaml
# group_vars/prod/vault.yml (before encryption)
vault_db_password: "change-me"
```

```yaml
- name: Create DB config with secret
  ansible.builtin.template:
    src: db.conf.j2
    dest: /etc/myapp/db.conf
    mode: "0600"
  no_log: true
```

**Why it matters / how it connects:** "How do you manage secrets in Ansible?" is asked in almost every Ansible interview. Mention Vault, Vault IDs, the `vault_` prefix pattern, `no_log`, and external secret managers.

---

### Check mode and diff mode

**In simple words:** `--check` is a dry run: Ansible reports what **would** change without changing anything. `--diff` shows the exact lines that would change in files. Together they are Ansible's version of `terraform plan`.

**How it works:**
- `ansible-playbook site.yml --check --diff`.
- Modules that support check mode predict changes; modules that do not (like `command`/`shell`) are skipped in check mode.
- A task that depends on an earlier task's real result may fail in check mode (for example a service that was "installed" only in simulation). Use `when: not ansible_check_mode` or `ignore_errors: "{{ ansible_check_mode }}"` where needed.
- `check_mode: false` on a task forces it to run even in check mode (for read-only commands that gather info).
- `check_mode: true` on a task always runs it in check mode.
- `diff: false` on a task hides the diff (useful for secrets).

**Example:**

```bash
ansible-playbook -i inventory.ini site.yml --check --diff --limit web1
```

```yaml
- name: Read current app version (safe, read-only)
  ansible.builtin.command: /opt/app/bin/app --version
  register: app_version
  changed_when: false
  check_mode: false
```

**Why it matters / how it connects:** Running check/diff in a pull request pipeline gives reviewers a preview of configuration changes, like a Terraform plan comment.

---

### Rolling updates with serial

**In simple words:** `serial` makes Ansible update servers in small batches instead of all at once, so the service stays up during a deployment. It is like painting a bridge one lane at a time so traffic keeps moving.

**How it works:**
- `serial: 1` - one host at a time. `serial: "25%"` - a quarter of hosts at a time. `serial: [1, 5, "50%"]` - a canary of 1, then 5, then half at a time.
- Each batch runs the whole play (all tasks and handlers) before the next batch starts.
- `max_fail_percentage: 0` - stop the whole rollout if any host in a batch fails.
- `any_errors_fatal: true` - stop all hosts immediately on any error.
- Use `pre_tasks` to remove the host from the load balancer and `post_tasks` to add it back, often with `delegate_to: lb_host`.
- Use `ansible.builtin.uri` or `wait_for` to health-check before moving on.
- `throttle: N` limits concurrency for a single task; `run_once: true` runs a task on one host only.
- Do not confuse `serial` with `forks`: forks is how many hosts Ansible talks to at once overall; serial is the batch size of the play.

**Example:**

```yaml
- name: Rolling deploy of web tier
  hosts: web
  become: true
  serial: [1, "50%"]
  max_fail_percentage: 0

  pre_tasks:
    - name: Disable host in load balancer
      community.general.haproxy:
        state: disabled
        host: "{{ inventory_hostname }}"
        backend: web_backend
        socket: /run/haproxy/admin.sock
      delegate_to: "{{ groups['lb'][0] }}"

  tasks:
    - name: Deploy new release
      ansible.builtin.unarchive:
        src: "files/app-{{ app_version }}.tar.gz"
        dest: /opt/app
      notify: Restart app

    - name: Run handlers now
      ansible.builtin.meta: flush_handlers

    - name: Wait for health check
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8080/health"
        status_code: 200
      register: health
      retries: 10
      delay: 5
      until: health.status == 200

  post_tasks:
    - name: Enable host in load balancer
      community.general.haproxy:
        state: enabled
        host: "{{ inventory_hostname }}"
        backend: web_backend
        socket: /run/haproxy/admin.sock
      delegate_to: "{{ groups['lb'][0] }}"

  handlers:
    - name: Restart app
      ansible.builtin.service:
        name: app
        state: restarted
```

**Why it matters / how it connects:** Zero-downtime deployment is a key interview scenario. Mention serial, health checks, load balancer drain, and stopping on failure.

---

### Error handling: block, rescue, always

**In simple words:** `block` groups tasks; `rescue` runs if something in the block fails; `always` runs no matter what. It is like `try / catch / finally` in programming.

**How it works:**
- Use `rescue` to roll back or alert; use `always` to clean up.
- `ignore_errors: true` continues after a failure (use sparingly).
- `failed_when` and `changed_when` customise status.
- `ignore_unreachable: true` continues when a host cannot be reached.

**Example:**

```yaml
- name: Upgrade with rollback
  block:
    - name: Install new version
      ansible.builtin.apt:
        name: "myapp={{ new_version }}"
        state: present
    - name: Check health
      ansible.builtin.uri:
        url: http://localhost:8080/health
  rescue:
    - name: Roll back to previous version
      ansible.builtin.apt:
        name: "myapp={{ old_version }}"
        state: present
        allow_downgrade: true
  always:
    - name: Report result
      ansible.builtin.debug:
        msg: "Upgrade finished on {{ inventory_hostname }}"
```

**Why it matters / how it connects:** Shows you can write safe automation, which matters for rolling updates and production changes.

---

### Tags and limits

**In simple words:** Tags let you run only part of a playbook; `--limit` lets you run on only some hosts. They are like filters on a big list.

**How it works:**
- Add `tags: [nginx, config]` to tasks, blocks, roles, or plays.
- `--tags config` runs only tagged tasks; `--skip-tags slow` skips them; `--list-tags` and `--list-tasks` show what would run.
- Special tags: `always` (runs unless skipped explicitly) and `never` (runs only when asked).
- `--limit web1` or `--limit 'web:!web3'` narrows hosts. `--start-at-task "name"` resumes from a task.

**Example:**

```yaml
- name: Deploy config only
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/conf.d/site.conf
    mode: "0644"
  tags: [nginx, config]
```

```bash
ansible-playbook site.yml --tags config --limit web1 --check --diff
```

**Why it matters / how it connects:** Useful for fast, targeted fixes in production, and for testing changes on one host first.

---

# Part D - Using them together

### Terraform and Ansible together

**In simple words:** Terraform builds the infrastructure (servers, networks, load balancers, DNS); Ansible configures what runs inside the servers. Terraform is the builder; Ansible is the interior designer. Each tool does the job it is best at.

**How it works:**
- Typical pipeline order:
  1. `terraform apply` creates VMs, networks, security groups, DNS records, and **tags** each VM (for example `Role=web`).
  2. Ansible finds the hosts (dynamic inventory by tag, or an inventory file generated by Terraform).
  3. `ansible-playbook` installs packages, writes configs, deploys the app.
- Ways to connect them:
  - **Dynamic inventory by tags** (best for cloud): Terraform sets tags; Ansible's `aws_ec2` plugin groups by tag. No file passing.
  - **Generated inventory**: Terraform writes an inventory file with `local_file` + `templatefile`, or the pipeline uses `terraform output -json`.
  - **The `cloud/terraform` Ansible collection** (`cloud.terraform`) can run Terraform from Ansible or read Terraform state as inventory.
  - **Image baking**: Ansible runs inside Packer to build an image; Terraform deploys the image (immutable).
  - **cloud-init / user_data**: Terraform passes a small bootstrap script (create user, install Python) so Ansible can connect.
- Avoid: running Ansible from a Terraform `local-exec` provisioner in production. Provisioners are a "last resort" in the Terraform docs: they are not shown in plans, do not re-run on config change, and failures leave resources "tainted". Run the tools as separate pipeline stages instead.
- Keep clear ownership: if Terraform manages something (like a security group), Ansible must not change it, and the reverse. Otherwise they fight and cause drift.

**Example:** Terraform tags instances and exports a list; Ansible uses dynamic inventory.

```hcl
resource "aws_instance" "web" {
  for_each      = toset(["web1", "web2"])
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  key_name      = "deploy"
  tags = {
    Name        = each.key
    Role        = "web"
    Environment = "prod"
  }
}

output "web_private_ips" {
  value = { for name, vm in aws_instance.web : name => vm.private_ip }
}
```

```yaml
# inventory/prod.aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions: [eu-west-1]
filters:
  tag:Environment: prod
  instance-state-name: running
keyed_groups:
  - key: tags.Role
    prefix: role
compose:
  ansible_host: private_ip_address
```

```bash
terraform -chdir=infra apply -auto-approve tfplan
ansible-playbook -i inventory/prod.aws_ec2.yml site.yml --limit role_web
```

**Why it matters / how it connects:** "How do you use Terraform and Ansible together?" is one of the most common IaC interview questions. Say: separate responsibilities, separate pipeline stages, connected by tags or outputs.

---

### Passing data from Terraform to Ansible

**In simple words:** Ansible needs to know the IP addresses and roles of the servers Terraform created. The simplest way is to let Terraform write an inventory file from a template.

**How it works:**
- Write a template (`inventory.tftpl`) with a loop over hosts.
- `templatefile()` fills it in; `local_file` writes it.
- Ansible reads the generated file with `-i`.
- Good for labs, on-prem, and small setups. For the cloud, dynamic inventory is usually better (no file to keep in sync).
- Do not commit generated files; regenerate them in the pipeline.

**Example:**

```text
# inventory.tftpl
[web]
%{ for name, ip in web_hosts ~}
${name} ansible_host=${ip}
%{ endfor ~}

[web:vars]
ansible_user=ubuntu
```

```hcl
resource "local_file" "ansible_inventory" {
  filename = "${path.module}/../ansible/inventory.ini"
  content = templatefile("${path.module}/inventory.tftpl", {
    web_hosts = { for name, vm in aws_instance.web : name => vm.private_ip }
  })
  file_permission = "0644"
}
```

**Why it matters / how it connects:** This exact pattern is used in Lab 12 with local Docker containers, so you can practise it for free.

---

### Image baking with Packer (immutable pattern)

**In simple words:** Instead of configuring each server after it starts, you configure **one image** in advance and start every server from it. Packer builds the image, Ansible configures it during the build, and Terraform deploys it. It is like baking bread in a factory instead of in every customer's kitchen.

**How it works:**
- Packer starts a temporary VM, runs the `ansible` provisioner (your playbook), then saves an image (AMI, vSphere template, Docker image).
- Terraform uses a data source to find the latest image and creates instances or an autoscaling group from it.
- Updates = new image + rolling replacement (for example instance refresh on an autoscaling group).
- Faster boot, fewer moving parts at runtime, servers are identical, easy rollback to the previous image.
- Ansible is still used at runtime for small, environment-specific settings or for long-lived servers.

**Example:** Packer HCL template using Ansible.

```hcl
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "~> 1.3"
    }
    ansible = {
      source  = "github.com/hashicorp/ansible"
      version = "~> 1.1"
    }
  }
}

source "amazon-ebs" "web" {
  region        = "eu-west-1"
  instance_type = "t3.micro"
  ssh_username  = "ubuntu"
  ami_name      = "web-{{timestamp}}"
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"
      virtualization-type = "hvm"
    }
    owners      = ["099720109477"]
    most_recent = true
  }
}

build {
  sources = ["source.amazon-ebs.web"]

  provisioner "ansible" {
    playbook_file = "./ansible/site.yml"
  }
}
```

**Why it matters / how it connects:** Showing you know both the mutable (Ansible on live servers) and immutable (Packer + Terraform) patterns, and when to use each, is a strong senior-level answer.

---

## What to do next

- Practise everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
- Revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
- Test yourself with [04-Interview-QA.md](04-Interview-QA.md).

Back to [README.md](README.md)

