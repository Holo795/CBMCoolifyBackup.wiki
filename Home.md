# CBM Documentation

Detailed docs for **CBM — Coolify Backup Manager**. New here? Start with the
[project README](https://github.com/Holo795/CBMCoolifyBackup/blob/main/README.md), then come back for the details.

- **[Installation](Installation)** — run the controller, install agents, deploy on Coolify
- **[Configuration](Configuration)** — every environment variable (controller & agent)
- **[Accounts & roles](Accounts-and-roles)** — users, roles (admin/operator/viewer), invitation links
- **[Email (SMTP)](Email-SMTP)** — password reset, account verification, the Mailpit dev mailer
- **[Destinations](Destinations)** — local · SSH/SFTP · jump host · S3 · tar vs restic engine
- **[Backups](Backups)** — how each resource type is captured, hooks, live mode, scheduling
- **[Restore](Restore)** — in place vs → new (clone)
- **[Disaster recovery](Disaster-recovery)** — self-backup, recovery file, restore onto a fresh Coolify
- **[Restoring without CBM](Restoring-without-CBM)** — the keys to keep, where backups are, decrypting and loading them by hand
- **[MCP server](MCP-server)** — drive CBM from any AI agent over a token-authenticated API
- **[Multi-server](Multi-server)** — one agent per server, routing, per-server schedules
- **[Alerts](Alerts)** — failed / missing / overdue webhooks
- **[Reconciliation & retention](Reconciliation-and-retention)** — detect lost backups, retention rules and pinning
- **[Security](Security)** — encryption at rest, tokens, the trust model
- **[Troubleshooting / FAQ](Troubleshooting)**

> These pages live in the repository's `docs/` folder, versioned with the code, and are
> published to the wiki on every change — please update them alongside any change (see
> [CONTRIBUTING](https://github.com/Holo795/CBMCoolifyBackup/blob/main/CONTRIBUTING.md)).
