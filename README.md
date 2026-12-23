I build security tools and data pipelines. My background is in threat hunting. My current work covers cloud detection, attack surface management, and data platforms for options trading and nonprofit grants.

## Security

**[Streamgauge](https://github.com/iukea1/streamgauge)**<br>
A detection engine for AWS CloudTrail that runs Sigma rules. When missing data prevents a rule from reaching a verdict, it reports that, holds the event, and evaluates it again once the data is repaired. Version 0.1; not yet tested on a live AWS account.<br>
<sub>Rust, Terraform, CloudFormation. Apache-2.0</sub>

**[recon-recursion](https://github.com/iukea1/recon-recursion)**<br>
A self-hosted attack surface management application built on [BBOT](https://github.com/blacklanternsecurity/bbot). It inventories internet-facing assets, ranks exposures, verifies fixes, and tracks changes between scans.<br>
<sub>Python, Docker. MIT</sub>

**[easm-replay](https://github.com/iukea1/easm-replay)**<br>
A reference pipeline that stores scanner evidence immutably and rebuilds the asset inventory from it, so parsing improvements do not require new scans.<br>
<sub>Python, PostgreSQL, Docker. MIT</sub>

## Data

**[Duck Pond](https://github.com/iukea1/personal-ducklake)**<br>
A market data lakehouse with bronze, silver, and gold layers on DuckLake. It includes scheduled ingestion, data quality monitoring, an options backtester, and research studies.<br>
<sub>Python, DuckDB, Dagster, PostgreSQL. AGPL-3.0</sub>

**Ledgerlight** (private)<br>
A portfolio ledger for options sellers. It reconstructs roll chains from broker history and calculates the breakeven for each stock.

**Grant data** (private)<br>
Pipelines over IRS 990 filings and federal grant programs that help nonprofits find funding.
