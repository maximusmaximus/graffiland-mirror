---
title: SPRAY.LAND Status — backups
schema: sprayland.public-status.v1
overall_status: operational
generated_at: 2026-12-08T08:11:41.350Z
json_api: https://api.spray.land/api/public/status
---

# SPRAY.LAND Disaster Recovery & Backups (`3-2-1-1-0`)

- **Health**: `awaiting_first_run` · **Encryption**: age X25519 asymmetric (public-key-only CI)
- **RPO**: `1s` (D1 Time Travel) / `6h` (off-Cloudflare) · **RTO**: `15 min`
- **Last Encrypted Backup**: `awaiting_first_run`
- **Last Restore Drill**: `awaiting_first_run`
- **Failover Mirror Repo**: https://github.com/maximusmaximus/graffiland-mirror
- **Independent Mirror Status**: https://maximusmaximus.github.io/graffiland-mirror/status/
- **Runbook**: https://github.com/maximusmaximus/graffiland/blob/main/docs/DISASTER_RECOVERY.md

## Agent Access
- Live JSON: `https://api.spray.land/api/public/status`
- Static Outage-Proof JSON: `https://spray.land/status/data/status.json`
- MCP Tools (`https://api.spray.land/api/mcp`): `get_network_status`, `get_model_catalog_status`, `get_feature_status`, `get_global_stats`

