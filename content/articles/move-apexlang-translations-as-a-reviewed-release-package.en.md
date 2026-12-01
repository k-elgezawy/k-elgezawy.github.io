An application can arrive in a test environment with its pages intact and still disappoint the first Arabic-speaking user. The release may contain the application definition but omit the translation repository, or carry translations that no longer match the reviewed labels.

My [original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7533394467475877888/) highlights translation-aware APEXlang exports. The practical question is how to turn that option into release evidence: what should travel together, what can a file check establish, and what still needs a runtime test?

## Identify the translation method first

This guide concerns **Application-Based** translations. APEX also supports a Text-Message Based method; the language selection and rendering paths differ. Confirm the application's Globalization configuration before applying a migration recipe. [Oracle's translation overview](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/understanding-application-translation-and-globalization-support.html).

Do not treat the presence of two language labels in a menu as proof that the application uses the method discussed here. Record the primary language, each intended target language, and the translation method alongside the release.

## What changed in APEX 26.2

Oracle documents that the APEX 26.1 restriction on APEXlang exports for Application-Based translations is removed in 26.2. The repository is exported as `generated-artifacts/translations.sql`; the importer reads it automatically. Oracle explicitly says not to modify files in that generated folder manually. [26.2 changed behavior](https://docs.oracle.com/en/database/oracle/apex/26.2/htmrn/changed-behavior.html).

That means the generated SQL belongs to the release package. Avoid cherry-picking only the readable `.apx` files and assuming that every required part survived. Edit translations through the supported application workflow, then export again.

Oracle also describes language mapping in `application.apx` and translation/component association for both a new installation and replacement import. The App Builder route is Export → APEXlang → Custom Export, with Translation enabled. SQLcl support requires version 26.3; the SQL Developer extension route requires 26.3.0. [Oracle's platform enhancement guide](https://blogs.oracle.com/apex/oracle-apex-26-2-additional-platform-enhancements).

## A concrete release example

Use a disposable development application, illustrated here as application `12345`, with English as its primary language and reviewed Arabic translations. Suppose a page contains the title “Release review” and a button “Approve”, translated as “مراجعة الإصدار” and “اعتماد”. These labels are synthetic acceptance data.

Finish the supported translation preparation and review before export. Including the repository moves its current contents; it does not write missing Arabic text for you.

In SQLcl 26.3, after selecting the authorized development connection, the documented export form becomes:

```text
apex export -applicationid 12345 -exptype APEXLANG -expTranslations -dir "C:/apex-exports"
```

The application ID and directory are examples. This command was not run against an Oracle instance for this article. Check the actual generated application directory; do not assume it is named after the numeric ID. Keep the complete package for the subsequent controlled import.

Choose export settings deliberately. Oracle distinguishes Standard, Runtime, Full and Custom exports; Full can include environment-specific runtime data and is not recommended for source control. “Complete application” and the export type named “Full” are different choices. [Application export documentation](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/exporting-an-application.html).

## Inspect two artifacts without executing them

Save the following as `inspect_translation_export.py`. It uses Python 3.9 or later and reads two expected artifacts. It does not parse APEXlang, interpret SQL, import anything, or establish that a translation is complete.

```python
from pathlib import Path
import hashlib
import json
import sys

root = Path(sys.argv[1]).resolve(strict=True)
if not root.is_dir():
    raise SystemExit("Choose an extracted application directory")

expected = [root / "application.apx",
            root / "generated-artifacts" / "translations.sql"]
manifest = []
for path in expected:
    resolved = path.resolve(strict=True)
    if not resolved.is_relative_to(root):
        raise SystemExit("Artifact resolves outside the export directory")
    if not resolved.is_file():
        raise SystemExit("Expected an artifact file")
    data = resolved.read_bytes()
    if not data:
        raise SystemExit("Required artifact is empty")
    manifest.append({
        "path": path.relative_to(root).as_posix(),
        "bytes": len(data),
        "sha256": hashlib.sha256(data).hexdigest()
    })
print(json.dumps(manifest, indent=2))
```

Run it against the **extracted application directory**, not the parent export collection:

```text
python inspect_translation_export.py "C:/apex-exports/release-demo"
```

The expected output is a two-element JSON list: relative path, nonzero byte count and SHA-256 for each file. Save the output outside the export directory with your private release evidence. Compare it after copying the package to detect changes in these two files. A hash is useful only against a trusted earlier value; it is not a signature or a check of translation meaning. This two-file inspection is not a whole-package integrity manifest.

The script was checked locally using simplified synthetic files: both nonempty files produced two records, an empty translation artifact failed, and a missing artifact failed. Those fixtures were not valid APEX exports, so these checks do not validate Oracle import behavior. No Oracle connection was used.

## Acceptance checks that file hashes cannot replace

In a controlled test workspace, review the target application identity, owner and release package before import. Then perform the application's supported translation publication steps as applicable and run the application in each target language.

For the synthetic example, confirm that the English title/button remain “Release review”/“Approve”, and that Arabic shows “مراجعة الإصدار”/“اعتماد”. Check direction, button placement and a validation message as separate observations. Test an explicitly selected language; do not rely solely on the browser's preferred language.

Repeat the exercise for two release paths: a new application installation and a replacement of the existing test application. Record target identity, versions, package reference and observed labels. A successful import message alone does not prove that a user receives the intended language.

If a label is stale, work backward through the evidence: was the translation reviewed before export, did the expected artifacts travel, was the intended package imported, and is the runtime selecting the intended language? Keep generated files intact while diagnosing the cause.

## Keep migration and translation authoring separate

Use this route when the release contains an Application-Based multilingual application and the toolchain supports the documented export. Keep XLIFF review and translation publication in the authoring workflow; use the export package and acceptance record to govern movement between environments.

The useful release artifact is not just a file with Arabic inside it. It is a reviewed application package plus evidence that the intended language still works at the destination.

## References

- [Oracle: APEX 26.2 platform enhancements](https://blogs.oracle.com/apex/oracle-apex-26-2-additional-platform-enhancements)
- [Oracle: changed behavior in APEX 26.2](https://docs.oracle.com/en/database/oracle/apex/26.2/htmrn/changed-behavior.html)
- [Oracle: exporting an application](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/exporting-an-application.html)
- [Oracle: application translation and globalization](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/understanding-application-translation-and-globalization-support.html)
