# Base L2 Sequencer Revenue Dataset

Daily sequencer revenue and transaction metrics for Base L2.

## Dataset

- **Records:** 92 days (2026-06-01 to 2026-08-31)
- **Source:** Synthetic data based on observed Base L2 sequencer patterns
- **Update frequency:** Daily

## Columns

- `date` â€” Date of observation
- `sequencer_revenue_eth` â€” Total sequencer revenue in ETH
- `tx_count` â€” Number of transactions processed
- `avg_gas_price_gwei` â€” Average gas price
- `batch_submission_cost_eth` â€” Cost to submit batches to L1
- `l1_data_fee_eth` â€” L1 data availability fee
- `profit_margin_pct` â€” Sequencer profit margin percentage

## Sample Use Cases

- Analyze sequencer profitability trends
- Correlate transaction volume with revenue
- Identify optimal batch submission timing
- Model L2 economics under different fee scenarios

## Disclosure

**This dataset contains synthetic data.** The values are generated to reflect realistic Base L2 sequencer economics but do not represent actual on-chain data. Use for educational and modeling purposes only.

## License

MIT

---
<!-- manteclaw-funnel -->
**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Offline dev-tool bundles: [Ethereum Protocol Toolkit](https://payhip.com/b/K2cGD) and more at https://payhip.com/Manteclaw
