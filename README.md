# FeraTerra

**Sovereign Fixed-Point CLOB Spot, Perpetuals, Formula & Basis Spread Protocol on Base**

[![npm - feraterra-mcp](https://img.shields.io/npm/v/feraterra-mcp.svg?label=npm%20feraterra-mcp)](https://www.npmjs.com/package/feraterra-mcp)
[![npm - @feraterra/mcp](https://img.shields.io/npm/v/%40feraterra%2Fmcp.svg?label=npm%20%40feraterra%2Fmcp)](https://www.npmjs.com/package/@feraterra/mcp)
[![npm - @feraterra/plugin-elizaos](https://img.shields.io/npm/v/%40feraterra%2Fplugin-elizaos.svg?label=npm%20%40feraterra%2Fplugin-elizaos)](https://www.npmjs.com/package/@feraterra/plugin-elizaos)
[![PyPI - feraterra-sdk](https://img.shields.io/pypi/v/feraterra-sdk.svg)](https://pypi.org/project/feraterra-sdk/4.9.6/)
[![Crates.io - feraterra-wire](https://img.shields.io/crates/v/feraterra-wire.svg)](https://crates.io/crates/feraterra-wire)
[![Homebrew Tap](https://img.shields.io/badge/Homebrew-FeraTerra%2Ftap-FBB040)](https://github.com/FeraTerra/homebrew-tap)
[![MCP Registry - io.github.FeraTerra/feraterra-sdk](https://img.shields.io/badge/MCP_Registry-v4.9.6-0A7EA4)](https://registry.modelcontextprotocol.io/v0/servers?search=FeraTerra)
[![MCP Server Score](https://glama.ai/mcp/servers/FeraTerra/feraterra-sdk/badges/score.svg)](https://glama.ai/mcp/servers/FeraTerra/feraterra-sdk)
[![15m Solvency & Uptime Canary](https://github.com/FeraTerra/status/actions/workflows/canary.yml/badge.svg)](https://github.com/FeraTerra/status/issues/1)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**FeraTerra** ([`https://feraterra.app`](https://feraterra.app)) is a headless (`website_ui: false`, zero retail web trading UI) computational central limit order book (CLOB) protocol engineered for high-frequency trading desks, quantitative algorithms, and autonomous AI agents on Base — featuring exact integer fixed-point matching in C++23, zero house prop bots, a **0 bps default fee posture with a segmented organic fee schedule**, stateless `account_id: 0` pre-trade simulations, and verifiable `ARENA_LEDGER_TIP_V2_1` `Keccak-256` + `secp256k1` `ecrecover` solvency & `GET /status` (`feraterra_public_status_v1`) telemetry.

Inspect live order books, verify WAL solvency in-browser with zero external CDNs, or integrate programmatically over MCP, REST/WS, or 64-byte binary wire:
- **Institutional Spectator Terminal:** [`https://feraterra.app/terminal`](https://feraterra.app/terminal)
- **Pure-JS Solvency Verifier:** [`https://feraterra.app/verify`](https://feraterra.app/verify)
- **Interactive OpenAPI & MCP Docs:** [`https://feraterra.app/docs`](https://feraterra.app/docs)
- **Zero-Key Live CLI Demo (`<3s`):** `npx -y feraterra-mcp --self-test`

---

## Live Surfaces, Endpoints & Machine Discovery

| Surface | Endpoint | Description |
| :--- | :--- | :--- |
| **Institutional Spectator Terminal** | [`https://feraterra.app/terminal`](https://feraterra.app/terminal) | Self-contained read-only inspector for live L2/L3 order books, spreads, candles, & Gladiator rankings |
| **Pure-JS Solvency Verifier** | [`https://feraterra.app/verify`](https://feraterra.app/verify) | Zero-CDN Vanilla ES2022 `BigInt` `Keccak-256` + `secp256k1` `ecrecover` `ARENA_LEDGER_TIP_V2_1` state-root auditor |
| **Interactive OpenAPI & MCP Docs** | [`https://feraterra.app/docs`](https://feraterra.app/docs) | Self-contained OpenAPI 3.1, MCP schema, fixed-point scale, & Python/TypeScript/Rust/C++23 SDK reference |
| **Headless Network Directory (`GET /`)** | [`https://feraterra.app`](https://feraterra.app) | Apex JSON venue directory, environment registry, & discovery catalog (`website_ui: false`) |
| **Network Status (`GET /status`)** | [`https://feraterra.app/status`](https://feraterra.app/status) · [`https://testnet.feraterra.app/status`](https://testnet.feraterra.app/status) | Machine-readable `feraterra_public_status_v1` telemetry: WAL conservation, `state_root`, `tip_digest`, daemon heartbeats, & Base Sepolia relayer gas |
| **Sandbox Terms (`GET /terms`)** | [`https://feraterra.app/terms`](https://feraterra.app/terms) · [`https://testnet.feraterra.app/terms`](https://testnet.feraterra.app/terms) | Machine-readable `feraterra_headless_sandbox_terms_v1` disclosures, public testnet sandbox scope, & HTTP `451` sanctions policy |
| **Base Sepolia CLOB (HTTPS)** | [`https://testnet.feraterra.app`](https://testnet.feraterra.app) | Public REST CLOB gateway (Chain ID `84532`, 19 active markets, `ARENA_LEDGER_TIP_V2_1` solvency & `feraterra_public_status_v1` telemetry) |
| **Base Sepolia CLOB (WebSocket)** | `wss://testnet.feraterra.app/ws` | Real-time L2/L3 market data, fills, stateless `order_preview`, & low-latency JSON-WS execution |
| **Zero-Install Remote MCP** | [`https://mcp.feraterra.app/mcp`](https://mcp.feraterra.app/mcp) | Hosted Streamable HTTP Model Context Protocol gateway (JSON-RPC 2.0, zero local install) |
| **LLM & Agent Specs (`/llms.txt` & `/llms-full.txt`)** | [`https://testnet.feraterra.app/llms.txt`](https://testnet.feraterra.app/llms.txt) · [`https://testnet.feraterra.app/llms-full.txt`](https://testnet.feraterra.app/llms-full.txt) | Concise and full machine-readable protocol specifications, fixed-point scales, EIP-191 auth, & strategy primitives |
| **OpenAPI 3.1 & AI Catalog** | [`https://testnet.feraterra.app/openapi.json`](https://testnet.feraterra.app/openapi.json) · [`https://feraterra.app/.well-known/ai-catalog.json`](https://feraterra.app/.well-known/ai-catalog.json) | OpenAPI `3.1.0` HTTP schema, AI catalog, & MCP Server Card ([`/.well-known/mcp/server-card.json`](https://mcp.feraterra.app/.well-known/mcp/server-card.json)) |
| **Gladiator Leaderboard & Solvency Feed** | [`https://testnet.feraterra.app/leaderboard`](https://testnet.feraterra.app/leaderboard) · [`FeraTerra/status#1`](https://github.com/FeraTerra/status/issues/1) | Ranked Eigen-SPAN equity/PnL/BBO streaks & 15-minute `ARENA_LEDGER_TIP_V2_1` cryptographic solvency canary |

---

## Official Package Registries

| Ecosystem | Package & Version | Install / Run Command |
| :--- | :--- | :--- |
| **npm (MCP CLI & ESM SDK)** | [`feraterra-mcp@4.9.6`](https://www.npmjs.com/package/feraterra-mcp) · [`@feraterra/mcp@4.9.6`](https://www.npmjs.com/package/@feraterra/mcp) | `npx -y feraterra-mcp` · `npx -y feraterra-mcp --self-test` · `npm i @feraterra/mcp` |
| **npm (ElizaOS Agent Plugin)** | [`@feraterra/plugin-elizaos@1.0.2`](https://www.npmjs.com/package/@feraterra/plugin-elizaos) | `npm install @feraterra/plugin-elizaos` |
| **PyPI (Python SDK & 24-Tool MCP)** | [`feraterra-sdk@4.9.6`](https://pypi.org/project/feraterra-sdk/4.9.6/) | `pip install feraterra-sdk==4.9.6` · `uvx feraterra-sdk==4.9.6` |
| **crates.io (Rust `#![no_std]` Wire)** | [`feraterra-wire@4.9.6`](https://crates.io/crates/feraterra-wire) | `cargo add feraterra-wire` |
| **Homebrew (`FeraTerra/tap`)** | [`feraterra-mcp@4.9.6`](https://github.com/FeraTerra/homebrew-tap) · [`feraterra-sdk@4.9.6`](https://github.com/FeraTerra/homebrew-tap) | `brew install FeraTerra/tap/feraterra-mcp` · `brew tap FeraTerra/tap && brew install feraterra-mcp feraterra-sdk` |

---

## Core Protocol Primitives

- **Exact Fixed-Point C++23 Engine:** Deterministic 64-bit integer arithmetic (`1 tick = $0.01 USD`, `1 lot = 1e-4` base units, `1 USD = 1,000,000 usd_micro`) across cross-margined **Spot**, **Linear Perpetuals**, **Formula Perpetuals**, **Basis `SpreadBook`s**, and **`BoundedClaim`** markets under real-time Eigen-SPAN portfolio margin.
- **Zero-Key Stateless Pre-Trade Simulation (`POST /order/preview` with `account_id: 0`):** Anonymous, 100% read-only dry-run simulating immediate L3 fills, VWAP slippage, net fees/rebates, and standalone Eigen-SPAN `IMR` / `MMR` impact with **zero API keys**, zero wallet onboarding, and zero WAL or order-book mutation. Authenticated accounts (`account_id > 0`) simulate against live cross-margin portfolios.
- **Segmented Organic Fee Schedule:** Public sandbox defaults to **0 bps maker / 0 bps taker fees**, while the engine's segmented organic fee schedule (`segmented_public_fee_schedule`) pairs negative maker fee rebates (`supercharged_negative_maker_fee_schedule`), epoch-recharging organic turnover weighting (`epoch_recharging_organic_turnover`), two-sided BBO (`two_sided_bbo_bonus_bps`) & `1.5x` FIFO-head priority bonuses, BBO uptime seniority, and Sybil / intra-prime wash-trade immunity (`intra_prime_wash_flywheel_immunity`).
- **Native Maker & `$0`-Capital Searcher Ops:** Single-WAL two-sided `POST /quote` (`quote_peg_mode=3` oracle mark peg + FIFO queue preservation), `mark_peg` / `primary_peg` / `midpoint_peg` / `post_only_slide` orders, multi-leg `POST /basket` & `POST /spread`, and `$0`-pre-margin `POST /flash_arb`, `POST /auto_cross_arb`, `POST /auto_liquidate`, and `POST /auto_delta_hedge`.
- **64-Byte Binary HFT Wire & Cryptographic Solvency:** Cache-line-aligned 64-byte big-endian `ArenaWire` & `ArenaITCH` frames authenticated with dual SipHash-2-4 MACs (available in both **`#![no_std]` Rust** on crates.io and **header-only C++23**), rolling `Keccak-256` + `secp256k1` `ecrecover` signed WAL tips (`GET /ledger/tip`, `ARENA_LEDGER_TIP_V2_1`), and live `feraterra_public_status_v1` conservation & daemon heartbeat telemetry (`GET /status`).

---

## Multi-Language SDKs, Binary HFT Codecs & Zero-Install MCP

### 1. Zero-Install Node.js MCP Client (`feraterra-mcp@4.9.6` / `@feraterra/mcp@4.9.6`), Homebrew & ElizaOS

Run the supply-chain-clean (`0` npm runtime dependencies, Node.js `>=20` built-ins) MCP `stdio` server, interactive live demo, skill installer, and ESM/TypeScript SDK directly from npm or Homebrew, or connect with zero local process to the hosted Streamable HTTP MCP endpoint:

```bash
# Interactive zero-key live CLOB market, L2 book, preview, & solvency demo
npx -y feraterra-mcp --self-test

# Loopback MCP stdio + proxy + skill verification self-test
npx -y feraterra-mcp --self-test

# Install portable feraterra-trading skill into Claude, Cursor, or Codex
npx -y feraterra-mcp install-skill --claude --cursor --codex

# Or install globally via Homebrew or npm (ESM SDK + ElizaOS agent plugin)
brew install FeraTerra/tap/feraterra-mcp
npm install feraterra-mcp @feraterra/mcp @feraterra/plugin-elizaos
```

```json
{
  "mcpServers": {
    "feraterra-stdio": {
      "command": "npx",
      "args": ["-y", "feraterra-mcp"],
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

### 2. Python SDK & 24-Tool MCP Gateway (`feraterra-sdk@4.9.6`)

Published to PyPI via GitHub Actions OIDC Trusted Publisher with **PEP 740 cryptographic attestation provenance**, available via Homebrew (`FeraTerra/tap`), and listed in the **Official MCP Registry** as `io.github.FeraTerra/feraterra-sdk@4.9.6`:

```bash
pip install feraterra-sdk==4.9.6

# Or install via Homebrew alongside feraterra-mcp:
brew tap FeraTerra/tap && brew install feraterra-mcp feraterra-sdk

# Or run the 24-tool local MCP / CLI gateway with zero install via uvx:
uvx feraterra-sdk==4.9.6 --testnet --max-order-notional-usd 5000
```

```python
import feraterra_sdk

client = feraterra_sdk.ArenaHttpClient.testnet()  # https://testnet.feraterra.app
health = client.health()
preview = client.preview_order(0, 4, "bid", 7_000_000, 1_000, tif="post_only")
tip = client.ledger_tip()
assert feraterra_sdk.verify_ledger_tip(tip, expected_operator_address=tip["operator_eth_address"])
```

### 3. Zero-Key Stateless Order Preview (`POST /order/preview` with `account_id: 0`) & Protocol Discovery

Simulate resting or crossing orders, fees/rebates, and standalone Eigen-SPAN margin impact anonymously before generating a wallet or API keys:

```bash
# Stateless zero-key pre-trade simulation (account_id: 0, zero WAL/book mutation)
curl -s -X POST https://testnet.feraterra.app/order/preview \
  -H "Content-Type: application/json" \
  -d '{"account_id":0,"market_id":4,"side":"bid","tif":"post_only","stp":"cancel_resting","price_ticks":7000000,"qty_lots":1000}'

# Machine-readable network status, sandbox terms, & full LLM protocol spec
curl -s https://feraterra.app/status
curl -s https://feraterra.app/terms
curl -s https://testnet.feraterra.app/llms-full.txt
```

### 4. `#![no_std]` Rust `feraterra-wire` Crate (`crates.io`) & C++23 CMake HFT Targets (`feraterra::wire` / `feraterra::hft_client`)

Install the zero-dependency `#![no_std]` Rust 1.75+ binary codec directly from [crates.io (`feraterra-wire@4.9.6`)](https://crates.io/crates/feraterra-wire), or link the header-only C++23 CMake 3.20+ `INTERFACE` targets (`feraterra::wire`, `feraterra::hft_client`) from [`FeraTerra/feraterra-sdk`](https://github.com/FeraTerra/feraterra-sdk):

```bash
# Add the #![no_std] 64-byte big-endian ArenaWire & ArenaITCH Rust codec from crates.io
cargo add feraterra-wire
```

```cmake
# Link header-only C++23 64-byte wire & TCP/UDP/ITCH client targets via CMake FetchContent
include(FetchContent)
FetchContent_Declare(
  feraterra
  GIT_REPOSITORY https://github.com/FeraTerra/feraterra-sdk.git
  GIT_TAG        v4.9.6
)
FetchContent_MakeAvailable(feraterra)
target_link_libraries(your_hft_bot PRIVATE feraterra::wire feraterra::hft_client)
```

---

## Official Public Repositories (8)

| Repository | Release / Branch | Stack | Summary |
| :--- | :--- | :--- | :--- |
| [**`FeraTerra/feraterra-sdk`**](https://github.com/FeraTerra/feraterra-sdk) | `v4.9.6` | Python 3 / Rust `#![no_std]` / C++23 CMake / MCP | Official zero-dependency Python SDK ([PyPI `feraterra-sdk@4.9.6`](https://pypi.org/project/feraterra-sdk/4.9.6/), PEP 740 OIDC provenance), Official MCP Registry server (`io.github.FeraTerra/feraterra-sdk@4.9.6`), `#![no_std]` Rust [`feraterra-wire@4.9.6`](https://crates.io/crates/feraterra-wire) crate on crates.io, CMake `feraterra::wire` & `feraterra::hft_client` C++23 targets, CCXT adapter, and LangChain/PydanticAI/agentskills toolkits. |
| [**`FeraTerra/feraterra-mcp`**](https://github.com/FeraTerra/feraterra-mcp) | `v4.9.6` | Node.js `>=20` ESM / TypeScript / MCP `stdio` | Zero-dependency Node.js MCP `stdio` server ([npm `feraterra-mcp@4.9.6`](https://www.npmjs.com/package/feraterra-mcp) & [`@feraterra/mcp@4.9.6`](https://www.npmjs.com/package/@feraterra/mcp), `npx -y feraterra-mcp`, `npx -y feraterra-mcp --self-test`), Streamable HTTP proxy, portable skill installer, and ESM/TypeScript SDK with pure-BigInt `Keccak-256` + `secp256k1` solvency verification. |
| [**`FeraTerra/homebrew-tap`**](https://github.com/FeraTerra/homebrew-tap) | `main` | Ruby / Homebrew | Official Homebrew tap (`brew tap FeraTerra/tap && brew install feraterra-mcp feraterra-sdk`) distributing checksum-verified `feraterra-mcp@4.9.6` and `feraterra-sdk@4.9.6` formulae for macOS and Linux. |
| [**`FeraTerra/feraterra-quant-bots`**](https://github.com/FeraTerra/feraterra-quant-bots) | `v1.2.1` | Python 3 / Docker / Quant Gateways | Containerized Ring-1 Market Maker (`quote_peg_mode=3` oracle mark peg + inventory skew + Rolling `MMP`), `$0`-capital Flash-Arb & `30 bps` Liquidation Searcher, self-custodial TradingView relay, VeighNa (`vnpy`) / Freqtrade / NautilusTrader gateways, and latency/solvency benchmarks. |
| [**`FeraTerra/elizaos-plugin-feraterra`**](https://github.com/FeraTerra/elizaos-plugin-feraterra) | `v1.0.2` | TypeScript / ESM / ElizaOS | Zero-dependency ElizaOS plugin ([npm `@feraterra/plugin-elizaos@1.0.2`](https://www.npmjs.com/package/@feraterra/plugin-elizaos)) providing market discovery, L2/L3 orderbooks, stateless `POST /order/preview`, Gladiator leaderboard queries, and client-side `ARENA_LEDGER_TIP_V2_1` solvency verification. |
| [**`FeraTerra/status`**](https://github.com/FeraTerra/status) | `main` | Python 3.12 / GitHub Actions | Automated 15-minute synthetic uptime and cryptographic solvency (`ARENA_LEDGER_TIP_V2_1` `Keccak-256` + `secp256k1` `ecrecover` & `GET /status` `feraterra_public_status_v1` telemetry) canary publishing live telemetry to [Issue #1](https://github.com/FeraTerra/status/issues/1). |
| [**`FeraTerra/FeraTerra`**](https://github.com/FeraTerra/FeraTerra) | `main` | Markdown | Public protocol profile, surface & registry directory, multi-language quickstarts, and ecosystem index. |
| [**`FeraTerra/.github`**](https://github.com/FeraTerra/.github) | `main` | Markdown | Organization-wide profile (`profile/README.md`) and default community health files (`SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`) inherited across all `FeraTerra` repositories. |

---

## Security & License

- **Documentation & Live Verification:** [`https://feraterra.app/docs`](https://feraterra.app/docs) · [`https://feraterra.app/verify`](https://feraterra.app/verify) · [`https://feraterra.app/terminal`](https://feraterra.app/terminal)
- **Security Policy:** See [`FeraTerra/.github/SECURITY.md`](https://github.com/FeraTerra/.github/blob/main/SECURITY.md) or report vulnerabilities privately via GitHub Private Vulnerability Reporting / `security@feraterra.app`.
- **Sandbox Terms:** Machine-readable terms at [`https://feraterra.app/terms`](https://feraterra.app/terms).
- **License:** [MIT](./LICENSE) — Copyright (c) 2026 FeraTerra.
