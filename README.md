# Second Desk

Second Desk builds data tools from public business records.

States and governments publish the raw material: new business filings, layoff notices, registries. The files are public and hard to use, thousands of lines with no structure and no search. Second Desk does the gathering, parsing, and cleaning once, then serves the result as APIs and MCP servers that people and agents can call directly.

The flagship is the New Business Filings API: 5,827,957 new business filings across 9 states (AK, CO, CT, FL, IA, LA, NY, OR, PA), searchable by state, city, region, industry category, and filing date. Alongside it, US Layoff Warnings covers 35,031 WARN Act notices from 27 states plus DC, with notice dates from 1998 to 2026.

## Start here

- The site: https://seconddesk.onrender.com
- The flagship repo: https://github.com/second-desk-data/filings-api
- Free filings API keys are self serve from the API site: all states, 50 searches a day.

## The servers

- **filings-api**: the filings dataset as MCP tools, backed by the same store and the same keys as the REST API.
- **new-business-leads**: the newest filings, sliced by state, industry, and likely need.
- **new-trucking-companies**: newly filed trucking companies, plus the likely hiring CDL drivers slice.
- **us-layoff-warnings**: WARN Act notices, with a complete free sample year (2022) in the repo.
- **agentready-storefront**: the Second Desk store served as tool calls, buy links included.
- **capsulekit**: inspect and verify sealed software capsules before trusting their claims.
- **store-link-resolver**: product queries resolved to live store offers and affiliate links, with the disclosure on every result.

## How the repos are kept

Every repo states its counts up front and keeps them to what the data actually holds. Where a field is an inference, the repo says so in its Limits section. Industry in the filings data is inferred from business names; need segments are labeled likely need, never verified need. The repos are MIT licensed unless a LICENSE file says otherwise.
