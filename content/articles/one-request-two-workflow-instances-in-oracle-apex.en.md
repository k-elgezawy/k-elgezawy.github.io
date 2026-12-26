A manager opens request 42 and sees Approved. The operations team sees Waiting. Both screens can be reading valid rows. Which workflow instance did each screen select?

## Capture both identifiers

In an APEX 26.2 workflow activity, use `:APEX$WORKFLOW_DETAIL_PK` for the linked business key and `:APEX$WORKFLOW_ID` for the instance ID. If a resubmission starts a new instance, keep both links. A retry inside an existing instance can keep the same ID.

## Reproduce the ambiguity

Run this single statement in SQL Developer on Oracle Database 19c. The inline rows represent one snapshot per instance. The outcomes are fictional business labels. The example assumes a single process per request and deliberately ties the start times.

```sql
with runs (request_id, instance_id, started_at, outcome) as (
  select 42, 901, timestamp '2026-12-01 09:00:00', 'APPROVED' from dual union all
  select 42, 902, timestamp '2026-12-01 09:00:00', 'WAITING' from dual union all
  select 43, 903, timestamp '2026-12-02 10:00:00', 'REJECTED' from dual
), ranked as (
  select r.*,
         count(*) over (partition by request_id) as attempts,
         row_number() over (
           partition by request_id
           order by started_at desc, instance_id desc
         ) as rn
  from runs r
)
select request_id, instance_id, attempts, outcome
from ranked
where rn = 1
order by request_id;
```

Expected rows are (42, 902, 2, WAITING) and (43, 903, 1, REJECTED). Compare the attempt counts with the three input rows. This is a worked example with expected output.

## Test the rule before building the dashboard

Move the WAITING filter into the ranked query and request 42 appears to have only one attempt. Apply it alongside rn = 1 instead to preserve the history count. Change 901's start time to 09:01 and request 42 should disappear from that filtered result.

The larger ID breaks ties deterministically. It cannot establish which submission the business accepted. If submissions can overlap, store the authoritative instance ID on the request and use it for decisions. In the report, link the selected instance to its history and flag multiple attempts for review. For an event log, first reduce each instance to one snapshot or the count will measure events.

[Oracle APEX 26.2](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/workflow-substitution-strings.html) · [ROW_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROW_NUMBER.html) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7459376690423574528/)