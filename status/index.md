---
title: SPRAY.LAND Status — overview
schema: sprayland.public-status.v1
overall_status: operational
generated_at: 2026-12-08T08:11:41.350Z
json_api: https://api.spray.land/api/public/status
---

# SPRAY.LAND Platform Status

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

## 3D Model Catalog Libraries

Total indexed: **13,732** GLB/3D assets across **8** sources (manifest refreshed `2026-12-05T11:56:59.474Z`).

| Library | Status | Assets | Placed | License | Pinned Commit | Latency |
| :--- | :--- | ---: | ---: | :--- | :--- | ---: |
| Kenney 3D (CC0) | `operational` | 4,812 | 8 | CC0-1.0 | `3694c68` | 87ms |
| Quaternius (CC0) | `operational` | 1,545 | 11 | CC0-1.0 | `0128ca5` | 184ms |
| NASA 3D | `operational` | 233 | 1 | Public Domain (NASA) | `11ebb4e` | 386ms |
| Khronos PBR | `operational` | 86 | 1 | CC0 / CC-BY / Apache-2.0 | `e124e8d` | 55ms |
| KayKit 3D (CC0) | `operational` | 203 | 0 | CC0-1.0 | `b0ca9bd` | 34ms |
| BabylonJS 3D | `operational` | 159 | 3 | CC-BY-4.0 | `c525fc5` | 614ms |
| Pixels Atlas | `degraded` | 6,194 | 9 | Open Catalog | `main` | 136ms |
| XeroEmoji Pile | `degraded` | 500 | 0 | Open Catalog | `main` | 492ms |

## Agent Access
- Live JSON: `https://api.spray.land/api/public/status`
- Static Outage-Proof JSON: `https://spray.land/status/data/status.json`
- MCP Tools (`https://api.spray.land/api/mcp`): `get_network_status`, `get_model_catalog_status`, `get_feature_status`, `get_global_stats`

