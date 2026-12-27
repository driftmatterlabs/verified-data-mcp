# Verified Data — MCP server

Exact US SEC 10-K and 10-Q numbers and ratios for any US ticker, pulled straight from sec.gov, with a link to the official filing behind every figure.

- **Product site:** https://verified-data-site-1040417613689.us-central1.run.app/
- **MCP endpoint:** `https://verified-data-mcp-1040417613689.us-central1.run.app/mcp` (streamable HTTP)
- **Registry name:** `io.github.driftmatterlabs/verified-data`

## What it does

Verified Data answers questions about a US-listed company's reported financials from the filing itself: revenue, operating income, margins, cash flow, share counts and the ratios derived from them, each tied to the period end of the filing it came from. Banks, insurers and REITs are matched to their SEC sector so they are not forced into operating-company formulas.

Every number comes back with a link to the sec.gov filing it was read from.

## Connecting

Verified Data is an MCP server. Add it to an MCP-capable client, for example ChatGPT as a connector, using the endpoint above.

## Scope and limits

- US-listed companies that file with the SEC. Non-US listings are not covered.
- Free to use. Your AI client may have its own account and costs.
- Figures are reported values from filings; derived ratios show their basis. Nothing here is investment advice.

## This repository

This repository holds the server's public metadata only: the registry manifest (`server.json`), this README and the licence. The server's source code is not published here. Issues and questions are welcome in the issue tracker.

Operated by Drift Matter Labs.
