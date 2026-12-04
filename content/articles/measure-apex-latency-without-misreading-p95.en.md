A slow approval can disappear inside a reasonable average. But adding a P95 tile does not automatically make the dashboard trustworthy: first decide what one observation means, which timings are missing, and where the measured operation ends.

This expands [my original post about approval timing](https://www.linkedin.com/feed/update/urn:li:activity:7510589893044154369/) into a reproducible SQL lesson. All numbers below are synthetic. The SQL is illustrative and was not executed against Oracle; the expected arithmetic was checked separately.

## Define the measurement before choosing the chart

Write down the application, operation, time window, duration unit, and counted entity. A logged page event is not necessarily an approved business request, a unique employee, or an entire workflow. Retries can produce several events for one business operation. A background job may continue after the foreground response.

An APEX log duration also does not establish browser click-to-visible-result time. Keep server activity timing, browser timing, and business completion timing as separate measurements, connected by an appropriate correlation identifier where available. A fast response can coexist with a slow downstream operation.

## A complete example with an awkward tail

Run this single statement in an Oracle development SQL worksheet. It creates no table and reads no application data. Eighteen events take one second, one takes five, one takes twenty-one, and one has an unknown duration.

```sql
with sample_events (event_no, elapsed_sec) as (
    select level,
           case when level <= 18 then 1
                when level = 19 then 5
                when level = 20 then 21
                else cast(null as number)
           end
      from dual
    connect by level <= 21
)
select count(*) as logged_events,
       count(elapsed_sec) as timed_events,
       count(*) - count(elapsed_sec) as missing_timings,
       round(avg(elapsed_sec), 2) as avg_sec,
       round(percentile_cont(0.95)
             within group (order by elapsed_sec), 2) as p95_cont_sec,
       percentile_disc(0.95)
             within group (order by elapsed_sec) as p95_disc_sec,
       max(elapsed_sec) as max_sec,
       count(case when elapsed_sec > 5 then 1 end) as over_5_sec,
       round(100 * count(case when elapsed_sec > 5 then 1 end)
             / nullif(count(elapsed_sec), 0), 2) as over_5_pct
  from sample_events;
```

Expected output:

| LOGGED_EVENTS | TIMED_EVENTS | MISSING_TIMINGS | AVG_SEC | P95_CONT_SEC | P95_DISC_SEC | MAX_SEC | OVER_5_SEC | OVER_5_PCT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 21 | 20 | 1 | 2.2 | 5.8 | 5 | 21 | 1 | 5 |

Oracle's [PERCENTILE_CONT documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_CONT.html) defines interpolation. Here the rank is `1 + 0.95 * (20 - 1) = 19.05`: five percent of the distance from 5 to 21 gives 5.8. No event actually took 5.8 seconds. [PERCENTILE_DISC](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_DISC.html) instead returns an observed value, which is 5 for this sample. State which definition your dashboard uses.

The maximum is 21 even though the average is 2.2. The exact threshold question, “How many known timings exceeded five seconds?”, has the direct answer one out of twenty. Use that count alongside the percentile; a percentile is not a substitute for a service threshold or an error rate.

## Do not turn an unknown duration into zero

[COUNT(*) counts rows; COUNT(expression) counts non-null expressions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COUNT.html). The percentile calculations ignore nulls. That is why the denominator above is 20, not 21. A missing measurement is unknown, not a successful zero-second execution.

Try three checks: change the threshold from `> 5` to `>= 5` and expect two events and 10%; change event 20 from 21 seconds to 5 and expect an average of 1.4 and both percentiles equal to 5; make every duration null and expect 21 missing timings, null averages/percentiles, and a null percentage. `NULLIF` prevents a zero denominator, but the null percentage still needs an explicit “no timed events” label in the dashboard.

## Move to a documented APEX log without mixing column names

The original post uses `APEX_WORKSPACE_ACTIVITY_LOG`. For the runnable reporting pattern below, use the separately documented `APEX_ACTIVITY_LOG`: `FLOW_ID` identifies the application, `STEP_ID` the page, `TIME_STAMP` the time logged at the end of the page view, and `ELAP` its duration in seconds. These names are not interchangeable with the other view's columns. [Oracle's column reference](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-custom-activity-reports-using-apex_activity_log.html).

In the correct development workspace, replace the illustrative application ID 9000 and dates with values for your own lab. Run the SELECT in SQL Workshop or use it as a report source. Logging must already be enabled and the requested period must still be retained. This statement groups all available events per page; it intentionally does not claim to count Approve operations.

```sql
with parameters as (
    select 9000 as app_id,
           date '2026-12-01' as from_date,
           date '2026-12-02' as to_date
      from dual
)
select l.step_id as page_id,
       count(*) as logged_events,
       count(l.elap) as timed_events,
       count(*) - count(l.elap) as missing_timings,
       round(avg(l.elap), 2) as avg_sec,
       round(percentile_cont(0.95)
             within group (order by l.elap), 2) as p95_cont_sec,
       max(l.elap) as max_sec,
       count(case when l.elap > 5 then 1 end) as over_5_sec,
       round(100 * count(case when l.elap > 5 then 1 end)
             / nullif(count(l.elap), 0), 2) as over_5_pct
  from apex_activity_log l
 cross join parameters p
 where l.flow_id = p.app_id
   and l.time_stamp >= p.from_date
   and l.time_stamp < p.to_date
 group by l.step_id
 order by p95_cont_sec desc nulls last, page_id;
```

The half-open interval includes December 1 and excludes December 2, avoiding double counting at the boundary when adjacent windows are compared. These are Oracle DATE values without a time-zone component; define the logging clock convention before calling a window a local business day. Match the same page, operation, release and workload when comparing results. A page that combines rendering, submissions and partial refreshes may need further separation before its percentile answers a useful question.

For operation-specific reporting with `APEX_WORKSPACE_ACTIVITY_LOG`, inspect the installed view in APEX Views and reproduce the operation in the lab to confirm which request and event-type values are actually logged. A filter such as `REQUEST_VALUE = 'APPROVE'` is valid only if that is the recorded contract for this path. A button caption is not evidence that the log stores that value. Count log records separately from business IDs and users.

## A thirty-day filter cannot recover expired observations

Oracle APEX 24.2 documents a default log retention interval of fourteen days, with administrator-controlled settings. Verify the actual setting and coverage before claiming a complete thirty-day comparison. No rows can mean missing logging, a scope mismatch or expired data; it does not mean “fast.” Summary archives may not retain the distribution needed to reconstruct exact percentiles. If storing longer-lived telemetry, design its scope and access deliberately; do not expose user IDs, IP addresses or raw log exports in public reports. [Oracle's retention guide](https://docs.oracle.com/en/database/oracle/apex/24.2/aeadm/configuring-and-deleting-logs-and-log-entries.html).

## Use the metric to choose the next investigation

Suppose a development page is slow. Oracle documents finding its `DEBUG_PAGE_VIEW_ID` through `APEX_WORKSPACE_ACTIVITY_LOG`. The IDs below are lab placeholders; no debug settings are changed by these queries.

```sql
select view_timestamp,
       application_id,
       page_id,
       debug_page_view_id
  from apex_workspace_activity_log
 where application_id = 9000
   and page_id = 10
 order by view_timestamp desc;
```

Select the entry matching the relevant time and operation, not simply the newest event. Bind its non-null debug ID as `P_DEBUG_PAGE_VIEW_ID` in a worksheet that supports binds, or replace the bind with that numeric lab ID:

```sql
select message_timestamp,
       message
  from apex_debug_messages
 where page_view_id = :P_DEBUG_PAGE_VIEW_ID
 order by message_timestamp;
```

Debug messages exist only when captured and retained. Review the slow processing steps, then investigate the relevant SQL, waits or external call. The activity percentile alone does not identify the cause. Oracle distinguishes rendering, processing and AJAX views when choosing the debug record and warns that extensive debug capture affects performance. [Debug guidance](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/viewing-debug-messages.html).

For a release comparison, retain the sample size, missing count, threshold count, percentile definition and interval with each result. Do not average daily P95 values to obtain a monthly P95: recompute from the combined observations. Small samples deserve their count beside the number. If exact reproducibility matters, confirm whether the database's `APPROX_FOR_PERCENTILE` setting substitutes approximate calculations; do not change instance settings for a dashboard example. [Oracle's parameter reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/APPROX_FOR_PERCENTILE.html).

## References

- [Oracle APEX 24.2: APEX_ACTIVITY_LOG columns and application logging](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-custom-activity-reports-using-apex_activity_log.html)
- [Oracle Database 19c: PERCENTILE_CONT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_CONT.html)
- [Oracle Database 19c: PERCENTILE_DISC](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_DISC.html)
- [Oracle Database 19c: COUNT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COUNT.html)
- [Oracle APEX 24.2: Viewing Debug Messages](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/viewing-debug-messages.html)
- [Oracle APEX 24.2: Managing log intervals and retention](https://docs.oracle.com/en/database/oracle/apex/24.2/aeadm/configuring-and-deleting-logs-and-log-entries.html)
- [Oracle Database 19c: APPROX_FOR_PERCENTILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/APPROX_FOR_PERCENTILE.html)
- [Original LinkedIn post by Karim El-Gezawy](https://www.linkedin.com/feed/update/urn:li:activity:7510589893044154369/)
