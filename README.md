# Terraform · EC2 + NGINX via Cloud-Init

<div align="center">

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![cloud-init](https://img.shields.io/badge/cloud--init-provisioning-blue?style=for-the-badge)

**Fully automated EC2 deployment — infrastructure provisioned by Terraform, server configured by cloud-init at boot. Zero manual steps after `terraform apply`.**

</div>

---

## What this deploys

```
terraform apply
      │
      ├── aws_security_group.web_sg
      │     ├── SSH  :22   → your IP only (var.my_ip)
      │     ├── HTTP :80   → 0.0.0.0/0
      │     └── egress     → all traffic
      │
      └── aws_instance.web_server
            ├── Ubuntu 22.04 LTS
            ├── user_data: cloud-init.yaml
            │     ├── installs: nginx, curl, git
            │     ├── writes:   /var/www/html/index.html
            │     │             /etc/nginx/sites-available/default
            │     └── runs:     systemctl enable/start nginx
            └── outputs: public IP + http:// URL
```

One command provisions the EC2 instance, locks down SSH to your IP, and boots a fully configured NGINX web server — no SSH required to set it up.

---

## File Structure

```
terraform/projects/
├── main.tf                    # EC2, security group, outputs
├── variables.tf               # Variable declarations
├── cloud-init.yaml            # Boot-time server configuration
├── terraform.tfvars.example   # Template — copy to terraform.tfvars
├── .gitignore                 # Keeps tfvars and state out of git
├── README.md                  ← you are here
└── screenshots/
    ├── cloud-init-terraform-apply-output.png
    ├── cloud-init-nginx-landing-page.png
    └── cloud-init-terraform-destroy-output.png
```

---

## Prerequisites

- Terraform installed (`brew install terraform` / [terraform.io](https://terraform.io))
- AWS CLI configured (`aws configure`)
- An existing EC2 key pair in your target region

---

## Quick Start

### 1 — Clone and set your variables

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars`:

```hcl
aws_region    = "eu-west-2"
ami_id        = "ami-0c02fb55956c7d316"   # Ubuntu 22.04 — region-specific
instance_type = "t3.micro"
key_name      = "your-key-pair-name"

# Your public IP — SSH is locked to this address only
# Run: curl ifconfig.me   then append /32
my_ip         = "YOUR_PUBLIC_IP/32"
```

### 2 — Deploy

```bash
terraform init      # download AWS provider
terraform validate  # check syntax
terraform plan      # preview what will be created
terraform apply     # deploy — type "yes" when prompted
```

Terraform outputs your EC2 public IP and the website URL on completion.

![terraform apply output showing security group and EC2 created, with public IP and website URL](screenshots/cloud-init-terraform-apply-output.png)

### 3 — Verify

Open the URL from the output in your browser — no SSH needed.

![NGINX landing page served from EC2 showing gradient card with EC2, cloud-init, Terraform, NGINX tags](screenshots/cloud-init-nginx-landing-page.png)

Or check via curl:

```bash
curl http://<your-public-ip>
```

SSH in to inspect cloud-init logs:

```bash
ssh -i ~/.ssh/your-key.pem ubuntu@<your-public-ip>
cat /var/log/cloud-init-output.log
cat /var/log/cloud-init-done.log
```

### 4 — Tear down

```bash
terraform destroy   # type "yes" — removes all resources
```

![terraform destroy output showing EC2 and security group destroyed, 2 resources removed](screenshots/cloud-init-terraform-destroy-output.png)

> All resources are removed cleanly. No leftover charges.

---

## Security Design

| Rule | Value | Reason |
|------|-------|--------|
| SSH (22) inbound | `var.my_ip` only | Restricts admin access to a single IP — set in `terraform.tfvars` |
| HTTP (80) inbound | `0.0.0.0/0` | Public web server — intended to be open |
| All egress | `0.0.0.0/0` | Allows package installs and outbound traffic |
| `terraform.tfvars` | gitignored | Keeps your IP, region, and key name out of source control |
| `*.tfstate` | gitignored | State files can contain sensitive resource details |

**`my_ip` has no default value** — Terraform will error at plan time if it's not set. This is intentional: it's impossible to accidentally deploy with SSH wide open.

---

## How cloud-init Works

`cloud-init` is the industry-standard multi-distribution package for cross-platform cloud instance initialisation. When EC2 boots, it fetches and runs the `user_data` script exactly once.

This project uses the `#cloud-config` format, which is more structured and reliable than raw bash:

| Section | What it does |
|---------|-------------|
| `package_update: true` | Runs `apt-get update` |
| `package_upgrade: true` | Upgrades existing packages |
| `packages` | Installs nginx, curl, git |
| `write_files` | Writes the HTML page and NGINX config before any service starts |
| `runcmd` | Enables and starts NGINX after files are in place |

The key advantage over user-data bash: `write_files` runs before `runcmd`, so NGINX starts with the correct config and content already on disk — no race conditions.

---

## Key Concepts Demonstrated

- **IaC with Terraform** — reproducible, version-controlled infrastructure
- **Variable separation** — no hardcoded values in `main.tf`; environment-specific values isolated to `terraform.tfvars`
- **Secure by default** — SSH restricted to `var.my_ip`, no default value forces explicit input
- **cloud-init over bash user-data** — declarative, structured, handles ordering guarantees
- **Provider version pinning** — `~> 5.0` prevents unexpected provider upgrades breaking the config
- **Outputs** — public IP and URL surfaced automatically after apply
- **Clean destroy** — `terraform destroy` removes everything; no orphaned resources

---

<div align="center">

Built by [Zain Raza Jafri](https://linkedin.com/in/zainjafri4) · [GitHub](https://github.com/zainjafri4)

</div>
