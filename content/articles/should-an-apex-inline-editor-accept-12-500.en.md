Someone edits a price inside an Oracle APEX Interactive Report and presses Save. The request carries 12.500. Should the callback accept it? That depends on whether the rule concerns the value or the characters the user entered. A numeric comparison cannot distinguish 12.500 from 12.50.

## Decide what crosses the network

For this example the callback accepts one to six ASCII digits and optionally a dot followed by one or two digits. Zero is valid. Signs, spaces, grouping and a third fractional digit are outside the contract. Keep the original text if the number of typed digits matters. Converting to a JavaScript number before sending can erase trailing zeros.

Run this read-only query in SQL Workshop under SQL Commands on Oracle Database 19c. Each row stands in for one incoming amount. No application tables are required.

```sql
with samples (id, txt) as (
  select 1, '12.50' from dual union all
  select 2, '12,50' from dual union all
  select 3, '12.505' from dual union all
  select 4, '0' from dual union all
  select 5, '12.500' from dual union all
  select 6, cast(null as varchar2(20)) from dual
), parsed as (
  select id, txt,
    case when regexp_like(txt,
      '^[0123456789]{1,6}([.][0123456789]{1,2})?$', 'c')
    then to_number(txt default null on conversion error,
      '999999D99', 'NLS_NUMERIC_CHARACTERS=''.,''')
    end as amount
  from samples
)
select id, txt, amount,
  case when txt is null then 'MISSING'
       when amount is null then 'INVALID'
       else 'OK' end as verdict
from parsed
order by id
```

## Read the rejected rows

Expect rows 1 and 4 to return OK with numeric values 12.5 and 0. Your client may display a decimal comma or omit trailing zeros. Rows 2, 3 and 5 should return INVALID. Row 6 should return MISSING. Change the fifth sample to 12.5 and expect it to pass. That single change demonstrates why checking the original spelling matters.

The pattern describes the accepted text. D in the format model uses the decimal character specified in the third argument. That choice keeps conversion independent of the session decimal separator. DEFAULT NULL ON CONVERSION ERROR handles conversion failures only. Substituting zero would turn a failure into a permitted price.

## Connect the check to Save

In an APEX Ajax callback receiving x01, replace the sample rows with a single SELECT 1, apex_application.g_x01 FROM dual inside the first CTE. Read the verdict and amount into PL/SQL variables before any update. Return a field error for MISSING or INVALID. For OK, still verify row ownership and version before writing. The query intentionally performs no save.

For a localized editor, define how the client converts local notation into the agreed request format. Blindly replacing commas can turn a grouping mark into a decimal point. If only numeric precision matters, accept equivalent spellings and check the unrounded number instead. On pre-12.2 databases the DEFAULT clause is unavailable. Handle conversion exceptions explicitly in PL/SQL.

[TO_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_NUMBER.html) · [REGEXP_LIKE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Pattern-matching-Conditions.html) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7470361980529332224/)