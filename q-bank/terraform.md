# Terraform Interview Notes

## 1. Terraform Fundamentals & Architecture

### 1. What is Terraform?
Terraform is an **Infrastructure as Code (IaC)** tool used to create, update and manage infrastructure through configuration files.

**Example:** Creating AWS EC2, S3, VPC and RDS resources using code.

### 2. What is Infrastructure as Code (IaC)?
IaC means managing infrastructure through code instead of manually creating it.

**Benefits:**
- Automation and consistency.
- Version control and collaboration.
- Faster deployments.
- Reduced human errors.

### 3. Declarative vs Imperative IaC

| Declarative | Imperative |
|---|---|
| Defines what is required. | Defines how to achieve it. |
| Terraform | Shell scripts |
| Tool decides execution steps. | User specifies execution steps. |

### 4. Terraform vs Ansible
- **Terraform:** Primarily provisions infrastructure like EC2, networks and databases.
- **Ansible:** Primarily configures existing servers, installs packages and manages software.

### 5. Why is Terraform cloud-agnostic?
Terraform uses **providers** to communicate with different platforms through their APIs.

Examples: AWS, Azure and GCP.

### 6. What are Terraform's competitors?
- AWS CloudFormation – AWS-specific IaC.
- Azure Bicep – Azure infrastructure.
- Pulumi – Uses programming languages like Python and TypeScript.
- OpenTofu – Open-source Terraform fork.
- Ansible – Configuration management with provisioning capabilities.

### 7. Explain Terraform's core workflow.

**Write → Plan → Apply**

1. Write infrastructure configuration in `.tf` files.
2. `terraform plan` previews proposed changes.
3. `terraform apply` executes the changes after approval.

### 8. What are Terraform's core architecture components?
- **CLI:** Accepts Terraform commands.
- **Core Engine:** Reads configuration and creates a dependency graph.
- **Providers:** Communicate with external APIs.
- **State:** Tracks managed infrastructure.

### 9. What are providers and resources?
- **Provider:** Plugin that connects Terraform to a platform.
- **Resource:** Infrastructure component Terraform manages.

Example: `aws` is a provider; `aws_instance` is a resource.

### 10. What is the basic structure of a Terraform configuration?

| Block | Purpose |
|---|---|
| `terraform` | Terraform settings and provider requirements |
| `provider` | Cloud provider configuration |
| `resource` | Creates infrastructure |
| `data` | Reads existing infrastructure |
| `variable` | Accepts input values |
| `locals` | Stores reusable expressions |
| `module` | Calls reusable configurations |
| `output` | Exposes useful values |

---

## 2. Terraform Commands & Workflow

### 11. What does `terraform init` do?
Initializes the Terraform working directory.

It:
- Downloads provider plugins.
- Initializes the backend.
- Downloads referenced modules.

### 12. What does `terraform plan` do?
Creates an execution plan by comparing configuration with the current infrastructure state.

It previews:
- Resources to create.
- Resources to update.
- Resources to destroy.

It does not apply changes.

### 13. `terraform apply` vs `terraform apply tfplan`

- `terraform apply`: Generates a fresh plan and normally asks for approval.
- `terraform apply tfplan`: Executes a previously saved plan.

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

Useful in CI/CD because the reviewed plan is the one applied.

### 14. What are `terraform validate` and `terraform fmt`?
- `terraform validate`: Checks configuration syntax and consistency.
- `terraform fmt`: Formats Terraform files into standard style.

Neither changes infrastructure.

### 15. Explain some other Terraform commands.

| Command | Purpose |
|---|---|
| `terraform console` | Test expressions interactively |
| `terraform graph` | Generate dependency graph |
| `terraform show` | Display state or saved plan |
| `terraform output` | Display output values |

### 16. What is `terraform destroy`?
Destroys infrastructure managed by the current Terraform state.

```bash
terraform destroy
```

To target a specific resource:

```bash
terraform destroy -target=aws_instance.example
```

Use targeting only in exceptional situations.

### 17. How do you recover from a stuck state lock?
If an operation crashes and leaves a stale lock, use:

```bash
terraform force-unlock LOCK_ID
```

First confirm that no other Terraform operation is running. Otherwise, state corruption may occur.

---

## 3. Terraform State Management

### 18. What is a Terraform state file?
`terraform.tfstate` is a JSON file that maps Terraform resources to real infrastructure.

It stores resource information and metadata required to calculate future changes.

### 19. Why use remote state?
Remote state stores infrastructure state centrally instead of on an individual developer's machine.

**Benefits:**
- Team collaboration.
- State locking.
- Versioning and recovery.
- Encryption and controlled access.

Examples: AWS S3 and Terraform Cloud.

### 20. What is state locking?
State locking prevents multiple users or processes from modifying the same state simultaneously.

It avoids conflicting operations and potential state corruption.

### 21. How do you secure sensitive data in state?
- Use an encrypted remote backend.
- Restrict backend access through IAM.
- Fetch secrets from a secrets manager.
- Mark sensitive variables using `sensitive = true`.

**Important:** Sensitive values can still exist in the state file. `sensitive = true` does not encrypt them.

### 22. What happens if you manually edit the state file?
Manual editing is risky because it can create a mismatch between Terraform state and actual infrastructure.

Prefer dedicated commands such as `terraform state` and `terraform import`.

### 23. What is infrastructure drift?
Drift occurs when actual infrastructure differs from the expected configuration/state.

**Common causes:**
- Manual changes through AWS Console.
- Changes by external automation.
- Failed or partial deployments.

### 24. How do you detect and fix drift?
Run:

```bash
terraform plan
```

If infrastructure differs, Terraform shows the proposed correction.

Two choices:
- Keep the manual change: update Terraform configuration.
- Reject the manual change: apply the configuration to restore the desired state.

`terraform plan -refresh-only` helps inspect and reconcile state with real infrastructure.

### 25. What is `terraform import`?
It brings an existing resource under Terraform management by adding its information to the state file.

```bash
terraform import aws_instance.example i-1234567890abcdef0
```

**Important:** It does not automatically generate the resource configuration. You must write the matching `.tf` block.

### 26. What is an import block?
Introduced in Terraform 1.5, it allows declarative imports through configuration.

```hcl
import {
  to = aws_instance.example
  id = "i-1234567890abcdef0"
}
```

- CLI import: Directly imports a resource into state.
- Import block: Makes the import part of a reviewable plan/apply workflow.

### 27. What is a moved block?
Used when renaming or moving a resource in Terraform configuration without destroying and recreating it.

```hcl
moved {
  from = aws_instance.old_name
  to   = aws_instance.new_name
}
```

Terraform updates the resource address in state.

### 28. What is a removed block?
Introduced in Terraform 1.7. It removes a resource from Terraform management without necessarily destroying the actual infrastructure.

```hcl
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false
  }
}
```

### 29. How do you recover corrupted Terraform state?
- Restore an earlier state version from remote backend history.
- If state is unavailable, import existing resources again.
- Match configuration with actual infrastructure.

**Prevention:** Use remote state with versioning and backups.

---

## 4. Variables, Outputs & Functions

### 30. Input variables vs Locals

| Input Variables | Locals |
|---|---|
| Receive external values. | Store internal expressions. |
| Configurable from outside. | Defined inside configuration. |
| Similar to function arguments. | Similar to local variables. |

### 31. How can you pass values to Terraform variables?

Three common methods:

```bash
terraform apply -var="region=us-east-1"
```

Using a variable file:

```bash
terraform apply -var-file="dev.tfvars"
```

Using environment variables:

```bash
export TF_VAR_region="us-east-1"
```

### 32. What is a `.tfvars` file?
It stores values for variables declared in Terraform configuration.

Example: `dev.tfvars` and `prod.tfvars`.

```hcl
region = "ap-south-1"
```

Useful for managing environment-specific configurations.

### 33. What are output values?
Outputs expose useful information from Terraform resources or modules.

Example:

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

View them using:

```bash
terraform output
```

### 34. What does `sensitive = true` do?
It hides sensitive values from normal CLI output.

```hcl
output "db_password" {
  value     = aws_db_instance.main.password
  sensitive = true
}
```

**Important:** It does not remove or encrypt the value in Terraform state.

### 35. What is `terraform_remote_state`?
It reads output values from another Terraform configuration's state file.

**Use case:** An application stack needs the VPC ID created by a separate networking stack.

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "my-tf-state"
    key    = "network/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

Access the output:

```hcl
data.terraform_remote_state.network.outputs.vpc_id
```

### 36. What are Terraform built-in functions?
Terraform provides functions to manipulate strings, numbers, collections and other values.

Common examples:

- `length()` – Returns collection/string length.
- `lookup()` – Retrieves a value from a map.
- `merge()` – Combines maps.
- `join()` / `split()` – Combines or separates strings.
- `cidrsubnet()` – Calculates subnet CIDR ranges.
- `jsonencode()` / `jsondecode()` – Converts JSON values.

---

## 5. Modules & Dependency Management

### 37. What is a Terraform module?
A module is a collection of related Terraform resources grouped together.

**Benefits:**
- Code reuse.
- Less duplication.
- Better organization.
- Consistent infrastructure.

Example: A reusable VPC module.

### 38. What is the typical module structure?

```text
modules/
  vpc/
    main.tf
    variables.tf
    outputs.tf
    README.md
```

- `main.tf`: Resources.
- `variables.tf`: Inputs.
- `outputs.tf`: Returned values.

### 39. Root module vs Child module
- **Root module:** Main configuration directory where Terraform commands are executed.
- **Child module:** Reusable module called by another module.

### 40. Why pin provider and module versions?
Version pinning prevents unexpected changes caused by newer provider or module releases.

Example:

```hcl
version = "~> 1.2"
```

It makes deployments more predictable.

### 41. What are Terraform version constraints?

| Operator | Meaning |
|---|---|
| `=` | Exact version |
| `!=` | Exclude version |
| `>` / `>=` | Greater than / equal |
| `<` / `<=` | Less than / equal |
| `~>` | Pessimistic version constraint |

Example:
- `~> 1.2` allows compatible 1.2.x updates, but not 1.3.0.
- `~> 1.2.0` allows patch updates within 1.2.x.

### 42. What is `.terraform.lock.hcl`?
It records the selected provider versions and checksums.

- Generated by `terraform init`.
- Usually committed to Git.
- Keeps provider versions consistent across machines and CI/CD.

### 43. What is provider aliasing?
It allows multiple configurations of the same provider, such as different AWS regions.

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "west_server" {
  provider = aws.west
}
```

### 44. `count` vs `for_each`

| count | for_each |
|---|---|
| Uses an integer. | Uses a map or set of strings. |
| Resources identified by index. | Resources identified by key. |
| `resource.example[0]` | `resource.example["web"]` |

### 45. When should you use `for_each` instead of `count`?
Use `for_each` when resources have identifiable keys or the collection may change.

Removing an item from `for_each` affects that specific key. With `count`, removing an item in the middle can shift indexes and cause unwanted replacements.

### 46. How does Terraform manage dependencies?
Terraform creates a dependency graph.

- **Implicit dependency:** Automatically detected through resource references.
- **Explicit dependency:** Defined using `depends_on`.

Example:

```hcl
vpc_id = aws_vpc.main.id
```

Terraform understands that the VPC must exist first.

### 47. How do you conditionally create a resource?

Use `count` with a conditional expression.

```hcl
resource "aws_instance" "example" {
  count = var.create_resource ? 1 : 0
}
```

If true, one instance is created; if false, none is created.

### 48. What are dynamic blocks?
Dynamic blocks generate repeated nested configuration blocks.

**Use case:** Creating multiple security group ingress rules from a list of ports instead of writing each block manually.

### 49. What is the lifecycle meta-argument?

It controls how Terraform creates, updates and destroys resources.

| Setting | Purpose |
|---|---|
| `create_before_destroy` | Creates replacement before destroying old resource |
| `prevent_destroy` | Prevents accidental destruction |
| `ignore_changes` | Ignores changes to selected attributes |
| `replace_triggered_by` | Triggers replacement when referenced resources change |

### 50. `terraform_data` vs `null_resource`
- `null_resource`: Resource from the external null provider, historically used for triggers and provisioners.
- `terraform_data`: Built-in Terraform resource used for similar purposes without an external provider.

For new configurations, prefer `terraform_data` where suitable.

### 51. What are Terraform provisioners?
Provisioners execute commands or scripts on local or remote machines during resource creation or destruction.

They are considered a **last resort** because Terraform cannot reliably model their actions in its dependency and execution plan.

---

## 6. Workspaces, Advanced Tools & Best Practices

### 52. Workspaces vs Modules

| Workspaces | Modules |
|---|---|
| Maintain separate state instances. | Organize reusable configuration. |
| Useful for lightweight environment separation. | Useful for code reuse. |
| Same configuration, different state. | Reusable infrastructure components. |

For stronger production isolation, separate directories and backends are often preferred.

### 53. How do you manage dev, staging and production?
- Use separate state files/backends.
- Pass environment-specific values through `.tfvars`.
- Reuse common infrastructure through modules.

Example:

```bash
terraform apply -var-file="dev.tfvars"
terraform apply -var-file="prod.tfvars"
```

### 54. Terraform Cloud vs Enterprise vs Open-source Terraform

- **Open-source Terraform:** CLI and core engine used locally or in CI/CD.
- **Terraform Cloud:** Managed SaaS platform with remote execution, team access and policy features.
- **Terraform Enterprise:** Self-hosted platform for organizations needing their own deployment environment.

### 55. What is Policy as Code?
Policy as Code means defining infrastructure rules in code and automatically checking them before deployment.

- **Sentinel:** HashiCorp policy framework.
- **OPA:** Open-source policy engine using Rego.

Example rule: Prevent deployment of publicly accessible production resources.

### 56. What is OpenTofu?
OpenTofu is an open-source fork of Terraform created after Terraform's licensing change in 2023.

It aims to provide a compatible IaC workflow using HCL.

### 57. What is Terragrunt?
Terragrunt is a wrapper around Terraform that helps manage large infrastructure configurations.

It provides:
- Reduced code duplication.
- Shared configuration.
- Backend generation.
- Multi-module orchestration.

### 58. What is Terraform's native testing framework?
Terraform supports native tests using `.tftest.hcl` files.

Run tests using:

```bash
terraform test
```

It helps verify infrastructure configurations and module behavior.

### 59. What is cost estimation in Terraform CI/CD?
Cost estimation predicts the expected infrastructure cost before deployment.

**Example:** Infracost analyzes Terraform plans and reports estimated cost changes in pull requests.

### 60. What is Atlantis?
Atlantis automates Terraform workflows through Git pull requests.

It can run:
- `terraform plan` on pull requests.
- `terraform apply` after approval.

This supports a review-based GitOps workflow.

### 61. What are Terraform best practices?
- Use reusable modules.
- Store state remotely.
- Enable state locking.
- Pin provider and module versions.
- Commit `.terraform.lock.hcl`.
- Use separate state for environments.
- Keep secrets out of source code.
- Review plans before applying.

### 62. How do you debug Terraform?
Useful commands:

```bash
terraform fmt -check
terraform validate
terraform plan
terraform show
```

For detailed logs:

```bash
TF_LOG=DEBUG terraform apply
```

Log levels include TRACE, DEBUG, INFO, WARN and ERROR.

---

## 7. AWS Integration & Scenario-Based Questions

### 63. How do you fetch secrets from AWS Secrets Manager?

Use the `aws_secretsmanager_secret_version` data source.

```hcl
data "aws_secretsmanager_secret_version" "db_creds" {
  secret_id = "prod/db/password"
}
```

This avoids hardcoding secrets in Terraform configuration.

**Important:** The retrieved secret can still be stored in Terraform state.

### 64. Someone manually changed an EC2 instance type in AWS Console. What will you do?
1. Run `terraform plan`.
2. Identify the infrastructure drift.
3. If the change is required, update Terraform code.
4. If not required, apply Terraform to restore the declared configuration.
5. Restrict unnecessary manual changes through IAM policies.

### 65. How do you prevent accidental deletion of an S3 bucket?

Use `prevent_destroy`.

```hcl
resource "aws_s3_bucket" "important" {
  bucket = "my-secure-bucket"

  lifecycle {
    prevent_destroy = true
  }
}
```

Terraform will reject a plan that destroys this resource while the protection remains configured.

### 66. Multiple engineers are modifying the same Terraform state. How do you prevent conflicts?
Use a remote backend with state locking.

This prevents simultaneous state modifications.

For AWS, the source suggests S3 with DynamoDB locking. The backend configuration must match the locking mechanism supported by your Terraform version.

### 67. How do you securely manage database credentials?
- Use AWS Secrets Manager or environment variables.
- Mark variables as `sensitive = true`.
- Never commit credentials to Git.
- Encrypt and restrict access to remote state.

Remember: Sensitive values may still exist in state.

### 68. EC2 deployment fails because its security group is not ready. How do you fix dependencies?

Prefer implicit dependencies through resource references.

```hcl
resource "aws_security_group" "web_sg" {
  name = "web-sg"
}

resource "aws_instance" "web" {
  ami             = "ami-123456"
  instance_type   = "t2.micro"
  security_groups = [aws_security_group.web_sg.name]
}
```

If no direct reference exists but ordering is required, use `depends_on`.

### 69. Why does Terraform recreate an RDS instance instead of updating it?
Some resource arguments require replacement instead of in-place updates.

**Solution:**
- Check provider documentation for replacement behavior.
- Avoid changing replacement-triggering arguments unnecessarily.
- If replacement is required, plan data migration and cutover to minimize downtime.

### 70. Multiple AWS accounts need identical S3 buckets. How do you avoid code duplication?
Create a reusable S3 module.

```hcl
module "s3" {
  source      = "./modules/s3"
  bucket_name = "project-storage"
}
```

Each account can reuse the same module with different inputs.

### 71. How do you integrate Terraform into CI/CD?
A typical pipeline:

1. Store Terraform code in Git.
2. Run `terraform fmt -check`.
3. Run `terraform validate`.
4. Generate `terraform plan`.
5. Review and approve the plan.
6. Apply the approved plan.

Store state remotely and use locking.

### 72. `terraform apply` fails because a required resource does not exist. How do you troubleshoot?
1. Run `terraform plan`.
2. Check whether the resource was manually deleted.
3. Inspect dependencies and configuration.
4. Use debug logs if necessary.

```bash
TF_LOG=DEBUG terraform apply
```

Fix the missing resource or configuration before retrying.

### 73. How do you replace an EC2 instance without downtime?
Use `create_before_destroy` where the infrastructure design supports it.

```hcl
lifecycle {
  create_before_destroy = true
}
```

The new instance should be created and pass health checks before the old instance is removed. A load balancer can help manage traffic during the replacement.

### 74. Terraform manages hundreds of resources in one state file, making deployments risky. What will you do?
Split the configuration into smaller independent stacks.

Example:
- Networking stack.
- IAM stack.
- Application infrastructure stack.

Each stack gets its own state file. Share required values through outputs and `terraform_remote_state`.

**Benefits:** Smaller blast radius, faster deployments and clearer team ownership.

---

## Quick Revision — Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize project |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform validate` | Validate configuration |
| `terraform fmt` | Format code |
| `terraform output` | Display outputs |
| `terraform state list` | List resources in state |
| `terraform import` | Import existing resource |
| `terraform workspace list` | List workspaces |
| `terraform refresh` | Refresh state (legacy workflow; prefer refresh-only planning) |
| `terraform test` | Run native tests |

## Most Important Topics for Interview

1. Terraform workflow and architecture.
2. Providers, resources and data sources.
3. State file, remote backend and locking.
4. Infrastructure drift and import.
5. Variables, locals and outputs.
6. Modules and module structure.
7. `count` vs `for_each`.
8. Implicit vs explicit dependencies.
9. Lifecycle rules.
10. Workspaces and environment management.
11. Terraform CI/CD workflow.
12. AWS-based troubleshooting scenarios.
