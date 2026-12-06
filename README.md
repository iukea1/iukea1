### Hi, I'm iukea 👋

I build data pipelines and the tools that sit on top of them, mostly for **options traders** and **nonprofit grant data**. Before that I spent years in threat hunting, living inside Elasticsearch. These days I still live in a database, just a smaller, duck-shaped one.

📍 Reno, NV

---

#### 🔨 What I'm building

**Ledgerlight**: a portfolio ledger for options sellers. Tracking your real P&L after a position has been rolled ten times across different strikes and expirations is miserable, so Ledgerlight rebuilds every roll chain from your broker history and gives you a true breakeven per stock. On my own account it rebuilt 2,300+ chains; the worst one has 33 rolls. *(tastytrade today, other brokers in progress. Private for now.)*

**Duck Pond**: a market-data lakehouse. Alpaca, SEC EDGAR, Treasury, Cboe and others feed bronze → silver → gold tables in DuckLake (Postgres catalog + Parquet), with a backtester and research notebooks on top. *(Private for now.)*

**Grant data**: pipelines over IRS 990 e-filings and federal grant programs, built to help nonprofits find funding.

#### 🧰 Tools I reach for

Python · DuckDB / DuckLake · PostgreSQL · Dagster · TypeScript · Next.js · Docker · Elasticsearch

#### 🛡️ Security tooling

**[easm-replay](https://github.com/iukea1/easm-replay)**: an attack-surface pipeline that keeps scanner evidence immutable and rebuilds the inventory as versioned PostgreSQL projections, so a better parser means replaying old evidence instead of re-scanning anyone. Dockerized, with a guided demo.

**[recon-recursion](https://github.com/iukea1/recon-recursion)**: bbot in Docker with reusable presets for subdomain enumeration, screenshots, port scans and nuclei.

#### 🗄️ From the security years

[elasticsearch-grok-patterns](https://github.com/iukea1/elasticsearch-grok-patterns) · [cisco-firepower-ips-pipeline](https://github.com/iukea1/cisco-firepower-ips-pipeline)
