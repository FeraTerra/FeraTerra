# Fera Terra

**Queue-Accurate Local C++23 L3 Price-Time FIFO Shadow-CLOB & Execution Simulator for Polymarket, Hyperliquid, and Crypto Trading Bots.**

- **Website & Live C++23 Sandbox:** [https://feraterra.app](https://feraterra.app)
- **Operational Manual & 21-Command CLI Guide:** [https://feraterra.app/docs](https://feraterra.app/docs)
- **Live Hyperliquid & Polymarket `0x` Wallet Audit & Whale Copy-Sim:** [https://feraterra.app/audit](https://feraterra.app/audit)
- **Live Hyperliquid Funding Carry & Polymarket L2 Scanner:** [https://feraterra.app/tools/live-market-scanner](https://feraterra.app/tools/live-market-scanner)
- **PyPI (`pip install -U feraterra`, `v1.3.3`):** [https://pypi.org/project/feraterra/](https://pypi.org/project/feraterra/)
- **Streamable HTTP & Official MCP Registry (`v1.3.3`):** `https://mcp.feraterra.app/mcp` ([`io.github.FeraTerra/mcp-server-feraterra`](https://registry.modelcontextprotocol.io/v0/servers?search=feraterra))
- **Free Microstructure Calculators & Engineering Guides:** [Calculators](https://feraterra.app/tools) | [Comparisons](https://feraterra.app/compare) | [Guides](https://feraterra.app/guides) | [`llms.txt`](https://feraterra.app/llms.txt)

## 30-Second Quickstart

```bash
pip install -U feraterra
feraterra doctor

# Scan live Hyperliquid l2Book funding carry & Polymarket binary/negRisk books
feraterra scan --venue all --direction positive --clip-usd 5000

# Audit any public Hyperliquid or Polymarket 0x wallet & test whale copy-trading
feraterra audit --sample --venue hyperliquid
feraterra copy-sim --sample --venue hyperliquid --clip-usd 1000 --delay-ms 2000

# Run a local 127.0.0.1:8085 C++23 Shadow-CLOB proxy for py-clob-client or hyperliquid-python-sdk
feraterra up --venue hyperliquid --symbols BTC --cancel-latency-ms 120
```

## Open-Source Starters, MCP Servers, IDE Extension & CI Gates (MIT)

- [**FeraTerra/feraterra-quickstart**](https://github.com/FeraTerra/feraterra-quickstart): 60-second runnable starter scripts, zero-dependency live `0x` wallet bleed & L2 book-walk CLI, and `127.0.0.1:8085` proxy examples.
- [**FeraTerra/mcp-server-feraterra**](https://github.com/FeraTerra/mcp-server-feraterra): Official MCP Registry server (`uvx mcp-server-feraterra`, `npx -y mcp-server-feraterra`, GHCR OCI, and `.mcpb`) for Claude Code, Cursor, Windsurf, and Claude Desktop.
- [**FeraTerra/feraterra-mcp**](https://github.com/FeraTerra/feraterra-mcp): Zero-dependency Node.js (`>=20`) MCP bridge, `install-skill` CLI, and ESM/TypeScript SDK (`feraterra-mcp`, `@feraterra/mcp`).
- [**FeraTerra/polymarket-paper-trading**](https://github.com/FeraTerra/polymarket-paper-trading): Polymarket `$0.001`-tick L3 FIFO backtest starter and `py-clob-client` template.
- [**FeraTerra/hyperliquid-backtest-sim**](https://github.com/FeraTerra/hyperliquid-backtest-sim): Hyperliquid `BTC-PERP` / `ETH-PERP` ALO post-only maker backtest starter.
- [**FeraTerra/quant-execution-skill**](https://github.com/FeraTerra/quant-execution-skill): Portable `SKILL.md` and Cursor `.mdc` rules for order-book execution auditing.
- [**FeraTerra/feraterra-benchmarks**](https://github.com/FeraTerra/feraterra-benchmarks): Reproducible L3 FIFO vs. Naive Paper illusion benchmarks.
- [**FeraTerra/ci-gate-action**](https://github.com/FeraTerra/ci-gate-action): Composite GitHub Action (`uses: FeraTerra/ci-gate-action@v1`) for pull-request L3 FIFO regression gates.
