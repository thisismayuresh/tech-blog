---
title: "Postgres Is All You Need (Until It Isn’t): Queues, CDC, Caching, Cron, Search and the Systems Engineering Underneath"
date: 2026-12-31
cover: https://commons.wikimedia.org/wiki/File:Postgresql_elephant.svg
description: "A deep technical tour of PostgreSQL as a job queue, event log, change-data-capture source, cache, pub/sub bus, scheduler, search engine and vector store, with Node.js and TypeScript code, internals, failure modes and the point where you should reach for something else."
tags: postgresql, distributed-systems, system-design, backend, typescript, nodejs, message-queue, cdc, kafka, redis, databases
---

![Slonik, the PostgreSQL elephant](https://commons.wikimedia.org/wiki/Special:FilePath/Postgresql_elephant.svg)

# Postgres Is All You Need (Until It Isn’t)

A typical “modern” backend diagram has PostgreSQL for data, Redis for caching and locks, RabbitMQ or SQS for jobs, Kafka for events, Elasticsearch for search, a vector database for embeddings and a cron box nobody wants to own. Each arrow between those boxes is a network hop, a failure mode and a consistency problem.

This article asks a practical question: **how many of those boxes can one Postgres cluster replace, how does each replacement work internally, and where does it break?**

## Contents

1. The real argument: transactions
2. The machinery: WAL, MVCC, indexes and vacuum
3. Project setup
4. Job queues with `SKIP LOCKED`
5. pgmq: an SQS-shaped queue
6. A Kafka-style log, and the ordering trap
7. The transactional outbox and idempotent consumers
8. Change data capture
9. `LISTEN` / `NOTIFY`
10. Caching, rate limiting and locks
11. Cron and durable workflows
12. Documents, search and vectors
13. Time series, geo, graphs, analytics and multi-tenancy
14. Scaling, high availability and operations
15. When not to use Postgres

---

## 1. The real argument: transactions

The weak version of “use Postgres for everything” is about saving money on infrastructure. The strong version is about **correctness**.

Consider an order service:

```ts
await db.query("INSERT INTO orders (...) VALUES (...)");
await broker.publish("order.created", payload); // process dies here
```

This is the **dual-write problem**. Two independent systems must both change, and no transaction spans them. Reverse the order and you can publish an event for an order that never committed. Retries do not fix it, because the process that was supposed to retry is the one that died.

Two-phase commit can solve it in theory, but it needs every participant to support it, and a lost coordinator can leave participants holding locks. Most brokers and teams avoid it.

If the job, the event and the business row live in the same database, the problem disappears:

```sql
BEGIN;
INSERT INTO orders (id, user_id, total_paise) VALUES ($1, $2, $3);
INSERT INTO jobs (kind, payload) VALUES ('send_receipt', $4);
COMMIT;
```

Both rows exist or neither does. That single property is why this pattern is worth taking seriously.

It does **not** give you exactly-once side effects. Sending an email or charging a card happens outside the database, so those still need idempotency.

---

## 2. The machinery you are relying on

### 2.1 The write-ahead log

Every change is described in the **write-ahead log (WAL)** before the modified data pages are written back. With `synchronous_commit = on`, a commit returns only after its WAL records are flushed to durable storage.

This gives you three things from one structure:

- Crash recovery replays WAL from the last checkpoint.
- Streaming replication ships WAL to standbys.
- Logical decoding turns WAL back into row-level changes, which is the basis of CDC.

In distributed-systems terms, Postgres is already a replicated log with a queryable materialised view on top. Kafka exposes the log and leaves the views to you. Postgres exposes the views and keeps the log mostly internal.

The flush is also your main write cost. **Group commit** lets concurrent transactions share one flush, so throughput under concurrency is far higher than `1 / fsync_latency`.

### 2.2 MVCC

Postgres uses **multi-version concurrency control**. An `UPDATE` does not overwrite a row. It writes a new tuple version and marks the old one with the updating transaction’s ID (`xmax`). Each query reads through a **snapshot** that decides which versions are visible.

Readers therefore do not block writers. The price is **dead tuples**. `VACUUM` can reclaim one only when no snapshot anywhere could still need it. The oldest such snapshot sets the **xmin horizon**.

Remember this phrase. A forgotten `idle in transaction` session, a long analytics query or a lagging replication slot can hold the horizon back and degrade a queue that looked fine in benchmarks.

Updates that change no indexed column can use **HOT** (heap-only tuple) updates when the page has free space, avoiding new index entries.

### 2.3 Indexes

| Index | Good for | Typical use here |
|---|---|---|
| B-tree | equality, ranges, ordering | queue polling, offsets |
| GIN | many keys per row | JSONB, full-text search, trigrams |
| GiST | overlap and nearest-neighbour | geo, ranges, exclusion constraints |
| BRIN | huge, naturally ordered tables | time series |
| HNSW / IVFFlat (pgvector) | approximate nearest neighbour | embeddings |

B-trees update in place, page by page. LSM-trees, used by systems such as Cassandra and RocksDB, buffer writes and merge sorted files later. LSM designs usually absorb random writes better and pay during compaction and reads. This is one reason a very write-heavy key-value workload may not belong in Postgres.

### 2.4 Isolation levels

- **Read Committed** (default): each statement gets a new snapshot.
- **Repeatable Read**: one snapshot for the whole transaction. It can still allow write skew.
- **Serializable**: uses Serializable Snapshot Isolation and aborts transactions that could produce a non-serial result. Your code must retry on SQLSTATE `40001`.

Write skew example: two doctors each check that another doctor is on call, then both go off duty. Each update touches a different row, so no row lock conflicts. Use `SERIALIZABLE`, or lock a shared parent row.

---

## 3. Project setup

```bash
npm init -y
npm i pg pg-logical-replication
npm i -D typescript tsx @types/pg @types/node
docker run --name pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:19 -c wal_level=logical
```

```ts
// src/db.ts
import pg from "pg";

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,
  statement_timeout: 10_000,
  idle_in_transaction_session_timeout: 15_000,
});

pool.on("error", (err) => console.error("idle client error", err));

export async function withTx<T>(fn: (c: pg.PoolClient) => Promise<T>): Promise<T> {
  const client = await pool.connect();
  let broken: Error | undefined;
  try {
    await client.query("BEGIN");
    const result = await fn(client);
    await client.query("COMMIT");
    return result;
  } catch (err) {
    try {
      await client.query("ROLLBACK");
    } catch (rollbackErr) {
      broken = rollbackErr as Error;
    }
    throw err;
  } finally {
    client.release(broken); // destroys the connection if rollback failed
  }
}

export const sleep = (ms: number) => new Promise<void>((r) => setTimeout(r, ms));
```

Never run `BEGIN` through `pool.query`. Each call may use a different connection.

The stock Docker image does not include pgmq, pg_cron, pgvector or PostGIS. Install them, or use an image or managed service that ships them.

---

## 4. Job queues with `FOR UPDATE SKIP LOCKED`

### 4.1 Why it works

Plain `FOR UPDATE` makes workers wait in line for the same head row. `SKIP LOCKED` tells each worker to ignore rows another transaction has locked and take the next one.

The result is deliberately an inconsistent view of the table. That would be wrong for a bank balance and is exactly right for handing out work.

### 4.2 Schema

```sql
CREATE TABLE jobs (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  kind         text        NOT NULL,
  payload      jsonb       NOT NULL,
  status       text        NOT NULL DEFAULT 'ready'
               CHECK (status IN ('ready','running','done','dead')),
  priority     smallint    NOT NULL DEFAULT 100,
  run_at       timestamptz NOT NULL DEFAULT now(),
  attempts     int         NOT NULL DEFAULT 0,
  max_attempts int         NOT NULL DEFAULT 8,
  lease_until  timestamptz,
  last_error   text,
  dedupe_key   text UNIQUE,
  created_at   timestamptz NOT NULL DEFAULT now()
) WITH (fillfactor = 80,
        autovacuum_vacuum_scale_factor = 0.01,
        autovacuum_vacuum_threshold = 1000);

CREATE INDEX jobs_ready_idx ON jobs (priority, run_at, id) WHERE status = 'ready';
CREATE INDEX jobs_lease_idx ON jobs (lease_until)          WHERE status = 'running';
```

The **partial indexes** stay small because finished jobs are not in them.

### 4.3 The state machine

```mermaid
stateDiagram-v2
  [*] --> ready
  ready --> running: claim
  running --> done: success
  running --> ready: retry with backoff
  running --> ready: lease expired
  running --> dead: attempts exhausted
```

### 4.4 The worker

Do **not** hold a transaction open while the job runs. It occupies a connection and pins the xmin horizon. Claim in one short statement, record a lease, do the work, then acknowledge.

```ts
// src/queue.ts
import type { PoolClient } from "pg";
import { pool, sleep } from "./db";

export interface Job<P = unknown> {
  id: string;          // bigint arrives as a string
  kind: string;
  payload: P;
  attempts: number;    // doubles as a fencing token
  max_attempts: number;
}

export async function enqueue(
  client: PoolClient,
  kind: string,
  payload: object,
  opts: { dedupeKey?: string; delayMs?: number } = {},
) {
  await client.query(
    `INSERT INTO jobs (kind, payload, dedupe_key, run_at)
     VALUES ($1, $2, $3, now() + $4 * interval '1 millisecond')
     ON CONFLICT (dedupe_key) DO NOTHING`,
    [kind, payload, opts.dedupeKey ?? null, opts.delayMs ?? 0],
  );
}

async function claim(limit: number): Promise<Job[]> {
  const { rows } = await pool.query<Job>(
    `WITH next AS (
       SELECT id FROM jobs
       WHERE status = 'ready' AND run_at <= now()
       ORDER BY priority, run_at, id
       FOR UPDATE SKIP LOCKED
       LIMIT $1
     )
     UPDATE jobs j
     SET status = 'running',
         attempts = attempts + 1,
         lease_until = now() + interval '60 seconds'
     FROM next
     WHERE j.id = next.id
     RETURNING j.id, j.kind, j.payload, j.attempts, j.max_attempts`,
    [limit],
  );
  return rows;
}

async function complete(job: Job) {
  // The attempts check stops a stale worker from acking a re-leased job.
  await pool.query(
    `UPDATE jobs SET status = 'done', lease_until = NULL
     WHERE id = $1 AND attempts = $2 AND status = 'running'`,
    [job.id, job.attempts],
  );
}

async function fail(job: Job, err: unknown) {
  const dead = job.attempts >= job.max_attempts;
  const backoffMs = Math.random() * Math.min(3_600_000, 1000 * 2 ** job.attempts);
  await pool.query(
    `UPDATE jobs
     SET status = $3, last_error = $4, lease_until = NULL,
         run_at = now() + $5 * interval '1 millisecond'
     WHERE id = $1 AND attempts = $2 AND status = 'running'`,
    [job.id, job.attempts, dead ? "dead" : "ready", String(err), Math.round(backoffMs)],
  );
}

export async function reapExpired() {
  await pool.query(
    `UPDATE jobs
     SET status = CASE WHEN attempts >= max_attempts THEN 'dead' ELSE 'ready' END,
         lease_until = NULL
     WHERE status = 'running' AND lease_until < now()`,
  );
}

type Handler = (job: Job) => Promise<void>;

export async function runWorker(
  handlers: Record<string, Handler>,
  signal: AbortSignal,
  concurrency = 10,
) {
  while (!signal.aborted) {
    try {
      const jobs = await claim(concurrency);
      if (jobs.length === 0) {
        await sleep(500 + Math.random() * 500);
        continue;
      }
      await Promise.all(
        jobs.map(async (job) => {
          try {
            const handler = handlers[job.kind];
            if (!handler) throw new Error(`no handler for ${job.kind}`);
            await handler(job);
            await complete(job);
          } catch (err) {
            await fail(job, err);
          }
        }),
      );
    } catch (err) {
      console.error("worker loop", err);
      await sleep(2000);
    }
  }
}
```

Call `reapExpired()` on a timer. For jobs longer than the lease, add a heartbeat that extends `lease_until` using the same `attempts` check.

The random delay in `fail` is **full jitter**. Without it, thousands of jobs that failed together retry together.

### 4.5 The death spiral

Every claim and acknowledgement creates dead tuples. If something pins the xmin horizon, vacuum cannot remove them. The poll query walks past more garbage, gets slower, falls further behind and creates more garbage.

The PgQue project, which rotates and truncates event tables to avoid this, publishes a [benchmark](https://github.com/NikolayS/pgque) in which a `SKIP LOCKED` queue under a held horizon lost about 35% of dequeue throughput. Treat it as that project’s own measurement and reproduce it with your workload.

Defences:

- Keep transactions short and set the timeouts shown above.
- Run heavy analytics somewhere else.
- Delete or archive finished rows in batches, or partition by time and drop old partitions.
- Alert on dead tuples and old transactions:

```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;

SELECT pid, state, now() - xact_start AS age, left(query, 80)
FROM pg_stat_activity
WHERE xact_start IS NOT NULL ORDER BY age DESC LIMIT 5;
```

Note that `hot_standby_feedback` can let a long replica query hold back cleanup on the primary.

### 4.6 A capacity sketch

Suppose you process 500 jobs per second. That is about 43 million jobs a day. Each job is at least one insert and two updates, so roughly 1,500 row writes per second. If an average row costs about 1 KB, keeping every finished job adds about 43 GB of heap a day before indexes. The arithmetic says retention will hurt you before raw throughput does. These are illustrative assumptions, not benchmark results.

### 4.7 Use a library when you can

[pg-boss](https://github.com/timgit/pg-boss) and [Graphile Worker](https://worker.graphile.org) are established Node options. Building your own teaches you the semantics. Running theirs saves you the edge cases.

---

## 5. pgmq: SQS semantics in SQL

[pgmq](https://github.com/pgmq/pgmq) provides queues as database objects, with a **visibility timeout** like Amazon SQS. A read hides the message for some seconds. If you do not delete or archive it, it becomes visible again.

```sql
CREATE EXTENSION pgmq;
SELECT pgmq.create('emails');
```

```ts
// src/pgmq.ts
import { pool } from "./db";

export const send = (queue: string, msg: object) =>
  pool.query("SELECT pgmq.send($1, $2::jsonb)", [queue, JSON.stringify(msg)]);

export async function consume(queue: string, handle: (m: any) => Promise<void>) {
  const { rows } = await pool.query(
    "SELECT msg_id, read_ct, message FROM pgmq.read($1, $2, $3)",
    [queue, 30, 10],
  );
  for (const row of rows) {
    if (row.read_ct > 5) {
      await pool.query("SELECT pgmq.archive($1, $2::bigint)", [queue, row.msg_id]);
      continue; // poison message: kept for inspection
    }
    try {
      await handle(row.message);
      await pool.query("SELECT pgmq.delete($1, $2::bigint)", [queue, row.msg_id]);
    } catch (err) {
      console.error(row.msg_id, err); // reappears after the timeout
    }
  }
}
```

All ten messages share the same 30-second window while this loop handles them one by one, so size the timeout for the whole batch.

pgmq does not escape MVCC: a read updates the row. Extension availability also varies between managed providers.

---

## 6. A Kafka-style log, and the trap almost everyone hits

A queue gives each message to **one** worker. A log keeps messages and lets **many consumer groups** read them independently, each with its own offset.

The naive design is `id bigint identity` plus `WHERE id > last_seen`. **It loses events.**

```
T1 takes id 41 ....................... commits at t=5
T2 takes id 42 ... commits at t=2
Consumer at t=3 sees 42, saves offset 42, and never sees 41.
```

Sequences are assigned at insert time, not commit time.

One fix is to record the transaction ID and read only events from transactions older than every transaction still in progress.

```sql
CREATE TABLE events (
  id         bigint GENERATED ALWAYS AS IDENTITY,
  tx         xid8   NOT NULL DEFAULT pg_current_xact_id(),
  topic      text   NOT NULL,
  key        text   NOT NULL,
  payload    jsonb  NOT NULL,
  PRIMARY KEY (tx, id)
);
CREATE INDEX events_topic_pos ON events (topic, tx, id);

CREATE TABLE consumer_offsets (
  consumer text   NOT NULL,
  topic    text   NOT NULL,
  last_tx  xid8   NOT NULL DEFAULT '0',
  last_id  bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (consumer, topic)
);
```

```ts
// src/log.ts
import type { PoolClient } from "pg";
import { withTx } from "./db";

export async function poll(
  consumer: string,
  topic: string,
  handle: (client: PoolClient, events: any[]) => Promise<void>,
) {
  return withTx(async (c) => {
    await c.query(
      `INSERT INTO consumer_offsets (consumer, topic) VALUES ($1, $2)
       ON CONFLICT DO NOTHING`,
      [consumer, topic],
    );
    // One active reader per (consumer, topic)
    const off = await c.query(
      `SELECT last_tx::text, last_id FROM consumer_offsets
       WHERE consumer = $1 AND topic = $2 FOR UPDATE SKIP LOCKED`,
      [consumer, topic],
    );
    if (off.rowCount === 0) return 0;

    const { rows } = await c.query(
      `SELECT id, tx::text AS tx_text, key, payload FROM events
       WHERE topic = $1
         AND (tx, id) > ($2::xid8, $3::bigint)
         AND tx < pg_snapshot_xmin(pg_current_snapshot())
       ORDER BY tx, id
       LIMIT 100`,
      [topic, off.rows[0].last_tx, off.rows[0].last_id],
    );
    if (rows.length === 0) return 0;

    await handle(c, rows);

    const last = rows[rows.length - 1];
    await c.query(
      `UPDATE consumer_offsets SET last_tx = $3::xid8, last_id = $4
       WHERE consumer = $1 AND topic = $2`,
      [consumer, topic, last.tx_text, last.id],
    );
    return rows.length;
  });
}
```

If the handler writes only through the supplied client, its effects and the offset commit atomically. That is effectively-once processing **inside this database**.

The trade-offs:

- A long-running write transaction anywhere in the cluster delays all consumers.
- Ordering is by transaction ID, which is not the same as commit order. Do not treat it as causal order between transactions. For strict per-key ordering, serialise writers per key, for example with a version number on the aggregate row.
- Keep handlers short, because this transaction also holds the horizon.
- For retention, partition the table and drop old partitions. The partition key must be part of the primary key.

This is a useful small log. It is not Kafka: there is no built-in partition rebalancing, tiered retention or ecosystem of connectors.

---

## 7. Transactional outbox and idempotent consumers

If you do have Kafka or another broker, the dual-write problem returns. The **outbox pattern** writes the event to a table in the business transaction, and a relay publishes it afterwards.

```sql
CREATE TABLE outbox (
  id           uuid PRIMARY KEY DEFAULT uuidv7(),
  aggregate_id text        NOT NULL,
  type         text        NOT NULL,
  payload      jsonb       NOT NULL,
  published_at timestamptz
);
CREATE INDEX outbox_pending ON outbox (id) WHERE published_at IS NULL;
```

`uuidv7()` arrived in PostgreSQL 18. Its time-ordered prefix gives better B-tree locality than random UUIDs.

```ts
// src/outbox.ts
import { withTx } from "./db";

export function relayBatch(publish: (e: any) => Promise<void>) {
  return withTx(async (c) => {
    const { rows } = await c.query(
      `SELECT id, aggregate_id, type, payload FROM outbox
       WHERE published_at IS NULL
       ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 50`,
    );
    for (const e of rows) await publish(e);
    await c.query("UPDATE outbox SET published_at = now() WHERE id = ANY($1::uuid[])", [
      rows.map((r) => r.id),
    ]);
    return rows.length;
  });
}
```

Give `publish` a timeout shorter than the transaction timeout. A crash after publishing but before committing sends the event again, so delivery is **at least once**. Several relays also give up strict ordering.

Consumers deduplicate in the same transaction as their effect:

```ts
import { withTx } from "./db";

export function applyOnce(eventId: string, userId: string, points: number) {
  return withTx(async (c) => {
    const seen = await c.query(
      "INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT DO NOTHING",
      [eventId],
    );
    if (seen.rowCount === 0) return;
    await c.query("UPDATE loyalty SET points = points + $2 WHERE user_id = $1", [userId, points]);
  });
}
```

```sql
CREATE TABLE processed_events (
  event_id uuid PRIMARY KEY,
  seen_at  timestamptz NOT NULL DEFAULT now()
);
```

For external APIs, pass the event ID as the provider’s idempotency key where the provider supports one.

---

## 8. Change data capture

**CDC** streams every committed change out of the database. Use it to update search indexes, invalidate caches, feed a warehouse or publish outbox rows without polling.

### 8.1 How logical decoding works

```mermaid
flowchart LR
  A[Transactions] --> W[WAL]
  W --> D[Logical decoding with pgoutput]
  S[(Replication slot)] --- D
  D --> C[Consumer]
  C -->|acknowledge LSN| S
```

- A **publication** chooses which tables are exposed.
- A **replication slot** remembers how far the consumer has confirmed, and makes the server retain the WAL it still needs.
- An **LSN** (log sequence number) is a position in the WAL.
- Changes are delivered per transaction, in commit order.

Unlike polling an `updated_at` column, this sees deletes and does not have the ordering trap from section 6.

```sql
CREATE PUBLICATION app_pub FOR TABLE orders, outbox;
SELECT pg_create_logical_replication_slot('app_slot', 'pgoutput');
```

### 8.2 A TypeScript consumer

```ts
// src/cdc.ts
import { LogicalReplicationService, PgoutputPlugin } from "pg-logical-replication";

const service = new LogicalReplicationService(
  { connectionString: process.env.DATABASE_URL },
  { acknowledge: { auto: false, timeoutSeconds: 0 } },
);
const plugin = new PgoutputPlugin({ protoVersion: 1, publicationNames: ["app_pub"] });

let chain: Promise<unknown> = Promise.resolve();
let confirmed = "0/0";

async function handleChange(msg: any) {
  if (["insert", "update", "delete"].includes(msg.tag)) {
    // Must be idempotent: changes can be replayed after a restart.
    console.log(msg.tag, msg.relation.name, msg.new ?? msg.key ?? msg.old);
  }
}

service.on("data", (lsn: string, msg: any) => {
  chain = chain
    .then(async () => {
      await handleChange(msg);
      if (msg.tag === "commit") {
        confirmed = lsn;
        await service.acknowledge(lsn);
      }
    })
    .catch((err) => {
      console.error("CDC failure, restarting from last confirmed LSN", err);
      process.exit(1);
    });
});

service.on("heartbeat", (_lsn: string, _time: number, shouldRespond: boolean) => {
  if (shouldRespond && confirmed !== "0/0") void service.acknowledge(confirmed);
});

service.on("error", (err: Error) => {
  console.error(err);
  process.exit(1);
});

void service.subscribe(plugin, "app_slot");
```

This is a teaching consumer. A production one needs backpressure (the promise chain can grow without limit), metrics and supervised restarts. Check the event signatures against the library version you install.

### 8.3 The operational hazard

**An abandoned slot retains WAL until the disk fills.** Monitor it:

```sql
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
```

Set `max_slot_wal_keep_size` as a safety limit, accepting that an invalidated consumer must resynchronise. PostgreSQL 18 added `idle_replication_slot_timeout`. PostgreSQL 17 added failover slots, so logical consumers can survive promotion of a properly configured standby. PostgreSQL 19 can [enable logical replication without a restart](https://www.postgresql.org/docs/19/release-19.html) when `wal_level` is `replica`.

Also watch for:

- **Schema changes:** logical replication does not replicate DDL.
- **Deletes and updates:** tables need a replica identity, normally the primary key.
- **Large unchanged values:** TOASTed columns may be omitted from an update message.
- **Initial load:** you need a consistent snapshot followed by streaming.

For fleets of consumers, [Debezium](https://debezium.io) handles snapshots, offsets and Kafka delivery.

---

## 9. Pub/sub with `LISTEN` / `NOTIFY`

```sql
LISTEN job_ready;
SELECT pg_notify('job_ready', '42');
```

Know the semantics before using it:

- Notifications are delivered only after commit.
- Disconnected listeners miss them. There is no replay.
- Payloads must be under 8,000 bytes by default.
- The listener needs a dedicated session, so transaction-mode poolers do not work for it.

**NOTIFY is a doorbell, not a queue.** Keep the data in a table and use notification only to wake a worker early.

```ts
// src/listen.ts
import pg from "pg";

export async function listen(channel: "job_ready", onWake: () => void) {
  const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
  let retrying = false;
  const retry = () => {
    if (retrying) return;
    retrying = true;
    client.end().catch(() => {});
    setTimeout(() => listen(channel, onWake).catch(console.error), 1000);
  };
  client.on("notification", onWake);
  client.on("error", retry);
  client.on("end", retry);
  try {
    await client.connect();
    await client.query(`LISTEN ${channel}`);
    onWake(); // catch up on anything missed while disconnected
  } catch {
    retry();
  }
}
```

### The scaling story

A transaction that calls `NOTIFY` takes a global lock during commit so notifications are queued in commit order. In 2025, [Recall.ai traced production outages](https://www.recall.ai/blog/postgres-listen-notify-does-not-scale) to this contention under many concurrent writers.

PostgreSQL 19 improves multi-channel workloads by waking listeners more selectively. [DBOS points out](https://www.dbos.dev/blog/postgres-listen-notify-scalability) that this does not remove the global lock, and reports that batching notifications greatly raised its throughput. So: batch, keep a polling fallback, and load-test your own commit path.

---

## 10. Where Redis usually appears: cache, limits and locks

### 10.1 Cache with an `UNLOGGED` table

```sql
CREATE UNLOGGED TABLE cache (
  key        text PRIMARY KEY,
  value      jsonb       NOT NULL,
  expires_at timestamptz NOT NULL
);
CREATE INDEX cache_expiry ON cache (expires_at);
```

`UNLOGGED` skips WAL for this table, so writes are cheaper. The table is emptied after crash recovery and its contents are not replicated to standbys. That is acceptable for a cache and unacceptable for money.

```ts
// src/cache.ts
import { pool, withTx } from "./db";

export async function cached<T>(key: string, ttlSec: number, load: () => Promise<T>): Promise<T> {
  const sql = "SELECT value FROM cache WHERE key = $1 AND expires_at > clock_timestamp()";
  const hit = await pool.query(sql, [key]);
  if (hit.rowCount) return hit.rows[0].value as T;

  return withTx(async (c) => {
    // Single-flight: only one process rebuilds this key.
    await c.query("SELECT pg_advisory_xact_lock(hashtextextended($1, 0))", [key]);
    const again = await c.query(sql, [key]);
    if (again.rowCount) return again.rows[0].value as T;

    const value = await load();
    await c.query(
      `INSERT INTO cache (key, value, expires_at)
       VALUES ($1, $2::jsonb, clock_timestamp() + $3 * interval '1 second')
       ON CONFLICT (key) DO UPDATE
       SET value = EXCLUDED.value, expires_at = EXCLUDED.expires_at`,
      [key, JSON.stringify(value), ttlSec],
    );
    return value;
  });
}
```

The catch: waiters hold pool connections, and `load` must not need another one from the same exhausted pool. Use this for fast loaders only. There is no automatic TTL eviction, so delete expired rows on a schedule.

Do you need this at all? A well-indexed query on a hot page already comes from Postgres shared buffers. Add a cache for expensive computation, not by reflex.

### 10.2 Atomic rate limiting

A token bucket in a single statement:

```sql
CREATE UNLOGGED TABLE rate_limits (
  key        text PRIMARY KEY,
  tokens     double precision NOT NULL,
  updated_at timestamptz      NOT NULL
);
```

```ts
import { pool } from "./db";

/** capacity must be >= 1 */
export async function allow(key: string, capacity: number, refillPerSec: number) {
  const { rowCount } = await pool.query(
    `INSERT INTO rate_limits AS r (key, tokens, updated_at)
     VALUES ($1, $2::float8 - 1, clock_timestamp())
     ON CONFLICT (key) DO UPDATE SET
       tokens = LEAST($2::float8, r.tokens
         + EXTRACT(EPOCH FROM clock_timestamp() - r.updated_at) * $3::float8) - 1,
       updated_at = clock_timestamp()
     WHERE LEAST($2::float8, r.tokens
         + EXTRACT(EPOCH FROM clock_timestamp() - r.updated_at) * $3::float8) >= 1
     RETURNING tokens`,
    [key, capacity, refillPerSec],
  );
  return rowCount === 1;
}
```

The row lock serialises callers for the same key. A very hot global key will become a bottleneck.

### 10.3 Locks and leader election

```ts
import { withTx } from "./db";

export function exclusively(name: string, fn: () => Promise<void>) {
  return withTx(async (c) => {
    const { rows } = await c.query(
      "SELECT pg_try_advisory_xact_lock(hashtextextended($1, 0)) AS ok",
      [name],
    );
    if (!rows[0].ok) return false;
    await fn();
    return true;
  });
}
```

This suits short critical sections. The transaction timeouts above apply, so a long `fn` will lose its connection and its lock.

A deeper rule applies to every distributed lock, Redis included: a paused process can believe it still holds a lock it has lost. Protect the resource with a **fencing token**, a number that increases on each grant and that the resource checks. The `attempts` check in the queue is exactly this.

---

## 11. Cron and durable workflows

### 11.1 pg_cron

[pg_cron](https://github.com/citusdata/pg_cron) runs SQL on a schedule inside the database. It must be listed in `shared_preload_libraries`.

```sql
CREATE EXTENSION pg_cron;

SELECT cron.schedule('reap-jobs', '30 seconds', $$
  UPDATE jobs
  SET status = CASE WHEN attempts >= max_attempts THEN 'dead' ELSE 'ready' END,
      lease_until = NULL
  WHERE status = 'running' AND lease_until < now()
$$);

SELECT cron.schedule('nightly-report', '30 18 * * *', $$
  INSERT INTO jobs (kind, payload, dedupe_key)
  VALUES ('report', '{}', 'report:' || current_date)
  ON CONFLICT (dedupe_key) DO NOTHING
$$);

SELECT cron.schedule('purge-jobs', '*/5 * * * *', $$
  DELETE FROM jobs WHERE id IN (
    SELECT id FROM jobs
    WHERE status = 'done' AND created_at < now() - interval '7 days'
    LIMIT 10000)
$$);
```

Schedules default to GMT, so `30 18 * * *` is midnight in India. Check `cron.job_run_details` for failures, and purge that table too.

The best pattern is **cron enqueues, workers execute**. You get retries and history without putting business logic in the scheduler.

### 11.2 Durable execution

A workflow such as “charge, reserve stock, send receipt” must resume after a crash without repeating finished steps. Persist each step’s result:

```sql
CREATE TABLE workflow_steps (
  workflow_id text  NOT NULL,
  step        text  NOT NULL,
  result      jsonb NOT NULL,
  PRIMARY KEY (workflow_id, step)
);
```

```ts
import { pool } from "./db";

export async function step<T>(wf: string, name: string, fn: (idemKey: string) => Promise<T>) {
  const prior = await pool.query(
    "SELECT result FROM workflow_steps WHERE workflow_id = $1 AND step = $2",
    [wf, name],
  );
  if (prior.rowCount) return prior.rows[0].result as T;

  const result = await fn(`${wf}:${name}`);
  await pool.query(
    `INSERT INTO workflow_steps VALUES ($1, $2, $3::jsonb) ON CONFLICT DO NOTHING`,
    [wf, name, JSON.stringify(result ?? null)],
  );
  return result;
}

// inside a job handler
// const charge = await step(orderId, "charge", (k) => payments.charge(order, k));
// await step(orderId, "reserve", (k) => inventory.reserve(order, k));
```

A crash between the call and the insert repeats the call, which is why each step receives a stable idempotency key. For compensation, timers and versioned long-running workflows, look at Temporal or a Postgres-backed engine such as DBOS.

---

## 12. Documents, search and vectors

### 12.1 JSONB as a document store

```sql
CREATE TABLE products (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  text  NOT NULL,
  descr text  NOT NULL DEFAULT '',
  attrs jsonb NOT NULL DEFAULT '{}'
);
CREATE INDEX products_attrs ON products USING gin (attrs jsonb_path_ops);

SELECT * FROM products WHERE attrs @> '{"color":"black","storage_gb":256}';
```

Use columns for fields you join, constrain or update often. Changing one key in a large document writes a new row version.

### 12.2 Full-text and fuzzy search

```sql
CREATE EXTENSION pg_trgm;

ALTER TABLE products ADD COLUMN search tsvector GENERATED ALWAYS AS (
  setweight(to_tsvector('english', name), 'A') ||
  setweight(to_tsvector('english', descr), 'B')
) STORED;

CREATE INDEX products_search ON products USING gin (search);
CREATE INDEX products_trgm   ON products USING gin (name gin_trgm_ops);

SELECT id, name, ts_rank_cd(search, q) AS score
FROM products, websearch_to_tsquery('english', 'wireless -wired headphones') q
WHERE search @@ q
ORDER BY score DESC LIMIT 20;

SELECT name FROM products WHERE name % 'hedphones'
ORDER BY similarity(name, 'hedphones') DESC LIMIT 5;
```

Built-in ranking is not BM25. If relevance quality matters, evaluate [pg_search](https://pgxn.org/dist/pg_search/) from ParadeDB (AGPL licensed) or `pg_textsearch`, and confirm your host and Postgres version support it.

### 12.3 Vector and hybrid search

[pgvector](https://github.com/pgvector/pgvector) stores embeddings beside your rows, so tenant filters, permissions and deletes use ordinary SQL.

```sql
CREATE EXTENSION vector;
ALTER TABLE products ADD COLUMN embedding vector(1536);
CREATE INDEX products_hnsw ON products USING hnsw (embedding vector_cosine_ops);
```

**HNSW** is a layered proximity graph: search starts in a sparse layer and descends into denser ones. It is approximate, trading recall for speed. Highly selective filters can return too few results; pgvector 0.8 added iterative index scans to help.

Hybrid search with **Reciprocal Rank Fusion** combines rankings without comparing incompatible scores:

```ts
import { pool } from "./db";

export async function hybridSearch(text: string, embedding: number[]) {
  const { rows } = await pool.query(
    `WITH kw AS (
       SELECT id, row_number() OVER (ORDER BY ts_rank_cd(search, q) DESC) AS r
       FROM products, websearch_to_tsquery('english', $1) q
       WHERE search @@ q
       ORDER BY r LIMIT 50
     ), sem AS (
       SELECT id, row_number() OVER (ORDER BY dist) AS r
       FROM (SELECT id, embedding <=> $2::vector AS dist
             FROM products ORDER BY dist LIMIT 50) t
     )
     SELECT p.id, p.name,
            coalesce(1.0 / (60 + kw.r), 0) + coalesce(1.0 / (60 + sem.r), 0) AS score
     FROM kw FULL JOIN sem USING (id)
     JOIN products p USING (id)
     ORDER BY score DESC LIMIT 10`,
    [text, JSON.stringify(embedding)],
  );
  return rows;
}
```

---

## 13. The long tail

### 13.1 Time series

```sql
CREATE TABLE metrics (
  ts     timestamptz NOT NULL,
  device bigint      NOT NULL,
  value  double precision NOT NULL
) PARTITION BY RANGE (ts);

CREATE TABLE metrics_2027_01 PARTITION OF metrics
  FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');

CREATE INDEX ON metrics USING brin (ts);
```

Dropping a partition is far cheaper than deleting millions of rows. Automate partition creation with `pg_partman`. TimescaleDB adds compression and continuous aggregates; check which features fall under its non-Apache licence.

### 13.2 Geospatial

PostGIS is one of the strongest reasons to choose Postgres at all.

```sql
CREATE EXTENSION postgis;
CREATE TABLE drivers (id bigint PRIMARY KEY, pos geography(Point, 4326) NOT NULL);
CREATE INDEX ON drivers USING gist (pos);

SELECT id FROM drivers
WHERE ST_DWithin(pos, ST_MakePoint(79.0882, 21.1458)::geography, 2000)
ORDER BY pos <-> ST_MakePoint(79.0882, 21.1458)::geography
LIMIT 10;
```

### 13.3 Graphs

Recursive CTEs cover hierarchies and modest traversals:

```sql
WITH RECURSIVE reach(id, depth) AS (
  SELECT 1::bigint, 0
  UNION
  SELECT f.followee, r.depth + 1
  FROM reach r JOIN follows f ON f.follower = r.id
  WHERE r.depth < 3
)
SELECT id, min(depth) FROM reach GROUP BY id;
```

SQL/PGQ graph queries appeared during PostgreSQL 19 development but [were reverted before release](https://neon.com/postgresql/postgresql-19-new-features). Ignore older previews that list them.

### 13.4 Analytics

Materialised views serve precomputed dashboards. `REFRESH MATERIALIZED VIEW CONCURRENTLY` keeps them readable but needs a suitable unique index and recomputes the query. Heavy scans belong on a replica or in a columnar engine. Extensions such as `pg_duckdb` bring DuckDB execution closer to Postgres.

### 13.5 Multi-tenancy with row-level security

```sql
ALTER TABLE orders ADD COLUMN tenant_id uuid NOT NULL;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

(Adding a `NOT NULL` column like this works only on an empty table. Backfill first on a live one.)

```ts
import type { PoolClient } from "pg";
import { withTx } from "./db";

export const asTenant = <T>(tenantId: string, fn: (c: PoolClient) => Promise<T>) =>
  withTx(async (c) => {
    await c.query("SELECT set_config('app.tenant_id', $1, true)", [tenantId]);
    return fn(c);
  });
```

The `true` makes the setting local to the transaction, so it cannot leak to the next pool user. Connect as a non-superuser without `BYPASSRLS`, or the policy does nothing.

### 13.6 APIs and constraints

PostgREST and Hasura can expose a database as an API. And many “services” are really one constraint:

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE bookings (
  room_id int NOT NULL,
  during  tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

Double booking is now impossible, however many application servers race.

---

## 14. Scaling, availability and operations

### 14.1 Connections

Postgres uses a process per connection. Fifty pods with a pool of 20 means 1,000 connections. Put PgBouncer in front, usually in transaction mode, and keep listeners and session-level advisory locks on direct connections.

Little’s Law sizes the pool: concurrency = throughput × latency. At 2,000 queries per second and 5 ms each, only about 10 are in flight on average. Add headroom for bursts, not hundreds of idle backends.

### 14.2 Replicas and read-your-writes

Asynchronous replicas lag, so a user may save a profile and then read the old one. PostgreSQL 19 adds `WAIT FOR LSN`:

```ts
// on the primary, after COMMIT
const { rows } = await primary.query("SELECT pg_current_wal_insert_lsn()::text AS lsn");
const lsn: string = rows[0].lsn;

// on the replica, outside a transaction
if (!/^[0-9A-F]+\/[0-9A-F]+$/i.test(lsn)) throw new Error("bad lsn");
await replica.query(`WAIT FOR LSN '${lsn}' WITH (TIMEOUT '2s')`);
const profile = await replica.query("SELECT * FROM profiles WHERE id = $1", [userId]);
```

Use the same checked-out replica connection for the wait and the read if a load balancer sits in between. On timeout, fall back to the primary.

### 14.3 Failover and consistency

With asynchronous replication, failover can lose recently acknowledged commits. Synchronous replication narrows that window at the cost of latency, and can stall writes if no eligible standby responds. This is the CAP and PACELC trade-off in concrete form.

Automated failover needs a consensus-backed coordinator, such as Patroni with etcd, or a managed service. Two nodes that each believe they are primary is worse than downtime.

**Replicas are not backups.** They replicate your `DROP TABLE` faithfully. Use base backups plus WAL archiving (pgBackRest is one option) and rehearse point-in-time recovery.

### 14.4 How far can one primary go?

Further than folklore suggests, for the right workload. OpenAI [described](https://openai.com/index/scaling-postgresql/) serving ChatGPT with a single unsharded primary and nearly 50 read replicas, at millions of queries per second. The same account is candid about the limit: the workload is read-heavy, write spikes were a source of incidents, and shardable write-heavy work was moved to sharded systems.

The usual order of operations:

1. Fix queries and indexes using `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)`.
2. Pool connections.
3. Scale the machine up.
4. Move tolerant reads to replicas.
5. Partition large tables.
6. Split noisy workloads (queue, analytics) onto separate clusters.
7. Shard, for example with Citus, or move that workload elsewhere.

Step 6 gives up the single-transaction advantage across the split. Use an outbox when you do it.

### 14.5 Safe migrations

```sql
SET lock_timeout = '2s';
CREATE INDEX CONCURRENTLY orders_tenant_idx ON orders (tenant_id);
```

A blocked `ALTER TABLE` can queue every later query behind it, so fail fast and retry. PostgreSQL 19 also brings `REPACK (CONCURRENTLY)` into core for rebuilding bloated tables with much less blocking.

---

## 15. When not to use Postgres

| Need | Postgres is fine when | Reach for something else when |
|---|---|---|
| Job queue | jobs relate to database state; moderate, predictable load | sustained very high throughput or huge backlogs (SQS, RabbitMQ) |
| Event log | a few consumers, short retention | high-volume fan-out, long replay, stream processing (Kafka, Redpanda) |
| Cache | shared, modest traffic | very low latency, very high ops/s, rich data structures (Redis, Valkey) |
| Pub/sub | wake-up hints | durable or high-fan-out messaging (NATS, Kafka) |
| Search | search is a feature | search is the product (OpenSearch, Elasticsearch) |
| Vectors | embeddings live with app data | very large indexes with strict latency and recall targets |
| Analytics | dashboards over moderate data | large scans and aggregations (ClickHouse, BigQuery, Snowflake) |
| Blobs | small values | files and media (object storage) |

Consolidation also has a cost: **one blast radius**. A runaway queue can starve checkout. Watch these signals:

- Queue or cache traffic dominates WAL generation or CPU.
- Vacuum cannot keep up despite short transactions and tuning.
- Workloads need conflicting memory or storage settings.
- One team’s incident keeps becoming every team’s incident.

## A sensible default architecture

```mermaid
flowchart TB
  API[Node API] --> P[PgBouncer]
  P --> PG[(Primary: data, jobs, outbox)]
  PG --> R[(Replica: reads)]
  W[Workers] --> PG
  CRON[pg_cron] --> PG
  PG -.->|CDC, only when needed| K[Broker or warehouse]
```

Start here. Keep queue and cache code behind small interfaces. When measurements show a component outgrowing the database, replace that one component.

## Closing

“Postgres is all you need” is false as a law and very useful as a default. It lets a small team get atomicity, durability, backups and one query language across problems that would otherwise need six systems.

The engineering skill is knowing what you are leaning on: WAL for durability, MVCC for concurrency, row locks for coordination and replication slots for change streams. Each has a failure mode. Learn those, measure them, and add the next system only when you can say which limit you hit.

---

## References and further reading

- [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html)
- [OpenAI: Scaling PostgreSQL](https://openai.com/index/scaling-postgresql/)
- [Recall.ai: Postgres LISTEN/NOTIFY does not scale](https://www.recall.ai/blog/postgres-listen-notify-does-not-scale)
- [DBOS: LISTEN/NOTIFY scalability](https://www.dbos.dev/blog/postgres-listen-notify-scalability)
- [PgQue](https://github.com/NikolayS/pgque)
- [Conduktor: Kafka vs Postgres](https://www.conduktor.io/glossary/kafka-vs-postgres)
- [pgmq](https://github.com/pgmq/pgmq), [pg_cron](https://github.com/citusdata/pg_cron), [pgvector](https://github.com/pgvector/pgvector)

*Image: Slonik, the PostgreSQL logo, via Wikimedia Commons. The elephant logo is a trademark; see the PostgreSQL trademark policy before reuse.*
