An email can have a valid message ID and still never reach an inbox. An attachment can also be missing even though the code that creates the message succeeds. A useful implementation distinguishes **composition, queueing, SMTP handoff and recipient delivery**.

This extends [my original post about APEX email attachments](https://www.linkedin.com/feed/update/urn:li:activity:7459482488831365120/) into a small, inspectable exercise. The example targets the **Oracle APEX 26.2 API** and uses synthetic CSV data. The PL/SQL and mail delivery were **not executed against Oracle**; the expected CSV fixture was checked separately offline.

## Prepare a mail laboratory

Use a dedicated APEX workspace named `MAIL_LAB`, with its parsing schema mapped to that workspace. An administrator must configure the instance mail service and the required network access. Use an approved sender and a recipient mailbox you control. Replace the two `example.com` addresses before running; they are placeholders, not a delivery test. See [Oracle's application email setup](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/sending-email-from-an-application.html).

For an Autonomous Database deployment using OCI Email Delivery, follow its [specific configuration guide](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-send-email.html), including approved senders and applicable service limits. Do not copy SMTP credentials into application code. Keep the configured security and sending limits in place.

Run the following as a **SQLcl script in that isolated workspace-mapped schema**, with no unrelated uncommitted work. Outside an APEX request, `APEX_UTIL.SET_WORKSPACE` establishes the workspace context. This is not a Page Designer process: omit SQLcl commands and let the application's transaction policy own commits when adapting it to a page. Oracle describes the [outside-application context requirements](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/APEX_MAIL.html).

## A complete message with a generated attachment

The declared `CLOB` selects the text attachment overload. A small generated CSV needs no uploaded file, application table, template or temporary LOB management. The same `l_mail_id` connects the attachment to the message. Oracle documents the [SEND function](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/SEND-Function-Signature-1.html) and the [CLOB attachment overload](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/ADD_ATTACHMENT-Procedure-Signature-2.html).

```sql
set serveroutput on
declare
  l_mail_id number;
  l_csv clob := 'item_id,qty' || chr(13) || chr(10)
             || '101,2' || chr(13) || chr(10)
             || '102,3' || chr(13) || chr(10);
begin
  apex_util.set_workspace(p_workspace => 'MAIL_LAB');
  l_mail_id := apex_mail.send(
    p_to   => 'recipient@example.com',
    p_from => 'sender@example.com',
    p_subj => 'Attachment lab: two items',
    p_body => 'The attached CSV contains two synthetic items.');
  apex_mail.add_attachment(
    p_mail_id    => l_mail_id,
    p_attachment => l_csv,
    p_filename   => 'items.csv',
    p_mime_type  => 'text/csv');
  commit;
  dbms_output.put_line('QUEUED_MAIL_ID=' || l_mail_id);
end;
/
```

The script deliberately commits **after** composing the message and adding its attachment. The commit belongs to this standalone mail-only exercise; embedding it in a reusable business package could also commit the caller's other changes. A successful run is expected to print `QUEUED_MAIL_ID=` followed by the generated numeric identifier. Its actual value is environment dependent.

## Verify three different outcomes

First, inspect the message in the APEX mail queue or mail log in the correct workspace/administrative context. Locate this test by its subject and recipient, and retain the returned identifier for correlation. A background sender may already have processed it, so absence from the queue alone is not failure. Oracle installs the `ORACLE_APEX_MAIL_QUEUE` background job; see [APEX_MAIL](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/APEX_MAIL.html).

Second, inspect SMTP handoff independently. `APEX_MAIL_LOG` records successfully submitted messages. That is evidence of submission to the gateway, not proof that a person received or opened the message. If approved for your isolated test environment, a mail operator can request queue processing with this separate SQLcl block:

```sql
begin
  apex_mail.push_queue;
end;
/
```

`PUSH_QUEUE` processes queued mail, **not just the ID from this example**. Its legacy hostname and port arguments are ignored; instance configuration controls the gateway. Avoid using it as a per-click delivery guarantee. See [Oracle's PUSH_QUEUE reference](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/PUSH_QUEUE-Procedure.html).

Third, check the controlled inbox, including spam handling, and open `items.csv`. The expected logical content is:

```text
item_id,qty
101,2
102,3
```

There must be one header, two data rows, item IDs 101 and 102, and a quantity total of 5. The fixture uses CRLF row endings, including a final CRLF. Compare the received file's content, not merely its name. This verifies the small ASCII fixture; it does not establish encoding behavior for every character set or mail client.

## Failures worth testing before release

- **Binary file treated as text:** use a `BLOB` variable for PDF/image bytes and the [BLOB overload](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/ADD_ATTACHMENT-Procedure-Signature-1.html); changing only the MIME type does not turn CSV into an Excel workbook. If loading an existing file, resolve exactly the intended file and validate access before composing the message. A zero-row attachment loop must not silently mean “send without the required document.”
- **Body grows into one long line:** Oracle's SEND documentation imposes a 1,000-character line constraint. Insert suitable line breaks in text and HTML bodies; the sample body is intentionally short. If using both `p_body` and `p_body_html`, keep their types consistent. See [SEND usage notes](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/SEND-Function-Signature-1.html).
- **Connection validation succeeds but mail is absent:** an administrator's [VALIDATE_EMAIL_CONFIG](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/VALIDATE_EMAIL_CONFIG-Procedure.html) checks connectivity and raises configuration-related errors. It does not validate your CSV, recipient authorization or inbox placement. Check these separately.
- **User retries after a timeout:** calling `SEND` again creates another message. Preserve the first outcome and inspect it before resending. For business notifications, design a separate notification/outbox record keyed by the business event and recipient; define retry and duplicate-handling rules. This example does not implement exactly-once delivery.

A production adaptation also needs recipient authorization, attachment size policy, operational monitoring and controlled retries. Start with the small fixture, verify each boundary, then substitute an authorized document source. A returned ID is the beginning of that evidence chain.
