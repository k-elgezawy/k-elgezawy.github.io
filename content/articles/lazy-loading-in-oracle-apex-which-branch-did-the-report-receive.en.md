A dashboard opens quickly. The branch selector says Alexandria, but the sales total still belongs to Cairo. Two different tests would catch this. When did the report become useful, and which filter did the server actually receive?

## Build a report that shows its input

On a blank Oracle APEX 24.2 page 10, create a Select List named P10_BRANCH. Use static LOV STATIC:Cairo;CAI,Alexandria;ALX, disable the null option and set the static default to CAI. Start with cleared page cache. Create a Classic Report called Sales with this SQL source. It needs no tables.

```sql
with orders (id, branch, amount) as (
  select 1, 'CAI', 120 from dual union all
  select 2, 'CAI',  80 from dual union all
  select 3, 'ALX', 150 from dual
)
select :P10_BRANCH as requested_branch,
       count(*) as order_count,
       nvl(sum(amount), 0) as total_amount
from orders
where branch = :P10_BRANCH
```

Set Page Items to Submit on Sales to P10_BRANCH without a colon. Add a Change dynamic action on P10_BRANCH with a Refresh true action targeting Sales. Turn off Fire on Initialization for that action. Enable Lazy Loading under the report attributes. Oracle introduced lazy loading for Classic and Interactive Reports in 21.1. On older releases use the normal initial render and test the refresh separately.

## Check the number before the stopwatch

Expect CAI, 2, 200 on first load. Select Alexandria and expect ALX, 1, 150. Switch back and expect the original row. COUNT(*) without GROUP BY keeps one diagnostic row even when nothing matches. NVL makes the empty total zero. A blank requested branch with two zeros points to missing input, while ALX with two zeros would warrant checking the data or predicate.

In a sandbox, remove P10_BRANCH from Page Items to Submit and repeat the switch. The server may see an earlier value or null depending on session state. Compare the returned branch with the selection, then restore the setting. A browser selection alone cannot authorize access to a branch. Enforce permissions on the server.

## Measure two finish lines

In the browser Network panel, compare reloads with lazy loading off and on using the same branch and cache conditions. Record when the selector becomes usable and when the correct total appears. Inspect Fetch/XHR for the report request and check for a second refresh triggered by page initialization. A network response can finish before the rows are painted.

Lazy loading moves work past page rendering or until a containing tab becomes active. It does not make the aggregation cheaper. If the total drives the first decision, keep it visible early and defer detail instead. If the user edits several filters together, replace the Change action with one Apply button that refreshes Sales after all selections. This three-row example checks correctness and request timing, not production speed.

[Oracle APEX 21.1](https://blogs.oracle.com/apex/announcing-oracle-apex-211) · [Oracle APEX 24.2](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/editing-page-items.html) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7407298597869793280/)