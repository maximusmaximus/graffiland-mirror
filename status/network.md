---
title: SPRAY.LAND Status — network
schema: sprayland.public-status.v1
overall_status: operational
generated_at: 2026-12-08T08:11:41.350Z
json_api: https://api.spray.land/api/public/status
---

# SPRAY.LAND Network Status

- **Overall**: **All Systems Operational** (`operational`)
- **90-Day Uptime**: `100%` · **Avg Probe Latency**: `246ms` · **D1 Read**: `1617ms`
- **Components Healthy**: 11/11 · **3D Model Libraries**: 6/8 · **Features**: 26/26
- **Global Totals**: 263 lands · 441 active artworks · 20 creators · 6 verified agents · 13,732 catalog models

## Network Components

| Component | Group | Status | Latency | Uptime | Host |
| :--- | :--- | :--- | ---: | ---: | :--- |
| Web & AR App | Core | `operational` | 228ms | 100% | `spray.land` |
| Edge API Worker | Core | `operational` | 228ms | 100% | `api.spray.land` |
| D1 Spatial Database | Storage | `operational` | 1617ms | 100% | `graffiland-db` |
| R2 3D Media Store | Storage | `operational` | 182ms | 100% | `graffiland-media` |
| IPFS & Pinata Pinning | Storage | `operational` | 0ms | 100% | `gateway.pinata.cloud` |
| Realtime WebSocket & Pairing DO | Core | `operational` | 0ms | 100% | `PairCoordinator` |
| Robinhood Chain RPC | Web3 | `operational` | 0ms | 100% | `testnet` |
| Sponsored Gas Relayer | Web3 | `operational` | 0ms | 100% | `relayer` |
| MCP Agent Server | Agentic | `operational` | 228ms | 100% | `api.spray.land/api/mcp` |
| Browser Web Push | Notifications | `operational` | 0ms | 100% | `VAPID` |
| GitHub Pages Fallback | Resilience | `operational` | 0ms | 100% | `maximusmaximus/graffiland` |

## Agent Access
- Live JSON: `https://api.spray.land/api/public/status`
- Static Outage-Proof JSON: `https://spray.land/status/data/status.json`
- MCP Tools (`https://api.spray.land/api/mcp`): `get_network_status`, `get_model_catalog_status`, `get_feature_status`, `get_global_stats`

