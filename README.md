![Awesome In-Memory Query Accelerator](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Focus-In--Memory%20OLAP%20%26%20SIMD-blue?style=flat-square" alt="Focus" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-In-Memory-Query-Accelerator

## 🚀 Top In-Memory Query Accelerator Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Vectorized Execution Engines, In-Memory Columnar Analytics, SIMD/GPU Query Acceleration, Sub-Second OLAP & Materialized Caching*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Memory Query Accelerators**. These engines eliminate disk and network I/O bottlenecks by keeping hot working sets in RAM, NVMe caches, or GPU memory—leveraging columnar SIMD vectorization, Apache Arrow zero-copy memory layouts, Just-In-Time (JIT) LLVM code compilation, and incremental materialized views to deliver sub-second analytical queries over billions of rows.



**Examples** include Oracle MySQL HeatWave, Snowflake (Query Acceleration Service), SingleStore, ClickHouse Cloud, Apache Druid (Imply), StarRocks (CelerData), Firebolt, Databricks Photon, SAP HANA Cloud, and Redis (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for in-memory columnar & vectorized OLAP engines (`ClickHouse`, `StarRocks`, `Apache Doris`, `DuckDB`, `Apache Druid`, `Apache Pinot`), native C++/Rust vectorized query accelerators (`Apache DataFusion`, `Meta Velox`, `Apache Gluten`, `Polars`), in-memory caching & HTAP grids (`Valkey`, `Dragonfly`, `Apache Ignite`, `Hazelcast`, `Cube`), and GPU-accelerated SQL engines (`NVIDIA RAPIDS cuDF`, `HeavyDB`) — ideal for database engineers, lakehouse architects, and high-frequency analytics builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global in-memory database market is estimated at **$8.0B–$10.9B in 2026** (with the dedicated in-memory analytics segment at **$4.3B–$6.2B**), growing at a **14%–20% CAGR** driven by real-time AI inference, sub-second BI, and low-latency HTAP workloads. The sector is **moderately fragmented**: hyperscalers and major cloud data platforms (Oracle, SAP, Databricks, Snowflake) capture significant enterprise spend, while specialized vectorized OLAP and in-memory caching engines compete aggressively on latency, TCO, and developer ergonomics.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle MySQL HeatWave](https://oracle.com)** | In-memory, massively parallel query accelerator integrated into MySQL Cloud Service delivering real-time OLAP, ML, and lakehouse querying without separate ETL pipelines. | ~$0.04–$0.05/ECPU-hr + ~$0.012+/HeatWave capacity-hr; ~$0.04–$0.05/GB/mo storage | **Always Free:** 1 standalone MySQL HeatWave cluster, 50 GB storage, 50 GB backup storage.<br>**Free Trial:** $300 OCI credits for 30 days. | ~$377.5B Market Cap (~$67.4B FY26 Revenue) |
| **[SAP HANA Cloud](https://sap.com)** | In-memory, column-oriented relational database management system unifying high-speed transactional processing, real-time analytics, graph, and spatial workloads in RAM. | Metered via SAP Capacity Units (pay-as-you-go/CPEA based on vCPU, RAM, and hyperscaler) | **Free Tier:** 1 vCPU, 16 GB RAM, 80 GB storage (no calendar expiration; auto-stops nightly, deleted if not restarted within 30 days).<br>**Free Trial:** 30 days (extendable up to 90 days). | ~$220B–$248B Market Cap (~$41.6B FY25 Revenue) |
| **[Databricks Photon](https://databricks.com)** | Native C++ vectorized query engine accelerating Apache Spark SQL and DataFrame workloads across Delta Lake and Apache Iceberg with SIMD hardware utilization. | $0.15/DBU base (Jobs Compute); Photon adds ~2x–2.9x DBU multiplier on classic clusters | **Free Trial:** 14-day trial (~$400 in DBU credits; underlying cloud VM/EC2 costs still apply). | $236B Valuation ($8B+ ARR) |
| **[Snowflake (Query Acceleration Service & Hybrid Tables)](https://snowflake.com)** | Cloud data platform accelerating high-concurrency point lookups and large-scan analytical queries using serverless compute bursts, result caching, and pruning metadata. | $2.00/credit (Standard), $3.00/credit (Enterprise), $4.00/credit (Business Critical); ~$23/TB/mo storage | **Free Trial:** 30 days with $400 in free credits (whichever expires first). | ~$104B Market Cap (~$4.68B FY26 Revenue) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless cloud edition of the open-source ClickHouse columnar OLAP database powered by SIMD vectorized execution, sparse primary indexes, and tiered NVMe/S3 caching. | ~$0.056–$0.21+/compute unit-hr (8 GiB RAM, 2 vCPU); ~$25.30/TB/mo storage | **Free Trial:** 30 days with $300 in free credits (no permanent free tier). | $25B Valuation (~$500M ARR) |
| **[Redis Cloud (Redis Query Engine & Enterprise)](https://redis.io)** | In-memory data structure store and real-time query engine delivering sub-millisecond secondary indexing, aggregations, JSON querying, and vector search in RAM. | $0.007/hr (~$5/mo) for Essentials (250 MB); $0.014/hr ($200/mo min) for Pro | **Always Free:** 30 MB memory, 1 database, 30 concurrent connections, 100 ops/sec. | $2B Valuation ($300M+ ARR) |
| **[Imply (Managed Apache Druid)](https://imply.io)** | Real-time analytics cloud built on Apache Druid delivering sub-second slice-and-dice queries over streaming event data with memory-mapped segment caching. | $100/mo (Starter projects); $600/mo+ (Standard production tiers) | **Free Trial:** 30 days with $500 in credits and waived ingestion fees (no credit card required). | $1.1B Valuation (~$38M–$63M est. Revenue) |
| **[SingleStore (SingleStore Helios)](https://singlestore.com)** | Distributed in-memory rowstore and disk-backed columnstore HTAP database executing sub-millisecond transactional and real-time analytical SQL queries with LLVM code generation. | $0.99/hr (S-00: 2 vCPU, 16 GB RAM); ~$0.023/GB/mo storage | **Always Free (Shared):** ~1 GB compressed (~4 GB total) storage, no credit card required.<br>**Free Trial:** $500 in credits for dedicated Standard clusters. | ~$500M Buyout Valuation ($123M+ ARR) |
| **[CelerData (Managed StarRocks)](https://celerdata.com)** | Enterprise lakehouse analytics cloud powered by StarRocks featuring an MPP vectorized engine, Cost-Based Optimizer (CBO), and intelligent local NVMe/RAM data caching. | ~$0.65/CCU (Concurrent Compute Unit), billed in 1% increments | **Free Developer Tier:** Lightweight non-production cluster.<br>**Free Trial:** 30 days with $0 billing (no credit card required). | ~$320M Valuation (~$10.8M est. Revenue) |
| **[Firebolt](https://firebolt.io)** | Cloud data warehouse engineered for sub-second low-latency analytics using sparse indexing, vectorized execution, and aggressive NVMe/RAM caching over decoupled S3 storage. | ~$0.92/hr (small compute-optimized node, billed per-second); ~$23–$27/TB/mo S3 pass-through storage | **Free Trial:** $200 in free credits (no credit card required); Firebolt Core is free to self-host. | $164M Acquisition by MongoDB (~$40.4M est. ARR) |



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and uncompressed/LZ4 RAM caches for real-time SQL analytics.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed high-performance in-process analytical SQL database executing vectorized columnar queries directly in application RAM over Parquet, Arrow, and Iceberg datasets.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  MIT-licensed multi-threaded Rust DataFrame and SQL query engine leveraging Apache Arrow in-memory arrays, SIMD vectorization, and lazy query plan optimization.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore drop-in compatible with Redis/Memcached APIs delivering 25x higher throughput and 30% lower RAM overhead.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source in-memory key-value and data-structure store engineered for sub-millisecond query caching, pub/sub, and multi-threaded I/O.

- **[TimescaleDB (`timescale/timescaledb`)](https://github.com/timescale/timescaledb)** [![GitHub stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  PostgreSQL extension for time-series, events, and real-time analytics featuring hypertables, columnar compression, and continuous aggregates.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Apache-2.0 semantic layer and in-memory/Cube Store pre-aggregation accelerator caching rolled-up analytical tables in Apache Arrow/Parquet for sub-second BI dashboard queries.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC Java/C++ ingestion.

- **[Apache Arrow (`apache/arrow`)](https://github.com/apache/arrow)** [![GitHub stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Language-independent in-memory columnar format and Arrow Flight SQL high-speed wire protocol eliminating serialization overhead between query engines.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** [![GitHub stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Apache-2.0 distributed SQL query engine for running interactive analytic queries against data sources of all sizes, with native C++ (Prestissimo/Velox) acceleration.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized execution engine, pipeline execution model, and inverted indexes for sub-second BI.

- **[Apache Druid (`apache/druid`)](https://github.com/apache/druid)** [![GitHub stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  Apache-2.0 real-time analytics database designed for fast slice-and-dice queries on streaming and historical event data using memory-mapped columnar segments and bitmap indexes.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Apache-2.0 fast distributed SQL query engine for big data analytics across heterogeneous data lakes, warehouses, and in-memory connectors.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, intelligent materialized views, and in-memory/NVMe caching over Apache Iceberg and Delta Lake.

- **[Garnet (`microsoft/garnet`)](https://github.com/microsoft/garnet)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  MIT-licensed remote cache-store from Microsoft Research built on Tsavorite offering sub-millisecond in-memory throughput and tiered storage.

- **[NVIDIA RAPIDS cuDF (`rapidsai/cudf`)](https://github.com/rapidsai/cudf)** [![GitHub stars](https://img.shields.io/github/stars/rapidsai/cudf?style=social&color=white)](https://github.com/rapidsai/cudf/stargazers)  
  Apache-2.0 GPU-accelerated DataFrame and SQL execution library keeping Apache Arrow columnar tables in high-bandwidth GPU HBM memory for massive parallel query speedups.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Apache-2.0 extensible, ultra-fast vectorized query execution framework written in Rust on Apache Arrow in-memory columnar buffers.

- **[Alluxio (`Alluxio/alluxio`)](https://github.com/Alluxio/alluxio)** [![GitHub stars](https://img.shields.io/github/stars/Alluxio/alluxio?style=social&color=white)](https://github.com/Alluxio/alluxio/stargazers)  
  Apache-2.0 distributed in-memory/NVMe data orchestration cache sitting between S3/GCS data lakes and Trino/Spark/Presto compute clusters.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com/hazelcast/hazelcast)** [![GitHub stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Apache-2.0 distributed in-memory data grid and Jet stream-processing engine accelerating real-time SQL queries and low-latency microservices in RAM.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Apache-2.0 real-time distributed OLAP datastore created at LinkedIn delivering ultra-low-latency user-facing analytics with star-tree pre-aggregated indexes and memory-mapped segments.

- **[Meta Velox (`facebookincubator/velox`)](https://github.com/facebookincubator/velox)** [![GitHub stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social&color=white)](https://github.com/facebookincubator/velox/stargazers)  
  Apache-2.0 C++ unified vectorized database acceleration library optimizing memory layouts, SIMD expression evaluation, and operators for Presto, Spark, and PyTorch.

- **[HeavyDB (`heavyai/heavydb`)](https://github.com/heavyai/heavydb)** [![GitHub stars](https://img.shields.io/github/stars/heavyai/heavydb?style=social&color=white)](https://github.com/heavyai/heavydb/stargazers)  
  Apache-2.0 open-source GPU- and CPU-accelerated in-memory SQL analytics and visual query engine compiling SQL via LLVM for interactive geospatial and billion-row exploration.

- **[ChDB (`chdb-io/chdb`)](https://github.com/chdb-io/chdb)** [![GitHub stars](https://img.shields.io/github/stars/chdb-io/chdb?style=social&color=white)](https://github.com/chdb-io/chdb/stargazers)  
  Apache-2.0 in-process ClickHouse engine embedded inside Python executing zero-copy vectorized queries directly over Pandas/Arrow memory.

- **[Apache Gluten (`apache/incubator-gluten`)](https://github.com/apache/incubator-gluten)** [![GitHub stars](https://img.shields.io/github/stars/apache/incubator-gluten?style=social&color=white)](https://github.com/apache/incubator-gluten/stargazers)  
  Apache-2.0 middle-layer plugin offloading Apache Spark SQL execution plans directly to native C++ vectorized engines (Velox and ClickHouse) for Photon-class acceleration.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com/apache/ignite-3)** [![GitHub stars](https://img.shields.io/github/stars/apache/ignite-3?style=social&color=white)](https://github.com/apache/ignite-3/stargazers)  
  Apache-2.0 distributed memory-centric database and compute grid providing ACID SQL transactions, colocated compute, and RAM-speed caching over existing RDBMS storage.

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-In-Memory-Query-Accelerator&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-In-Memory-Query-Accelerator&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Memory-Query-Accelerator&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Memory-Query-Accelerator&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-In-Memory-Query-Accelerator**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with your team and the data engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
