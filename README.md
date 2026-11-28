# FeraTerra

**100% Headless Sovereign CLOB Spot, Perpetuals, Formula & Basis Spread Protocol on Base (`website_ui: false`)**

[![PyPI - feraterra-sdk](https://img.shields.io/pypi/v/feraterra-sdk.svg)](https://pypi.org/project/feraterra-sdk/4.9.5/)
[![MCP Registry - io.github.FeraTerra/feraterra-sdk](https://img.shields.io/badge/MCP_Registry-v4.9.5-0A7EA4)](https://registry.modelcontextprotocol.io/v0/servers?search=FeraTerra)
[![MCP Server Score](https://glama.ai/mcp/servers/FeraTerra/feraterra-sdk/badges/score.svg)](https://glama.ai/mcp/servers/FeraTerra/feraterra-sdk)
[![15m Solvency & Uptime Canary](https://github.com/FeraTerra/status/actions/workflows/canary.yml/badge.svg)](https://github.com/FeraTerra/status/issues/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**FeraTerra** ([`https://feraterra.app`](https://feraterra.app)) is a **100% headless** (`website_ui: false`, zero retail web frontend) computational central limit order book (CLOB) protocol engineered for high-frequency trading desks, quantitative algorithms, and autonomous AI agents on Base — featuring exact integer fixed-point matching in C++23, zero house prop bots, a **0 bps default fee posture with a segmented organic fee schedule**, stateless `account_id: 0` pre-trade simulations, and verifiable `ARENA_LEDGER_TIP_V2_1` `Keccak-256` + `secp256k1` `ecrecover` solvency & `GET /status` (`feraterra_public_status_v1`) telemetry.

---

## Live Headless Endpoints & Machine Discovery

All public surfaces emit machine-readable JSON, OpenAPI 3.1, Markdown specs, WebSocket frames, or JSON-RPC 2.0 (`website_ui: false`):

| Surface | Endpoint | Description |
| :--- | :--- | :--- |
| **Headless Network Directory** | [`https://feraterra.app`](https://feraterra.app) | Apex JSON venue directory, environment registry, & discovery catalog (`website_ui: false`) |
| **Headless Network Status (`GET /status`)** | [`https://feraterra.app/status`](https://feraterra.app/status) · [`https://testnet.feraterra.app/status`](https://testnet.feraterra.app/status) | Machine-readable `feraterra_public_status_v1` telemetry: WAL conservation, `state_root`, `tip_digest`, daemon heartbeats, & Base Sepolia relayer gas |
| **Headless Sandbox Terms (`GET /terms`)** | [`https://feraterra.app/terms`](https://feraterra.app/terms) · [`https://testnet.feraterra.app/terms`](https://testnet.feraterra.app/terms) | Machine-readable `feraterra_headless_sandbox_terms_v1` disclosures, public testnet sandbox scope, & HTTP `451` sanctions policy |
| **Base Sepolia CLOB (HTTPS)** | [`https://testnet.feraterra.app`](https://testnet.feraterra.app) | Public REST CLOB gateway (Chain ID `84532`, 19 active markets, `ARENA_LEDGER_TIP_V2_1` solvency & `feraterra_public_status_v1` telemetry) |
| **Base Sepolia CLOB (WebSocket)** | `wss://testnet.feraterra.app/ws` | Real-time L2/L3 market data, fills, stateless `order_preview`, & low-latency JSON-WS execution |
| **Zero-Install Remote MCP** | [`https://mcp.feraterra.app/mcp`](https://mcp.feraterra.app/mcp) | Hosted Streamable HTTP Model Context Protocol gateway (JSON-RPC 2.0, zero local install) |
| **LLM & Agent Specs (`/llms.txt` & `/llms-full.txt`)** | [`https://testnet.feraterra.app/llms.txt`](https://testnet.feraterra.app/llms.txt) · [`https://testnet.feraterra.app/llms-full.txt`](https://testnet.feraterra.app/llms-full.txt) | Concise and full machine-readable protocol specifications, fixed-point scales, EIP-191 auth, & strategy primitives |
| **OpenAPI 3.1 & AI Catalog** | [`https://testnet.feraterra.app/openapi.json`](https://testnet.feraterra.app/openapi.json) · [`https://feraterra.app/.well-known/ai-catalog.json`](https://feraterra.app/.well-known/ai-catalog.json) | OpenAPI `3.1.0` HTTP schema, AI catalog, & MCP Server Card ([`/.well-known/mcp/server-card.json`](https://mcp.feraterra.app/.well-known/mcp/server-card.json)) |
| **Gladiator Leaderboard & Solvency Feed** | [`https://testnet.feraterra.app/leaderboard`](https://testnet.feraterra.app/leaderboard) · [`FeraTerra/status#1`](https://github.com/FeraTerra/status/issues/1) | Ranked Eigen-SPAN equity/PnL/BBO streaks & 15-minute `ARENA_LEDGER_TIP_V2_1` cryptographic solvency canary |

---

## Core Protocol Primitives

- **Exact Fixed-Point C++23 Engine:** Deterministic 64-bit integer arithmetic (`1 tick = $0.01 USD`, `1 lot = 1e-4` base units, `1 USD = 1,000,000 usd_micro`) across cross-margined **Spot**, **Linear Perpetuals**, **Formula Perpetuals**, **Basis `SpreadBook`s**, and **`BoundedClaim`** markets under real-time Eigen-SPAN portfolio margin.
- **Zero-Key Stateless Pre-Trade Simulation (`POST /order/preview` with `account_id: 0`):** Anonymous, 100% read-only dry-run simulating immediate L3 fills, VWAP slippage, net fees/rebates, and standalone Eigen-SPAN `IMR` / `MMR` impact with **zero API keys**, zero wallet onboarding, and zero WAL or order-book mutation. Authenticated accounts (`account_id > 0`) simulate against live cross-margin portfolios.
- **Segmented Organic Fee Schedule:** Public sandbox defaults to **0 bps maker / 0 bps taker fees**, while the engine's segmented organic fee schedule (`segmented_public_fee_schedule`) pairs negative maker fee rebates (`supercharged_negative_maker_fee_schedule`), epoch-recharging organic turnover weighting (`epoch_recharging_organic_turnover`), two-sided BBO (`two_sided_bbo_bonus_bps`) & `1.5x` FIFO-head priority bonuses, BBO uptime seniority, and Sybil / intra-prime wash-trade immunity (`intra_prime_wash_flywheel_immunity`).
- **Native Maker & `$0`-Capital Searcher Ops:** Single-WAL two-sided `POST /quote` (`quote_peg_mode=3` oracle mark peg + FIFO queue preservation), `mark_peg` / `primary_peg` / `midpoint_peg` / `post_only_slide` orders, multi-leg `POST /basket` & `POST /spread`, and `$0`-pre-margin `POST /flash_arb`, `POST /auto_cross_arb`, `POST /auto_liquidate`, and `POST /auto_delta_hedge`.
- **64-Byte Binary HFT Wire & Cryptographic Solvency:** Cache-line-aligned 64-byte big-endian `ArenaWire` & `ArenaITCH` frames authenticated with dual SipHash-2-4 MACs (available in both **`#![no_std]` Rust** and **header-only C++23**), rolling `Keccak-256` + `secp256k1` `ecrecover` signed WAL tips (`GET /ledger/tip`, `ARENA_LEDGER_TIP_V2_1`), and live `feraterra_public_status_v1` conservation & daemon heartbeat telemetry (`GET /status`).

---

## Multi-Language SDKs, Binary HFT Codecs & Zero-Install MCP

### 1. Python SDK & 24-Tool MCP Gateway (`feraterra-sdk v4.9.5`)

Published to PyPI via GitHub Actions OIDC Trusted Publisher with **PEP 740 cryptographic attestation provenance** and listed in the **Official MCP Registry** as `io.github.FeraTerra/feraterra-sdk@4.9.5`:

```bash
pip install feraterra-sdk==4.9.5

# Or run the 24-tool local MCP / CLI gateway with zero install via uvx:
uvx feraterra-sdk==4.9.5 --testnet --max-order-notional-usd 5000
```

```python
import feraterra_sdk

client = feraterra_sdk.ArenaHttpClient.testnet()  # https://testnet.feraterra.app
health = client.health()
preview = client.preview_order(0, 4, "bid", 7_000_000, 1_000, tif="post_only")
tip = client.ledger_tip()
assert feraterra_sdk.verify_ledger_tip(tip, expected_operator_address=tip["operator_eth_address"])
```

### 2. Zero-Install Node.js MCP Client (`FeraTerra/feraterra-mcp v4.9.5`) & Remote Streamable HTTP MCP

Run the supply-chain-clean (`0` npm runtime dependencies, Node.js `>=20` built-ins) MCP `stdio` server and ESM/TypeScript SDK directly from GitHub, or connect with zero local process to the hosted Streamable HTTP MCP endpoint:

```bash
# Zero-install local MCP stdio server & loopback self-test (FeraTerra/feraterra-mcp v4.9.5)
npx -y github:FeraTerra/feraterra-mcp --self-test
```

```json
{
  "mcpServers": {
    "feraterra-stdio": {
      "command": "npx",
      "args": ["-y", "github:FeraTerra/feraterra-mcp"],
      "env": {
        "FERATERRA_API_URL": "https://testnet.feraterra.app"
      }
    },
    "feraterra-remote": {
      "type": "streamable-http",
      "url": "https://mcp.feraterra.app/mcp"
    }
  }
}
```

### 3. Zero-Key Stateless Order Preview (`POST /order/preview` with `account_id: 0`) & Headless Discovery

Simulate resting or crossing orders, fees/rebates, and standalone Eigen-SPAN margin impact anonymously before generating a wallet or API keys:

```bash
# Stateless zero-key pre-trade simulation (account_id: 0, zero WAL/book mutation)
curl -s -X POST https://testnet.feraterra.app/order/preview \
  -H "Content-Type: application/json" \
  -d '{"account_id":0,"market_id":4,"side":"bid","tif":"post_only","stp":"cancel_resting","price_ticks":7000000,"qty_lots":1000}'

# Headless machine-readable network status, sandbox terms, & full LLM protocol spec
curl -s https://feraterra.app/status
curl -s https://feraterra.app/terms
curl -s https://testnet.feraterra.app/llms-full.txt
```

### 4. `#![no_std]` Rust `feraterra-wire` Crate & C++23 CMake HFT Targets (`feraterra::wire` / `feraterra::hft_client`)

Both the zero-dependency `#![no_std]` Rust 1.75+ binary codec (`crates/feraterra-wire`) and the header-only C++23 CMake 3.20+ `INTERFACE` targets (`feraterra::wire`, `feraterra::hft_client`) ship inside [`FeraTerra/feraterra-sdk`](https://github.com/FeraTerra/feraterra-sdk):

```bash
# Add the #![no_std] 64-byte big-endian ArenaWire & ArenaITCH Rust codec (dual SipHash-2-4 MACs)
cargo add feraterra-wire --git https://github.com/FeraTerra/feraterra-sdk --tag v4.9.5
```

```cmake
# Link header-only C++23 64-byte wire & TCP/UDP/ITCH client targets via CMake FetchContent
include(FetchContent)
FetchContent_Declare(
  feraterra
  GIT_REPOSITORY https://github.com/FeraTerra/feraterra-sdk.git
  GIT_TAG        v4.9.5
)
FetchContent_MakeAvailable(feraterra)
target_link_libraries(your_hft_bot PRIVATE feraterra::wire feraterra::hft_client)
```

---

## Official Public Repositories (7)

| Repository | Release / Branch | Stack | Summary |
| :--- | :--- | :--- | :--- |
| [**`FeraTerra/feraterra-sdk`**](https://github.com/FeraTerra/feraterra-sdk) | `v4.9.5` | Python 3 / Rust `#![no_std]` / C++23 CMake / MCP | Official zero-dependency Python SDK (`pip install feraterra-sdk==4.9.5`, PyPI PEP 740 OIDC provenance), Official MCP Registry server (`io.github.FeraTerra/feraterra-sdk@4.9.5`), `#![no_std]` Rust `feraterra-wire` crate (`crates/feraterra-wire`), CMake `feraterra::wire` & `feraterra::hft_client` C++23 targets, CCXT adapter, and LangChain/PydanticAI/agentskills toolkits. |
| [**`FeraTerra/feraterra-mcp`**](https://github.com/FeraTerra/feraterra-mcp) | `v4.9.5` | Node.js `>=20` ESM / TypeScript / MCP `stdio` | Zero-dependency Node.js MCP `stdio` server (`npx -y github:FeraTerra/feraterra-mcp`) and ESM/TypeScript SDK supporting stateless `account_id: 0` `POST /order/preview`, headless `GET /terms` (`feraterra://protocol/terms`), and pure-BigInt `Keccak-256` + `secp256k1` solvency verification. |
| [**`FeraTerra/feraterra-quant-bots`**](https://github.com/FeraTerra/feraterra-quant-bots) | `v1.2.1` | Python 3 / Docker / Quant Gateways | Containerized Ring-1 Market Maker (`quote_peg_mode=3` oracle mark peg + inventory skew + Rolling `MMP`), `$0`-capital Flash-Arb & `30 bps` Liquidation Searcher, self-custodial TradingView relay, VeighNa (`vnpy`) / Freqtrade / NautilusTrader gateways, and latency/solvency benchmarks. |
| [**`FeraTerra/elizaos-plugin-feraterra`**](https://github.com/FeraTerra/elizaos-plugin-feraterra) | `v1.0.2` | TypeScript / ESM / ElizaOS | Zero-dependency ElizaOS plugin (`@feraterra/plugin-elizaos`) providing market discovery, L2/L3 orderbooks, stateless `POST /order/preview`, Gladiator leaderboard queries, and client-side `ARENA_LEDGER_TIP_V2_1` solvency verification. |
| [**`FeraTerra/status`**](https://github.com/FeraTerra/status) | `main` | Python 3.12 / GitHub Actions | Automated 15-minute synthetic uptime and cryptographic solvency (`ARENA_LEDGER_TIP_V2_1` `Keccak-256` + `secp256k1` `ecrecover` & `GET /status` `feraterra_public_status_v1` telemetry) canary publishing live telemetry to [Issue #1](https://github.com/FeraTerra/status/issues/1). |
| [**`FeraTerra/FeraTerra`**](https://github.com/FeraTerra/FeraTerra) | `main` | Markdown | Public headless protocol profile, machine discovery directory, multi-language quickstarts, and ecosystem index. |
| [**`FeraTerra/.github`**](https://github.com/FeraTerra/.github) | `main` | Markdown | Organization-wide profile (`profile/README.md`) and default community health files (`SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`) inherited across all `FeraTerra` repositories. |

---

## Security & License

- **Security Policy:** See [`FeraTerra/.github/SECURITY.md`](https://github.com/FeraTerra/.github/blob/main/SECURITY.md) or report vulnerabilities privately via GitHub Private Vulnerability Reporting / `security@feraterra.app`.
- **Headless Sandbox Terms:** Machine-readable terms at [`https://feraterra.app/terms`](https://feraterra.app/terms).
- **License:** [MIT](./LICENSE) — Copyright (c) 2026 FeraTerra.
