# Multi-ATS Hiring Intent & Signals (Sample Dataset, Schemas & Remote MCP)

[![Run on Apify Console](https://img.shields.io/badge/Run_on_Apify_Console-00C853?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/nazim_data_ops/multi-ats-hiring-intent-actor)

This repo holds live sample outputs, Input/Dataset JSON schemas, and the remote Apify MCP config for [Multi-ATS Hiring Intent & Signal Extractor](https://apify.com/nazim_data_ops/multi-ats-hiring-intent-actor). The Actor reads public Greenhouse, Lever, Ashby, and SmartRecruiters JSON endpoints directly at $0.00 proxy cost inside a 256 MB container.

No source code is hosted here. You can inspect the 21-item live sample below or run any of the pre-configured Apify Tasks in one click.

## 1-Click Apify Cloud Tasks

- [AI Infrastructure & ML Platform Hiring Signals](https://apify.com/nazim_data_ops/multi-ats-hiring-intent-actor/examples/ai-infrastructure-ml-hiring-signals)
- [FinTech Risk, Payments & Compliance Engineering](https://apify.com/nazim_data_ops/multi-ats-hiring-intent-actor/examples/fintech-payments-compliance-hiring)
- [Developer Tools, Observability & Cloud Native Teams](https://apify.com/nazim_data_ops/multi-ats-hiring-intent-actor/examples/devtools-observability-cloud-hiring)

## Sample Data (21 Live Records)

- [`samples/sample_hiring_signals.json`](./samples/sample_hiring_signals.json): 21 public job postings pulled live across Greenhouse (8), Ashby (7), Lever (4), and SmartRecruiters (2).
- [`samples/sample_hiring_signals.csv`](./samples/sample_hiring_signals.csv): UTF-8 BOM CSV export ready for Excel or Google Sheets.

Each record carries 8 normalized fields: `record_pk` (`{provider}:{slug}:{job_id}`), `provider`, `company_slug`, `title`, `salary_min_usd` / `salary_max_usd` (null when omitted by the employer), `tech_stack`, and `hiring_intent_score` (0 to 100).

## Remote MCP Setup (`@apify/actors-mcp-server`)

You don't need a local Python or Docker install. Copy [`mcp/apify_mcp_config.json`](./mcp/apify_mcp_config.json) into Claude Desktop, Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "apify-multi-ats-hiring": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "nazim_data_ops/multi-ats-hiring-intent-actor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Input & Dataset Schemas

- [`schema/input_schema.json`](./schema/input_schema.json): lists the four ATS providers, allowlisted company slugs, per-company record cap, and locked `useProxy: false`.
- [`schema/dataset_schema.json`](./schema/dataset_schema.json): defines the 8 output columns and field types.

## Run via Apify API (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/nazim_data_ops~multi-ats-hiring-intent-actor/runs?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"providers":["greenhouse","ashby"],"companySlugs":["stripe","linear"],"maxRecordsPerCompany":5,"useProxy":false}'
```

## Pricing

Pay-Per-Event at $1.20 per 1,000 records ($0.0012 per record), with a $0.75 minimum run charge and $0.00 proxy overhead.
