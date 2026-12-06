A request can spend most of its life waiting for a database connection, even when its SQL is relatively short. Adding application replicas can multiply the number of connections competing for the same database. A useful investigation separates waiting, holding a connection, and doing useful work before changing capacity.

This extends my original LinkedIn post about locating the bottleneck before scaling. The exercise below uses invented jobs and no database. It demonstrates queue arithmetic, not the capacity of an Oracle installation.

## First separate the clocks

For a single sequential borrow-and-return interval, record these boundaries: request received; connection acquisition started; connection acquired; connection returned; response finished. Acquisition wait is the interval between the middle two acquisition events. Hold time runs from acquisition to return. Total response time also includes work before and after the connection. Multiple borrows, asynchronous work and overlapping spans need a trace rather than adding overlapping durations.

Measure SQL spans and external calls inside the hold interval. A connection held while waiting for a remote service is unavailable to another borrower even if no SQL is running. Conversely, high database CPU does not by itself identify which statement is responsible. Correlate application spans with appropriately authorized database diagnostics; keep credentials and personal data out of traces.

## What the Oracle settings actually control

In Oracle UCP 19c, `setInitialPoolSize` controls connections created at initialization; `setMinPoolSize` is a maintenance floor, not an instruction to immediately pre-create that many; `setMaxPoolSize` caps available plus borrowed connections. When all connections at the maximum are borrowed, another connection must return before one is available. [Oracle UCP reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/controlling-pool-size.html)

ORDS 26.3 exposes pool-specific `jdbc.InitialLimit`, `jdbc.MinLimit` and `jdbc.MaxLimit`, documented with defaults 0, 2 and 10 respectively. Inspect the effective configuration for the actual pool and deployment version; a generic UCP default is not an ORDS default. `jdbc.statementTimeout` concerns statements, not the complete HTTP request budget. [ORDS configuration reference](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html)

## A complete offline experiment

Requirements: Node.js 22 or later; no packages, server or credentials. Save the following as `pool-wait.cjs`. It models 20 jobs arriving together at time zero, FIFO scheduling, identical service duration and a fixed number of slots. Time is calculated; the program does not sleep or open connections.

```javascript
const assert = require('node:assert/strict');

function simulate(slots, serviceMs) {
  if (!Number.isInteger(slots) || slots < 1 || serviceMs <= 0) {
    throw new RangeError('Use positive capacity and service time');
  }
  const availableAt = Array(slots).fill(0);
  const jobs = Array.from({ length: 20 }, (_, id) => {
    const arrival = 0;
    let slot = 0;
    for (let i = 1; i < slots; i++) {
      if (availableAt[i] < availableAt[slot]) slot = i;
    }
    const start = Math.max(arrival, availableAt[slot]);
    const finish = start + serviceMs;
    availableAt[slot] = finish;
    return { id, wait: start - arrival, response: finish - arrival, finish };
  });
  const mean = key => jobs.reduce((sum, job) => sum + job[key], 0) / jobs.length;
  return {
    slots, serviceMs, completed: jobs.length,
    finishMs: Math.max(...jobs.map(job => job.finish)),
    meanWaitMs: mean('wait'), meanResponseMs: mean('response')
  };
}

const results = [simulate(2, 1000), simulate(4, 1000), simulate(2, 250)];
assert.deepEqual(results.map(r => [r.finishMs, r.meanWaitMs, r.meanResponseMs]), [
  [10000, 4500, 5500],
  [5000, 2000, 3000],
  [2500, 1125, 1375]
]);
assert.ok(results.every(r => r.completed === 20));
assert.throws(() => simulate(0, 1000), RangeError);
console.table(results);
console.log('3 scenario checks, completion check, invalid-capacity check passed.');
```

Run from the directory containing that file:

```shell
node pool-wait.cjs
```

The expected columns are `slots`, `serviceMs`, `completed`, `finishMs`, `meanWaitMs` and `meanResponseMs`:

- 2 slots, 1000 ms service: 20 completed; final finish 10000 ms; mean wait 4500 ms; mean response 5500 ms.
- 4 slots, 1000 ms service: 20 completed; final finish 5000 ms; mean wait 2000 ms; mean response 3000 ms.
- 2 slots, 250 ms service: 20 completed; final finish 2500 ms; mean wait 1125 ms; mean response 1375 ms.

The program checks all three result triples, completed-job counts and rejection of zero capacity. These assertions passed in the local offline run. No Oracle or ORDS workload was executed.

Check the first case by hand: ten batches start at 0, 1000, through 9000 ms, with two jobs in each batch. Their mean wait is 4500 ms. Adding the fixed 1000 ms service gives 5500 ms response. This is a finite burst; dividing 20 completions by the final finish gives a batch completion rate, not a measured steady-state production throughput.

## Why the faster model does not justify a bigger pool

The four-slot scenario assumes service time stays at 1000 ms. A real database may have more CPU contention, lock waits or I/O pressure when additional sessions execute concurrently. That invalidates this assumption. The shorter-service scenario instead explores reducing how long a scarce slot is occupied. It does not promise a fourfold real-world speedup.

The model also omits connection creation, heterogeneous queries, cancellations, timeouts, retries, finite queue limits and failed jobs. Invalid zero capacity is rejected rather than silently producing an endless queue. If your workload has these behaviors, extend the model explicitly or use a controlled workload test with realistic distributions and failure accounting.

## Turn the model into a measured decision

First group timings by route and outcome. Record acquisition wait, hold time, SQL duration, total latency, in-flight requests, successful completions and timeouts during the same observation window. Include slow and failed requests; a fast average among survivors can hide overload. Distinguish a cold start from an already initialized pool.

Next inventory every application replica and pool targeting the database. For an invented deployment of three replicas each capped at ten connections, the configured ceiling is thirty for that one pool across those replicas. This is neither the observed session count nor the complete database connection budget: other pools, jobs and applications add their own demand.

If acquisition wait dominates while hold time remains stable and the database has headroom, a bounded concurrency experiment may be justified. If hold time grows as concurrency grows, investigate the SQL, locking or resource contention before increasing the ceiling again. If an external call occupies the connection unnecessarily, review transaction boundaries and correctness before shortening the hold interval.

Finally define separate acquisition, statement and end-to-end deadlines. A statement deadline cannot bound time spent waiting before a statement starts. Retrying timed-out work can add load; whether retry is safe depends on transaction outcome and idempotency. Change one variable in a controlled environment and compare successful throughput, latency distribution and errors together. A pool size is a limit to validate, not a diagnosis.

## References

- [Oracle UCP 19c: controlling pool size](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjucp/controlling-pool-size.html)
- [ORDS 26.3: configuration settings](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html)
- [Node.js: strict assertions](https://nodejs.org/api/assert.html)
- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7508782519882805248/)
