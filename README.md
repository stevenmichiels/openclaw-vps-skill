# openclaw-vps

An OpenClaw-specific deployment skill built on the same infrastructure patterns as [`dual-agent-vps`](https://github.com/stevenmichiels/dual-agent-vps).

This repository focuses on provisioning and operating a private OpenClaw VPS on Hetzner. For the broader platform design, infrastructure decisions, and agent-workbench setup, see `dual-agent-vps`.

I keep this layer separate so the broader VPS workbench can stay platform-focused while OpenClaw deployment and operations evolve as a reusable skill.

This is a sanitized deployment template, not a copy of a live production VPS configuration. Agents should follow [`SKILL.md`](SKILL.md); this README is the human-facing entry point.

## Scope

This repo adds the OpenClaw-specific layer:

- OpenClaw deployment and runtime configuration with Terraform, Ansible, and Docker Compose
- private access through narrow bootstrap SSH, Tailscale, loopback binds, and SSH tunnels
- backups, restore guidance, and Docker cleanup
- health, timer, and stable-release checks with transition alerts
- optional private Firecrawl integration

It is an opinionated deployment skill for operators who review infrastructure changes, not a hosted service or turnkey SaaS product.

## Prerequisites

- Terraform
- Ansible
- a Hetzner Cloud account and API token
- SSH access from your local machine
- Tailscale for the intended private-access setup
- optional GitHub deploy key or SSH key for repository access

## Quick Start

1. Copy the local configuration examples:

   ```sh
   cp templates/ansible/inventory.ini.example templates/ansible/inventory.ini
   cp templates/ansible/vars/local.yml.example templates/ansible/vars/local.yml
   cp templates/infra/terraform.tfvars.example templates/infra/terraform.tfvars
   ```

2. Fill in your local values. For the first bootstrap, restrict `bootstrap_public_ssh_cidr` to your current public IP `/32` and keep `openclaw_enable_service=false` until `/etc/openclaw/.env` is configured on the VPS. Review the pinned OpenClaw image and keep optional Firecrawl disabled unless you need it.

3. Initialize and review the infrastructure plan before applying it. Stop if Terraform proposes an unexpected server replacement:

   ```sh
   terraform -chdir=templates/infra init
   terraform -chdir=templates/infra plan
   terraform -chdir=templates/infra apply
   ```

4. Add the bootstrap VPS IP to the Ansible inventory and run the playbook:

   ```sh
   cd templates/ansible
   ansible-playbook -i inventory.ini site.yml
   ```

5. Configure `/etc/openclaw/.env` on the VPS, set `openclaw_enable_service=true` in your local Ansible values, and rerun the playbook. After SSH access over the Tailscale network works, remove the temporary public bootstrap access.

6. Verify the deployment on the VPS:

   ```sh
   openclaw-vps status
   openclaw-vps timers
   openclaw-vps release-check
   openclaw-vps healthcheck
   openclaw-vps backup
   ```

Real inventory, variable, state, plan, environment, backup, OAuth, pairing, and key files must remain private. See [`SECURITY.md`](SECURITY.md) before deployment or publication.

## Recovery Model

Treat the VPS as replaceable infrastructure: recreate it with Terraform, reapply Ansible, restore OpenClaw state from backup, and rerun the health and access checks. Follow the [restore runbook](references/restore.md) for the detailed sequence.

## Acknowledgements

This template was partly inspired by public discussions around running coding agents on always-on VPS infrastructure, including [a post by @levelsio](https://x.com/levelsio/status/2019056230866595874). The OpenClaw deployment, hardening choices, and operational tooling are specific to this project.
