# Awesome-In-Memory-Query-Accelerator

# Top In-Memory Query Accelerator Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Vectorized Execution Engines, In-Memory Columnar Analytics, SIMD/GPU Query Acceleration, Sub-Second OLAP & Materialized Caching*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Memory Query Accelerators**. These engines eliminate disk and network I/O bottlenecks by keeping hot working sets in RAM, NVMe caches, or GPU memory—leveraging columnar SIMD vectorization, Apache Arrow zero-copy memory layouts, Just-In-Time (JIT) LLVM code compilation, and incremental materialized views to deliver sub-second analytical queries over billions of rows.

**Examples** include Oracle MySQL HeatWave, Snowflake (Query Acceleration Service), SingleStore, ClickHouse Cloud, Apache Druid (Imply), StarRocks (CelerData), Firebolt, Databricks Photon, SAP HANA Cloud, and Redis (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for in-memory columnar & vectorized OLAP engines (`ClickHouse`, `StarRocks`, `Apache Doris`, `DuckDB`, `Apache Druid`, `Apache Pinot`), native C++/Rust vectorized query accelerators (`Apache DataFusion`, `Meta Velox`, `Apache Gluten`, `Polars`), in-memory caching & HTAP grids (`Valkey`, `Dragonfly`, `Apache Ignite`, `Hazelcast`, `Cube`), and GPU-accelerated SQL engines (`NVIDIA RAPIDS cuDF`, `HeavyDB`) — ideal for database engineers, lakehouse architects, and high-frequency analytics builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle MySQL HeatWave](https://oracle.com)**  
  In-memory, massively parallel query accelerator integrated into MySQL Cloud Service delivering real-time OLAP, ML, and lakehouse querying without separate ETL pipelines.

- **[Snowflake (Query Acceleration Service & Hybrid Tables)](https://snowflake.com)**  
  Cloud data platform accelerating high-concurrency point lookups and large-scan analytical queries using serverless compute bursts, result caching, and pruning metadata.

- **[SingleStore (SingleStore Helios)](https://singlestore.com)**  
  Distributed in-memory rowstore and disk-backed columnstore HTAP database executing sub-millisecond transactional and real-time analytical SQL queries with LLVM code generation.

- **[ClickHouse Cloud](https://clickhouse.com)**  
  Serverless cloud edition of the open-source ClickHouse columnar OLAP database powered by SIMD vectorized execution, sparse primary indexes, and tiered NVMe/S3 caching.

- **[Imply (Managed Apache Druid)](https://imply.io)**  
  Real-time analytics cloud built on Apache Druid delivering sub-second slice-and-dice queries over streaming event data with memory-mapped segment caching.

- **[CelerData (Managed StarRocks)](https://celerdata.com)**  
  Enterprise lakehouse analytics cloud powered by StarRocks featuring an MPP vectorized engine, Cost-Based Optimizer (CBO), and intelligent local NVMe/RAM data caching.

- **[Firebolt](https://firebolt.io)**  
  Cloud data warehouse engineered for sub-second low-latency analytics using sparse indexing, vectorized execution, and aggressive NVMe/RAM caching over decoupled S3 storage.

- **[Databricks Photon](https://databricks.com)**  
  Native C++ vectorized query engine accelerating Apache Spark SQL and DataFrame workloads across Delta Lake and Apache Iceberg with SIMD hardware utilization.

- **[SAP HANA Cloud](https://sap.com)**  
  In-memory, column-oriented relational database management system unifying high-speed transactional processing, real-time analytics, graph, and spatial workloads in RAM.

- **[Redis Cloud (Redis Query Engine & Enterprise)](https://redis.io)**  
  In-memory data structure store and real-time query engine delivering sub-millisecond secondary indexing, aggregations, JSON querying, and vector search in RAM.

## Open-Source GitHub Projects

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and uncompressed/LZ4 RAM caches for real-time SQL analytics.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, intelligent materialized views, and in-memory/NVMe caching over Apache Iceberg and Delta Lake.

- **[Apache Doris (`apache/doris`)](https://github.com)**  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized execution engine, pipeline execution model, and inverted indexes for sub-second BI.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  MIT-licensed high-performance in-process analytical SQL database executing vectorized columnar queries directly in application RAM over Parquet, Arrow, and Iceberg datasets.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  
  Apache-2.0 extensible, ultra-fast vectorized query execution framework written in Rust on Apache Arrow in-memory columnar buffers.

- **[Meta Velox (`facebookincubator/velox`)](https://github.com)**  
  Apache-2.0 C++ unified vectorized database acceleration library optimizing memory layouts, SIMD expression evaluation, and operators for Presto, Spark, and PyTorch.

- **[Apache Gluten (`apache/incubator-gluten`)](https://github.com)**  
  Apache-2.0 middle-layer plugin offloading Apache Spark SQL execution plans directly to native C++ vectorized engines (Velox and ClickHouse) for Photon-class acceleration.

- **[Apache Druid (`apache/druid`)](https://github.com)**  
  Apache-2.0 real-time analytics database designed for fast slice-and-dice queries on streaming and historical event data using memory-mapped columnar segments and bitmap indexes.

- **[Apache Pinot (`apache/pinot`)](https://github.com)**  
  Apache-2.0 real-time distributed OLAP datastore created at LinkedIn delivering ultra-low-latency user-facing analytics with star-tree pre-aggregated indexes and memory-mapped segments.

- **[Valkey (`valkey-io/valkey`)](https://github.com)**  
  BSD-3-Clause Linux Foundation open-source in-memory key-value and data-structure store engineered for sub-millisecond query caching, pub/sub, and multi-threaded I/O.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore drop-in compatible with Redis/Memcached APIs delivering 25x higher throughput and 30% lower RAM overhead.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com)**  
  Apache-2.0 distributed memory-centric database and compute grid providing ACID SQL transactions, colocated compute, and RAM-speed caching over existing RDBMS storage.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com)**  
  Apache-2.0 distributed in-memory data grid and Jet stream-processing engine accelerating real-time SQL queries and low-latency microservices in RAM.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Apache-2.0 semantic layer and in-memory/Cube Store pre-aggregation accelerator caching rolled-up analytical tables in Apache Arrow/Parquet for sub-second BI dashboard queries.

- **[Polars (`pola-rs/polars`)](https://github.com)**  
  MIT-licensed multi-threaded Rust DataFrame and SQL query engine leveraging Apache Arrow in-memory arrays, SIMD vectorization, and lazy query plan optimization.

- **[NVIDIA RAPIDS cuDF (`rapidsai/cudf`)](https://github.com)**  
  Apache-2.0 GPU-accelerated DataFrame and SQL execution library keeping Apache Arrow columnar tables in high-bandwidth GPU HBM memory for massive parallel query speedups.

- **[HeavyDB (`heavyai/heavydb`)](https://github.com)**  
  Apache-2.0 open-source GPU- and CPU-accelerated in-memory SQL analytics and visual query engine compiling SQL via LLVM for interactive geospatial and billion-row exploration.

### Additional Strong Open-Source Options

- **[Apache Arrow & Arrow Flight SQL (`apache/arrow`)](https://github.com)** for the language-independent in-memory columnar format and high-speed wire protocol eliminating serialization overhead between query engines.
- **[QuestDB (`questdb/questdb`)](https://github.com)** for an Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC Java/C++ ingestion.
- **[ChDB (`chdb-io/chdb`)](https://github.com)** for an Apache-2.0 in-process ClickHouse engine embedded inside Python executing zero-copy vectorized queries directly over Pandas/Arrow memory.
- **[Garnet (`microsoft/garnet`)](https://github.com)** for an MIT-licensed remote cache-store from Microsoft Research built on Tsavorite offering sub-millisecond in-memory throughput and tiered storage.
- **[Alluxio (`Alluxio/alluxio`)](https://github.com)** for an Apache-2.0 distributed in-memory/NVMe data orchestration cache sitting between S3/GCS data lakes and Trino/Spark/Presto compute clusters.
