# CLAUDE.md — tf-modules

This file documents the codebase structure, conventions, and workflows for AI assistants working in this repository.

## Repository Purpose

A collection of reusable Terraform modules for AWS infrastructure. Each module wraps an official [terraform-aws-modules](https://registry.terraform.io/namespaces/terraform-aws-modules) community module and exposes a curated, opinionated interface.

## Directory Structure

```
tf-modules/
├── CLAUDE.md           # This file
├── README.md           # Minimal project readme
└── aws/                # AWS provider modules
    ├── EC2/            # EC2 instance + security group module
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── VPC/            # VPC with subnets and NAT gateway module
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

New modules go under `aws/<SERVICE>/` following the same three-file layout.

## Module Conventions

### File layout

Every module must contain exactly three files:

| File | Purpose |
|------|---------|
| `main.tf` | Single `module` block delegating to the upstream terraform-aws-modules source |
| `variables.tf` | All input variable declarations |
| `outputs.tf` | All output value declarations |

Do not add `versions.tf`, `providers.tf`, or `locals.tf` unless the module genuinely requires them — keep modules thin wrappers.

### Variable naming

- Use `snake_case` for all variable names.
- For module-level grouping, prefix variables with the service name (e.g., `vpc_name`, `vpc_cidr`). The EC2 module currently lacks this prefix — new variables added there should use `instance_` or `ec2_` as a prefix for consistency.
- Always include a `description` field. (The EC2 module is missing descriptions — add them when touching those variables.)
- Always use quoted variable names: `variable "name" {}`, not `variable name {}`.
- Variables without sensible defaults must be required (no `default` block).

### Output naming

- Use `snake_case`.
- Always include a `description` field (currently missing — add when touching outputs).
- Outputs are thin pass-throughs from the upstream module: `value = module.<name>.<output>`.

### Module source pinning

Always pin the upstream module to an explicit version:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.0.1"
  ...
}
```

When upgrading a version, update it in `main.tf` and note the change in the commit message.

### Commented-out code

Several variables and arguments are currently commented out (e.g., `key_name`, `vpc_security_group_ids`, `vpc_tags`). These represent intentionally deferred features. Do not delete them without understanding why they were deferred. Do not uncomment them without implementing the full wiring (variable → main.tf argument → output if needed).

## Current Modules

### `aws/EC2`

Wraps [`terraform-aws-modules/ec2-instance/aws` v6.0.1](https://registry.terraform.io/modules/terraform-aws-modules/ec2-instance/aws/6.0.1).

**Required inputs:** `instance_ami`, `instance_type`, `tags`, `subnet_id`, `create_security_group`, `security_group_description`, `security_group_ingress_rules`, `security_group_name`, `security_group_vpc_id`

**Optional inputs:** `associate_public_ip_address` (default `false`)

**Outputs:** `arn`, `private_ip`, `public_ip`

**Known issues / tech debt:**
- Variable names `instance_ami`, `tags` use no quotes in the `variable` keyword — fix on next touch.
- No `description` on any variable or output.
- Commented-out `key_name` and `vpc_security_group_ids` indicate planned SSH key and external SG support.

### `aws/VPC`

Wraps [`terraform-aws-modules/vpc/aws` v6.0.1](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/6.0.1).

**Required inputs:** `vpc_name`, `vpc_cidr`, `vpc_azs`

**Optional inputs:** `vpc_private_subnets` (default `["10.0.1.0/24","10.0.2.0/24"]`), `vpc_public_subnets` (default `["10.0.3.0/24","10.0.4.0/24"]`), `enable_nat_gateway` (default `true`), `single_nat_gateway` (default `true`), `create_private_nat_gateway_route` (default `true`)

**Outputs:** `vpc_id`, `vpc_cidr_block`, `private_subnets`, `public_subnets`

**Known issues / tech debt:**
- `vpc_tags` is commented out in both `variables.tf` and `main.tf`; tagging support is incomplete.
- `vpc_azs` has no default — callers must always supply AZs explicitly.

## Development Workflow

### Prerequisites

- Terraform ≥ 1.3 (for `optional()` in object types, used in EC2's `security_group_ingress_rules`)
- AWS credentials configured in the environment

### Working on a module

```bash
cd aws/<MODULE>
terraform init          # downloads the upstream module
terraform validate      # syntax + type check
terraform plan          # requires real AWS credentials and a tfvars file
```

There is no shared `terraform.tfvars` — callers supply their own. Do not commit `.tfvars` files or `.terraform/` directories.

### Adding a new module

1. Create `aws/<SERVICE>/` with `main.tf`, `variables.tf`, `outputs.tf`.
2. Source an official terraform-aws-modules module and pin a specific version.
3. Expose only the arguments callers will actually need — keep the interface minimal.
4. Add descriptions to every variable and output.
5. Document the module in this file under **Current Modules**.

### Git workflow

- Development branch for AI-assisted work: `claude/claude-md-docs-qxgKz`
- Merge target: `main`
- Commit messages use imperative mood, lowercase, no period: e.g., `add rds module`, `fix ec2 variable quoting`

## What Does Not Exist Yet (but should)

The following are absent and worth adding as the repo matures:

| Missing | Why it matters |
|---------|---------------|
| `versions.tf` in each module | Enforces minimum Terraform and AWS provider versions |
| `.gitignore` | Prevents accidental commits of `.terraform/`, `*.tfstate`, `*.tfvars` |
| `examples/` directory | Shows callers how to compose modules together |
| CI pipeline (GitHub Actions) | Runs `terraform validate` and `terraform fmt --check` on PRs |
| `terraform fmt` enforcement | Current code is not consistently formatted |
| Variable `validation` blocks | Catches invalid inputs (e.g., bad CIDR format) early |
| Output `description` fields | Required for generated documentation |
| `.tflint.hcl` | Lint rules for AWS-specific best practices |

## Code Quality Notes for AI Assistants

- **Do not silently remove commented-out code** — it represents deferred intent. Ask or note the removal in the commit message.
- **Always run `terraform validate`** after editing any `.tf` file before committing.
- **Match the style of the file being edited** — if a file uses 4-space indentation, keep it.
- **Do not add new modules without updating this CLAUDE.md** under **Current Modules**.
- **Do not introduce a `provider` block inside a module** — provider configuration belongs in the calling root module, not reusable child modules.
- The EC2 module's `security_group_ingress_rules` type uses `optional()` — this requires Terraform ≥ 1.3; do not backport to an older syntax without understanding the impact.
