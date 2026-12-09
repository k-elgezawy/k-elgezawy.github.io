“Sign in with Google” can work perfectly while your application links the person to the wrong local account. The risky step is often the mapping after authentication: treating a changeable email address as a permanent account key, or automatically granting access to every successful sign-in.

This expands my original LinkedIn post about Google authentication in Oracle APEX. The focus here is a reviewable sign-in design and a complete synthetic SQL exercise. It does not register a Google application, change a live authentication scheme or claim a completed login test.

## Start with the supported integration

For an APEX 26.2 lab, use Shared Components → Authentication Schemes → Create → Social Sign-In; select Google and the credential store holding the provider client ID and secret. Set Scope to `email,profile` if needed; APEX adds `openid`. A documented Username expression is `#sub# (#APEX_AUTH_NAME#)`; preserve case. Register the exact public callback URL with the provider. Oracle's example is `https://www.example.com/apex/apex_authentication.callback`, with `callback2` as another documented option. Confirm your deployment path rather than copying that example. [Oracle setup reference](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/social-sign-in.html)

Keep the secret server-side, separate development and production registrations, and check the provider's current consent and test-user requirements. A successful redirect is only one acceptance check. This built-in route is an alternative to implementing the custom flow mentioned in my original post.

## Choose a stable identity key

Google documents `sub` as the stable account identifier; email can change and should not be the account-linking key. An email-domain suffix is also not a Google Workspace membership test: Google documents the `hd` claim for that purpose. [Google's identity guidance](https://developers.google.com/identity/openid-connect/openid-connect)

Across providers, retain issuer plus subject as the identity key. OpenID Connect defines this combination as the stable identifier, while values such as email and preferred username do not offer the same guarantee. Preserve the subject exactly. [OpenID Connect claim stability](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)

Choose a trusted internal provider identifier at your validated integration boundary. Google documents two issuer spellings; any mapping to a canonical provider value must be explicit and provider-specific. Do not normalize arbitrary issuer URLs into an accepted provider. Do not accept issuer, subject or roles from a page item as proof of identity.

## A complete mapping exercise

Run this single query in an Oracle Database 19c or later development SQL editor. It reads synthetic rows from `DUAL`, creates no tables and changes no business data. The `demo-sub-*` values are invented identifiers, not real Google accounts or tokens.

The samples represent identity attributes **after** a trusted authentication component has validated them. The query itself does not validate an ID token, contact Google or establish an APEX session.

```sql
with identity_map (issuer, subject_key, local_user_id, enabled) as (
  select 'https://accounts.google.com', 'demo-sub-a', 101, 'Y' from dual
  union all
  select 'https://accounts.google.com', 'demo-sub-b', 202, 'N' from dual
), identity_samples (case_id, issuer, subject_key, email) as (
  select 1, 'https://accounts.google.com', 'demo-sub-a',
         'old@example.test' from dual
  union all
  select 2, 'https://accounts.google.com', 'demo-sub-a',
         'new@example.test' from dual
  union all
  select 3, 'https://accounts.google.com', 'demo-sub-b',
         'new@example.test' from dual
  union all
  select 4, 'https://other.example.test', 'demo-sub-a',
         'new@example.test' from dual
  union all
  select 5, 'https://accounts.google.com', 'demo-sub-c',
         'new@example.test' from dual
)
select s.case_id,
       s.email,
       m.local_user_id,
       case when m.enabled = 'Y' then 'ALLOW'
            else 'DENY' end as account_gate
  from identity_samples s
  left join identity_map m
    on m.issuer = s.issuer
   and m.subject_key = s.subject_key
 order by s.case_id;
```

Expected rows, ordered by `CASE_ID`:

- 1: `old@example.test`, local user 101, `ALLOW`.
- 2: `new@example.test`, local user 101, `ALLOW`.
- 3: `new@example.test`, local user 202, `DENY`.
- 4: `new@example.test`, null local user, `DENY`.
- 5: `new@example.test`, null local user, `DENY`.

Cases 1 and 2 model the same subject before and after an email change. Case 3 has the same email as case 2 but a different, disabled local account. Case 4 deliberately changes the issuer while keeping the subject text. Case 5 has an unregistered subject. None should borrow another person's permissions through matching email text.

The `LEFT JOIN` keeps unrecognized identities visible for the deny decision. Moving `m.enabled = 'Y'` into a WHERE filter would hide the rejected cases rather than show the complete result. [Oracle join reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html)

## Verify the result and challenge the join

Check that five rows return: exactly two `ALLOW` and three `DENY`, with both email snapshots still linked to 101. In a disposable copy of the query, remove only the issuer condition. Case 4 should incorrectly map to 101 and become `ALLOW`; that deliberate defect demonstrates why the provider is part of the key. Restore the condition afterward.

The expected row tuples and the deliberate broken-join result were checked separately in an in-memory SQLite exercise with a one-row `DUAL` stand-in. The Oracle SQL and the APEX/Google login were **not** executed. That local relational check is not an Oracle compatibility or authentication test.

## Connect the model to application authorization

`ALLOW` here means only “this identity maps to an enabled local account.” It is not permission to view every record, approve a request or administer the application. Apply server-side authorization at the relevant application components and business operations, with record access checked independently.

In a real registry, enforce a unique non-null provider/subject pair and a valid local-user reference. Choose comparison semantics that preserve the identifier's case; test the actual column collation. Keep profile fields separate from identity keys. More than one external identity may deliberately map to one local account, but linking them requires a controlled, verified process; a matching email alone is insufficient.

Because the example username includes the scheme name, review account mappings before renaming that scheme.

## Acceptance cases beyond the happy path

Test an approved account, an unknown account, a locally disabled account and an account whose profile email changed. Also test callback mismatch, cancelled consent, expired application session and sign-out behavior. Confirm direct access to a protected page and operation is denied when local authorization fails.

Use the supported authentication component for protocol validation; decoding a JWT payload is not validation. Signing out of APEX and signing out of the provider are separate behaviors to verify. Request only profile attributes needed by the application, and keep tokens and secrets out of browser code, screenshots and diagnostic logs. A reliable integration keeps provider authentication, local account linking and business permissions independently testable.

## References

- [Oracle APEX 26.2: Social Sign-In](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/social-sign-in.html)
- [Google: OpenID Connect and identity claims](https://developers.google.com/identity/openid-connect/openid-connect)
- [OpenID Connect Core: claim stability](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)
- [Oracle Database 19c: joins](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html)
- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7473134843032289281/)
