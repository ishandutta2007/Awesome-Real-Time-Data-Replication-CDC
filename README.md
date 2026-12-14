# Awesome-Real-Time-Data-Replication-CDC 🚀

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Real-Time Data Replication & CDC Ecosystem 📊


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Log-Based Change Capture, Streaming Replication & Self-Hosted Pipelines*  

**Last updated: December 2026**

---

## Sector Overview & Market Dynamics 📈

The **Real-Time Data Replication & CDC market** is estimated at **$8.5B+ in 2024** (growing ~18% CAGR), driven by cloud migration, real-time analytics, and AI/ML data pipeline demands. The sector is **moderately concentrated** — dominated by **Oracle GoldenGate**, **Fivetran/HVR**, **Qlik Replicate**, and **Confluent** for enterprise/mainframe workloads, while **Debezium**, **Airbyte**, **Flink CDC**, and **RisingWave** lead the open-source/streaming-native segment. No single winner-take-all; buyers choose based on source coverage (mainframe vs. cloud DBs), operational model (managed vs. self-hosted), and latency requirements.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) |
|---------|------------------------|--------------------------|----------------------------------|
| [Oracle GoldenGate](https://docs.oracle.com/en/database/goldengate/) | **$1.3441/OCPU-hour** (OCI GoldenGate); BYOL for on-prem | **30-day free trial** — up to 3 OCPUs, 10 TB/month ingest | Oracle: **$50B+ annual revenue** (FY2024) |
| [Fivetran HVR](https://fivetran.com/docs/hvr6/getting-started/pricing) | **$0.75/MAR** (Monthly Active Row); min $2,500/mo | **14-day free trial** — unlimited MAR, all connectors | Fivetran: **$5.6B valuation** (2024), ~$300M+ ARR |
| [Qlik Replicate](https://www.qlik.com/) | **~$15,000–$50,000/year** per source (MSU-based for mainframe) | **30-day free trial** — full features, limited to 5 tasks | Qlik: **$3B+ valuation** (Thoma Bravo, 2023), ~$800M+ revenue |
| [Striim](https://www.striim.com/clickhouse/) | **Standard: $2.40/hr** (4 cores) + $0.50/M events; **Premium: $4.80/hr** (8 cores, Oracle/Salesforce) + $0.50–1.00/M events | **14-day free trial** — Standard tier, up to 1M events/day | Striim: **~$200M valuation** (2023), ~$40M ARR |
| [Confluent Cloud](https://www.confluent.io/pricing/) | **$0.06–$0.30/task-hour** (connectors, tiered to 80% off) + **$0.025/GB** data transfer; Dedicated Connect: $0.28/hr | **Free tier** — $400/month credits (~10 connectors + 100 GB/mo) | Confluent: **$7.5B market cap** (2024), ~$900M ARR |
| [Arcion](https://www.arcion.io/) | **$2,894.76/month** (self-managed); Arcion Cloud: custom | **30-day free trial** — full platform, up to 5 pipelines | Arcion: **Acquired by Databricks (2024, ~$100M)** |
| [Airbyte Cloud](https://airbyte.com/) | **$1.50/credit** (1 credit = 1M rows synced); min $250/mo | **Free tier** — 100K rows/mo, 5 connectors, 1 destination | Airbyte: **$1.5B valuation** (2023), ~$50M ARR |
| [Estuary Flow](https://estuary.dev/) | **$0.50/M collections** + **$0.10/GB** storage + **$0.02/GB** egress | **Free tier** — 10 collections, 10 GB storage, 5 GB egress/mo | Estuary: **~$100M valuation** (2023), ~$5M ARR |
| [Matillion](https://www.matillion.com/) | **Value-based** — ~$2,000–$5,000/mo typical; no per-row/connector fees | **14-day free trial** — full platform, unlimited pipelines | Matillion: **$1.8B valuation** (2022), ~$100M ARR |

*Sorted by company size (revenue/valuation) descending.*

---

## Open-Source GitHub Projects 🌟

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [Debezium](https://github.com/debezium/debezium) | ![Debezium Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white) | The reference open-source CDC platform (Apache-2.0). Captures row-level changes from MySQL, PostgreSQL, SQL Server, Oracle, MongoDB, CockroachDB, and more, streaming them to Kafka or directly to applications via Debezium Server. **Log-based**—reads transaction logs (WAL, binlog, redo) without polling or dual writes. Records LSN/position per event for fault-tolerant resume. Debezium Server 3.7+ adds a native Zerobus Ingest sink for direct Delta Lake writes without Kafka. **Best for**: Kafka-centric CDC pipelines and any team wanting the most mature open-source CDC implementation. |
| [Airbyte Core (self-managed)](https://github.com/airbytehq/airbyte) | ![Airbyte Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white) | Open-source data replication platform (MIT for platform, connectors vary). 700+ connectors covering databases, SaaS, files, and APIs. Supports CDC, incremental, and full-refresh sync modes. Connector Builder for custom sources; PyAirbyte for Python workflows. **Best for**: broad connector coverage when you need ELT and CDC from many source types. |
| [RisingWave](https://github.com/risingwavelabs/risingwave) | ![RisingWave Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white) | Streaming database (Apache-2.0) with **direct CDC source**—connects to PostgreSQL's replication slot without middleware. Changes become queryable SQL tables; materialized views transform and route them downstream. **Best for**: teams wanting CDC data immediately queryable with SQL, not just piped to another system. |
| [Flink CDC](https://github.com/apache/flink-cdc) | ![Flink CDC Stars](https://img.shields.io/github/stars/apache/flink-cdc?style=social&color=white) | Streaming data integration built on Apache Flink (Apache-2.0). Three API layers: **YAML Pipeline API** (zero-code source-to-sink with transforms and schema evolution), **SQL API** (Flink SQL DDL for CDC sources), and **DataStream API** (programmatic). Pipeline connectors for Doris, Elasticsearch, Hudi, Iceberg, Kafka, MySQL, Oracle, PostgreSQL, StarRocks, and more. SQL connectors for MySQL, PostgreSQL, Oracle, SQL Server, MongoDB, TiDB, Db2. **Best for**: teams already on Flink needing CDC with stateful stream processing. |
| [Estuary Flow (open-source runtime)](https://github.com/estuary/flow) | ![Estuary Flow Stars](https://img.shields.io/github/stars/estuary/flow?style=social&color=white) | Right-time data platform runtime (Apache-2.0). Unifies batch and streaming via **collections**—millisecond-latency datasets stored as JSON in cloud storage. Capture connectors for databases (PostgreSQL CDC via logical replication) and SaaS; materialize connectors project collections into PostgreSQL, Snowflake, Databricks, Elasticsearch, and more. **Best for**: teams wanting a unified batch/streaming abstraction with BYOC deployment options. |
| [SeaTunnel](https://github.com/apache/seatunnel) | ![SeaTunnel Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white) | Multimodal, high-performance distributed data integration tool (Apache-2.0, Java). Listed among GitHub's `change-data-capture` topic with 629+ repositories. Broader than CDC—handles batch and streaming sync across many sources. **Best for**: teams needing a unified batch+streaming engine with broad connector ecosystem. |
| [Apache NiFi](https://github.com/apache/nifi) | ![NiFi Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white) | Flow-based data integration with processors for database CDC and change capture; heavier than Debezium for pure CDC but useful when you need a full dataflow orchestration platform. **Best for**: visual dataflow orchestration with CDC as one component. |
| [PeerDB](https://github.com/peerdb-io/peerdb) | ![PeerDB Stars](https://img.shields.io/github/stars/peerdb-io/peerdb?style=social&color=white) | PostgreSQL-focused CDC and replication (Apache-2.0, Rust). Native logical replication with parallel snapshot, DDL replication, and 10x faster initial sync. Targets PostgreSQL → Data Warehouses/Lakes. **Best for**: PostgreSQL-centric teams needing fast, reliable CDC to analytics. |
| [Canoe](https://github.com/canoe-io/canoe) | ![Canoe Stars](https://img.shields.io/github/stars/canoe-io/canoe?style=social&color=white) | Lightweight CDC framework for MySQL/PostgreSQL (MIT, Go). Binlog/WAL parsing with schema registry integration. **Best for**: embedding CDC in custom applications. |
| [Maxwell](https://github.com/zendesk/maxwell) | ![Maxwell Stars](https://img.shields.io/github/stars/zendesk/maxwell?style=social&color=white) | MySQL binlog CDC to Kafka/Kinesis (Apache-2.0, Java). Simple, reliable, used at scale by Zendesk. **Best for**: MySQL-only CDC pipelines needing minimal ops overhead. |

*Sorted by GitHub_Stars (descending).*

### Additional Strong Open-Source Options 🔧

- **Apache Kafka Connect** — Framework for building CDC connectors; Debezium runs on top of it. The foundation for most JVM-based CDC.
- **Vector** — High-performance observability pipeline (Rust) with CDC sources; can route changes to any sink.
- **Bytebase** — Database CI/CD with built-in schema-aware CDC for MySQL/PostgreSQL (Apache-2.0).
- **Dolt** — SQL database with Git-style versioning; exposes changes as commit history queryable via SQL.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚖️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **CDC vs. ELT vs. streaming databases**: Debezium and Flink CDC are **CDC engines**—they capture changes and emit events. Airbyte is an **ELT platform** that supports CDC among other sync modes. RisingWave is a **streaming database** that consumes CDC and makes changes queryable. Estuary Flow unifies batch and streaming under one abstraction. These solve different problems and are often combined.
- **Log-based vs. polling CDC**: Debezium reads transaction logs (WAL, binlog, redo) for low-impact, low-latency capture. Polling-based approaches query tables periodically and miss intermediate states. For production CDC, log-based is the standard.
- **Source coverage varies significantly**: Open-source connectors cover MySQL, PostgreSQL, SQL Server, MongoDB, and Oracle (via Debezium), but **mainframe sources** (Db2 z/OS, VSAM) require commercial tools like Oracle GoldenGate or Qlik Replicate. Verify source availability before committing.
- **Pricing models differ**: GoldenGate bills per OCPU-hour, HVR per Monthly Active Row, Striim per core-hour + event, Confluent per task-hour + GB. The cheapest option depends on your data volume, source types, and whether you already run Kafka.

---

**Made for data engineers, platform teams, and architects evaluating real-time replication and CDC infrastructure.**  

Let's make CDC choices more open, source-aware, and honestly scoped. 🎯

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Data-Replication-CDC&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Data-Replication-CDC&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Data-Replication-CDC&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Data-Replication-CDC&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out this curated list! If you find it useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 📢 **Sharing** it with your network
- 💬 **Contributing** by adding missing tools or updating entries
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this list updated and maintained! 🙏
