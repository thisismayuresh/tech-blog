---
title: "Break It Before It Breaks You: Chaos Engineering and the Fine Art of Letting It Crash"
date: 2026-12-31
cover: https://commons.wikimedia.org/wiki/File:Lorenz_attractor_yb.svg
description: "Why the best engineering teams sabotage their own systems, what Erlang’s “let it crash” really means, and how to run chaos experiments in Node.js and TypeScript without becoming the incident."
tags: chaos-engineering, erlang, let-it-crash, resilience, distributed-systems, sre, typescript, system-design
---

![The Lorenz attractor, the poster child of chaos theory](https://commons.wikimedia.org/wiki/Special:FilePath/Lorenz_attractor_yb.svg)

# Break It Before It Breaks You

Your system is going to fail. Not “might”. **Will.**

A disk will fill. A certificate will expire on a Sunday. Someone will push a config file that is perfectly valid and completely deranged. A dependency you have never heard of, owned by a team you have never met, will take a nap, and your checkout page will go down with it.

The only choice you get is *when you find out how your system behaves*: on a Tuesday afternoon with coffee in hand, or at 3 a.m. with your phone screaming and your manager typing “any update??” every ninety seconds.

Chaos engineering is picking Tuesday.

---

## The comforting lie called an architecture diagram

Every architecture diagram is a work of fiction. It has neat boxes, confident arrows and a little cylinder labelled “DB”.

It does not show the retry loop someone added in 2023. It does not show that the “optional” recommendation service is called synchronously during login. It definitely does not show the cron job on a machine called `temp-test-2`, which is, naturally, load-bearing.

Your real system is the diagram plus every timeout, default, cache, queue and bad assumption nobody wrote down. You cannot reason your way to all of it. You have to poke it and watch.

## Where the monkey came from

In August 2008, a database corruption left Netflix [unable to ship DVDs for three days](https://newrelic.com/blog/observability/chaos-engineering-explained). Yes, DVDs, in envelopes. Ask your parents.

Netflix then moved to the cloud, where machines vanish whenever they please. Its answer was gloriously unhinged: build a program that **kills your own production instances at random**. Chaos Monkey appeared [around 2010](https://www.infoworld.com/article/3543233/what-is-chaos-monkey-chaos-engineering-explained.html) and was open-sourced in 2012.

The logic is better than it sounds. If instances die rarely, surviving it is a theory. If they die every working day, surviving it is a requirement, and engineers design for it because otherwise their afternoon is ruined. The monkey is less a testing tool than a very aggressive design review.

## It is not “randomly breaking stuff”

Let’s kill this myth first. Unplugging things to see who cries is not chaos engineering. It is vandalism with a Jira ticket.

Netflix engineers framed the discipline as [experimentation](https://www.infoq.com/articles/chaos-engineering), built on four ideas: form a hypothesis about steady-state behaviour, vary real-world events, run experiments in production, and automate them continuously. Keeping the **blast radius** small is what stops all that from being reckless.

### Step 1: define “fine”

Steady state is a number that says users are getting what they came for. Netflix watched how often people successfully pressed play. Yours might be orders per minute or payment success rate.

CPU at 40% is not steady state. Nobody has ever opened your app to admire your CPU.

### Step 2: make a falsifiable bet

> “If one of three API pods dies, checkout success stays above 99.5% and p99 latency stays under 800 ms.”

That can be proven wrong. “The system should be resilient” cannot. That’s a horoscope.

### Step 3: inject a realistic fault

Realistic matters. Servers do fail cleanly, but the nasty failures are the half-alive ones: slow, flaky, lying. **A dead dependency is a problem. A slow one is a hostage situation.** It holds your threads, connections and memory while politely promising to reply any moment now.

### Step 4: compare, learn, fix

If the hypothesis holds, you earned some confidence, not immortality. If it breaks, congratulations: you found an outage before your customers did.

### The rules that keep you employed

- Have an abort button, and test the abort button.
- Set automatic stop conditions on user-facing metrics.
- Start in staging, then a sliver of production.
- Tell people. A surprise experiment is just an attack with good intentions.
- If you already *know* it will break, don’t run it. Go fix it, you donkey.

---

## Let it crash: the most misunderstood sentence in engineering

Now meet the other half of this story, from a telecom lab rather than a streaming company.

**Joe Armstrong**, co-creator of Erlang, wrote a 2003 thesis on a beautifully blunt problem: [how do you build reliable systems out of software that contains errors](https://mirror.its.dal.ca/freebsd/distfiles/erlang-doc/r13/armstrong_thesis_2003.pdf)? Note the premise. Not “how do we write bug-free code”. He assumed your code is at least a bit crap, as all code is.

His answer:

1. Split the system into tiny **isolated processes** that share no memory.
2. Let them talk only by **messages**.
3. When one hits something it cannot handle, let it **die**.
4. Have a **supervisor**, a separate process, restart it into a known good state.

Instead of every function nervously wrapping everything in defensive junk, the worker does the work and someone else handles the funeral.

```mermaid
flowchart TD
  R[Root supervisor] --> A[API supervisor]
  R --> B[Billing supervisor]
  A --> W1[Worker]
  A --> W2[Worker]
  B --> W3[Worker]
```

If a worker keeps dying, its supervisor gives up and dies too, pushing the problem to the level above. Failure escalates like a sensible complaint, not like a building fire.

### Why does restarting even work?

Because many production bugs are transient: a weird timing window, a corrupted bit of in-memory state, a connection that went stale. Jim Gray called the elusive ones **Heisenbugs** back in the 1980s. Restarting clears the state that made them possible. Yes, “turn it off and on again” is computer science. Your uncle was right.

### What it does NOT mean

- It does not mean “never handle errors”. A user typing a wrong password is not a crash. It is Tuesday.
- It does not mean “ignore the crash”. Log it, count it, alert on it, fix it.
- It does not fix deterministic bugs. If a config file is missing, restarting 4,000 times will not summon it. You have invented a very expensive metronome.
- It is not safe if a crash can lose or duplicate important work.

That last one matters most. **Crashing is only cheap when state lives somewhere durable and operations are idempotent.**

---

## Let it crash in Node.js

Node is not Erlang. One process handles thousands of requests, so one crash takes all of them down. You can still borrow the philosophy: separate expected errors from broken invariants, and let something outside the process restart it.

```ts
import { createServer } from "node:http";

/** Expected problems: handle them and carry on. */
class DomainError extends Error {
  constructor(message: string, readonly status = 400) {
    super(message);
  }
}

async function route(url: string) {
  if (url === "/pay") throw new DomainError("card declined", 402);
  return { ok: true };
}

const server = createServer(async (req, res) => {
  try {
    const body = await route(req.url ?? "/");
    res.end(JSON.stringify(body));
  } catch (err) {
    if (err instanceof DomainError) {
      res.writeHead(err.status).end(err.message);
      return;
    }
    res.writeHead(500).end("internal error");
    die(err); // we no longer trust this process
  }
});

let dying = false;
function die(err: unknown) {
  console.error("fatal", err);
  if (dying) return;
  dying = true;
  server.close(() => process.exit(1));
  setTimeout(() => process.exit(1), 5000).unref();
}

process.on("uncaughtException", die);
process.on("unhandledRejection", die);
server.listen(3000);
```

Kubernetes, systemd or PM2 plays supervisor. Run several replicas, or “let it crash” becomes “let it be completely offline”.

### A tiny supervisor, to see the idea

```ts
import { fork } from "node:child_process";

export function supervise(script: string, maxRestarts = 5, windowMs = 60_000) {
  let restarts: number[] = [];

  const start = () => {
    const child = fork(script);
    child.on("exit", (code, signal) => {
      if (code === 0) return;
      const now = Date.now();
      restarts = [...restarts.filter((t) => now - t < windowMs), now];
      if (restarts.length > maxRestarts) {
        console.error("restart limit hit, escalating");
        process.exit(1);
      }
      console.warn(`child died (${signal ?? code}), restarting`);
      setTimeout(start, Math.min(30_000, 200 * 2 ** restarts.length));
    });
  };

  start();
}
```

The restart limit is the whole point. Infinite instant restarts are not resilience. They are a tantrum.

---

## The things that turn a hiccup into a disaster

### Missing timeouts

A call without a deadline is a promise to wait forever. Put one on everything.

```ts
export const get = (url: string) => fetch(url, { signal: AbortSignal.timeout(800) });
```

### Enthusiastic retries

Three layers that each make 3 attempts can turn one request into 27 hits on the poor service at the bottom, right when it is already on its knees. Retry in **one** layer, with backoff and jitter, and only for operations safe to repeat.

```ts
export async function retry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  for (let i = 0; ; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i >= attempts - 1) throw err;
      const delay = Math.random() * Math.min(2000, 100 * 2 ** i);
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

This is how you get **metastable failures**: the original trigger disappears, but retries and cold caches keep the system down anyway. The match is out and the house is still on fire.

### No circuit breaker

If something is clearly broken, stop hammering it.

```ts
export function breaker<T>(fn: () => Promise<T>, fallback: () => T, limit = 5, coolMs = 10_000) {
  let failures = 0;
  let openUntil = 0;
  let probing = false;

  return async (): Promise<T> => {
    const tripped = failures >= limit;
    if (tripped && (Date.now() < openUntil || probing)) return fallback();
    if (tripped) probing = true; // half-open: one scout goes in
    try {
      const value = await fn();
      failures = 0;
      return value;
    } catch {
      failures++;
      if (failures >= limit) openUntil = Date.now() + coolMs;
      return fallback();
    } finally {
      if (tripped) probing = false;
    }
  };
}
```

A recommendation service going down should give users a boring list of popular items, not a blank page and an existential crisis.

---

## Your first experiment: make the database slow

[Toxiproxy](https://github.com/Shopify/toxiproxy) sits between your app and a dependency and misbehaves on command. Point your app at port 6000 instead of the database, then run this in staging.

```ts
const API = "http://localhost:8474";

async function call(path: string, method: string, body?: object) {
  const res = await fetch(API + path, {
    method,
    headers: { "Content-Type": "application/json" },
    body: body ? JSON.stringify(body) : undefined,
  });
  if (!res.ok) throw new Error(`${method} ${path}: ${res.status}`);
}

async function successRate(samples = 100) {
  let ok = 0;
  for (let i = 0; i < samples; i++) {
    try {
      const r = await fetch("http://localhost:3000/health/checkout", {
        signal: AbortSignal.timeout(1000),
      });
      if (r.ok) ok++;
    } catch {}
  }
  return ok / samples;
}

async function experiment() {
  await call("/proxies", "POST", { name: "db", listen: "0.0.0.0:6000", upstream: "postgres:5432" });
  try {
    const before = await successRate();
    if (before < 0.99) throw new Error("already unhealthy, abort");

    await call("/proxies/db/toxics", "POST", {
      name: "lag",
      type: "latency",
      attributes: { latency: 2000, jitter: 500 },
    });

    const during = await successRate();
    console.log({ before, during, held: during >= 0.99 });
  } finally {
    await call("/proxies/db", "DELETE"); // the undo button, always
  }
}

experiment();
```

Here `/health/checkout` is an endpoint you write that exercises the real checkout path safely. With a two-second delay and a one-second client timeout, a path that truly needs the database **will** fail. The interesting questions are the next ones: does the app fail fast, does the pool drain, and does it recover on its own once the delay is gone?

Other tools when you grow up: [Chaos Mesh](https://chaos-mesh.org) and [LitmusChaos](https://litmuschaos.io) for Kubernetes, AWS Fault Injection Service, and Gremlin.

---

## Real life is meaner than your test plan

**AWS, October 2025.** A [latent race condition in DynamoDB’s DNS automation](https://www.infoq.com/news/2025/11/aws-dynamodb-outage-postmortem) left the regional endpoint in us-east-1 with an empty DNS record, and the automation could not repair it. Other services depended on DynamoDB, so the pain spread for many hours. The lesson: the automation that heals you can also be the thing that stabs you. Map your hidden dependencies and rehearse losing them.

**Cloudflare, November 2025.** A database permissions change [doubled the size of a feature file](https://securityboulevard.com/2026/12/the-outages-of-2026-11-failures-in-the-providers-words/) used by bot management, and the core proxy fell over. No attacker. Just a file that got too big. The lesson: treat internally generated config like hostile input. Validate it, roll it out gradually and keep the last good version.

That one also shows the limit of “let it crash”. If every process reads the same poisoned file, every restart eats the same poison. **Supervision protects against independent failures, not against a mistake copied everywhere at once.**

---

## Marrying the two ideas

They are a couple that argues but works:

- **Let it crash** says: recovery should be a normal, boring code path.
- **Chaos engineering** says: prove that path works, because you have been lying to yourself.

One is design. The other is the audit.

### A starter game day

1. Pick one user journey and one metric.
2. Write down what you expect to happen. Have everyone guess before you run it.
3. Kill one instance. Then add latency. Then make a dependency return errors.
4. Stop the moment users are hurt beyond your limit.
5. Write what surprised you, assign an owner to each fix, and run it again after.

The arguments during step 2 are half the value. When three senior engineers give three different predictions, you have found a problem without breaking anything.

---

## The human bit

None of this survives a blame culture. If the person who finds a weakness gets grilled for it, people stop looking, and the weakness waits patiently for Diwali sale traffic.

Run blameless reviews. Ask how the system made the mistake easy, not who was the idiot. Usually the answer is “all of us, gradually”.

## Closing

Hope is not a reliability strategy. Neither is a dashboard with forty green panels that nobody trusts.

Good systems are not the ones that never fall over. They are the ones that fall over in small pieces, get back up without drama and teach you something each time. So go break something. Carefully. With an abort button. And for the love of uptime, not on Friday evening.

---

## Further reading

- [Joe Armstrong’s thesis](https://mirror.its.dal.ca/freebsd/distfiles/erlang-doc/r13/armstrong_thesis_2003.pdf)
- [Chaos Engineering, InfoQ](https://www.infoq.com/articles/chaos-engineering)
- [Chaos Engineering, O’Reilly](https://www.oreilly.com/content/chaos-engineering/)
- [AWS DynamoDB outage analysis, InfoQ](https://www.infoq.com/news/2025/11/aws-dynamodb-outage-postmortem)

*Image: Lorenz attractor via Wikimedia Commons. Check the file page for attribution and licence terms before publishing.*
