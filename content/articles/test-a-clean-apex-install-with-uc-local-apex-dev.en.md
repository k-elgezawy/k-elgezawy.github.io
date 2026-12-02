“It installs on my development database” can mean “it depends on things I forgot were already there.” An old table, a manually granted privilege or a package left from a previous experiment can hide a gap in an application release.

In my [original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7513244587965014016/), I highlighted uc-local-apex-dev by United Codes and Philipp Hartenfeller as a way to spend less time maintaining a local Oracle APEX environment. One especially useful capability is repeatable clean-install testing. Here is a focused way to use it as release evidence, with a synthetic example and clear limits.

## A local sandbox has a specific purpose

The project packages Oracle Database, APEX and ORDS with development scripts and supports Docker and Podman. Its maintainers explicitly limit the default environment to local development: passwords are stored in plaintext and security settings are relaxed. Keep real customer data and production credentials out of this lab. [Project documentation](https://www.united-codes.com/products/uc-local-apex-dev/docs/).

This article assumes the lab has already been installed using the project's setup guide. The commands below are examples for that disposable local environment. They were not executed against an Oracle instance for this article.

## Know what the test resets

The documented `test-app-install` command creates or clears `UC_TESTINSTALL_1`, installs an application and its supporting objects, and reports object counts, invalid objects and an APEX dependency scan. It therefore changes a dedicated test schema/workspace; it is not a read-only validation command. [Install testing guide](https://www.united-codes.com/products/uc-local-apex-dev/docs/getting-started/install-apps-scripts/).

Use this only where the dedicated test state may be discarded. Treat its name as a scope to verify, not permission to point the scripts at another database. Keep the confirmation prompt while learning the workflow.

Two people or two CI jobs sharing this same test target can interfere with one another. Serialize the tests, or give each job an independently provisioned lab. A clean test environment must also have a clear owner during the run.

## Record the environment before the result

From the checked-out project directory, record its commit and working tree state, then inspect the available command syntax:

```bash
git rev-parse HEAD
git status --short
./local-26ai.sh --help
```

Also record the actual database, APEX and ORDS versions, the application export filename and the test time. The project revision and the APEX version are separate facts. Avoid “latest” as the only version description: a result needs to be tied to the environment that produced it. The wrapper's documented command interface is described in the [command reference](https://www.united-codes.com/products/uc-local-apex-dev/docs/reference/commands/).

## Build a tiny, inspectable installation example

Save this synthetic script as `release/probe.sql`. It defines a table, adds two rows and prints a simple reconciliation query:

```sql
create table demo_install_probe (
    probe_id number primary key,
    label    varchar2(40) not null,
    units    number not null check (units >= 0)
);

insert into demo_install_probe values (1, 'First sample', 3);
insert into demo_install_probe values (2, 'Second sample', 5);
commit;

select count(*) as row_count, sum(units) as total_units
  from demo_install_probe;
```

For a successful first installation, the final query should return `ROW_COUNT = 2` and `TOTAL_UNITS = 8`. These are expected results derived from the two inserts, not results observed from a live Oracle execution.

In the local lab, the corresponding script test is:

```bash
./local-26ai.sh test-script-install ./release/probe.sql
```

The project's `test-script-install` also recreates a clean test target before running the SQL and reports object counts and invalid objects. It does not have the same application dependency-scan result as the application-install path. [Command reference](https://www.united-codes.com/products/uc-local-apex-dev/docs/reference/commands/).

Inspect the script output and the summary together. Confirm the sample table is present and the reconciliation values are correct; do not assume the schema's total object count will be exactly one, since the environment can include other objects.

## Test the actual application artifact

For the next exercise, build a small lab application whose report reads `DEMO_INSTALL_PROBE`. Include the table creation and synthetic seed data in its supporting installation objects, then produce the SQL application export as `release/demo_app.sql`.

Run this as a separate clean-install test:

```bash
./local-26ai.sh test-app-install ./release/demo_app.sql
```

This second test clears the dedicated target again. The table from the earlier script test is not a prerequisite you can silently rely on. The application package must recreate its own required objects, or explicitly document prerequisites that the chosen test setup supplies.

Read the install output, invalid-object list and dependency scan. Then run the installed application, open the report and confirm both sample rows. Exercise one form validation or application action as well. These runtime checks answer questions that a metadata installation summary cannot answer alone.

## Use a deliberate failure to challenge the package

Create a separate experimental export that omits the table installation script. Run that artifact through the same clean-install path, retaining its failure evidence separately from the candidate release. If the application definition imports but its report fails because the table is missing, the overall release test has failed.

Then restore the complete package and repeat. If both variants appear successful, check whether you verified the runtime report and whether your supposedly clean target still contains a dependency. The useful result is a reproducible difference between an incomplete package and the complete one.

A repeated clean installation is not proof that an upgrade script is safe on an existing database. Resetting the target avoids the very historical state that an upgrade must preserve. Design an independent upgrade test with representative synthetic existing data when that is the release question.

## Keep backup scope and upgrade scope explicit

The backup guide explains that `backup-all` selects schemas using password entries in the project's `.env`; its name does not mean a physical backup of everything in Oracle. Verify what your backup covers and test restoration separately. Do not paste that file into a release log or public issue. [Backup documentation](https://www.united-codes.com/products/uc-local-apex-dev/docs/getting-started/backups/).

For this clean-install exercise, the evidence can be compact: project revision, component versions, artifact identity, install output, invalid/dependency findings, and the two runtime observations. An installation pass establishes a useful foundation. Authentication, external services, permissions, performance and existing-data migrations still need their own tests.

## References

- [United Codes: project and local development boundary](https://www.united-codes.com/products/uc-local-apex-dev/docs/)
- [United Codes: testing application and script installs](https://www.united-codes.com/products/uc-local-apex-dev/docs/getting-started/install-apps-scripts/)
- [United Codes: command reference](https://www.united-codes.com/products/uc-local-apex-dev/docs/reference/commands/)
- [United Codes: backup scope](https://www.united-codes.com/products/uc-local-apex-dev/docs/getting-started/backups/)
- [Project repository](https://github.com/United-Codes/uc-local-apex-dev)
