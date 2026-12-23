# Hi, I'm iukea 👋

I build data pipelines and the tools that sit on top of them, mostly for **options traders**, **nonprofit grant data** and **security teams**. I spent years in threat hunting, living inside Elasticsearch. These days I still live in a database, just a smaller, duck-shaped one.

📍 Reno, NV

## 🛡️ Open-source security tools

### [Streamgauge](https://github.com/iukea1/streamgauge) · new

**Security detections that tell you when they could not see.** A detection engine for AWS CloudTrail, written in Rust and built to replace StreamAlert. It runs the Sigma rules you already have.

- **Three answers, not two.** A rule says yes, no or *unknown*. Unknown events are held and judged again after you fix the cause, so a broken field means a late alert instead of no alert.
- **No bare zeros.** An empty result is marked quiet, blind or unproven, with the reason.
- **Little to run.** One queue, one Lambda function and one bucket, deployed with Terraform or CloudFormation.

Version 0.1, not yet tested on a real AWS account. The demo runs locally without one. *Rust · Apache-2.0*

### [recon-recursion](https://github.com/iukea1/recon-recursion) · major update

**See everything your company exposes to the internet, where it came from, and how to close it.** It began as presets for the [BBOT](https://github.com/blacklanternsecurity/bbot) scanner and is now a full attack-surface app that runs on your own machine.

- **Find it.** Asset inventory with screenshots, acquired companies, and systems missing from your cloud accounts.
- **Fix it.** Ranked exposures, attack paths, owners and tickets, and a re-check that proves each fix.
- **Track it.** Changes between scans, reports, audit evidence, and a GitHub Action for nightly runs.
- **Scan safely.** A scope file records who gave permission, with set hours, speed limits and an emergency stop.

Try it on a made-up company with `./bbot.sh demo`. *Python · Docker · MIT*

### [easm-replay](https://github.com/iukea1/easm-replay)

An attack-surface pipeline that keeps scanner evidence immutable and rebuilds the inventory as versioned PostgreSQL projections. A better parser means replaying old evidence instead of re-scanning anyone. *Python · PostgreSQL · Docker*

## 📈 Data and markets

### [Duck Pond](https://github.com/iukea1/personal-ducklake)

A market-data lakehouse I run at home, published as `personal-ducklake`. Alpaca, SEC EDGAR, Treasury, Cboe, Yahoo and Ken French feed bronze → silver → gold tables in DuckLake (Postgres catalog, Parquet on S3), scheduled from Dagster.

It comes with a data-quality dashboard, an options backtester (Optlab) and about 20 research studies that each end in a decision. Built largely with Claude Code agents. No market data included. *Python · AGPL-3.0*

### Ledgerlight (private for now)

A portfolio ledger for options sellers. Tracking your real P&L after a position has been rolled ten times across strikes and expirations is miserable, so Ledgerlight rebuilds every roll chain from your broker history and gives you a true breakeven per stock.

On my own account it rebuilt 2,300+ chains; the worst one has 33 rolls. Works with tastytrade today, with other brokers in progress.

### Grant data (private for now)

Pipelines over IRS 990 e-filings and federal grant programs, built to help nonprofits find funding.

## 📡 Also running

**[Radar](https://github.com/iukea1/radar-dev1)**: my deployment of [Radar](https://github.com/Scognamiglio1969/radar-intelligence), an open-source media-intelligence and social-listening app by [@Scognamiglio1969](https://github.com/Scognamiglio1969). So far I've updated its dependencies to clear security alerts. *TypeScript · AGPL-3.0*

## 🧰 Tools I reach for

| Area | Tools |
| --- | --- |
| **Data** | Python · DuckDB / DuckLake · PostgreSQL · Dagster |
| **Security** | Rust · Sigma · BBOT · nuclei · Elasticsearch |
| **Apps and infrastructure** | TypeScript · Next.js · Docker · AWS · Terraform |

## 🗄️ From the security years

[elasticsearch-grok-patterns](https://github.com/iukea1/elasticsearch-grok-patterns) · [cisco-firepower-ips-pipeline](https://github.com/iukea1/cisco-firepower-ips-pipeline)
