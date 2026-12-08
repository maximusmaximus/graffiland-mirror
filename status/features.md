---
title: SPRAY.LAND Status — features
schema: sprayland.public-status.v1
overall_status: operational
generated_at: 2026-12-08T08:11:41.350Z
json_api: https://api.spray.land/api/public/status
---

# SPRAY.LAND Feature Status Matrix

Total: **26** (22 operational, 4 beta, 0 degraded).

| Feature | Category | Status | Platforms | Summary |
| :--- | :--- | :--- | :--- | :--- |
| WebXR & Camera AR Studio | spatial_ar | `operational` | iOS, Android, WebXR | Full-screen live camera & WebXR spatial drawing with reticle lock and compass heading calibration. |
| 4× Voxel 3D Sculpting | spatial_ar | `operational` | iOS, Android, Desktop | Multi-finish voxel brush strokes, pencil plane guide, 10 ft origin tether, undo/redo, and draft autosave. |
| Custom 3D Model Upload (GLB/GLTF/OBJ/STL/PLY) | spatial_ar | `operational` | iOS, Android, Desktop, Agent | 1 unit = 1 meter strict physical scale placement with interactive gizmo dragging and collision detection. |
| 13,700+ Built-In 3D Catalog Search | spatial_ar | `operational` | iOS, Android, Desktop, Agent | Synonym-aware instant search across Kenney, Quaternius, NASA, KayKit, Babylon, Khronos, Pixels & XeroEmoji. |
| Draco & Meshopt GLB Decoding | spatial_ar | `operational` | iOS, Android, Desktop | Self-hosted WASM Draco decoders for fast low-bandwidth 3D rendering on mobile networks. |
| Edge-of-Land Add vs Mint New Toggle | spatial_ar | `operational` | iOS, Android, Desktop, Agent | Choose adding to an adjacent land or minting a distinct non-overlapping parcel with regional ft/m sizing checks. |
| AR & Desktop Camera Snapshots | spatial_ar | `operational` | iOS, Android, Desktop | Capture, watermark, scrub timeline, and share still moments from inside any Virtual Land. |
| 3D Virtual Land & Map Viewer | lands_social | `operational` | iOS, Android, Desktop | Auto-framed boundary view with nearest-edge fade, nearby land arrows, 2D/3D toggle, and AR Follow navigation. |
| Encrypted Location Chat (E2EE) | lands_social | `operational` | iOS, Android, Desktop, Agent | End-to-end encrypted land chat unlocked by verified in-person proof-of-sight or Secret Spot question. |
| Secret Spot Clue Unlocks | lands_social | `operational` | iOS, Android, Desktop | Optional riddle/question set when minting a new land to gate chat rooms and secret triggers. |
| Notification Inbox & Searchable History | lands_social | `operational` | iOS, Android, Desktop | Real-time inbox with Approve All, searchable/filterable history drawer, and auto-cleanup of stale requests. |
| Encrypted Browser Web Push Alerts | lands_social | `operational` | iOS, Android, Desktop | Opt-in VAPID push notifications for pending AI agent approvals, mints, and land activity. |
| Dynamic 1200×630 OG Share Banners | lands_social | `operational` | X, Discord, Slack, iMessage | Cache-busted social preview cards for Virtual Lands, 3D Artworks, profiles, snapshots, and Status Portal tabs. |
| Public Creator Profiles & Privacy Controls | lands_social | `operational` | iOS, Android, Desktop | Shareable @handle pages with unit preferences (Auto/ft/m) and optional AI agent name display toggles. |
| Open-Data Zero-PII Lands Archive | lands_social | `operational` | GitHub, GeoJSON, API, Agent | Nightly public JSON/GeoJSON/NDJSON/voxel snapshots plus offline custom GLB release bundles and single-land export API. |
| WebAuthn Passkey Embedded Wallets | web3_governance | `operational` | iOS, Android, Desktop | AES-encrypted user wallets with biometric Passkey signing, custom payout proof, and guarded key export. |
| Robinhood Chain Testnet NFT Minting | web3_governance | `beta` | Web3, Agent | ERC-721 GraffilandNFT & ERC-4906 metadata revision updates with sponsored gasless human minting. |
| Virtual Land Deeds & 5%/3%/2% Royalties | web3_governance | `beta` | Web3 | On-chain stewardship deeds awakening permanently on first IRL human artwork with deterministic royalty splits. |
| Marketplace Listings & Direct Transfers | web3_governance | `beta` | iOS, Android, Desktop, Agent | Secondary listings for Virtual Land deeds and 3D sculptures with signed transfer approvals. |
| Land DAOs & Proposal Queues | web3_governance | `beta` | Desktop, Mobile, Agent | Co-curator governance, weighted voting, proposal audit log, and shared treasury ledger per land. |
| Spatial Triggers, Entity Links & Quests | web3_governance | `operational` | iOS, Android, Desktop, Agent | Proximity triggers, cross-land portals, and bountied IRL Art Quests extending any Virtual Land. |
| MCP JSON-RPC 2.0 Server (60 Tools) | agentic_mcp | `operational` | Agent, CLI | Full spatial build, search, fit-check, governance, chat, and public status toolset over Streamable HTTP MCP. |
| Deduplicated Human-in-the-Loop Approvals | agentic_mcp | `operational` | iOS, Android, Desktop, Agent | Paired GLP agent mutations with automatic duplicate suppression, sibling superseding, and idempotent deletes. |
| Agent Discovery Stack (llms.txt & .well-known) | agentic_mcp | `operational` | Agent, Crawler | OpenAPI 3.1, RFC 8288 Link headers, MCP server card, A2A agent card, Content-Signal, and SHA-256 Agent Skills. |
| Markdown Content Negotiation | agentic_mcp | `operational` | Agent, LLM | Accept: text/markdown (or ?format=md) returns token-counted LLM Markdown with X-Markdown-Tokens headers. |
| RFC 9421 Web Bot Auth (Ed25519) | agentic_mcp | `operational` | Agent | Cryptographic HTTP Message Signatures verification against agent JWKS directories for verified bots. |

## Agent Access
- Live JSON: `https://api.spray.land/api/public/status`
- Static Outage-Proof JSON: `https://spray.land/status/data/status.json`
- MCP Tools (`https://api.spray.land/api/mcp`): `get_network_status`, `get_model_catalog_status`, `get_feature_status`, `get_global_stats`

