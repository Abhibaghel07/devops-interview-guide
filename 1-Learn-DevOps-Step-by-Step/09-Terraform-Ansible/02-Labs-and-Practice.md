# 02 - Labs and Practice: Terraform and Ansible

Learning IaC means typing code, running it, breaking it, and fixing it. This file has:

- **12 hands-on labs** (Labs 1-8 Terraform, Labs 9-11 Ansible, Lab 12 both together)
- **17 practice tasks** with short solutions
- **5 challenges** with full solutions

Back to [README.md](README.md)

---

## Lab setup (do this once)

Almost every lab is **free and local**. Lab 3B is optional and uses AWS free tier.

**What you need:**

| Tool | Check command | Notes |
|------|---------------|-------|
| Terraform 1.10+ | `terraform version` | Install from the official HashiCorp site or a package manager |
| Docker | `docker run --rm hello-world` | Docker Desktop or Docker Engine |
| Python 3.10+ | `python3 --version` | Needed for Ansible |
| Ansible | `ansible --version` | `python3 -m pip install --user ansible` (includes `community.docker`) |
| Optional: tflint | `tflint --version` | Lab 8 |
| Optional: checkov | `checkov --version` | Lab 8, `python3 -m pip install --user checkov` |
| Optional: AWS CLI | `aws sts get-caller-identity` | Lab 3B only |

**Shell:** all commands are for **Bash** (Linux, macOS, or WSL2 on Windows). The Ansible control node does not run natively on Windows, so Windows users should use WSL2 with Docker Desktop's WSL integration turned on.

**Docker provider on Windows without WSL:** if you run Terraform in PowerShell with Docker Desktop, set the provider host:

```hcl
provider "docker" {
  host = "npipe:////./pipe/docker_engine"
}
```

**Workspace and .gitignore:**

```bash
mkdir -p ~/iac-labs && cd ~/iac-labs
cat > .gitignore <<'EOF'
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
.vault_pass
*.retry
EOF
```

**Ports used:** 8080, 8081-8083, 8091-8092. Free them if something else uses them.

---

## Lab 1 - Your first Terraform configuration

**Goal:** Write a config with two providers (local and docker), run the full workflow, and see an nginx page in your browser.

**Steps:**

1. Create the folder and file:

```bash
mkdir -p ~/iac-labs/lab01 && cd ~/iac-labs/lab01
```

`main.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform\n"
}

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

2. Run the workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply        # type: yes
```

3. Check the result:

```bash
cat hello.txt
curl -s http://localhost:8080 | head -n 5
docker ps --filter name=tf-web
terraform state list
terraform show
ls -a                  # see .terraform/, .terraform.lock.hcl, terraform.tfstate
```

4. Run `terraform plan` again. It should say **No changes**. This is declarative behaviour.

**Expected result:** `hello.txt` exists, `curl` returns the nginx welcome HTML, `terraform state list` shows three resources, and the second plan shows `No changes. Your infrastructure matches the configuration.`

**Break it & fix it:**

- Change `external = 8080` to `8081` and run `terraform plan`. You see `-/+` and `# forces replacement` on the container. Port changes cannot be done in place. Apply it and check `curl localhost:8081`.
- Change `docker_container` to `docker_containr` and run `terraform validate`. Read the error (`Invalid resource type`). Fix it.
- Delete `.terraform/` and run `terraform plan`. Error: provider not installed / `terraform init` required. Fix: `terraform init`.

**Cleanup:** `terraform destroy` (type yes). Check `docker ps` shows no `tf-web`.

---

## Lab 2 - Variables, locals, outputs, and validation

**Goal:** Make Lab 1 reusable with inputs, computed values, and outputs. Learn tfvars and precedence.

**Steps:**

1. Create the folder:

```bash
mkdir -p ~/iac-labs/lab02 && cd ~/iac-labs/lab02
```

2. `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}
```

3. `variables.tf`:

```hcl
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be one of: dev, test, prod."
  }
}

variable "external_port" {
  description = "Host port for nginx"
  type        = number
  default     = 8080

  validation {
    condition     = var.external_port >= 1024 && var.external_port <= 65535
    error_message = "external_port must be between 1024 and 65535."
  }
}

variable "nginx_version" {
  type    = string
  default = "1.27-alpine"
}
```

4. `main.tf`:

```hcl
locals {
  name = "web-${var.environment}"
  labels = {
    environment = var.environment
    managed_by  = "terraform"
  }
}

resource "docker_image" "nginx" {
  name         = "nginx:${var.nginx_version}"
  keep_locally = true
}

resource "docker_container" "web" {
  name  = local.name
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.external_port
  }

  dynamic "labels" {
    for_each = local.labels
    content {
      label = labels.key
      value = labels.value
    }
  }
}
```

5. `outputs.tf`:

```hcl
output "container_name" {
  value = docker_container.web.name
}

output "url" {
  description = "Open this in a browser"
  value       = "http://localhost:${var.external_port}"
}
```

6. `test.tfvars`:

```hcl
environment   = "test"
external_port = 8081
```

7. Run:

```bash
terraform init
terraform apply -auto-approve
terraform output
terraform output -raw url
terraform apply -auto-approve -var-file=test.tfvars
TF_VAR_external_port=8082 terraform plan -var-file=test.tfvars
terraform plan -var-file=test.tfvars -var external_port=8083
```

**Expected result:** First apply creates `web-dev` on 8080. Applying `test.tfvars` replaces it with `web-test` on 8081. With `TF_VAR_external_port=8082` **and** `-var-file`, the plan still uses 8081, because `-var-file` beats environment variables. With `-var external_port=8083` after `-var-file`, the plan uses 8083 (last on the command line wins). `docker inspect web-test --format '{{json .Config.Labels}}'` shows your labels.

**Break it & fix it:**

- Run `terraform plan -var environment=stage`. You get your custom validation error. Fix by using an allowed value.
- Run `terraform plan -var external_port=80`. Validation fails. This is how you stop bad input before it reaches real infrastructure.
- Remove the `default` from `nginx_version` and run `terraform plan -input=false`. Error: no value for required variable. Fix by adding it to `test.tfvars` or restoring the default.

**Cleanup:** `terraform destroy -auto-approve -var-file=test.tfvars`

---

## Lab 3 - State, locking, and backends

**Goal:** Understand what is in the state, see state locking in action, use state commands, and (optionally) move state to S3 with native locking.

### Part A - Local state and locking (free)

1. Reuse Lab 2:

```bash
cd ~/iac-labs/lab02
terraform apply -auto-approve
```

2. Inspect the state:

```bash
terraform state list
terraform state show docker_container.web
terraform state pull | head -n 30
```

3. See locking. Open **two terminals** in `~/iac-labs/lab02`.
   - Terminal 1: `terraform apply -var external_port=8085` and **do not** type yes yet (leave it waiting).
   - Terminal 2: `terraform plan`
   - Terminal 2 shows `Error acquiring the state lock` with a Lock ID, who holds it, and when.
   - Terminal 1: type `no`. Then in terminal 2 run `terraform plan -lock-timeout=60s` while terminal 1 is waiting again, and answer terminal 1 within 60 seconds. Terminal 2 waits and then continues.

4. Move the state file with a local backend path:

`backend.tf`:

```hcl
terraform {
  backend "local" {
    path = "state/dev.tfstate"
  }
}
```

```bash
terraform init -migrate-state    # answer yes
ls state/
terraform state list             # still works, same resources
```

5. State surgery (practice only):

```bash
terraform state pull > backup.tfstate
terraform state rm docker_container.web
terraform plan                   # wants to CREATE web, but the container still exists
docker ps --filter name=web-dev
```

Terraform forgot the container, so it plans to create it again and would fail with "name already in use". Fix it with an import (find the ID first):

```bash
docker inspect -f '{{.Id}}' web-dev
terraform import docker_container.web <FULL_CONTAINER_ID>
terraform plan
```

**Expected result:** You saw the lock error, you moved state to `state/dev.tfstate`, and after import the plan is back to `No changes` (or only small in-place updates of computed attributes).

**Break it & fix it:**

- Kill a running apply with `Ctrl+C` twice in a real backend and you can get a stale lock. Practise the fix (only when you are sure nothing is running): `terraform force-unlock <LOCK_ID>`.
- Delete `state/dev.tfstate` (keep `backup.tfstate`). `terraform plan` now wants to create everything. Restore: `cp backup.tfstate state/dev.tfstate`. Lesson: always enable versioning on remote state.

**Cleanup:** `terraform destroy -auto-approve`, then `rm -rf state backup.tfstate backend.tf .terraform` (the next `terraform init` uses the default local backend again).

### Part B - Remote state in S3 with native locking (optional, AWS free tier)

> Costs: an S3 bucket with a few KB of state is free-tier friendly. Delete it at the end.

1. Create a bucket with versioning and encryption (bucket names are global, so use a random suffix):

```bash
export BUCKET="tfstate-lab-$RANDOM$RANDOM"
export AWS_REGION=eu-west-1
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket "$BUCKET" --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
echo "$BUCKET"
```

2. In a new folder copy Lab 2 files and add a backend with partial configuration:

```bash
mkdir -p ~/iac-labs/lab03b && cp ~/iac-labs/lab02/{versions.tf,variables.tf,main.tf,outputs.tf} ~/iac-labs/lab03b/
cd ~/iac-labs/lab03b
```

`backend.tf`:

```hcl
terraform {
  backend "s3" {}
}
```

`dev.s3.tfbackend` (replace the bucket name):

```hcl
bucket       = "tfstate-lab-REPLACE_ME"
key          = "lab03b/terraform.tfstate"
region       = "eu-west-1"
encrypt      = true
use_lockfile = true
```

3. Initialise and apply:

```bash
terraform init -backend-config=dev.s3.tfbackend
terraform apply
```

4. While `apply` waits for "yes", in another terminal run:

```bash
aws s3 ls "s3://$BUCKET/lab03b/"
```

**Expected result:** You see `terraform.tfstate` (after the first apply) and, during the apply prompt, a `terraform.tfstate.tflock` object. After the apply finishes, the `.tflock` object is gone. No DynamoDB table was needed.

**Break it & fix it:** Run `terraform plan` in a second terminal during the apply and read the lock error, which now points to the S3 lock file. Then remove `use_lockfile = true`, run `terraform init -reconfigure -backend-config=dev.s3.tfbackend`, and notice there is **no** locking any more. Put it back.

**Cleanup (important):**

```bash
terraform destroy -auto-approve
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions \
  --bucket "$BUCKET" --query '{Objects: [Versions[].{Key:Key,VersionId:VersionId}, DeleteMarkers[].{Key:Key,VersionId:VersionId}][]}' --output json)"
aws s3api delete-bucket --bucket "$BUCKET"
```

---

## Lab 4 - Write and use a module

**Goal:** Turn the nginx container into a reusable module and call it several times with `for_each`.

**Steps:**

1. Create the structure:

```bash
mkdir -p ~/iac-labs/lab04/modules/web && cd ~/iac-labs/lab04
```

2. `modules/web/main.tf`:

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

variable "name" {
  description = "Container name"
  type        = string
}

variable "external_port" {
  description = "Host port"
  type        = number
}

variable "image" {
  description = "Image to run"
  type        = string
  default     = "nginx:1.27-alpine"
}

resource "docker_image" "this" {
  name         = var.image
  keep_locally = true
}

resource "docker_container" "this" {
  name  = var.name
  image = docker_image.this.image_id

  ports {
    internal = 80
    external = var.external_port
  }
}

output "url" {
  value = "http://localhost:${var.external_port}"
}

output "id" {
  value = docker_container.this.id
}
```

3. Root `main.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

variable "sites" {
  type = map(number)
  default = {
    blue  = 8091
    green = 8092
  }
}

module "web" {
  source   = "./modules/web"
  for_each = var.sites

  name          = "site-${each.key}"
  external_port = each.value
}

output "urls" {
  value = { for k, m in module.web : k => m.url }
}
```

4. Run:

```bash
terraform init
terraform apply -auto-approve
terraform output urls
terraform state list
curl -s localhost:8091 >/dev/null && echo blue OK
curl -s localhost:8092 >/dev/null && echo green OK
```

**Expected result:** Two containers. State addresses look like `module.web["blue"].docker_container.this`. The output is a map of URLs.

**Break it & fix it:**

- Add a variable to the module without a default (for example `variable "owner" { type = string }`) and run `terraform plan`. Error: missing required argument for each module call. Fix by passing `owner = "team-a"` in the module block or adding a default.
- Change `source = "./modules/web"` to `"./modules/website"` and run `terraform plan`. Error: module not installed. Fix the path and run `terraform init` (every new or changed module source needs `init`).

**Cleanup:** `terraform destroy -auto-approve`

---

## Lab 5 - count vs for_each (see the index problem)

**Goal:** See why removing an item from a `count` list causes unwanted changes, and why `for_each` does not.

**Steps:**

1. Create `~/iac-labs/lab05/main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

variable "users" {
  type    = list(string)
  default = ["alice", "bob", "carol"]
}

resource "local_file" "by_count" {
  count    = length(var.users)
  filename = "${path.module}/count/${count.index}.txt"
  content  = "user=${var.users[count.index]}\n"
}

resource "local_file" "by_each" {
  for_each = toset(var.users)
  filename = "${path.module}/each/${each.key}.txt"
  content  = "user=${each.key}\n"
}
```

2. Apply:

```bash
cd ~/iac-labs/lab05
terraform init && terraform apply -auto-approve
terraform state list
```

3. Remove `"alice"` from the default list (now `["bob", "carol"]`) and run `terraform plan`.

**Expected result:**

- `local_file.by_count[0]` and `[1]` are **replaced** (their content changes from alice/bob to bob/carol) and `[2]` is **destroyed**. Three changes to remove one user.
- `local_file.by_each["alice"]` is **destroyed**. Bob and carol are untouched. One change.

Imagine these were databases instead of files. That is why `for_each` is preferred for things with an identity.

**Break it & fix it:**

- Try `for_each = var.users` (a list, without `toset`). Error: `for_each` needs a map or a set of strings. Fix with `toset()`.
- Try `for_each = toset([for f in local_file.by_count : f.id])`. Error (on a fresh state): the keys depend on values known only after apply. Fix: use values known at plan time (input variables, constants).

**Cleanup:** `terraform destroy -auto-approve`

---

## Lab 6 - Import, moved, and removed blocks

**Goal:** Adopt a resource created by hand, rename it safely, and stop managing it without deleting it.

**Steps:**

1. Create a Docker network **by hand** (simulating "ClickOps"):

```bash
docker network create lab-net
docker network inspect -f '{{.Id}}' lab-net
```

Copy the full ID.

2. Create `~/iac-labs/lab06/main.tf` (replace the ID):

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

import {
  to = docker_network.lab
  id = "PASTE_FULL_NETWORK_ID_HERE"
}

resource "docker_network" "lab" {
  name = "lab-net"
}
```

3. Plan and apply:

```bash
cd ~/iac-labs/lab06
terraform init
terraform plan
terraform apply -auto-approve
terraform state list
```

The plan should say `1 to import, 0 to add, 0 to change, 0 to destroy`. If it shows small in-place changes, look at what differs and add those arguments to your code until the plan shows only the import. This is normal real-world import work.

4. Try config generation. Remove the `resource` block (keep the `import` block), run `terraform state rm docker_network.lab`, then:

```bash
terraform plan -generate-config-out=generated.tf
cat generated.tf
```

Terraform wrote the resource block for you. Clean it up (remove computed or default values you do not need), then `terraform apply -auto-approve`.

5. Rename safely with `moved`. Rename the resource from `lab` to `shared` in the code (in `generated.tf` or `main.tf`), delete the `import` block, and add:

```hcl
moved {
  from = docker_network.lab
  to   = docker_network.shared
}
```

```bash
terraform plan
```

The plan says `docker_network.lab has moved to docker_network.shared` and `0 to add, 0 to change, 0 to destroy`. Apply it.

6. Stop managing it with `removed`. Delete the `resource "docker_network" "shared"` block and the `moved` block, and add:

```hcl
removed {
  from = docker_network.shared

  lifecycle {
    destroy = false
  }
}
```

```bash
terraform plan
terraform apply -auto-approve
terraform state list            # empty
docker network ls | grep lab-net   # still exists
```

**Expected result:** The network was imported without re-creation, renamed without re-creation, and finally removed from state while it still exists in Docker.

**Break it & fix it:**

- In step 5, rename the resource but do **not** add the `moved` block. Run `terraform plan`. You see `1 to add, 1 to destroy` (and the create would fail because the name exists). Add the `moved` block and plan again.
- In step 6, delete the resource block **without** a `removed` block. The plan wants to **destroy** the network. This is why `removed` with `destroy = false` exists.

**Cleanup:** `docker network rm lab-net` and `rm -rf ~/iac-labs/lab06/.terraform*`

---

## Lab 7 - Drift detection, refresh-only, and -replace

**Goal:** Change infrastructure "by hand", detect the drift, decide how to fix it, and force a replacement.

**Steps:**

1. Create `~/iac-labs/lab07/main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "local_file" "config" {
  filename = "${path.module}/app.conf"
  content  = "max_connections=100\n"
}

resource "docker_image" "nginx" {
  name         = "nginx:1.27-alpine"
  keep_locally = true
}

resource "docker_container" "web" {
  name  = "drift-web"
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = 8080
  }
}
```

```bash
cd ~/iac-labs/lab07
terraform init && terraform apply -auto-approve
```

2. **Drift 1 - someone edits a file:**

```bash
echo "max_connections=999" > app.conf
terraform plan -refresh-only
terraform plan
```

The refresh-only plan reports that `local_file.config` changed outside Terraform (the local provider treats a changed file as gone). The normal plan wants to write the file again. Code wins: `terraform apply -auto-approve`, then `cat app.conf` shows `100` again.

3. **Drift 2 - someone deletes a container:**

```bash
docker rm -f drift-web
terraform plan -detailed-exitcode; echo "exit code: $?"
```

Exit code `2` means "changes present". A nightly CI job uses this to alert on drift.

4. **Accept reality into state** (without changing infrastructure):

```bash
terraform apply -refresh-only -auto-approve
terraform state list        # docker_container.web is gone from state
terraform plan              # plans to create it
terraform apply -auto-approve
```

5. **Force a replacement** even though nothing changed:

```bash
docker inspect -f '{{.Id}} {{.Created}}' drift-web
terraform plan -replace=docker_container.web
terraform apply -replace=docker_container.web -auto-approve
docker inspect -f '{{.Id}} {{.Created}}' drift-web
```

**Expected result:** You detected two kinds of drift, used exit code 2, used `-refresh-only` to sync state, and saw a new container ID after `-replace`.

**Break it & fix it:**

- Add `lifecycle { prevent_destroy = true }` to `docker_container.web` and run `terraform apply -replace=docker_container.web`. Terraform refuses with an error. Remove the line to continue. This is how you protect databases.
- Run the old command `terraform taint docker_container.web`. It still works but is deprecated; `-replace` is preferred because you see the change in the plan first. Run `terraform untaint docker_container.web` to undo.

**Cleanup:** `terraform destroy -auto-approve`

---

## Lab 8 - Code quality and testing (fmt, validate, tflint, checkov, terraform test)

**Goal:** Run the same checks a CI pipeline runs, and write your first `terraform test`.

**Steps:**

1. Create `~/iac-labs/lab08/main.tf`:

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

variable "name" {
  description = "Name used for the file"
  type        = string

  validation {
    condition     = length(var.name) >= 3
    error_message = "name must be at least 3 characters."
  }
}

resource "local_file" "this" {
  filename = "${path.module}/out/${var.name}.txt"
  content  = "hello ${var.name}\n"
}

output "filename" {
  value = local_file.this.filename
}
```

2. Create `~/iac-labs/lab08/tests/basic.tftest.hcl`:

```hcl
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

3. Create `~/iac-labs/lab08/.tflint.hcl`:

```hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}
```

4. Create `~/iac-labs/lab08/checkov-demo/insecure.tf` (this folder is only scanned, never applied):

```hcl
resource "aws_security_group" "ssh_open" {
  name        = "ssh-open"
  description = "Demo of an insecure rule"

  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

5. Run the checks in CI order:

```bash
cd ~/iac-labs/lab08
terraform fmt -check -recursive; echo "fmt exit: $?"
terraform init -input=false
terraform validate
tflint --init && tflint
checkov -d checkov-demo --compact --quiet
terraform test
```

**Expected result:** `fmt` exit code 0, `validate` says `Success!`, `tflint` shows no issues, `checkov` lists failed checks including `CKV_AWS_24` (SSH open to the world), and `terraform test` prints `Success! 3 passed, 0 failed.` The test created and then destroyed the file automatically.

**Break it & fix it:**

- Mess up the indentation in `main.tf` and run `terraform fmt -check`. Exit code 3 and the file name is listed. Fix with `terraform fmt`.
- Add `variable "unused" {}` and run `tflint`. You get warnings for an unused declaration and a missing type. Remove it.
- Change the expected content in the test to `"hi demo\n"`. `terraform test` fails with your error message. Fix it.
- Change `cidr_blocks` in `insecure.tf` to `["10.0.0.0/8"]` and run checkov again. `CKV_AWS_24` now passes.

**Cleanup:** `rm -rf .terraform out`

---

## Ansible labs setup (for Labs 9-11)

We use **Docker containers as target servers**. Ansible connects with the `community.docker.docker` connection plugin (it uses `docker exec`), so no SSH is needed. The idea is the same as SSH to a VM.

Important differences from a real VM:

- You are already `root` inside the container, so we do **not** use `become: true` (there is no `sudo`).
- Containers have no systemd, so we start nginx with the `nginx` command instead of the `service` module. On a real VM you would use `ansible.builtin.service`.

Keep your Ansible lab folder in the Linux file system (for example `~/iac-labs`), not under `/mnt/c` in WSL. Ansible ignores `ansible.cfg` in world-writable folders.

---

## Lab 9 - Inventory and ad-hoc commands

**Goal:** Create targets, write an inventory, bootstrap Python, and run ad-hoc commands.

**Steps:**

1. Start three "servers":

```bash
mkdir -p ~/iac-labs/ansible && cd ~/iac-labs/ansible
for i in 1 2 3; do
  docker run -d --name web$i -p 808$i:80 debian:12 sleep infinity
done
docker ps --format '{{.Names}} {{.Ports}}'
```

2. `ansible.cfg`:

```ini
[defaults]
inventory = ./inventory.ini
interpreter_python = auto_silent
forks = 10
```

3. `inventory.ini`:

```ini
[web]
web1 host_port=8081
web2 host_port=8082
web3 host_port=8083

[web:vars]
ansible_connection=community.docker.docker
```

4. Check the inventory:

```bash
ansible --version             # shows which config file is used
ansible-inventory --graph
ansible-inventory --host web2
```

5. Try to ping:

```bash
ansible web -m ansible.builtin.ping
```

This **fails**: the `debian:12` image has no Python. Most modules need Python on the target.

6. Bootstrap Python with the `raw` module (it does not need Python):

```bash
ansible web -m ansible.builtin.raw -a "apt-get update && apt-get install -y python3 python3-apt"
ansible web -m ansible.builtin.ping
```

7. More ad-hoc commands:

```bash
ansible web -a "hostname"
ansible web -m ansible.builtin.setup -a "filter=ansible_distribution*"
ansible web -m ansible.builtin.apt -a "name=curl state=present"
ansible web -m ansible.builtin.apt -a "name=curl state=present"   # run again
ansible web -m ansible.builtin.copy -a "content='hello from ansible\n' dest=/root/hello.txt mode=0644"
ansible 'web:!web3' -a "cat /root/hello.txt"
ansible web --limit web1 -m ansible.builtin.file -a "path=/root/hello.txt state=absent"
ansible-doc ansible.builtin.copy | head -n 30
```

**Expected result:** `ping` returns `pong` after bootstrap. The first `apt` run shows `CHANGED` (yellow), the second shows `SUCCESS` with `"changed": false` (green). That is idempotency. The pattern `web:!web3` targets only web1 and web2.

**Break it & fix it:**

- Add `web4` to the inventory and run `ansible web -m ping`. web4 is `UNREACHABLE` (no such container). Remove it, or create it with `docker run`.
- Run `ansible web -a "echo hi > /root/x.txt"`. The `command` module does not use a shell, so `>` is passed as an argument. Use `-m ansible.builtin.shell` when you really need shell features (and prefer real modules).
- Run `ansible web -b -m ping`. It fails because `sudo` is not installed. In containers you are root already; on VMs `-b` is normal.

---

## Lab 10 - Playbook: install nginx with a template and a handler

**Goal:** Write a real playbook that installs nginx, renders templates, reloads only on change, and is idempotent.

**Steps:**

1. Create templates:

```bash
cd ~/iac-labs/ansible
mkdir -p templates
```

`templates/default-site.j2`:

```jinja
# {{ ansible_managed }}
server {
    listen 80 default_server;
    server_name {{ inventory_hostname }};
    root /var/www/html;
    index index.html;

    add_header X-Served-By "{{ inventory_hostname }}";

    location /health {
        default_type text/plain;
        return 200 "ok {{ app_version }}\n";
    }
}
```

`templates/index.html.j2`:

```jinja
<!DOCTYPE html>
<html>
  <body>
    <h1>{{ inventory_hostname }}</h1>
    <p>Version: {{ app_version }}</p>
    <p>OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}</p>
  </body>
</html>
```

2. `nginx.yml`:

```yaml
- name: Install and configure nginx
  hosts: web
  vars:
    app_version: "1.0"

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Deploy site config
      ansible.builtin.template:
        src: templates/default-site.j2
        dest: /etc/nginx/sites-available/default
        mode: "0644"
      notify: Reload nginx

    - name: Deploy home page
      ansible.builtin.template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html
        mode: "0644"

    - name: Start nginx (containers have no systemd)
      ansible.builtin.command: nginx
      args:
        creates: /run/nginx.pid

  handlers:
    - name: Reload nginx
      ansible.builtin.shell: nginx -t && nginx -s reload
```

3. Run it, then run it again:

```bash
ansible-playbook nginx.yml --syntax-check
ansible-playbook nginx.yml
ansible-playbook nginx.yml
curl -s localhost:8081 ; curl -s localhost:8082/health ; curl -sI localhost:8083 | grep X-Served-By
```

4. Preview a change with check and diff:

```bash
ansible-playbook nginx.yml --check --diff -e app_version=1.1
ansible-playbook nginx.yml -e app_version=1.1
```

**Expected result:**

- First run: several `changed`, and the handler `Reload nginx` runs once per host at the end.
- Second run: `PLAY RECAP` shows `changed=0` on all hosts. The handler does not run.
- `--check --diff` shows the exact lines that would change in both templates, but changes nothing.
- After the real run with `app_version=1.1`, `curl localhost:8082/health` returns `ok 1.1`.

**Break it & fix it:**

- Add this task and run the playbook twice:

  ```yaml
      - name: Bad - not idempotent
        ansible.builtin.shell: echo "visited" >> /var/www/html/log.txt
  ```

  It is `changed` every time and the file grows. Replace it with `ansible.builtin.lineinfile` (`path`, `line: visited`, `create: true`) and run twice: second run is `ok`.
- Put a typo in `default-site.j2` (remove a `;`) and run with `-e app_version=1.2`. The handler fails at `nginx -t`, and nginx keeps running with the **old** config (the reload never happened). Fix the template and run again. On a VM you would add `validate: nginx -t -c %s` for full config files.
- Stop nginx: `docker exec web1 nginx -s stop`. Run the playbook. Only web1 reports a change for the start task (the pid file was removed).

---

## Lab 11 - Roles, variable precedence, and Ansible Vault

**Goal:** Move the playbook into a role, see variable precedence, and store a secret with Vault.

**Steps:**

1. Create the role skeleton and move files:

```bash
cd ~/iac-labs/ansible
ansible-galaxy role init roles/webserver
cp templates/*.j2 roles/webserver/templates/
```

2. `roles/webserver/defaults/main.yml`:

```yaml
app_version: "1.0"
admin_token: "not-set"
```

3. `roles/webserver/tasks/main.yml`:

```yaml
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Deploy site config
  ansible.builtin.template:
    src: default-site.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
  notify: Reload nginx

- name: Deploy home page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: "0644"

- name: Store admin token
  ansible.builtin.copy:
    content: "{{ admin_token }}\n"
    dest: /etc/nginx/admin_token
    mode: "0600"
  no_log: true

- name: Start nginx (containers have no systemd)
  ansible.builtin.command: nginx
  args:
    creates: /run/nginx.pid
```

4. `roles/webserver/handlers/main.yml`:

```yaml
- name: Reload nginx
  ansible.builtin.shell: nginx -t && nginx -s reload
```

5. `site.yml`:

```yaml
- name: Web tier
  hosts: web
  roles:
    - role: webserver
```

6. Run and check the defaults are used:

```bash
ansible-playbook site.yml
curl -s localhost:8081/health          # ok 1.0
```

7. **Precedence:** create `group_vars/web/vars.yml`:

```yaml
app_version: "1.5"
admin_token: "{{ vault_admin_token }}"
```

8. **Vault:** create a password file and an encrypted vars file:

```bash
echo 'lab-only-vault-password' > .vault_pass && chmod 600 .vault_pass
ansible-vault create --vault-password-file .vault_pass group_vars/web/vault.yml
```

In the editor, write:

```yaml
vault_admin_token: "s3cr3t-token-123"
```

Save and exit. Then:

```bash
cat group_vars/web/vault.yml            # starts with $ANSIBLE_VAULT;1.1;AES256
ansible-vault view --vault-password-file .vault_pass group_vars/web/vault.yml
ansible-playbook site.yml --vault-password-file .vault_pass
curl -s localhost:8081/health           # ok 1.5 (group_vars beat role defaults)
docker exec web1 cat /etc/nginx/admin_token
ansible-playbook site.yml --vault-password-file .vault_pass -e app_version=9.9 --check --diff
```

**Expected result:** The role works the same as the playbook. `group_vars` (1.5) overrides role `defaults` (1.0). Extra vars (`-e`) override everything. The token file contains the decrypted secret, and the playbook output does not print it (`no_log`). In Git, `vault.yml` is unreadable ciphertext. `.vault_pass` is in `.gitignore`.

**Break it & fix it:**

- Run `ansible-playbook site.yml` without the password. Error: `Attempting to decrypt but no vault secrets found`. Fix: add `--vault-password-file .vault_pass` (or set `vault_password_file` in `ansible.cfg`).
- Move `app_version: "1.0"` from `defaults/main.yml` to `vars/main.yml` in the role and run again. Now the page shows `1.0` even though `group_vars` says `1.5`, because role `vars` have higher precedence than inventory `group_vars`. Move it back to `defaults`. Lesson: put overridable values in `defaults/`.
- Remove `no_log: true` and run with `-v`. The secret appears in the output. Put it back.

**Cleanup (before Lab 12):** `docker rm -f web1 web2 web3`

---

## Lab 12 - Terraform and Ansible together, with a rolling update

**Goal:** Terraform creates the servers and writes the Ansible inventory. Ansible configures them and performs a rolling update one server at a time, stopping on failure.

**Steps:**

1. Prepare folders and reuse the role from Lab 11:

```bash
docker rm -f web1 web2 web3 2>/dev/null
mkdir -p ~/iac-labs/lab12/terraform ~/iac-labs/lab12/ansible
cp -r ~/iac-labs/ansible/roles ~/iac-labs/lab12/ansible/
```

2. `lab12/terraform/main.tf`:

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "docker" {}

variable "web_nodes" {
  description = "Container name => host port"
  type        = map(number)
  default = {
    web1 = 8081
    web2 = 8082
    web3 = 8083
  }
}

resource "docker_image" "debian" {
  name         = "debian:12"
  keep_locally = true
}

resource "docker_container" "node" {
  for_each = var.web_nodes
  name     = each.key
  image    = docker_image.debian.image_id
  command  = ["sleep", "infinity"]

  ports {
    internal = 80
    external = each.value
  }

  labels {
    label = "role"
    value = "web"
  }
}

resource "local_file" "inventory" {
  filename = "${path.module}/../ansible/inventory.ini"
  content = templatefile("${path.module}/inventory.tftpl", {
    nodes = { for name, c in docker_container.node : name => c.ports[0].external }
  })
  file_permission = "0644"
}

output "nodes" {
  value = { for name, c in docker_container.node : name => "http://localhost:${c.ports[0].external}" }
}
```

3. `lab12/terraform/inventory.tftpl`:

```text
[web]
%{ for name, port in nodes ~}
${name} host_port=${port}
%{ endfor ~}

[web:vars]
ansible_connection=community.docker.docker
```

4. `lab12/ansible/ansible.cfg`:

```ini
[defaults]
inventory = ./inventory.ini
interpreter_python = auto_silent
```

5. `lab12/ansible/bootstrap.yml`:

```yaml
- name: Bootstrap Python on new nodes
  hosts: web
  gather_facts: false
  tasks:
    - name: Install Python if missing
      ansible.builtin.raw: test -e /usr/bin/python3 || (apt-get update && apt-get install -y python3 python3-apt)
      register: bootstrap
      changed_when: "'Setting up python3' in bootstrap.stdout"
```

6. `lab12/ansible/rolling.yml`:

```yaml
- name: Rolling update of the web tier
  hosts: web
  serial: 1
  max_fail_percentage: 0
  vars:
    fail_host: ""

  pre_tasks:
    - name: Announce this batch
      ansible.builtin.debug:
        msg: "Updating {{ inventory_hostname }} to version {{ app_version }}"

  roles:
    - role: webserver

  post_tasks:
    - name: Simulate a failure on one host (lab only)
      ansible.builtin.fail:
        msg: "Simulated failure on {{ inventory_hostname }}"
      when: inventory_hostname == fail_host

    - name: Health check from the control node
      ansible.builtin.uri:
        url: "http://localhost:{{ host_port }}/health"
        return_content: true
      delegate_to: localhost
      register: health
      retries: 5
      delay: 2
      until: health.status == 200 and app_version in health.content
```

7. Build and configure:

```bash
cd ~/iac-labs/lab12/terraform
terraform init && terraform apply -auto-approve
cat ../ansible/inventory.ini

cd ../ansible
ansible-playbook bootstrap.yml
ansible-playbook rolling.yml -e app_version=1.0
```

8. Watch a rolling update. In a second terminal:

```bash
while true; do for p in 8081 8082 8083; do printf "%s " "$(curl -s localhost:$p/health)"; done; echo; sleep 1; done
```

In the first terminal:

```bash
ansible-playbook rolling.yml -e app_version=2.0
```

**Expected result:** Terraform creates three containers and writes `inventory.ini`. In the rolling run, the output shows one host per batch: web1 is fully updated and health-checked, then web2, then web3. The watch loop shows versions change one server at a time (`ok 2.0 ok 1.0 ok 1.0`, then `ok 2.0 ok 2.0 ok 1.0`, then all `2.0`).

**Break it & fix it:**

- Simulate a bad release on web2:

  ```bash
  ansible-playbook rolling.yml -e app_version=3.0 -e fail_host=web2
  ```

  web1 is updated to 3.0, web2 is updated but fails its post-deployment check, and because `max_fail_percentage: 0`, the play **stops**. web3 stays on 2.0. In production (with load balancer drain in `pre_tasks`), this protects most of your fleet from a bad release. Fix: run again without `fail_host`.
- Change `serial: 1` to `serial: "100%"` and run with a new version. All hosts change at once (no safety). Put it back.
- Add `web4 = 8084` to `web_nodes` and run `terraform apply`. The inventory file updates automatically. Run `bootstrap.yml` and `rolling.yml` to configure the new node. This is the Terraform -> Ansible hand-off.

**Cleanup:**

```bash
cd ~/iac-labs/lab12/terraform && terraform destroy -auto-approve
```

---

## Practice tasks

Try each task yourself first. Open the solution only after you try.

### Task 1 - Random names

Use the `hashicorp/random` provider to generate a name with `random_pet` and write it into a `local_file`.

<details>
<summary>Solution</summary>

```hcl
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "random_pet" "name" {
  length = 2
}

resource "local_file" "name" {
  filename = "${path.module}/name.txt"
  content  = "${random_pet.name.id}\n"
}
```

The name stays the same on every plan because it is saved in state. Use `-replace=random_pet.name` to get a new one.
</details>

### Task 2 - Output a computed map

Create three files with `for_each` and output a map of `file name => content length`.

<details>
<summary>Solution</summary>

```hcl
resource "local_file" "f" {
  for_each = { a = "one", b = "three", c = "eleven" }
  filename = "${path.module}/${each.key}.txt"
  content  = each.value
}

output "lengths" {
  value = { for k, f in local_file.f : f.filename => length(f.content) }
}
```
</details>

### Task 3 - Object variable with optional attributes

Create a variable `app` with `name` (required), `port` (optional, default 8080), and `replicas` (optional, default 1). Output the final object.

<details>
<summary>Solution</summary>

```hcl
variable "app" {
  type = object({
    name     = string
    port     = optional(number, 8080)
    replicas = optional(number, 1)
  })
  default = {
    name = "shop"
  }
}

output "app" {
  value = var.app
}
```

`optional()` with a default is available since Terraform 1.3.
</details>

### Task 4 - Explore functions in the console

In `terraform console`, split `10.20.0.0/16` into four /24 subnets, join a list with commas, and merge two maps.

<details>
<summary>Solution</summary>

```text
> [for i in range(4) : cidrsubnet("10.20.0.0/16", 8, i)]
> join(",", ["a", "b", "c"])
> merge({ a = 1 }, { b = 2, a = 3 })
```

Results: `10.20.0.0/24` to `10.20.3.0/24`, `"a,b,c"`, and `{ a = 3, b = 2 }` (the later map wins).
</details>

### Task 5 - On/off switch with count

Create a file only when `var.debug` is `true`. Output its path, or `null` when it does not exist.

<details>
<summary>Solution</summary>

```hcl
variable "debug" {
  type    = bool
  default = false
}

resource "local_file" "debug" {
  count    = var.debug ? 1 : 0
  filename = "${path.module}/debug.log"
  content  = "debug on\n"
}

output "debug_file" {
  value = one(local_file.debug[*].filename)
}
```

`one()` returns the single element or `null` for an empty list.
</details>

### Task 6 - Render a config file with templatefile

Write `app.conf.tftpl` with a loop over a list of backends and render it with `local_file`.

<details>
<summary>Solution</summary>

```text
# app.conf.tftpl
listen_port = ${port}
%{ for b in backends ~}
backend = ${b}
%{ endfor ~}
```

```hcl
resource "local_file" "conf" {
  filename = "${path.module}/app.conf"
  content = templatefile("${path.module}/app.conf.tftpl", {
    port     = 9000
    backends = ["10.0.0.11:8080", "10.0.0.12:8080"]
  })
}
```
</details>

### Task 7 - Containers from a map of objects

Create containers from a map where each value has `image` and `port`.

<details>
<summary>Solution</summary>

```hcl
variable "apps" {
  type = map(object({
    image = string
    port  = number
  }))
  default = {
    nginx  = { image = "nginx:1.27-alpine", port = 8091 }
    apache = { image = "httpd:2.4-alpine", port = 8092 }
  }
}

resource "docker_image" "app" {
  for_each     = var.apps
  name         = each.value.image
  keep_locally = true
}

resource "docker_container" "app" {
  for_each = var.apps
  name     = "app-${each.key}"
  image    = docker_image.app[each.key].image_id
  ports {
    internal = 80
    external = each.value.port
  }
}
```
</details>

### Task 8 - create_before_destroy and unique names

Add `lifecycle { create_before_destroy = true }` to a `docker_container` with a fixed name and change its image. What happens? How do you fix it?

<details>
<summary>Solution</summary>

The apply fails: Terraform tries to create the new container **before** destroying the old one, but the name is already taken (and so is the host port). Fix: make names unique, for example add a `random_id` that changes with the image, or let the platform generate names (`name_prefix` on AWS resources). Real-world example: launch templates and target groups use `name_prefix` with `create_before_destroy`.

```hcl
variable "image" {
  type    = string
  default = "nginx:1.27-alpine"
}

resource "random_id" "suffix" {
  byte_length = 2
  keepers = {
    image = var.image
  }
}

resource "docker_container" "web" {
  name  = "web-${random_id.suffix.hex}"
  image = var.image
  lifecycle {
    create_before_destroy = true
  }
}
```

(The host port must also be free, so in this example no fixed port is published.)
</details>

### Task 9 - CLI workspaces

Use `terraform workspace` to create `dev` and `test` copies of a `local_file` whose name includes the workspace.

<details>
<summary>Solution</summary>

```hcl
resource "local_file" "env" {
  filename = "${path.module}/env-${terraform.workspace}.txt"
  content  = "workspace=${terraform.workspace}\n"
}
```

```bash
terraform workspace new dev && terraform apply -auto-approve
terraform workspace new test && terraform apply -auto-approve
terraform workspace list
ls terraform.tfstate.d/
```

Each workspace has its own state under `terraform.tfstate.d/<name>/`.
</details>

### Task 10 - Postcondition

Add a `postcondition` that fails if the Docker container did not get an IP address after create.

<details>
<summary>Solution</summary>

```hcl
resource "docker_container" "web" {
  name  = "post-web"
  image = docker_image.nginx.image_id

  lifecycle {
    postcondition {
      condition     = length(self.network_data) > 0 && self.network_data[0].ip_address != ""
      error_message = "Container did not get an IP address."
    }
  }
}
```

`self` refers to the resource's own attributes inside a postcondition.
</details>

### Task 11 - Terraform with kind (Kubernetes in Docker)

Create a kind cluster and use the Kubernetes provider to create a namespace and a ConfigMap.

<details>
<summary>Solution</summary>

```bash
kind create cluster --name iac
kubectl config current-context   # kind-iac
```

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.35"
    }
  }
}

provider "kubernetes" {
  config_path    = "~/.kube/config"
  config_context = "kind-iac"
}

resource "kubernetes_namespace_v1" "lab" {
  metadata {
    name = "iac-lab"
  }
}

resource "kubernetes_config_map_v1" "app" {
  metadata {
    name      = "app-config"
    namespace = kubernetes_namespace_v1.lab.metadata[0].name
  }
  data = {
    LOG_LEVEL = "info"
  }
}
```

Check with `kubectl get cm -n iac-lab`. Clean up with `terraform destroy` and `kind delete cluster --name iac`.
</details>

### Task 12 - Ansible: create users with a loop

Create users `deploy` and `monitor` on all web hosts, each with a different shell.

<details>
<summary>Solution</summary>

```yaml
- name: Users
  hosts: web
  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item.name }}"
        shell: "{{ item.shell }}"
        create_home: true
      loop:
        - { name: deploy, shell: /bin/bash }
        - { name: monitor, shell: /usr/sbin/nologin }
      loop_control:
        label: "{{ item.name }}"
```
</details>

### Task 13 - Ansible: conditionals with facts

Install `htop` only on Debian-family hosts and print a message on other hosts.

<details>
<summary>Solution</summary>

```yaml
- name: Facts and conditions
  hosts: all
  tasks:
    - name: Install htop on Debian family
      ansible.builtin.apt:
        name: htop
        state: present
      when: ansible_facts['os_family'] == "Debian"

    - name: Message for other systems
      ansible.builtin.debug:
        msg: "Skipping {{ inventory_hostname }} ({{ ansible_facts['os_family'] }})"
      when: ansible_facts['os_family'] != "Debian"
```
</details>

### Task 14 - Ansible: register and changed_when

Read the nginx version with a command, never report `changed`, and print only the version line.

<details>
<summary>Solution</summary>

```yaml
- name: Read nginx version
  hosts: web
  gather_facts: false
  tasks:
    - name: Get version
      ansible.builtin.command: nginx -v
      register: nginx_v
      changed_when: false

    - name: Show it
      ansible.builtin.debug:
        msg: "{{ nginx_v.stderr }}"
```

`nginx -v` prints to stderr, which is a nice detail to notice.
</details>

### Task 15 - Ansible: encrypt one variable

Encrypt a single value with `ansible-vault encrypt_string` and use it inside a normal vars file.

<details>
<summary>Solution</summary>

```bash
ansible-vault encrypt_string --vault-password-file .vault_pass 'p@ssw0rd' --name 'vault_db_password'
```

Paste the output (it starts with `vault_db_password: !vault |`) into `group_vars/web/vars.yml`. The rest of the file stays readable. Run playbooks with `--vault-password-file .vault_pass`.
</details>

### Task 16 - Ansible: tags and listing

Tag the template tasks in your role with `config`, list tasks, and run only the config tasks on web1.

<details>
<summary>Solution</summary>

```yaml
- name: Deploy site config
  ansible.builtin.template:
    src: default-site.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
  notify: Reload nginx
  tags: [config]
```

```bash
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --tags config --limit web1 --vault-password-file .vault_pass
```
</details>

### Task 17 - Ansible: block and rescue

Write a block that tries to download a file from a bad URL and, on failure, writes a fallback file instead.

<details>
<summary>Solution</summary>

```yaml
- name: Block and rescue
  hosts: web
  tasks:
    - name: Try download, fall back on error
      block:
        - name: Download
          ansible.builtin.get_url:
            url: https://invalid.example.invalid/file.txt
            dest: /root/file.txt
            timeout: 5
      rescue:
        - name: Write fallback
          ansible.builtin.copy:
            content: "fallback\n"
            dest: /root/file.txt
            mode: "0644"
      always:
        - name: Done
          ansible.builtin.debug:
            msg: "Finished on {{ inventory_hostname }}"
```

The PLAY RECAP shows `rescued=1` for each host.
</details>

---

## Challenges

These are bigger and closer to real work. Each has a full solution.

### Challenge 1 - Refactor count to for_each with zero destroys

You have this code in production:

```hcl
variable "buckets" {
  type    = list(string)
  default = ["logs", "assets", "backup"]
}

resource "local_file" "bucket" {
  count    = length(var.buckets)
  filename = "${path.module}/buckets/${var.buckets[count.index]}.txt"
  content  = var.buckets[count.index]
}
```

Change it to `for_each` keyed by name. The plan must show **0 to add, 0 to change, 0 to destroy**.

<details>
<summary>Solution</summary>

```hcl
variable "buckets" {
  type    = list(string)
  default = ["logs", "assets", "backup"]
}

resource "local_file" "bucket" {
  for_each = toset(var.buckets)
  filename = "${path.module}/buckets/${each.key}.txt"
  content  = each.key
}

moved {
  from = local_file.bucket[0]
  to   = local_file.bucket["logs"]
}

moved {
  from = local_file.bucket[1]
  to   = local_file.bucket["assets"]
}

moved {
  from = local_file.bucket[2]
  to   = local_file.bucket["backup"]
}
```

`terraform plan` shows three `has moved to` lines and no changes. After everyone has applied, the `moved` blocks can be removed. For long lists, generate the blocks with a small script, because `moved` blocks cannot use `for_each`.
</details>

### Challenge 2 - A tested, validated module

Write a module `modules/site` that creates an nginx container. Requirements:

- inputs: `name` (lowercase letters and dashes only), `port` (8000-8999)
- output: `url`
- a `terraform test` file with: one passing plan, one test that expects the name validation to fail, one test that expects the port validation to fail

<details>
<summary>Solution</summary>

`modules/site/main.tf`:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

variable "name" {
  type = string
  validation {
    condition     = can(regex("^[a-z-]+$", var.name))
    error_message = "name may contain only lowercase letters and dashes."
  }
}

variable "port" {
  type = number
  validation {
    condition     = var.port >= 8000 && var.port <= 8999
    error_message = "port must be between 8000 and 8999."
  }
}

resource "docker_image" "nginx" {
  name         = "nginx:1.27-alpine"
  keep_locally = true
}

resource "docker_container" "this" {
  name  = var.name
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = var.port
  }
}

output "url" {
  value = "http://localhost:${var.port}"
}
```

`modules/site/tests/site.tftest.hcl`:

```hcl
provider "docker" {}

variables {
  name = "my-site"
  port = 8100
}

run "valid_inputs_plan" {
  command = plan

  assert {
    condition     = output.url == "http://localhost:8100"
    error_message = "URL is wrong."
  }
}

run "bad_name" {
  command = plan
  variables {
    name = "My_Site"
  }
  expect_failures = [var.name]
}

run "bad_port" {
  command = plan
  variables {
    port = 80
  }
  expect_failures = [var.port]
}
```

Run `cd modules/site && terraform init && terraform test`. All three runs pass. Because every run uses `command = plan`, no containers are created.
</details>

### Challenge 3 - Fix a non-idempotent playbook

This playbook "works" but reports changes on every run and has hidden bugs. Make it idempotent and safe. The second run must show `changed=0`.

```yaml
- name: Bad playbook
  hosts: web
  tasks:
    - name: Install packages
      ansible.builtin.shell: apt-get update && apt-get install -y nginx curl

    - name: Set worker processes
      ansible.builtin.shell: echo "worker_processes 2;" >> /etc/nginx/nginx.conf

    - name: Create app dir
      ansible.builtin.command: mkdir /opt/app

    - name: Reload nginx every time
      ansible.builtin.shell: nginx -s reload
```

<details>
<summary>Solution</summary>

```yaml
- name: Good playbook
  hosts: web
  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name: [nginx, curl]
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Set worker processes
      ansible.builtin.lineinfile:
        path: /etc/nginx/nginx.conf
        regexp: '^\s*worker_processes\s'
        line: "worker_processes 2;"
      notify: Reload nginx

    - name: Create app dir
      ansible.builtin.file:
        path: /opt/app
        state: directory
        mode: "0755"

    - name: Start nginx if not running (container lab)
      ansible.builtin.command: nginx
      args:
        creates: /run/nginx.pid

  handlers:
    - name: Reload nginx
      ansible.builtin.shell: nginx -t && nginx -s reload
```

What changed and why:

- `shell apt-get` -> `apt` module: knows if packages are already installed.
- `echo >>` -> `lineinfile` with `regexp`: replaces the existing line instead of adding a duplicate (the original also broke nginx with duplicate directives).
- `mkdir` -> `file state=directory`: does not fail when the folder exists.
- Reload on every run -> handler: reload only when the config changed, and test the config first.
</details>

### Challenge 4 - Canary rollout with automatic stop

Write a playbook for the Lab 12 web group that:

- updates 1 host first (canary), then the rest in batches of 50%
- stops everything if any host fails
- after each host, checks `/health` returns the new version
- at the very end, prints one summary message (only once, not per host)

<details>
<summary>Solution</summary>

```yaml
- name: Canary rollout
  hosts: web
  serial: [1, "50%"]
  max_fail_percentage: 0

  roles:
    - role: webserver

  post_tasks:
    - name: Health check
      ansible.builtin.uri:
        url: "http://localhost:{{ host_port }}/health"
        return_content: true
      delegate_to: localhost
      register: health
      retries: 5
      delay: 2
      until: health.status == 200 and app_version in health.content

- name: Summary
  hosts: web
  gather_facts: false
  tasks:
    - name: Print summary once
      ansible.builtin.debug:
        msg: "Rollout of {{ app_version }} finished on {{ ansible_play_hosts_all | length }} hosts"
      run_once: true
```

Run with `ansible-playbook canary.yml -e app_version=4.0`. Percentages in `serial` are calculated from the total number of hosts and rounded down (never below 1). With 3 hosts, 50% of 3 is 1, so the batches are web1, web2, web3. With 10 hosts, the batches would be 1, 5, and then the remaining 4 (the last value repeats). Because of `max_fail_percentage: 0`, a failure stops the rollout and the summary play has no hosts left to run on.
</details>

### Challenge 5 - Split a state file safely

You have one root module (`app/`) that manages two Docker networks: `docker_network.app` and `docker_network.shared` (named `shared-net`). Move `docker_network.shared` to a new root module (`shared/`) with its own state, **without deleting or re-creating** the network.

<details>
<summary>Solution</summary>

Step 1 - get the ID with `docker network inspect -f '{{.Id}}' shared-net`, then create `shared/main.tf` with the resource and an import block:

```hcl
# shared/main.tf
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

import {
  to = docker_network.shared
  id = "PASTE_NETWORK_ID"
}

resource "docker_network" "shared" {
  name = "shared-net"
}
```

Step 2 - in `app/main.tf`, delete the resource block and add:

```hcl
removed {
  from = docker_network.shared

  lifecycle {
    destroy = false
  }
}
```

Step 3 - order of operations:

```bash
cd shared && terraform init && terraform plan   # 1 to import, 0 to add/change/destroy
terraform apply
cd ../app && terraform plan                     # 0 to destroy, 1 forgotten
terraform apply
```

Step 4 - if `app` still needs values from `shared`, read them with a data source (`data "docker_network" "shared" { name = "shared-net" }`) or with `terraform_remote_state`.

Why this order: import into the new state first, so that the object is always managed by at least one state. Both steps are visible in plans and can be reviewed in one pull request. The older way (`terraform state mv -state-out=...`) works on local state only and is not reviewable.
</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md), then practise answers in [04-Interview-QA.md](04-Interview-QA.md).

Back to [README.md](README.md)

