An APEX order form rejects 13 boxes. A spreadsheet import accepts the same order. When the limit changes to 15, how many places will you have to edit?

## Give both callers the same contract

Suppose each order line must contain 1 to 12 whole boxes. The page needs a translated message and the importer needs a reason per row. A package function can return a short code that both callers understand. The specification declares the interface. The body owns the decision.

## Try six boundary cases

Run the script in SQLcl in a fresh Oracle Database 19c lab schema with CREATE PROCEDURE and an unused DEMO_QTY_29 name. DDL commits, so use a dedicated session. The query supplies all its data.

```sql
create package demo_qty_29 as
  function verdict(q number) return varchar2;
end demo_qty_29;
/
create package body demo_qty_29 as
  function verdict(q number) return varchar2 is
  begin
    if q is null then return 'MISSING'; end if;
    if q <> trunc(q) then return 'FRACTION'; end if;
    if q < 1 or q > 12 then return 'RANGE'; end if;
    return 'OK';
  end;
end demo_qty_29;
/
with samples (id, qty, expected) as (
  select 1, cast(null as number), 'MISSING' from dual union all
  select 2, 0, 'RANGE' from dual union all
  select 3, 1, 'OK' from dual union all
  select 4, 1.5, 'FRACTION' from dual union all
  select 5, 12, 'OK' from dual union all
  select 6, 13, 'RANGE' from dual
)
select id, qty, expected, demo_qty_29.verdict(qty) actual,
       case when demo_qty_29.verdict(qty) = expected
            then 'PASS' else 'FAIL' end result
from samples order by id;
```

Expect six PASS rows and exactly two OK results, IDs 3 and 5. These are expected results. To check the test itself, change the upper comparison to >= in a separate lab copy. Row 5 should fail because the new condition rejects 12.

## Connect the two paths

After converting input to a number with the intended locale, pass it to demo_qty_29.verdict in the APEX submit process before saving. Map MISSING to a required-field message and stop the save for any result other than OK. In the import query, replace the samples CTE with the staging rows and retain each row ID and verdict for reconciliation. Recheck inside the shared write procedure so a caller that skips the form still faces the rule.

A blank requires its own branch because comparisons with NULL yield unknown. For 12.5 the first failing check wins, so FRACTION takes priority. Rounding during conversion could hide that error. Keep the original precision through validation. If direct table writes are allowed, also enforce the invariant with NOT NULL and a CHECK constraint. A package only covers callers that use it.

[Oracle 19c PL/SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/database-pl-sql-language-reference.pdf#page=422) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7486276513961553920/)