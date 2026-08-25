**Branch:** `1-investigate-potential-scalability-bottlenecks`
Testing was performed on an experimental branch with the intent of not merging into `main`, but to be used as a testbed and place to test potential patches. The branch maps to the original issue linked here (https://github.com/NASA-AMMOS/anms/issues/1), which was where this report was initially posted.

---

## Executive Summary

The investigation identified PostgreSQL connection pool exhaustion as the primary bottleneck, not the application layer. Two patches were benchmarked and both showed significant speedups on the `/report/page` endpoint:

| Patch | Sequential speedup | Concurrent speedup |
|-------|-------------------|-------------------|
| **DB pool resize** | 127x | 33x |
| **TRANSMORGIFIER lru_cache** | 6.3x | 11x |
| **Both combined** | **143x** | **57x** |

Redis caching proxy (external) showed 88–94% latency reduction, but requires separate infrastructure.

---

## Where the Initial Bottleneck Was

### Root Cause: PostgreSQL Connection Pool Exhaustion

The `/report/page` endpoint was averaging **1,587ms** per request with a p95 of **4.4s** under load. Investigation revealed:

**Code location:** `anms-core/anms/shared/config.py`
```python
DB_POOL_SIZE = 50      # Per-worker pool
DB_MAX_OVERFLOW = 10   # Overflow per worker
DB_POOL_TIMEOUT = 30   # Seconds to wait
```

**The problem:** With 4 Uvicorn workers, this created:
- 4 × 50 = **200 base connections** (theoretical)
- 4 × 60 = **240 max connections** (theoretical)
- PostgreSQL default: `max_connections = 100`

When requests arrived faster than connections were returned to the pool, new requests blocked waiting up to 30 seconds for a connection. This was the primary bottleneck.

**Supporting code location:** `anms-core/anms/models/relational/report.py`
```python
@orm.reconstructor
def init_on_load(self):
    self.nonce_cbor = TRANSMORGIFIER.transcode("0x"+getattr(self, 'nonce_cbor').hex())['uri']
    self.report_source = TRANSMORGIFIER.transcode("0x"+getattr(self, 'report_source').hex())['uri']
    self.report_items = [TRANSMORGIFIER.transcode("0x"+x.hex())['uri'] for x in getattr(self, 'report_items')]
```

The `init_on_load` hook runs `TRANSMORGIFIER.transcode()` 3+ times per row, blocking the async event loop. While CPU-intensive, this was **secondary** to the pool exhaustion.

Note that the class name in `anms-core/anms/shared/transmogrifier.py` has a typo in it in the source code, it should be called `Transmogrifier` and `TRANSMOGRIFIER`.

In addition, Grafana + image renderer also uses Postgres and compete for the same database pool. Grafana could be given its own separate database to help alleviate competition for pool resources.

---

## Test Data

| Parameter        | Value                                         |
| ---------------- | --------------------------------------------- |
| Database         | PostgreSQL `amp_core`                         |
| Data volume      | 24 reports in `vw_ari_rpt_set` view           |
| CBOR payloads    | Mock ARI report data (nonces, sources, items) |
| Report view      | `vw_ari_rpt_set` (joins multiple tables)      |
| Uvicorn workers  | 4 (`SERVER_WORKERS = 4`)                      |
| Test environment | Podman containers (RHEL 9), `DIRECT=1` mode   |
|                  |                                               |

---

## Benchmark Results

### Test Type: Backend Direct

All benchmarks hit the FastAPI endpoint directly on port 5555 with `DIRECT=1`, bypassing authnz entirely. This isolates the backend behavior.

### Patch 1: DB Pool Resize

**File:** `anms-core/anms/shared/config.py`

| Setting | Before | After |
|---------|--------|-------|
| `DB_POOL_SIZE` | 50 | 20 |
| `DB_MAX_OVERFLOW` | 10 | 10 (unchanged) |
| `DB_POOL_TIMEOUT` | 30 | 5 |
| `DB_POOL_RECYCLE` | 3600 | 1800 |

**Result:**

| Metric                      | Before  | After  | Speedup  |
| --------------------------- | ------- | ------ | -------- |
| Sequential avg (10 req)     | 1,587ms | 12.5ms | **127x** |
| Concurrent avg (20 req, 5w) | 3,014ms | 92ms   | **33x**  |
| Sequential errors           | 0       | 0      | -        |
| Concurrent errors           | 0       | 0      | -        |

**Script:** `scripts/db_pool_optimizer.py`

This naive fix could also be remedied by instead using something like [pgbouncer](https://www.pgbouncer.org/), which acts a middle layer to broker and multiplex DB connections.

---

### Patch 2: TRANSMORGIFIER lru_cache

**File:** `anms-core/anms/models/relational/report.py`

Wraps transcoding calls in `init_on_load()` with `@lru_cache(maxsize=10000)`:

```python
@lru_cache(maxsize=10000)
def cached_transcode(hex_string: str) -> str:
    return TRANSMORGIFIER.transcode(hex_string)['uri']
```

**Result (alone, pool=50):**

| Metric | Before | After | Speedup |
|--------|--------|-------|---------|
| Sequential avg | 1,587ms | 251ms | **6.3x** |
| Concurrent avg | 3,014ms | 274ms | **11x** |

**Result (combined with DB pool, pool=20):**

| Metric         | DB pool only | DB pool + cache | Delta        |
| -------------- | ------------ | --------------- | ------------ |
| Sequential avg | 12.5ms       | 11.1ms          | ~1ms faster  |
| Concurrent avg | 92ms         | 52.6ms          | ~40ms faster |

**Script:** `scripts/transmogrifier_cache_patch.py`

---

### Patch 3: Redis Cache Proxy

**File:** `scripts/redis_cache_proxy.py`

External proxy on port 5556 with TTL-based caching (60s for `/report/*`).

**Result:**

| Endpoint | Baseline | Cached | Improvement |
|----------|----------|--------|-------------|
| `/report/all` | 2,129ms | 122ms | **94% faster** |
| `/report/page` | 2,254ms | 268ms | **88% faster** |
| `/agents/all` | 850ms | 443ms | **48% faster** |
| `/sys_status/services` | 503ms | 502ms | ~0% |

**Limitation:** Requires separate Redis proxy infrastructure; not integrated into main stack.

**Test type:** Backend (port 5556 proxy → port 5555 backend)

---
## Full Stress Test Context

### Backend Throughput (All Endpoints)

| Endpoint | Throughput | Avg Latency | p95 |
|----------|-----------|-------------|-----|
| `/hello` | 773.9 req/s | 6.1ms | 13ms |
| `/agents/all` | 382.3 req/s | 13ms | 22ms |
| `/ari/all` | 205.3 req/s | 23ms | 37ms |
| `/sys_status/services` | 37.3 req/s | 129ms | 217ms |
| `/nm/version` | 11.5 req/s | 404ms | 910ms |
| `/report/page` | 2.6 req/s | 1,847ms | 4,427ms |
| `/report/all` | 2.8 req/s | 1,745ms | 3,074ms |

**`/report/page` is 30–230x slower than other endpoints.** All other endpoints are healthy.

### Connection Pool Saturation

| Workers | Throughput | Avg Latency | p99 |
|---------|-----------|-------------|-----|
| 10 | 34 req/s | 243ms | 2,450ms |
| 50 | 47 req/s | 816ms | 1,594ms |
| 100 | 33 req/s | 1,585ms | 2,981ms |
| 150 | 41 req/s | 1,638ms | 2,400ms |
| 200 | 62 req/s | 967ms | 1,557ms |

Latency degrades significantly above 50 workers, confirming pool exhaustion.

### Sustained Load

4,200 requests over 31.5s:
- Average latency: 120.2ms
- Throughput: ~133 req/s
- Core backend CPU: under 2%

### UI Performance Under Load

| Tab | Avg (ms) | Max (ms) |
|-----|----------|----------|
| Home | 723 | 1,752 |
| Monitor | 1,222 | 3,949 |
| Status | 575 | 1,016 |
| Agents | 749 | 1,791 |
| Help | 611 | 1,250 |

Monitor tab shows highest variability (670–3,949ms) due to heavy data rendering.

---

## Recommendations (In Priority Order)

### 1. Apply DB pool resize (Critical)

**Impact:** 127x sequential speedup on `/report/page`  
**Effort:** Change 4 values in `config.py`  
**Risk:** Low - reduces connection count to fit within PostgreSQL limits

```python
DB_POOL_SIZE = 20       # Was 50
DB_POOL_TIMEOUT = 5     # Was 30
DB_POOL_RECYCLE = 1800  # Was 3600
DB_MAX_OVERFLOW = 10    # Unchanged
```

### 2. Apply TRANSMORGIFIER lru_cache (Recommended)

**Impact:** Additional ~40ms improvement under concurrent load  
**Effort:** Wrap 3 transcode calls in `report.py` with `@lru_cache`  
**Risk:** Low - CBOR decoding is deterministic (same input = same output)

### 3. Consider Redis caching for high-traffic endpoints (Optional)

**Impact:** 88–94% latency reduction on report endpoints  
**Effort:** Deploy `redis_cache_proxy.py` on port 5556  
**Risk:** Medium - requires cache invalidation strategy

---

## Files Modified

| File | Change | Purpose |
|------|--------|---------|
| `anms-core/anms/shared/config.py` | Pool settings | DB pool resize patch |
| `anms-core/anms/models/relational/report.py` | lru_cache wrapper | TRANSMORGIFIER cache patch |
| `scripts/transmogrifier_cache_patch.py` | New | Apply/revert cache patch |
| `scripts/db_pool_optimizer.py` | Existing | Apply/revert pool patch |
| `scripts/measure_report_page.py` | New | Focused benchmark script |
| `docker-compose-benchmark-override.yml` | Updated | Volume mount for `report.py` |

---

## Performance Issues Identified Without Benchmarked Patches

The following were identified as real performance issues across the investigation but never actually patched and benchmarked. Each includes the recommended fix that was proposed but not validated.

### 1. Synchronous OpenSearch Logging (High Impact)
**Location:** `anms-core/anms/shared/opensearch_logger.py`
**Severity:** High - blocks the async event loop on every log call
**How to discover:** Run `grep -n 'client\.create\|client\.index' anms-core/anms/shared/opensearch_logger.py` - look for synchronous `opensearchpy` calls with no `async`/`await` keywords or connection pool timeout configuration.

**How to verify in code:** Open `anms-core/anms/shared/opensearch_logger.py` at line 148 - `self.client.create(index=self.index_name, id=uuid.uuid4(), body=document)` is a blocking HTTP POST.

**How to verify at runtime:** With the stack running, execute:
```bash
podman exec anms-opensearch-1 curl -s localhost:9200/_count -H 'Content-Type: application/json' -d '{"query":{"match_all":{}}}'
```
Then send 100 concurrent requests to any endpoint and re-check - you'll see document counts increase by ~100, confirming each request triggers a synchronous write.

**Problem:** Every `logger.info()`, `logger.warn()`, etc. performs a synchronous HTTP POST to OpenSearch. There's no connection pooling, no timeout override, and no async support. Under 100+ concurrent requests, each request's log call competes with DB queries and response serialization.

**Current code path:**
```
Request handler -> logger.info() -> OpenSearchLogger.log() -> client.create() -> BLOCKING HTTP POST
```

**Proposed fix (not tested):** Queue-based async flush with bulk indexing:
- Shared `asyncio.Queue(maxsize=2000)` per process
- `put_nowait()` from request handlers (fire-and-forget)
- Background task collects batches of 50 docs, calls `client.bulk()`
- Graceful degradation: drop logs when queue is full

**Why not benchmarked:** Requires refactoring `OpenSearchLogger` class and testing log delivery fidelity. No isolated script was created.

---

### 2. Authnz Proxy MPM Thread Pool Tuning (Medium Impact)
**Location:** `auth/demo/httpd.conf`
**Severity:** Medium - 146–481% latency overhead on sequential requests
**How to discover:** Run `grep -c 'MaxRequestWorkers\|KeepAlive\|MaxConnectionsPerChild' auth/demo/httpd.conf` - a count of 0 means no MPM tuning exists. Run `grep 'LogLevel' auth/demo/httpd.conf` - you'll see `debug` which adds CPU overhead.

**How to verify in code:** Open `auth/demo/httpd.conf` at line 318 - `LogLevel debug` is active. Search for `MaxRequestWorkers` - zero results means Apache uses default thread pool sizing (typically 250 max workers, but no KeepAlive tuning).

**How to verify at runtime:** Compare latency through authnz vs direct:
```bash
# Direct (no authnz):
time curl -s http://localhost:5555/agents/all > /dev/null
# Through authnz:
time curl -s -H 'Cookie: session=...' http://localhost:8084/agents/all > /dev/null
```
The ratio demonstrates the proxy overhead with untuned MPM.

**Problem:** Apache httpd's MPM Event thread pool has no tuning. `LogLevel debug` is enabled (adds CPU overhead). No `MaxRequestWorkers`, `MaxConnectionsPerChild`, or `KeepAlive` configured.

**Confirmed overhead (not from tuning, just measurement):**

| Endpoint     | Sequential overhead | Concurrent overhead |
| ------------ | ------------------- | ------------------- |
| `nm/version` | +372%               | +100%               |
| `ari/all`    | +481%               | +77.5%              |
| `hello`      | +273%               | +118%               |
| `agents/all` | +146%               | +199%               |

**Proposed fix (not tested):**
- `LogLevel warn` (from `debug`)
- `MaxRequestWorkers 150`
- `KeepAlive On`, `KeepAliveTimeout 5`, `MaxKeepAliveRequests 100`

**Why not benchmarked:** Requires modifying Apache config and restarting authnz container. Outside scope of `DIRECT=1` backend tests.

---

### 3. `SELECT *` Without LIMIT on `/all` Endpoints (Medium Impact)
**Location:** `anms-core/anms/routes/ARIs/ari.py` (line 151–162)
**Severity:** Medium - loads entire tables into memory, holding DB connections longer
**How to discover:** Run `grep -rn 'def.*all\|\.all()' anms-core/anms/routes/ARIs/ | grep -v paginate` - look for endpoints that call `result.all()` without a preceding `.limit()`.

**How to verify in code:** Open `anms-core/anms/routes/ARIs/ari.py` at line 147:
```python
stmt = select(ARI)  # no .limit()
result: Result = await session.scalars(stmt)
for ari in result.all():  # loads EVERY row
```
Also check `anms-core/anms/routes/ARIs/reports.py` at line 77:
```python
stmt = select(Report)  # no .limit()
result: Result = await session.scalars(stmt)
res = result.all()  # loads EVERY row
```

**How to verify at runtime:** Query the DB to see table sizes:
```bash
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SELECT relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC;"
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SELECT COUNT(*) FROM ari;"
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SELECT COUNT(*) FROM vw_ari_rpt_set;"
```
Large row counts confirm the endpoints will hold connections open while loading all rows.

**Problem:** `/ari/all` executes `SELECT * FROM ari` with no pagination. If the `ari` table has 10K+ rows, each request holds 10K ORM objects in memory and keeps a DB connection checked out for the duration.

**Proposed fix (not tested):** Add `fastapi_pagination` to all `/all` endpoints, or at minimum `.limit(500)`.

**Why not benchmarked:** This is an API-breaking change. Would need to confirm client compatibility.

---

### 4. Database View Overhead on `/report/page` (Medium Impact)
**Location:** `anms-core/anms/models/relational/report.py` (`__tablename__ = 'vw_ari_rpt_set'`)
**Severity:** Medium - views execute underlying queries at query time
**How to discover:** Run `grep -n "__tablename__.*vw_" anms-core/anms/models/relational/` - look for models pointing to views (table names starting with `vw_`).

**How to verify in code:** Open `anms-core/anms/models/relational/report.py` at line 38:
```python
__tablename__ = 'vw_ari_rpt_set'  # view, not table
```

**How to verify at runtime:** Check the view definition and confirm it's not materialized:
```bash
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "\dv vw_ari_rpt_set"
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SELECT matviewname FROM pg_matviews WHERE matviewname='vw_ari_rpt_set';"
```
The second query returns 0 rows, confirming it's a regular view (executes joins on every query).

**Problem:** The `Report` model queries `vw_ari_rpt_set`, which is a PostgreSQL view (not a materialized view). The view definition likely joins multiple tables, so every query to the view executes the full join logic.

**Proposed fix (not tested):**
```sql
CREATE MATERIALIZED VIEW mv_ari_rpt_set AS SELECT * FROM vw_ari_rpt_set;
CREATE INDEX idx_mv_rptset_time ON mv_ari_rpt_set (reference_time DESC);
-- Periodic refresh: REFRESH MATERIALIZED VIEW mv_ari_rpt_set;
```

**Why not benchmarked:** Requires database schema changes and access to run SQL. No SQL benchmark script was created.

---

### 5. Network MTU Reduction (Low-Medium Impact)
**Location:** `docker-compose.yml` (network `driver_opts`)
**Severity:** Low-medium - jumbo frames (MTU 65535) can cause fragmentation on standard Ethernet
**How to discover:** Run `grep -n 'mtu\|MTU' docker-compose.yml` - look for non-standard values (anything other than 1500).

**How to verify in code:** Open `docker-compose.yml` at line 34:
```yaml
com.docker.network.driver.mtu: 65535
```

**How to verify at runtime:** Check the actual bridge MTU:
```bash
ip link show br-anms | grep mtu
```
This will show `mtu 65535` - on standard 1500-byte Ethernet this causes packet fragmentation.

**Problem:** The ANMS Docker network uses `com.docker.network.driver.mtu: 65535`. On standard 1500-byte Ethernet, this causes fragmentation that adds latency.

**Proposed fix (not tested):** Change MTU from 65535 to 1500 in `docker-compose.yml`.

**Why not benchmarked:** Requires full stack restart. Was listed as "quickest win" but never validated with before/after numbers.

---

### 6. Container Resource Limits (Low Impact)
**Location:** `docker-compose.yml`
**Severity:** Low - containers currently have no CPU/memory limits
**How to discover:** Run `grep -n 'deploy\|mem_limit\|cpus\|memswap_limit' docker-compose.yml` - if results only show comments, no limits are configured.

**How to verify in code:** Open `docker-compose.yml` and search for `deploy:` - the only result is a comment on line 96 (`# ulimits: causes permission error`), meaning no limits are active.

**How to verify at runtime:** Run:
```bash
podman inspect anms-anms-core-1 --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}'
```
A result of `0 0` confirms no CPU or memory limits.

**Problem:** Unbounded resource consumption. A memory leak or runaway query in one container can starve others.

**Proposed fix (not tested):**
| Container | CPU limit | Memory limit |
|-----------|----------|-------------|
| anms-core | 1.0 | 512MB |
| postgres | 2.0 | 2GB |
| opensearch | 2.0 | 2GB |
| grafana | 1.0 | 512MB |

**Why not benchmarked:** This is a safety measure, not a performance improvement. No before/after benchmark is meaningful.

---

### 7. Connection-Level Query Timeouts (Low-Medium Impact)
**Location:** Route handlers in `anms-core/anms/routes/`
**Severity:** Low-medium - prevents any single query from hanging indefinitely
**How to discover:** Run `grep -rn 'statement_timeout' anms-core/anms/routes/ anms-core/anms/models/` - zero results means no per-query timeouts exist.

**How to verify at runtime:** Check the current PostgreSQL timeout setting:
```bash
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SHOW statement_timeout;"
```
A result of `0` (or `0ms`) means queries can run indefinitely.

**Proposed fix (not tested):** Add `SET statement_timeout = '5s'` before queries in route handlers.

**Why not benchmarked:** This is a safety net, not a performance fix. No query was observed hanging without reason.

---

### 8. Read-Only Mode for SELECT Queries (Low Impact)
**Location:** `anms-core/anms/routes/`
**Severity:** Low - helps Postgres optimize read-only connections
**How to discover:** Run `grep -rn 'begin_read_only\|read_only' anms-core/anms/routes/ anms-core/anms/models/` - zero results means all transactions run in read-write mode.

**Proposed fix (not tested):** Call `session.begin_read_only()` before SELECT queries.

**Why not benchmarked:** Marginal benefit; PostgreSQL auto-optimizes read-only transactions. No measurable impact expected.

---

### 9. Redis Query Caching (Application-Level) (Medium Impact)
**Location:** `anms-core/anms/routes/ARIs/reports.py`
**Severity:** Medium - 95%+ cache hit rate expected for report data
**How to discover:** Run `grep -rn 'redis\|cache.*ttl\|lru_cache' anms-core/anms/routes/ anms-core/anms/models/` - zero results (outside of benchmark scripts) means no application-level caching exists.

**How to verify at runtime:** Hit `/report/page` twice rapidly and observe identical DB queries:
```bash
podman exec anms-postgres-1 psql -U $DB_USER -d $DB_NAME -c "SELECT COUNT(*) FROM pg_stat_statements WHERE query LIKE '%vw_ari_rpt_set%' ORDER BY calls DESC LIMIT 5;"
```
The `calls` count increases by 2 for 2 identical requests, confirming each request hits the DB (no cache).

**Problem:** Report data changes slowly (agent heartbeats). A TTL-based cache in the application could eliminate DB queries entirely for cached pages.

**Proposed fix (not tested):** Add Redis cache with 60s TTL in `/report/page` route handler, checking `report:page:{params}` before querying.

**Why not benchmarked:** The external Redis proxy (`redis_cache_proxy.py`) was benchmarked separately, but an application-level cache embedded in the route handler was never implemented or tested.

---

### Summary Table: Benchmarked vs Not Benchmarked

| Issue                              | Benchmarked? | Speedup Verified?            |
| ---------------------------------- | ------------ | ---------------------------- |
| DB pool exhaustion                 | Yes          | 127x sequential              |
| TRANSMORGIFIER per-row transcoding | Yes          | 6.3x sequential              |
| Redis cache proxy (external)       | Yes          | 88–94% latency reduction     |
| External transcoder optimizations  | Yes          | Rejected (worse performance) |
| Synchronous OpenSearch logging     | No           | Not verified                 |
| Authnz MPM tuning                  | No           | Not verified                 |
| `SELECT *` without LIMIT           | No           | Not verified                 |
| Database view → materialized view  | No           | Not verified                 |
| Network MTU reduction              | No           | Not verified                 |
| Container resource limits          | No           | Safety measure               |
| Query-level timeouts               | No           | Safety measure               |
| Read-only SELECT queries           | No           | Not verified                 |
| Application-level Redis cache      | No           | Not verified                 |

---

## Final Performance Analysis

### What Was Learned

The investigation started with a hypothesis that the authnz proxy was the scalability bottleneck. That was an incorrect assumption, as the demo proxy was the one being tested. Instead the core backend was tested and in most cases it scaled well (173 req/s at 200 concurrent workers). The actual bottleneck was **PostgreSQL connection pool misconfiguration** that only manifested under specific conditions (`/report/page` endpoint + concurrent load).

The `/report/page` endpoint was uniquely affected because it combines three factors:
1. Queries a DB view (not a table) - adds query overhead
2. Triggers per-row Python CBOR decoding - blocks the event loop
3. Runs against an exhausted connection pool - adds seconds of queuing

Other endpoints don't exhibit this because they either query tables directly, don't do per-row transcoding, or both.

### The Gap: What Remains to Be Validated

The 9 unbenchmarked issues above span three categories:

**High-effort, high-impact:** Async OpenSearch logging, materialized view for reports, pagination on `/all` endpoints. These require code changes and integration testing.

**Low-effort, medium-impact:** Authnz MPM tuning, network MTU, Redis application cache. These require infrastructure changes and stack restarts.

**Safety measures (not performance):** Container resource limits, query timeouts, read-only mode. These are defensive and don't improve throughput.

Additionally, HTTP traffic was the main avenue for load testing. Another scaling axis is the number of connected DTN Agents, which was not load tested with this performance analysis. Load testing with the number of connected DTN agents could expose issues with the MQTT/AMP manager side of things.

It would also be worth looking into the Redis server configuration, such as the number of databases, max memory limits, and eviction policy. Additionally, uses of `asyncio.create_task` should be investigated to ensure process lifecycle is managed properly, as this is used in things like `ResourceCache` instances. Additionally, `ResourceCache` instances should be investigated to see how many cache hits/misses occur, as well as have explicit error handling.

### Recommendation for Next Steps

If the DB pool resize + TRANSMORGIFIER cache patches are applied (the two benchmarked fixes), the next highest-impact item to validate would be **async OpenSearch logging** - it's the only remaining issue that blocks the async event loop and affects all endpoints, not just `/report/page`.

### Scaling Efforts (Kubernetes)

Looking forward, working on Kubernetes enablement would likely be a big lift and won't address many of the issues here, as most of the issues are related to services that won't scale well if given more resources or instances. Kubernetes would really only improve scaling for the stateless web tier, which is the `anms-core`, `anms-ui`, and `authnz`. Scaling `authnz` is a bit trickier as that is technically not something we maintain, so if we just look at `anms-core` and `anms-ui`, auto-scaling, multi-node spread, self-healing, and service discovery would be nice additions but there are some coupled layers that would make this implementation difficult. Namely, the `sockdir` shared volume and use of `proxy.sock` between `ion-manager` and `amp-manager`. The Postgres issues would still be present as that is the main bottleneck, and `anms-core` and `anms-ui` already scale well enough with 100s of requests per second being handled in the test platform used. 
