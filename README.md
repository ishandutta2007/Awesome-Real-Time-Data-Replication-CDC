# Awesome-Real-Time-Data-Replication-CDC

# Top Real-Time Data Replication & CDC Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Log-Based Change Capture, Streaming Replication & Self-Hosted Pipelines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Data Replication & CDC**. These tools read database transaction logs—or poll for changes—and stream every insert, update, and delete to downstream systems within seconds, eliminating batch windows and preserving the full history of data modifications .

**Examples** include Oracle GoldenGate, Fivetran HVR, Debezium, Qlik Replicate, Striim, Airbyte, Estuary Flow, Confluent, Matillion, Arcion, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation**, led by **Debezium** as the reference CDC platform for Kafka-based pipelines . **Flink CDC** extends CDC into stream processing with a declarative YAML pipeline API and schema evolution support . **Airbyte** covers 700+ connectors across ELT and CDC modes, with a self-managed Core edition . **RisingWave** consumes CDC sources directly and exposes changes as queryable SQL tables . **Estuary Flow** unifies batch and streaming with millisecond-latency collections . The gap versus SaaS is managed operations at scale and enterprise-grade source coverage—Oracle GoldenGate and Qlik Replicate handle mainframe and legacy sources that open-source connectors do not.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle GoldenGate](https://docs.oracle.com/en/database/goldengate/)**  
  Enterprise real-time data replication with log-based CDC across heterogeneous databases. OCI GoldenGate bills per **OCPU-hour at $1.3441**, with auto-scaling up to 3× the base capacity. BYOL available for on-premises licenses . The benchmark for mission-critical, cross-platform replication, including mainframe sources.

- **[Fivetran HVR](https://fivetran.com/docs/hvr6/getting-started/pricing)**  
  Real-time CDC replication with **Monthly Active Rows (MAR)** pricing—charged per distinct primary key synced per destination per month. Hourly usage reporting to Fivetran; seven-day license keys issued daily. Business Critical plan includes a 5-day free troubleshooting window for table refreshes . Strong for high-volume, on-premises-to-cloud replication.

- **[Qlik Replicate](https://www.qlik.com/)**  
  Enterprise CDC platform with **log-based replication across mainframe and distributed sources**. Government pricing catalogs show per-MSU subscription tiers for mainframe sources and per-100TB tiers for DW/DL/file sources . Positioned for heterogeneous, high-volume enterprise environments.

- **[Striim](https://www.striim.com/clickhouse/)**  
  Unified streaming integration with **sub-second CDC** from Oracle, MySQL, PostgreSQL, Salesforce, and 100+ sources. Usage-based pricing: Standard at **$2.40/hour** (4 cores) + $0.50/million events; Premium at **$4.80/hour** (8 cores, Oracle/Salesforce CDC) + $0.50–$1.00/million events. SOC 2 Type II certified .

- **[Confluent Cloud](https://www.confluent.io/pricing/)**  
  Managed Kafka with **120+ pre-built connectors** including CDC for databases and SaaS. Connector billing: **$0.06–$0.30 per task-hour** (tiered discounts up to 80% at scale) + **$0.025/GB** data transfer. Dedicated Connect clusters add $0.28/hr . Best for Kafka-centric architectures.

- **[Arcion](https://www.arcion.io/)**  
  Distributed CDC platform with zero data loss architecture, automatic schema conversion, and 10× faster replication claims. Starts at **$2,894.76/month**; Arcion Cloud offers fully managed deployment .

- **[Airbyte Cloud](https://airbyte.com/)**  
  Managed version of Airbyte's 700+ connector platform; handles ELT and CDC from databases, SaaS apps, files, and APIs into warehouses, lakes, and databases .

- **[Estuary Flow](https://estuary.dev/)**  
  Right-time data platform with millisecond-latency collections stored in cloud storage; supports CDC from databases (MySQL, PostgreSQL), SaaS capture, and real-time transformations via stateful stream workflows .

- **[Matillion](https://www.matillion.com/)**  
  Data Productivity Cloud with value-based pricing—charged only when pipelines run and deliver business outcomes, not by rows, connectors, or compute time . Focused on transformation-heavy pipelines rather than raw CDC.

## Open-Source GitHub Projects

- **[Debezium](https://github.com/debezium/debezium)**  
  The reference open-source CDC platform (Apache-2.0). Captures row-level changes from MySQL, PostgreSQL, SQL Server, Oracle, MongoDB, CockroachDB, and more, streaming them to Kafka or directly to applications via Debezium Server. **Log-based**—reads transaction logs (WAL, binlog, redo) without polling or dual writes. Records LSN/position per event for fault-tolerant resume . Debezium Server 3.7+ adds a native Zerobus Ingest sink for direct Delta Lake writes without Kafka . **Best for**: Kafka-centric CDC pipelines and any team wanting the most mature open-source CDC implementation.

- **[Flink CDC](https://github.com/apache/flink-cdc)**  
  Streaming data integration built on Apache Flink (Apache-2.0). Three API layers: **YAML Pipeline API** (zero-code source-to-sink with transforms and schema evolution), **SQL API** (Flink SQL DDL for CDC sources), and **DataStream API** (programmatic). Pipeline connectors for Doris, Elasticsearch, Hudi, Iceberg, Kafka, MySQL, Oracle, PostgreSQL, StarRocks, and more. SQL connectors for MySQL, PostgreSQL, Oracle, SQL Server, MongoDB, TiDB, Db2 . **Best for**: teams already on Flink needing CDC with stateful stream processing.

- **[Airbyte Core (self-managed)](https://github.com/airbytehq/airbyte)**  
  Open-source data replication platform (MIT for platform, connectors vary). 700+ connectors covering databases, SaaS, files, and APIs. Supports CDC, incremental, and full-refresh sync modes. Connector Builder for custom sources; PyAirbyte for Python workflows . **Best for**: broad connector coverage when you need ELT and CDC from many source types.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)**  
  Streaming database (Apache-2.0) with **direct CDC source**—connects to PostgreSQL's replication slot without middleware. Changes become queryable SQL tables; materialized views transform and route them downstream . **Best for**: teams wanting CDC data immediately queryable with SQL, not just piped to another system.

- **[Estuary Flow (open-source runtime)](https://github.com/estuary/flow)**  
  Right-time data platform runtime (Apache-2.0). Unifies batch and streaming via **collections**—millisecond-latency datasets stored as JSON in cloud storage. Capture connectors for databases (PostgreSQL CDC via logical replication) and SaaS; materialize connectors project collections into PostgreSQL, Snowflake, Databricks, Elasticsearch, and more . **Best for**: teams wanting a unified batch/streaming abstraction with BYOC deployment options.

### Additional Strong Open-Source Options

- **SeaTunnel** — Multimodal, high-performance distributed data integration tool (Apache-2.0, Java). Listed among GitHub's `change-data-capture` topic with 629+ repositories . Broader than CDC—handles batch and streaming sync across many sources.
- **Apache NiFi** — Flow-based data integration with processors for database CDC and change capture; heavier than Debezium for pure CDC but useful when you need a full dataflow orchestration platform.

**Frameworks for building custom systems**: For **Kafka-based CDC**, **Debezium** is the default—mature, log-based, and supports the widest range of databases . For **CDC with stream processing**, **Flink CDC** adds SQL transformations, schema evolution, and pipeline connectors to warehouses and lakes . For **CDC data immediately queryable as SQL**, **RisingWave** consumes replication slots directly and exposes changes as tables . For **broad connector coverage including SaaS sources**, **Airbyte** covers 700+ connectors across ELT and CDC . For **unified batch and streaming with BYOC**, **Estuary Flow** provides millisecond-latency collections . None of these match Oracle GoldenGate's mainframe source support or Qlik Replicate's per-MSU enterprise pricing model.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **CDC vs. ELT vs. streaming databases**: Debezium and Flink CDC are **CDC engines**—they capture changes and emit events. Airbyte is an **ELT platform** that supports CDC among other sync modes. RisingWave is a **streaming database** that consumes CDC and makes changes queryable. Estuary Flow unifies batch and streaming under one abstraction. These solve different problems and are often combined.
- **Log-based vs. polling CDC**: Debezium reads transaction logs (WAL, binlog, redo) for low-impact, low-latency capture . Polling-based approaches query tables periodically and miss intermediate states . For production CDC, log-based is the standard.
- **Source coverage varies significantly**: Open-source connectors cover MySQL, PostgreSQL, SQL Server, MongoDB, and Oracle (via Debezium) , but **mainframe sources** (Db2 z/OS, VSAM) require commercial tools like Oracle GoldenGate or Qlik Replicate . Verify source availability before committing.
- **Pricing models differ**: GoldenGate bills per OCPU-hour , HVR per Monthly Active Row , Striim per core-hour + event , Confluent per task-hour + GB . The cheapest option depends on your data volume, source types, and whether you already run Kafka.

---

**Made for data engineers, platform teams, and architects evaluating real-time replication and CDC infrastructure.**  
Let's make CDC choices more open, source-aware, and honestly scoped.
