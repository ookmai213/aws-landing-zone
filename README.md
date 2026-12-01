# AWS Landing Zone — Single-Account Infrastructure Lab

A staged AWS infrastructure project demonstrating Terraform, VPC networking, secure administrative access, RHEL configuration management, remote state, GitHub Actions and Python-based infrastructure validation.

This is a **single-account, single-AZ learning environment**, not a full AWS Control Tower or enterprise multi-account landing zone. Its purpose is to demonstrate the foundational building blocks of cloud infrastructure engineering.

## Architecture

Region: `ap-south-1` (Mumbai). Both subnets are configured in `ap-south-1a`.

```mermaid
flowchart TB
    Admin["Administrator / Ansible controller"]
    Internet["Internet"]
    subgraph AWS["AWS account · ap-south-1"]
        State["S3 Terraform state · versioned and encrypted"]
        subgraph VPC["VPC · 10.0.0.0/16"]
            IGW["Internet gateway"]
            subgraph PUB["Public subnet · 10.0.1.0/24"]
                Bastion["RHEL 9 bastion · t3.micro · public IP"]
                NAT["NAT gateway · Elastic IP"]
                PRT["Public route table · default to IGW"]
            end
            subgraph PRIV["Private subnet · 10.0.2.0/24"]
                RHEL["RHEL 9 server · t3.micro · private IP"]
                RT["Private route table · default to NAT"]
            end
            Bastion -->|"SSH TCP 22 · bastion SG reference"| RHEL
            RHEL -->|"Outbound traffic"| RT
            RT --> NAT
            NAT --> PRT
            PRT --> IGW
        end
    end
    Admin -->|"SSH TCP 22 · trusted public IPv4 /32"| Bastion
    IGW <--> Internet
    Admin -. "Terraform state" .-> State
```

The diagram represents the infrastructure defined in Terraform, not a claim that the resources are currently running.

### Network and access design

| Component | Configuration | Purpose |
|---|---|---|
| VPC | 10.0.0.0/16; DNS support and hostnames enabled | Isolated network and DNS resolution |
| Public subnet | 10.0.1.0/24; public IP mapping enabled | Bastion and public NAT gateway |
| Private subnet | 10.0.2.0/24 | RHEL workload without a public IP |
| Public route table | 0.0.0.0/0 → internet gateway | Internet connectivity for public resources |
| Private route table | 0.0.0.0/0 → NAT gateway | Outbound internet access for private workloads |
| Bastion security group | TCP 22 from operator IPv4 /32 | Restricted administrative access |
| Private security group | TCP 22 from bastion security group | SSH access through bastion only |
| Public security group | TCP 22 from operator IP; TCP 80 from anywhere | Defined but not attached to either instance |

Both attached security groups permit outbound traffic. No HTTPS ingress rule is implemented, despite the public security group's description mentioning HTTPS. No public web application, load balancer, or HTTPS endpoint is deployed by this configuration.

A private workload can reach the internet through the NAT gateway, but the NAT gateway does not provide an unsolicited inbound path. A bastion provides an authenticated SSH jump path. Security groups are stateful; route tables determine forwarding, not authorization.

## Repository structure and learning stages

| Stage | Source | Learning objective |
|---|---|---|
| 1 | [stage1-first-resource/main.tf](stage1-first-resource/main.tf) | First Terraform-managed S3 bucket; providers, resources and state |
| 2 | [stage2-vpc/main.tf](stage2-vpc/main.tf), [variables.tf](stage2-vpc/variables.tf) | VPC, subnets, gateways, route tables, security groups, AMI lookup, key pair and EC2 |
| 3 | [stage3-ansible/harden.yml](stage3-ansible/harden.yml), [inventory.example.ini](stage3-ansible/inventory.example.ini) | Configure a private RHEL host through a bastion |
| 4 | [stage4-remote-state-setup/main.tf](stage4-remote-state-setup/main.tf) | S3 state bootstrap, encryption, versioning and public-access protection |
| 5 | [stage5-validation/validate.py](stage5-validation/validate.py) | AWS API checks and end-to-end SSH verification |
| Automation | [.github/workflows/terraform.yml](.github/workflows/terraform.yml) | Terraform format, initialization, validation, plan and conditional apply |

The original network blueprint is available at [stage2-vpc/blueprint.png](stage2-vpc/blueprint.png). The code and architecture above are the reference for the current intended configuration.

## Terraform and remote state

The Terraform roots use the AWS provider constraint `~> 5.0`. Stage 1 creates a separate demonstration S3 bucket. Stage 4 bootstraps the S3 bucket required by Stage 2; the **operational dependency order is Stage 4 before Stage 2**, even though the learning stages were numbered differently.

Stage 2 uses an S3 backend in Mumbai with a dedicated state key, encryption enabled and native S3 lockfile locking (`use_lockfile = true`). Stage 4 enables S3 versioning, SSE-S3 (AES256), all four public-access-block settings and Terraform `prevent_destroy` for the bucket. Versioning helps recover previous state versions; locking prevents conflicting concurrent state operations. Neither is a substitute for least-privilege access.

The bucket name is fixed in the current code and must be globally unique. If adapting the project, keep the bootstrap bucket and backend configuration consistent. State may contain sensitive infrastructure data and must not be committed to Git. The bootstrap root's own state is separate from Stage 2's remote state.

EC2 instances use a dynamically selected RHEL 9 x86_64 HVM AMI and an existing public SSH key embedded in the Terraform source. The corresponding private key is required for access and must never be committed or shared. Replace the public key with your own before any new deployment; do not assume the existing key is available.

## Configuration management (Ansible)

Stage 3 targets the private RHEL server using an example inventory with a bastion ProxyCommand. It connects initially as `ec2-user`, escalates privileges and:

- Creates a dedicated administrator in the `wheel` group and installs the public SSH key.
- Configures passwordless sudo for wheel members and disables password-based and direct root SSH login.
- Creates a 1 GiB swap file when absent and adds a persistent fstab entry.
- Installs and starts firewalld, permits SSH and HTTP, and disables the Cockpit service rule.

The private EC2 security group still permits only SSH from the bastion; opening HTTP in the host firewall does not independently expose HTTP through AWS. Validate alternate administrative access before changing SSH authentication. The playbook restarts sshd unconditionally; a handler would improve idempotency. Swap creation is conditional on file existence, not actual activation; a partial failure can require manual recovery. Review passwordless sudo and SSH configuration drop-ins before production use.

## CI/CD and verification evidence

The GitHub Actions workflow runs on relevant Stage 2 or workflow-file changes to main and pull requests, and supports manual dispatch. It configures AWS credentials from repository secrets, installs Terraform, checks formatting, initializes the backend, validates configuration and creates a plan. On a push to main, it applies the saved plan with `-auto-approve`.

**Important:** this is a deployment-capable workflow, not just offline validation. Do not push changes to Stage 2 or the workflow until the plan, cost and authorization have been reviewed. Documentation-only changes are outside the configured push path filters.

The [October 25, 2026 workflow run](https://github.com/ookmai213/aws-landing-zone/actions/runs/40176586120) at commit `d966a34` records successful credential configuration, format, init, validate, plan and apply steps. This is historical CI evidence, not proof of current AWS resources, current security posture, or successful Ansible execution.

The workflow currently uses long-lived credential secrets (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) and `MY_IP`. Prefer short-lived OIDC role credentials, least-privilege policies, separate validation and protected deployment jobs, and explicit approval before apply. Avoid exposing credentials to untrusted PR workflows.

## Safe local review

No AWS resources are necessary to study the repository. From a clean checkout, with Terraform and the required provider available:

```bash
terraform -chdir=stage1-first-resource fmt -check
terraform -chdir=stage2-vpc fmt -check
terraform -chdir=stage4-remote-state-setup fmt -check

terraform -chdir=stage2-vpc init -backend=false
terraform -chdir=stage2-vpc validate

python3 -m py_compile stage5-validation/validate.py
```

Use a fresh disposable checkout for backend-disabled initialization; do not reconfigure a working deployment's state directory merely to run offline checks. Provider downloads can require internet access. These commands do not create AWS resources. Formatting, syntax and schema checks are not runtime tests. For Ansible syntax checks, install the required Ansible collections (including `ansible.posix` for the relevant modules) and use the example inventory.

## Deployment runbook — only after explicit approval

1. Verify the intended AWS account, region, caller identity, budget, permissions and any existing resources/state. Never assume a previous deployment has been destroyed.
2. Correct the SSH input convention: `my_ip` is currently described as a CIDR, but the two security-group rules append `/32`. With the existing implementation supply a plain IPv4 address such as `203.0.113.10` (documentation example only); use your actual trusted public IPv4 address in a real plan. Fix the variable description/validation before general reuse.
3. Verify ownership of the S3 backend bucket; bootstrap Stage 4 only if necessary, with a reviewed plan. Do not create a duplicate backend or overwrite existing state.
4. Initialize Stage 2 using the intended backend, then validate and review a saved Terraform plan. Check resource creation, changes, replacement, costs and all security rules. Apply only the explicitly approved plan.
5. Obtain the bastion public IP and private instance IP using authorized AWS queries. The existing `instance_public_ip` output is expected to be empty for the private host; a private IP output would be more useful. Fill a local copy of the inventory with the actual addresses and key path.
6. Test SSH via the bastion before running hardening. Review the playbook in a disposable or authorized host environment, execute it with the correct inventory and verify a second authenticated session before closing the original session.
7. Install `boto3` and `paramiko` in an isolated Python virtual environment. Run Stage 5 with authorized read access to EC2 and the correct private key. Inspect both successful and failed checks; independently verify hardening, routing and permissions.
8. Record the evidence, then review whether resources should remain running. For teardown, inspect a destroy plan for the Stage 2 state, obtain approval and verify resource removal. Do not delete the remote-state bucket while infrastructure depends on it. The protected/versioned backend and separate Stage 1 bucket need their own lifecycle decisions.

## Validation and troubleshooting

| Symptom | Investigate |
|---|---|
| Terraform cannot initialize | Bucket existence, backend region, IAM permissions, encryption and lockfile permissions |
| State lock error | Active Terraform operation and lock ownership; never force-unlock blindly |
| Invalid SSH CIDR | Check whether `/32` has been appended twice |
| Bastion SSH timeout | Public IP, internet gateway, subnet association, route, trusted IP, SG, NACL and sshd |
| Private SSH timeout | Bastion reachability, private IP, referenced SG, host firewall and sshd |
| Permission denied (publickey) | Correct private key, username, authorized key and permissions |
| Private server cannot reach package repositories | Private default route, NAT status, Elastic IP, public subnet route, DNS and egress |
| Ansible hardening failed | Inventory, proxy connection, sudo, collections, SSH config syntax and task output |
| Unexpected AWS bill | NAT gateway hours/data processing, instances, EBS, public IPv4, S3 and data transfer |

The Python validator checks running instances, bastion public IP, absence of a private server public IP, expected security group starting ports and a hostname command over an SSH tunnel. It does not prove source-CIDR restrictions, full port ranges, all protocols, VPC membership, routing, host hardening or NAT health. Its lookups are name-based, and it accepts unknown SSH host keys via Paramiko AutoAddPolicy. For robust verification, constrain lookups to the expected VPC and instance IDs, validate complete rules, verify host keys, inspect command exit status and ensure connection cleanup on errors.

## Cost, security and production boundaries

- Two EC2 instances, EBS storage, a NAT gateway, public IPv4 addresses and data transfer may incur charges. The NAT gateway can accrue hourly charges while idle; stopping EC2 instances does not remove the NAT gateway. RHEL pricing and account-specific credits must be checked separately. No free-tier or zero-cost claim is made.
- The design uses one AZ, one bastion and one NAT gateway; it does not provide multi-AZ high availability. No organization structure, account vending, SCPs, centralized audit logging, IAM role design, SSM access, VPC flow logs, or managed guardrails are implemented here.
- Before production use: protect apply with approvals, use OIDC, scope IAM and security group egress, require IMDSv2 and explicit EBS encryption, manage SSH keys securely, strengthen state access and audit controls, add network and host observability, and improve validation.
- For learning, consider SSM Session Manager as an alternative to a publicly reachable bastion, and assess simpler network patterns if NAT costs outweigh the exercise's goals.

## Project status

| Area | Status |
|---|---|
| Terraform infrastructure and backend configuration | Implemented in repository |
| GitHub Actions plan and apply | Historical successful run at d966a34 |
| Ansible hardening and Python validation | Implemented; fresh runtime results not verified in this documentation review |
| Current deployed inventory, AWS charges and account configuration | Unknown; requires authorized live AWS inspection |
| Multi-account governance and production hardening | Not implemented |

Reviewed source baseline: [d966a344](https://github.com/ookmai213/aws-landing-zone/commit/d966a3449507efc74cb792f1cf1dffa98110f477). This README documents the existing implementation without changing Terraform, Ansible, validation code or workflows.

## Portfolio focus

This project demonstrates infrastructure provisioning, subnet routing, network isolation, bastion-based administration, infrastructure state management, configuration management, automation and infrastructure verification. It complements the [Cloud Deployment Platform](https://github.com/ookmai213/cloud-deployment-platform), which focuses on application delivery, containerization, CI/CD and observability. Together they illustrate the distinction between building the cloud foundation and operating workloads on top of it.
