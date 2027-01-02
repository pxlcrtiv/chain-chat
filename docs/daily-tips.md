# chain-chat data tips of the day

> Maintained by `scripts/daily_update.py` (Daily Green automation) — one
> dated, non-empty on-chain data/analytics tip per day, rotated from the
> pool in `scripts/tips_pool.json`. Pause by creating a `.daily-pause`
> file in the repo root, or unload the scheduler job (see README,
> Daily Green).


## 2026-08-23 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-08-24 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-08-25 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-08-26 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-08-27 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-08-28 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-08-29 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-08-30 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-08-31 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-09-01 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-09-02 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2026-09-03 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2026-09-04 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-09-05 — Tip of the day: CTEs are the documentation your future self needs

A 200-line nested subquery reads like a stack of receipts; the same logic as 4 named CTEs reads like a report: define `yesterday`, `volume`, then `SELECT`. Every chain-chat golden query uses this shape so the 'why' survives the 'what'.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT COUNT(*) FROM transfers, d WHERE CAST(ts AS DATE) = d.day"`


## 2026-09-06 — Tip of the day: Read-only connections for untrusted SQL

Guardrails are code; read-only connections are physics. Open analytics against duckdb connect(path, read_only=True) so even a buggy/LLM-generated query cannot mutate state. chain-chat does both: guardrails in chain_chat/guardrails.py AND read_only=True in chain_chat/db.py.

> `python -c "import duckdb; c = duckdb.connect('data/snapshot/chainchat.db', read_only=True)"`


## 2026-09-07 — Tip of the day: Timeouts turn runaway queries into error messages

An LLM-generated query can accidentally be O(n³). Guard with a wall-clock timeout and interrupt() — a 2-second error is a feature, a 20-minute hang is an outage. chain-chat's db.query() interrupts on timeout and transparently reconnects.

> `duckdb data/snapshot/chainchat.db -c "SET statement_timeout='5s'"`


## 2026-09-08 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-09-09 — Tip of the day: Test your SQL against golden queries

NL→SQL systems rot silently: a new schema column or indexer change breaks generated queries nobody re-ran. Keep a golden file of question → SQL → expected-shape checks and run it in CI. chain-chat ships chain_chat/golden.py with 7 checks — 65 tests cover the stack.

> `python -m pytest tests/ -q`


## 2026-09-10 — Tip of the day: LEFT JOIN labels; don't filter them

When enriching flows with known addresses, use LEFT JOIN so unknown senders stay visible, then bucket with CASE: `CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END`. Filtering with INNER JOIN silently deletes the majority of on-chain traffic from your analysis.

> `SELECT CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END AS who, COUNT(*) FROM transfers x LEFT JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC`


## 2026-09-11 — Tip of the day: Synthetic data is a feature for demo apps

Production-funded demos can't ship real mainnet flows. Deterministic, seeded synthetic data (lognormal sizes, labeled actors, busy-day clustering) gives you reproducible screenshots, tests and CI — and zero liability. chain-chat regenerates its snapshot with one command.

> `python scripts/fetch_parquet.py --seed 42`


## 2026-09-12 — Tip of the day: DuckDB is embeddable — your whole analytics stack is one file

A DuckDB database is a single .db file: tables, metadata, no server, no port. Ship it with your repo, open it read-only, query it. That's the entire chain-chat storage layer — which is why the bundled snapshot is ~8 MB, not a cloud account.

> `du -sh data/snapshot/chainchat.db`


## 2026-09-13 — Tip of the day: Timestamps: store UTC, display local

Block timestamps are UTC by definition. If you render them in local time without marking it, your 'daily' aggregates silently shift by your timezone. Keep ts as TIMESTAMP UTC and apply timezone only at presentation: `CAST(ts AS TIMESTAMPTZ)`.

> `SELECT ts, CAST(ts AS TIMESTAMPTZ) AS local FROM transfers LIMIT 3`


## 2026-09-14 — Tip of the day: The cheapest anomaly detector is ORDER BY DESC

Before building ML, sort and look: `ORDER BY amount DESC LIMIT 10` per token. The synthetic top-mover and outlier-transfers questions in chain-chat are exactly this — most 'anomalies' are just the head of a long tail.

> `SELECT token, amount FROM transfers ORDER BY amount DESC LIMIT 10`


## 2026-09-15 — Tip of the day: Chain explorers are for humans; parquet is for you

Point-and-click explorers cap results and export CSVs by hand. The same dataset as parquet + DuckDB gives you full SQL, reproducible pipelines, and diffable files — the difference between a screenshot and an analysis.

> `duckdb data/snapshot/chainchat.db "DESCRIBE transfers"`


## 2026-09-16 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-09-17 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-09-18 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-09-19 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-09-20 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-09-21 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-09-22 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-09-23 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-09-24 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-09-25 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-09-26 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2026-09-27 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2026-09-28 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-09-28 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-09-29 — Tip of the day: CTEs are the documentation your future self needs

A 200-line nested subquery reads like a stack of receipts; the same logic as 4 named CTEs reads like a report: define `yesterday`, `volume`, then `SELECT`. Every chain-chat golden query uses this shape so the 'why' survives the 'what'.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT COUNT(*) FROM transfers, d WHERE CAST(ts AS DATE) = d.day"`


## 2026-09-30 — Tip of the day: Read-only connections for untrusted SQL

Guardrails are code; read-only connections are physics. Open analytics against duckdb connect(path, read_only=True) so even a buggy/LLM-generated query cannot mutate state. chain-chat does both: guardrails in chain_chat/guardrails.py AND read_only=True in chain_chat/db.py.

> `python -c "import duckdb; c = duckdb.connect('data/snapshot/chainchat.db', read_only=True)"`


## 2026-10-01 — Tip of the day: Timeouts turn runaway queries into error messages

An LLM-generated query can accidentally be O(n³). Guard with a wall-clock timeout and interrupt() — a 2-second error is a feature, a 20-minute hang is an outage. chain-chat's db.query() interrupts on timeout and transparently reconnects.

> `duckdb data/snapshot/chainchat.db -c "SET statement_timeout='5s'"`


## 2026-10-02 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-10-02 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-10-03 — Tip of the day: Test your SQL against golden queries

NL→SQL systems rot silently: a new schema column or indexer change breaks generated queries nobody re-ran. Keep a golden file of question → SQL → expected-shape checks and run it in CI. chain-chat ships chain_chat/golden.py with 7 checks — 65 tests cover the stack.

> `python -m pytest tests/ -q`


## 2026-10-04 — Tip of the day: LEFT JOIN labels; don't filter them

When enriching flows with known addresses, use LEFT JOIN so unknown senders stay visible, then bucket with CASE: `CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END`. Filtering with INNER JOIN silently deletes the majority of on-chain traffic from your analysis.

> `SELECT CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END AS who, COUNT(*) FROM transfers x LEFT JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC`


## 2026-10-06 — Tip of the day: DuckDB is embeddable — your whole analytics stack is one file

A DuckDB database is a single .db file: tables, metadata, no server, no port. Ship it with your repo, open it read-only, query it. That's the entire chain-chat storage layer — which is why the bundled snapshot is ~8 MB, not a cloud account.

> `du -sh data/snapshot/chainchat.db`


## 2026-10-07 — Tip of the day: Timestamps: store UTC, display local

Block timestamps are UTC by definition. If you render them in local time without marking it, your 'daily' aggregates silently shift by your timezone. Keep ts as TIMESTAMP UTC and apply timezone only at presentation: `CAST(ts AS TIMESTAMPTZ)`.

> `SELECT ts, CAST(ts AS TIMESTAMPTZ) AS local FROM transfers LIMIT 3`


## 2026-10-08 — Tip of the day: The cheapest anomaly detector is ORDER BY DESC

Before building ML, sort and look: `ORDER BY amount DESC LIMIT 10` per token. The synthetic top-mover and outlier-transfers questions in chain-chat are exactly this — most 'anomalies' are just the head of a long tail.

> `SELECT token, amount FROM transfers ORDER BY amount DESC LIMIT 10`


## 2026-10-09 — Tip of the day: Chain explorers are for humans; parquet is for you

Point-and-click explorers cap results and export CSVs by hand. The same dataset as parquet + DuckDB gives you full SQL, reproducible pipelines, and diffable files — the difference between a screenshot and an analysis.

> `duckdb data/snapshot/chainchat.db "DESCRIBE transfers"`


## 2026-10-10 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-10-11 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-10-12 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-10-13 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-10-14 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-10-15 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-10-16 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-10-17 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-10-18 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-10-19 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-10-20 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2026-10-21 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2026-10-22 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-10-23 — Tip of the day: CTEs are the documentation your future self needs

A 200-line nested subquery reads like a stack of receipts; the same logic as 4 named CTEs reads like a report: define `yesterday`, `volume`, then `SELECT`. Every chain-chat golden query uses this shape so the 'why' survives the 'what'.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT COUNT(*) FROM transfers, d WHERE CAST(ts AS DATE) = d.day"`


## 2026-10-24 — Tip of the day: Read-only connections for untrusted SQL

Guardrails are code; read-only connections are physics. Open analytics against duckdb connect(path, read_only=True) so even a buggy/LLM-generated query cannot mutate state. chain-chat does both: guardrails in chain_chat/guardrails.py AND read_only=True in chain_chat/db.py.

> `python -c "import duckdb; c = duckdb.connect('data/snapshot/chainchat.db', read_only=True)"`


## 2026-10-25 — Tip of the day: Timeouts turn runaway queries into error messages

An LLM-generated query can accidentally be O(n³). Guard with a wall-clock timeout and interrupt() — a 2-second error is a feature, a 20-minute hang is an outage. chain-chat's db.query() interrupts on timeout and transparently reconnects.

> `duckdb data/snapshot/chainchat.db -c "SET statement_timeout='5s'"`


## 2026-10-26 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-10-27 — Tip of the day: Test your SQL against golden queries

NL→SQL systems rot silently: a new schema column or indexer change breaks generated queries nobody re-ran. Keep a golden file of question → SQL → expected-shape checks and run it in CI. chain-chat ships chain_chat/golden.py with 7 checks — 65 tests cover the stack.

> `python -m pytest tests/ -q`


## 2026-10-28 — Tip of the day: LEFT JOIN labels; don't filter them

When enriching flows with known addresses, use LEFT JOIN so unknown senders stay visible, then bucket with CASE: `CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END`. Filtering with INNER JOIN silently deletes the majority of on-chain traffic from your analysis.

> `SELECT CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END AS who, COUNT(*) FROM transfers x LEFT JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC`


## 2026-10-29 — Tip of the day: Synthetic data is a feature for demo apps

Production-funded demos can't ship real mainnet flows. Deterministic, seeded synthetic data (lognormal sizes, labeled actors, busy-day clustering) gives you reproducible screenshots, tests and CI — and zero liability. chain-chat regenerates its snapshot with one command.

> `python scripts/fetch_parquet.py --seed 42`


## 2026-10-30 — Tip of the day: DuckDB is embeddable — your whole analytics stack is one file

A DuckDB database is a single .db file: tables, metadata, no server, no port. Ship it with your repo, open it read-only, query it. That's the entire chain-chat storage layer — which is why the bundled snapshot is ~8 MB, not a cloud account.

> `du -sh data/snapshot/chainchat.db`


## 2026-10-31 — Tip of the day: Timestamps: store UTC, display local

Block timestamps are UTC by definition. If you render them in local time without marking it, your 'daily' aggregates silently shift by your timezone. Keep ts as TIMESTAMP UTC and apply timezone only at presentation: `CAST(ts AS TIMESTAMPTZ)`.

> `SELECT ts, CAST(ts AS TIMESTAMPTZ) AS local FROM transfers LIMIT 3`


## 2026-11-01 — Tip of the day: The cheapest anomaly detector is ORDER BY DESC

Before building ML, sort and look: `ORDER BY amount DESC LIMIT 10` per token. The synthetic top-mover and outlier-transfers questions in chain-chat are exactly this — most 'anomalies' are just the head of a long tail.

> `SELECT token, amount FROM transfers ORDER BY amount DESC LIMIT 10`


## 2026-11-02 — Tip of the day: Chain explorers are for humans; parquet is for you

Point-and-click explorers cap results and export CSVs by hand. The same dataset as parquet + DuckDB gives you full SQL, reproducible pipelines, and diffable files — the difference between a screenshot and an analysis.

> `duckdb data/snapshot/chainchat.db "DESCRIBE transfers"`


## 2026-11-03 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-11-04 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-11-05 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-11-06 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-11-07 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-11-08 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-11-09 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-11-10 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-11-11 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-11-12 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-11-13 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2026-11-14 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2026-11-15 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-11-16 — Tip of the day: CTEs are the documentation your future self needs

A 200-line nested subquery reads like a stack of receipts; the same logic as 4 named CTEs reads like a report: define `yesterday`, `volume`, then `SELECT`. Every chain-chat golden query uses this shape so the 'why' survives the 'what'.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT COUNT(*) FROM transfers, d WHERE CAST(ts AS DATE) = d.day"`


## 2026-11-17 — Tip of the day: Read-only connections for untrusted SQL

Guardrails are code; read-only connections are physics. Open analytics against duckdb connect(path, read_only=True) so even a buggy/LLM-generated query cannot mutate state. chain-chat does both: guardrails in chain_chat/guardrails.py AND read_only=True in chain_chat/db.py.

> `python -c "import duckdb; c = duckdb.connect('data/snapshot/chainchat.db', read_only=True)"`


## 2026-11-18 — Tip of the day: Timeouts turn runaway queries into error messages

An LLM-generated query can accidentally be O(n³). Guard with a wall-clock timeout and interrupt() — a 2-second error is a feature, a 20-minute hang is an outage. chain-chat's db.query() interrupts on timeout and transparently reconnects.

> `duckdb data/snapshot/chainchat.db -c "SET statement_timeout='5s'"`


## 2026-11-19 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-11-20 — Tip of the day: Test your SQL against golden queries

NL→SQL systems rot silently: a new schema column or indexer change breaks generated queries nobody re-ran. Keep a golden file of question → SQL → expected-shape checks and run it in CI. chain-chat ships chain_chat/golden.py with 7 checks — 65 tests cover the stack.

> `python -m pytest tests/ -q`


## 2026-11-21 — Tip of the day: LEFT JOIN labels; don't filter them

When enriching flows with known addresses, use LEFT JOIN so unknown senders stay visible, then bucket with CASE: `CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END`. Filtering with INNER JOIN silently deletes the majority of on-chain traffic from your analysis.

> `SELECT CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END AS who, COUNT(*) FROM transfers x LEFT JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC`


## 2026-11-22 — Tip of the day: Synthetic data is a feature for demo apps

Production-funded demos can't ship real mainnet flows. Deterministic, seeded synthetic data (lognormal sizes, labeled actors, busy-day clustering) gives you reproducible screenshots, tests and CI — and zero liability. chain-chat regenerates its snapshot with one command.

> `python scripts/fetch_parquet.py --seed 42`


## 2026-11-23 — Tip of the day: DuckDB is embeddable — your whole analytics stack is one file

A DuckDB database is a single .db file: tables, metadata, no server, no port. Ship it with your repo, open it read-only, query it. That's the entire chain-chat storage layer — which is why the bundled snapshot is ~8 MB, not a cloud account.

> `du -sh data/snapshot/chainchat.db`


## 2026-11-24 — Tip of the day: Timestamps: store UTC, display local

Block timestamps are UTC by definition. If you render them in local time without marking it, your 'daily' aggregates silently shift by your timezone. Keep ts as TIMESTAMP UTC and apply timezone only at presentation: `CAST(ts AS TIMESTAMPTZ)`.

> `SELECT ts, CAST(ts AS TIMESTAMPTZ) AS local FROM transfers LIMIT 3`


## 2026-11-25 — Tip of the day: The cheapest anomaly detector is ORDER BY DESC

Before building ML, sort and look: `ORDER BY amount DESC LIMIT 10` per token. The synthetic top-mover and outlier-transfers questions in chain-chat are exactly this — most 'anomalies' are just the head of a long tail.

> `SELECT token, amount FROM transfers ORDER BY amount DESC LIMIT 10`


## 2026-11-26 — Tip of the day: Chain explorers are for humans; parquet is for you

Point-and-click explorers cap results and export CSVs by hand. The same dataset as parquet + DuckDB gives you full SQL, reproducible pipelines, and diffable files — the difference between a screenshot and an analysis.

> `duckdb data/snapshot/chainchat.db "DESCRIBE transfers"`


## 2026-11-27 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-11-28 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-11-29 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-11-30 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-12-01 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-12-02 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-12-03 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-12-04 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-12-05 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-12-06 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-12-07 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2026-12-08 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2026-12-09 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`


## 2026-12-10 — Tip of the day: CTEs are the documentation your future self needs

A 200-line nested subquery reads like a stack of receipts; the same logic as 4 named CTEs reads like a report: define `yesterday`, `volume`, then `SELECT`. Every chain-chat golden query uses this shape so the 'why' survives the 'what'.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT COUNT(*) FROM transfers, d WHERE CAST(ts AS DATE) = d.day"`


## 2026-12-11 — Tip of the day: Read-only connections for untrusted SQL

Guardrails are code; read-only connections are physics. Open analytics against duckdb connect(path, read_only=True) so even a buggy/LLM-generated query cannot mutate state. chain-chat does both: guardrails in chain_chat/guardrails.py AND read_only=True in chain_chat/db.py.

> `python -c "import duckdb; c = duckdb.connect('data/snapshot/chainchat.db', read_only=True)"`


## 2026-12-12 — Tip of the day: Timeouts turn runaway queries into error messages

An LLM-generated query can accidentally be O(n³). Guard with a wall-clock timeout and interrupt() — a 2-second error is a feature, a 20-minute hang is an outage. chain-chat's db.query() interrupts on timeout and transparently reconnects.

> `duckdb data/snapshot/chainchat.db -c "SET statement_timeout='5s'"`


## 2026-12-13 — Tip of the day: Approximate counts for huge tables

When a table outgrows COUNT(*), DuckDB's approx_count_distinct (HyperLogLog) is ~1000x cheaper for 'how many unique addresses' style questions and accuracy is plenty for trend analysis. Exact counts only when auditing.

> `SELECT approx_count_distinct(from_address) AS approx_senders FROM transfers`


## 2026-12-14 — Tip of the day: Test your SQL against golden queries

NL→SQL systems rot silently: a new schema column or indexer change breaks generated queries nobody re-ran. Keep a golden file of question → SQL → expected-shape checks and run it in CI. chain-chat ships chain_chat/golden.py with 7 checks — 65 tests cover the stack.

> `python -m pytest tests/ -q`


## 2026-12-15 — Tip of the day: LEFT JOIN labels; don't filter them

When enriching flows with known addresses, use LEFT JOIN so unknown senders stay visible, then bucket with CASE: `CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END`. Filtering with INNER JOIN silently deletes the majority of on-chain traffic from your analysis.

> `SELECT CASE WHEN l.label IS NULL THEN 'unlabeled' ELSE l.category END AS who, COUNT(*) FROM transfers x LEFT JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC`


## 2026-12-16 — Tip of the day: Synthetic data is a feature for demo apps

Production-funded demos can't ship real mainnet flows. Deterministic, seeded synthetic data (lognormal sizes, labeled actors, busy-day clustering) gives you reproducible screenshots, tests and CI — and zero liability. chain-chat regenerates its snapshot with one command.

> `python scripts/fetch_parquet.py --seed 42`


## 2026-12-17 — Tip of the day: DuckDB is embeddable — your whole analytics stack is one file

A DuckDB database is a single .db file: tables, metadata, no server, no port. Ship it with your repo, open it read-only, query it. That's the entire chain-chat storage layer — which is why the bundled snapshot is ~8 MB, not a cloud account.

> `du -sh data/snapshot/chainchat.db`


## 2026-12-18 — Tip of the day: Timestamps: store UTC, display local

Block timestamps are UTC by definition. If you render them in local time without marking it, your 'daily' aggregates silently shift by your timezone. Keep ts as TIMESTAMP UTC and apply timezone only at presentation: `CAST(ts AS TIMESTAMPTZ)`.

> `SELECT ts, CAST(ts AS TIMESTAMPTZ) AS local FROM transfers LIMIT 3`


## 2026-12-19 — Tip of the day: The cheapest anomaly detector is ORDER BY DESC

Before building ML, sort and look: `ORDER BY amount DESC LIMIT 10` per token. The synthetic top-mover and outlier-transfers questions in chain-chat are exactly this — most 'anomalies' are just the head of a long tail.

> `SELECT token, amount FROM transfers ORDER BY amount DESC LIMIT 10`


## 2026-12-20 — Tip of the day: Chain explorers are for humans; parquet is for you

Point-and-click explorers cap results and export CSVs by hand. The same dataset as parquet + DuckDB gives you full SQL, reproducible pipelines, and diffable files — the difference between a screenshot and an analysis.

> `duckdb data/snapshot/chainchat.db "DESCRIBE transfers"`


## 2026-12-21 — Tip of the day: Normalize token amounts before you compare anything

Transfer amounts live in token units with wildly different decimals (USDC=6, UNI/WETH=18). Always multiply by tokens.usd_reference_price when comparing volume across tokens — raw amount sums are apples-to-oranges. In chain-chat: `SELECT token, ROUND(SUM(amount * t.usd_reference_price), 2) AS usd_volume FROM transfers x JOIN tokens t ON t.token = x.token GROUP BY 1 ORDER BY 2 DESC`.

> `python -c "from chain_chat.golden import run_golden; print(run_golden(ChainDB('data/snapshot')))"`


## 2026-12-22 — Tip of the day: "Yesterday" is a window, not a constant

On-chain datasets lag (indexers, finality, timezones). Hardcoding CURDATE() in analytics SQL silently excludes recent blocks. Anchor to the data itself: `WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers)` — that is exactly what chain-chat's flagship question does.

> `duckdb data/snapshot/chainchat.db "WITH d AS (SELECT CAST(max(ts) AS DATE) - INTERVAL 1 DAY AS day FROM transfers) SELECT day FROM d"`


## 2026-12-23 — Tip of the day: Labeled addresses are joins, not constants

Don't hardcode 0x addresses in your queries. Keep an address → label registry (chain-chat ships labels.parquet) and JOIN on it: `SELECT l.label, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.from_address GROUP BY 1 ORDER BY 2 DESC LIMIT 5`. Labels drift; joins don't.

> `duckdb data/snapshot/chainchat.db "SELECT category, COUNT(*) FROM labels GROUP BY 1 ORDER BY 2 DESC"`


## 2026-12-24 — Tip of the day: ERC-20 Transfer events: sender vs. spender

The Transfer event's `from` is the token holder, not the msg.sender. When someone burns allowance via a router, Transfer(from=holder, to=router). Analysts who treat `from` as "the actor" misattribute flows — cross-reference the transaction's actual sender for the true initiator.

> `SELECT from_address, to_address, COUNT(*) AS n FROM transfers GROUP BY 1, 2 ORDER BY 3 DESC LIMIT 10`


## 2026-12-25 — Tip of the day: Volume ≠ liquidity

A token with $100M transfer volume can still be deeply illiquid if most of it ping-pongs between two hot wallets. When ranking 'most moved', look past the top line: count distinct counterparties (COUNT(DISTINCT to_address)) and distribution (stddev) before calling something liquid.

> `SELECT token, COUNT(DISTINCT to_address) AS counterparties FROM transfers GROUP BY 1`


## 2026-12-26 — Tip of the day: Run a trend, not a point-in-time number

Single-day aggregates mislead. Report 7-day windows when answering 'how much moved': `WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1` — 7 bars tell you more than 1 number.

> `duckdb data/snapshot/chainchat.db "WITH win AS (SELECT max(ts) - INTERVAL 7 DAY AS lo FROM transfers) SELECT CAST(ts AS DATE) AS day, COUNT(*) AS n FROM transfers, win WHERE ts >= win.lo GROUP BY 1 ORDER BY 1"`


## 2026-12-27 — Tip of the day: Query parameters defeat injection — every time

Never interpolate user input into SQL strings. Binding via ? or $name keeps hostile input data, not code: `SELECT * FROM transfers WHERE token = ?` with param "usdc' OR '1'='1" returns zero rows instead of wrecking your query. chain-chat enforces this in chain_chat/db.py.

> `duckdb data/snapshot/chainchat.db "PREPARE q AS SELECT COUNT(*) FROM transfers WHERE token = ?"`


## 2026-12-28 — Tip of the day: DuckDB reads parquet directly — skip the ETL

For one-off analytics you don't need a warehouse. `duckdb -c "SELECT COUNT(*) FROM 'transfers.parquet'"` queries the file in place, vectorized, often faster than a loaded DB. chain-chat compiles a read-only .db for safety, but the parquet files are the source of truth.

> `duckdb -c "SELECT COUNT(*) FROM 'data/snapshot/transfers.parquet'"`


## 2026-12-29 — Tip of the day: Checkpoint: block ranges are your timezone

Ethereum produces ~7,200 blocks/day. Financial analytics should bucket by block, not wall-clock: `(block_number / 7200)` gives you a stable day bucket that survives indexer delays, reorgs and DST. Use timestamps for display, blocks for math.

> `SELECT (block_number / 7200) AS day_bucket, COUNT(*) FROM transfers GROUP BY 1 ORDER BY 1 DESC LIMIT 7`


## 2026-12-30 — Tip of the day: Suspicious flow? Look at the recipient's history

A single large transfer into an EOA is noise; the same EOA receiving 50 transfers from 50 different tokens in 1 hour is a pattern (sweeper bot, mixer entry). Windowed counterparty counts per address are the cheapest wash-trading/sweep detector there is.

> `SELECT to_address, COUNT(DISTINCT token) AS tokens_in FROM transfers GROUP BY 1 HAVING COUNT(DISTINCT token) >= 3 ORDER BY 2 DESC LIMIT 5`


## 2026-12-31 — Tip of the day: UNION ALL beats OR for disjoint buckets

When splitting flows by category (exchange vs defi vs bridge), UNION ALL of filtered subqueries is often clearer and lets DuckDB parallelize partitions — and it keeps each bucket's filter explicit for review, which matters when a human must audit the logic.

> `SELECT 'exchange' AS bucket, COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'exchange' UNION ALL SELECT 'defi', COUNT(*) FROM transfers x JOIN labels l ON l.address = x.to_address WHERE l.category = 'defi'`


## 2027-01-01 — Tip of the day: Percentiles, not just averages, for transfer sizes

Lognormal transfer distributions make the mean useless. Report P50/P90/P99: `quantile_cont(amount, 0.5)`, `quantile_cont(amount, 0.9)`. chain-chat's synthetic data is deliberately lognormal — the median is a fraction of the mean.

> `SELECT token, ROUND(quantile_cont(amount, 0.5), 2) AS p50, ROUND(quantile_cont(amount, 0.9), 2) AS p90 FROM transfers GROUP BY 1`


## 2027-01-02 — Tip of the day: WETH is not ETH

Wrapped Ether is an ERC-20; native ETH moves have no Transfer event. If your dataset tracks only ERC-20 transfers, you are blind to raw ETH flows — a common gap when estimating 'total value moved'. Say 'token transfer volume', not 'on-chain volume'.

> `SELECT DISTINCT token FROM transfers ORDER BY 1`

