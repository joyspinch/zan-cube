# Zan.Cube

Native multi-model embedded & standalone data acceleration engine for Zan:

- Embedded KV store (`ZanStore`) with dual-slot manifest, CRC-checked segments, WAL recovery, and AES-GCM encryption
- Binary record tables (`RecordTable`) with ZTAB v1 / v2 / v3 storage, WAL + MVCC snapshots, paged B+Tree indexes (`.zbpt`), and cross-table ACID transactions (`CubeDbTx`)
- Pure-Zan SQLite-compatible SQL connection (`CubeSqlConnection`, zero `libsqlite3` dependency)
- BM25 full-text search, HNSW vector search, hybrid RRF, and physically isolated multi-tenant search (`TenantSearchHub`)
- Standalone TCP server mode (`Zan.Cube.Server`)

## Storage Formats (ZTAB v1 / v2 / v3)

- **ZTAB v1 (linear uncompressed)**: `RecordTable.SetRowCacheCap(N)` with `SetBlockCompression(false)`. Lowest CPU overhead for random point lookups and full-table scans when disk space is not the primary bottleneck.
- **ZTAB v2 (hot compact snapshot)**: default for in-RAM hot tables (`rowCacheCap == 0`). Zero-copy direct buffer reads with compact snapshot persistence on checkpoint/close.
- **ZTAB v3 (4 KiB block-compressed, default for bounded-cache large tables)**: `BLOCK_RAW_TARGET = 4096` with write-back dirty blocks, in-place slot reuse, and 256 KiB sequential batch prefetch. Reduces disk size substantially (typically 35–69% smaller depending on data entropy) at the cost of block decompression CPU on cache misses and full-table scans.

## Durability, Transactions & Recovery Boundaries

- **Durability modes**: `DUR_SYNC` (`PRAGMA synchronous=FULL`), `DUR_GROUP` (`NORMAL`), and `DUR_NONE` (`OFF`). When multiple `CubeSqlConnection` handles share one database path, effective durability is reference-counted so a lower setting on one connection never downgrades a stricter connection.
- **Crash recovery**: DB-level checkpoints flush all dirty tables (v1/v2/v3, `.zblob`, `.zbpt`, table `.zwal`) before truncating `.tx.zwal`, and table/DB WAL recovery enforces commit ordering across explicit transactions and autocommit writes.
- **MVCC & snapshots**: Native `RecordTable.BeginSnapshot()` / `ZanDatabase.BeginDbSnapshot()` and SQL `BEGIN` transactions freeze a consistent snapshot and share unified version publication across direct and transactional writes.

## Verified SQL Subset (`CubeSqlConnection`)

- **Supported & differentially verified against SQLite**: `CREATE TABLE` / `DROP TABLE` (including transactional `CREATE TABLE` + `ROLLBACK`), `CREATE [UNIQUE] INDEX`, `INSERT [OR IGNORE | OR REPLACE]`, `UPDATE`, `DELETE`, `SELECT` with `WHERE`, `ORDER BY`, `LIMIT` / `OFFSET` (including `LIMIT 0`), `GROUP BY` / `HAVING`, aggregates (`COUNT(*)`, `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX`), `JOIN` / `LEFT JOIN`, `VIEW` / CTE / recursive CTE / window functions, `last_insert_rowid()`, `BEGIN` / `COMMIT` / `ROLLBACK`, `PRAGMA synchronous`, `INTEGER PRIMARY KEY`, `NOT NULL`, `DEFAULT`, `UNIQUE`, and `NULL` / `IS [NOT] NULL` semantics.
- **Known limits**: Unknown columns in `INSERT` / `UPDATE` and constraint violations fail closed with `DbException`. `OpenReader` currently materializes the query `DbResult` before iteration; use explicit `LIMIT` / `OFFSET` or indexed predicates for large result sets.

## Multi-Tenant Search (`TenantSearchHub`)

- Physical per-tenant storage isolation under `<rootDir>/<indexName>/tenants/<tenantId>/gen_<N>/store.*` with atomic `CURRENT` generation pointer switching and bounded LRU handle pool (`maxOpenTenants`).
- Per-tenant fine-grained locking: `Search`, `Upsert`, `Delete`, and `RebuildTenant` lock only the target tenant during I/O and index construction, so rebuilding one tenant does not block concurrent searches on other tenants.
