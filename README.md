# Fera Terra

**Queue-Accurate Local C++23 L3 FIFO Shadow-CLOB & Execution Simulator for Polymarket, Hyperliquid, and Crypto Trading Bots.**

- **Website & Live C++23 Sandbox:** [https://feraterra.app](https://feraterra.app)
- **Live Hyperliquid `0x` & Polymarket CSV Execution Audit:** [https://feraterra.app/audit](https://feraterra.app/audit)
- **PyPI (`pip install feraterra`):** [https://pypi.org/project/feraterra/](https://pypi.org/project/feraterra/)
- **Official MCP Registry:** [`io.github.FeraTerra/mcp-server-feraterra`](https://registry.modelcontextprotocol.io/v0/servers?search=feraterra)
- **Polymarket Fee & Queue Calculator:** [https://feraterra.app/tools/polymarket-fee-calculator](https://feraterra.app/tools/polymarket-fee-calculator)
- **Hyperliquid Fee Tier & Slippage Calculator:** [https://feraterra.app/tools/hyperliquid-slippage-calculator](https://feraterra.app/tools/hyperliquid-slippage-calculator)
- **Backtester Comparisons (VectorBT, Testnet, Hummingbot):** [https://feraterra.app/compare](https://feraterra.app/compare)
- **Engineering Guides:** [https://feraterra.app/guides](https://feraterra.app/guides)
- **LLM Manifest (`llms.txt`):** [https://feraterra.app/llms.txt](https://feraterra.app/llms.txt)

## Open-Source Starters, IDE Extension, MCP Server & Agent Skills (MIT)

- [**FeraTerra/vscode-feraterra**](https://github.com/FeraTerra/vscode-feraterra) — VS Code, Cursor & Windsurf extension (`.vsix` on Releases): `.trace.jsonl` order-book queue/spread hover diagnostics, 1-click L3 FIFO replay, and MCP setup.
- [**FeraTerra/mcp-server-feraterra**](https://github.com/FeraTerra/mcp-server-feraterra) — Official MCP Registry (`stdio` JSON-RPC 2.0 + GHCR OCI + MCPB) server for Claude Code, Cursor, VS Code Copilot, and Claude Desktop.
- [**FeraTerra/polymarket-paper-trading**](https://github.com/FeraTerra/polymarket-paper-trading) — Polymarket L3 FIFO backtest template + 1-click Google Colab notebook.
- [**FeraTerra/hyperliquid-backtest-sim**](https://github.com/FeraTerra/hyperliquid-backtest-sim) — Hyperliquid `ETH-PERP` / `BTC-PERP` ALO backtester template + Google Colab notebook.
- [**FeraTerra/quant-execution-skill**](https://github.com/FeraTerra/quant-execution-skill) — `SKILL.md` & Cursor `.mdc` rules (`npx skills add FeraTerra/quant-execution-skill`) for auditing trading bots.
- [**FeraTerra/feraterra-benchmarks**](https://github.com/FeraTerra/feraterra-benchmarks) — Cross-OS GitHub Actions CI regression gates.
- [**FeraTerra/ci-gate-action**](https://github.com/FeraTerra/ci-gate-action) — Composite GitHub Action (`uses: FeraTerra/ci-gate-action@v1`) for pull-request L3 FIFO regression gates and `$GITHUB_STEP_SUMMARY` scorecards.
