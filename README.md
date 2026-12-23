I build security tools and data pipelines. My background is in threat hunting, and my current work covers cloud detection, attack surface management, and market data.

## Security

**[Streamgauge](https://github.com/iukea1/streamgauge)**<br>
An empty alert list can mean that nothing happened, or that a rule could not see. Streamgauge is a detection engine for AWS CloudTrail that tells the two apart. It holds events it cannot judge and evaluates them again once the data is repaired. It loads all 58 public Sigma rules for CloudTrail and includes a local demo. Version 0.1; not yet tested on a live AWS account.<br>
<sub>Rust, Terraform, CloudFormation. Apache-2.0</sub>

**[recon-recursion](https://github.com/iukea1/recon-recursion)**<br>
A self-hosted application that shows what an organization exposes to the internet, ranks what to fix, and verifies each fix with a new check. Built on [BBOT](https://github.com/blacklanternsecurity/bbot), with a demo that scans nothing.<br>
<sub>Python, Docker. MIT</sub>

**[easm-replay](https://github.com/iukea1/easm-replay)**<br>
A reference design for attack surface data. It keeps the original scanner evidence unchanged, so improving a parser means reprocessing old results, not scanning again.<br>
<sub>Python, PostgreSQL, Docker. MIT</sub>

## Data

**[personal-ducklake](https://github.com/iukea1/personal-ducklake)**<br>
A self-hosted market data lakehouse on DuckLake, fed by sources including Alpaca, SEC EDGAR, and the US Treasury. It includes scheduled ingestion, data quality checks, an options backtester, and research studies.<br>
<sub>Python, DuckDB, Dagster, PostgreSQL. AGPL-3.0</sub>

**In private development:** a portfolio ledger for options sellers, and data pipelines that help nonprofits find grant funding.
