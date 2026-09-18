# Security Policy

This repository is a sanitized deployment template. It does not provide a production-hardening guarantee, and operators are responsible for reviewing Terraform plans, Ansible changes, firewall exposure, and secret handling before use.

## Supported Versions

Security fixes are expected to land on the default branch. Tagged releases are snapshots and may lag until a new release is cut.

## Reporting a Vulnerability

Report suspected security issues through the private contact method published on the maintainer GitHub profile when available. If only public GitHub issues are available, report the minimal reproduction without live infrastructure details and ask for a private follow-up path.

Best-effort initial response target: 7 days.

Do not include secrets, tokens, private IPs, account IDs, hostnames, OAuth callback data, pairing codes, backup archives, or live infrastructure details in public reports.

## Threat Model and Assumptions

- This is a single-operator VPS, not a multi-tenant host.
- The controller machine holding Terraform, Ansible, SSH keys, and Hetzner credentials is trusted.
- The Tailscale network is trusted for admin SSH after bootstrap.
- Public SSH is temporary bootstrap access restricted to the operator's current `/32`.
- OpenClaw and Firecrawl dashboards and APIs remain private through loopback binds and SSH tunnels.
- Secrets live in local secret storage or VPS environment files, never in committed templates.

## Operator Responsibilities

- Review `terraform plan` before every apply and stop if it proposes an unexpected server replacement.
- Preserve access before enabling UFW, then remove temporary public bootstrap SSH after Tailscale SSH is proven.
- Keep `openclaw_enable_service=false` until `/etc/openclaw/.env` contains real values instead of placeholders.
- Keep runtime environment files, OAuth profiles, pairing state, backups, and SSH keys private.
- Pin external artifacts or consciously accept floating images before enabling optional stacks.
- Review image updates and runtime changes instead of auto-upgrading OpenClaw.

## Supply Chain Notes

- Tailscale is installed through the official `tailscale.com/install.sh` script.
- Optional Claude Code installation uses the official `claude.ai/install.sh` script.
- Optional Codex CLI installation uses `npm install -g @openai/codex`.
- OpenClaw uses an explicit known-good GHCR image tag by default, and its runtime image is built locally from that base.
- Host systemd mode can install or update `openclaw@latest`; prefer container mode when you require the pinned image path.
- Firecrawl is disabled by default. Pin its upstream image tags or digests before enabling it unless you deliberately set `firecrawl_allow_floating_images=true`.
- The release-check helper reports newer stable OpenClaw releases but never upgrades automatically.

## Local Files You Must Not Share

Do not commit or share:

- `templates/ansible/inventory.ini`
- `templates/ansible/vars/local.yml`
- `templates/infra/terraform.tfvars`
- `templates/infra/terraform.tfstate*`
- `templates/infra/tfplan*`
- `templates/infra/.terraform/`
- `templates/ansible/ansible-run.log`
- `/etc/openclaw/.env`
- backup archives, OAuth profiles, pairing state, or SSH keys

The repository ignores its local deployment files. Verify that they remain ignored before committing, and never include `/etc/openclaw/.env` in unencrypted backups, logs, or support bundles.

## Sharing Checklist

Run these checks before publishing or sharing the repository:

```sh
git status --short --ignored .
git grep -n -I -E 'BEGIN .*PRIVATE KEY|OPENAI_API_KEY=.+|ANTHROPIC_API_KEY=.+|GITHUB_TOKEN=.+|GH_TOKEN=.+|TELEGRAM_BOT_TOKEN=.+|SLACK_.*TOKEN=.+|OPENCLAW_GATEWAY_TOKEN=.+|HCLOUD_TOKEN=.+' -- . || true
git ls-files . | rg '(^|/)(inventory\.ini|terraform\.tfstate|terraform\.tfvars|tfplan|ansible-run\.log|local\.yml)$|\.terraform/' || true
```

The first command should show private deployment files only as ignored. The last two commands should not print real secrets or local deployment files. Add your own usernames, hostnames, account labels, and local path fragments to the search before publishing publicly.
