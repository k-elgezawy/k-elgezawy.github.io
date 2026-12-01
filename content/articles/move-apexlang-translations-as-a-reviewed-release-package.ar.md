قد يصل التطبيق إلى بيئة الاختبار بصفحاته كاملة، ثم يفاجأ أول مستخدم عربي بأن النصوص غير صحيحة. قد تحمل الحزمة تعريف التطبيق دون مستودع الترجمة، أو تحمل ترجمة لم تعد تطابق العناوين التي راجعها الفريق.

في [بوستي الأصلي على LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533394467475877888/) أشرت إلى تصدير APEXlang مع الترجمات. السؤال العملي هو كيف نحول هذا الخيار إلى دليل على سلامة الإصدار: ما الأجزاء التي يجب أن تنتقل معًا؟ وماذا يثبت فحص الملفات؟ وما الذي يحتاج اختبار تشغيل؟

## حدد طريقة الترجمة أولًا

هذا الدليل يخص ترجمة **Application-Based**. تدعم APEX كذلك طريقة Text-Message Based، وتختلف طريقة اختيار اللغة وعرض التطبيق بينهما. راجع إعدادات Globalization قبل تطبيق خطوات النقل. [نظرة Oracle العامة على الترجمة](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/understanding-application-translation-and-globalization-support.html).

وجود اسمَي لغتين في قائمة لا يثبت أن التطبيق يستخدم الطريقة المقصودة هنا. سجّل اللغة الأساسية واللغات المستهدفة وطريقة الترجمة ضمن معلومات الإصدار.

## ما الذي تغير في APEX 26.2؟

توثق Oracle إزالة قيد APEX 26.1 الذي كان يمنع تصدير تطبيقات Application-Based بالصيغة APEXlang. يُصدَّر المستودع في `generated-artifacts/translations.sql` ويقرأه الاستيراد تلقائيًا. وتوضح Oracle أن ملفات المجلد المولّد لا تُعدَّل يدويًا. [تغيّر السلوك في 26.2](https://docs.oracle.com/en/database/oracle/apex/26.2/htmrn/changed-behavior.html).

إذًا ملف SQL المولّد جزء من حزمة الإصدار. لا تنتقِ ملفات `.apx` المقروءة وحدها وتفترض بقاء كل الأجزاء المطلوبة. عدّل الترجمة من المسار المدعوم داخل التطبيق ثم أعد التصدير.

تشرح Oracle كذلك وجود ربط اللغات في `application.apx` وربط الترجمات بالمكونات عند تثبيت تطبيق جديد وعند الاستيراد البديل. في App Builder افتح Export ثم APEXlang ثم Custom Export وفعّل Translation. يحتاج مسار SQLcl إلى 26.3، ومسار إضافة SQL Developer إلى 26.3.0. [دليل تحسينات المنصة من Oracle](https://blogs.oracle.com/apex/oracle-apex-26-2-additional-platform-enhancements).

## مثال إصدار محدد

استخدم تطبيق تطوير قابلًا للاستغناء عنه، نرمز له هنا بالرقم `12345`، لغته الأساسية الإنجليزية وله ترجمة عربية مُراجَعة. افترض أن فيه عنوان صفحة “Release review” وزرًا “Approve”، وترجمتهما “مراجعة الإصدار” و“اعتماد”. هذه نصوص افتراضية لاختبار القبول.

أكمل تجهيز الترجمة ومراجعتها بالمسار المدعوم قبل التصدير. تضمين المستودع ينقل محتواه الحالي، ولا يكتب النص العربي الناقص بدلًا منك.

في SQLcl 26.3، بعد اختيار اتصال التطوير المصرح به، تصبح صيغة التصدير الموثقة:

```text
apex export -applicationid 12345 -exptype APEXLANG -expTranslations -dir "C:/apex-exports"
```

رقم التطبيق والمجلد أمثلة. لم يُنفذ هذا الأمر على Oracle لهذا المقال. راجع اسم مجلد التطبيق الناتج فعليًا، ولا تفترض أنه يحمل رقم التطبيق. احتفظ بالحزمة كاملة للاستيراد الخاضع للمراجعة لاحقًا.

اختر إعدادات التصدير عمدًا. تميز Oracle بين Standard وRuntime وFull وCustom؛ وقد يحتوي Full على بيانات تشغيل خاصة بالبيئة، ولذلك لا توصي به للتحكم في الإصدارات. عبارة «التطبيق كاملًا» تختلف عن نوع التصدير المسمى Full. [توثيق تصدير التطبيقات](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/exporting-an-application.html).

## افحص ملفين دون تنفيذهما

احفظ الكود التالي باسم `inspect_translation_export.py`. يحتاج Python 3.9 أو أحدث ويقرأ ملفين متوقعين. لا يحلل APEXlang ولا يفسر SQL ولا يستورد شيئًا ولا يثبت اكتمال الترجمة.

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

نفذه على **مجلد التطبيق بعد فك الضغط**، وليس المجلد الأب الذي يجمع عدة صادرات:

```text
python inspect_translation_export.py "C:/apex-exports/release-demo"
```

الناتج المتوقع قائمة JSON من عنصرين، لكل ملف مساره النسبي وعدد بايتات أكبر من صفر وبصمة SHA-256. احفظ الناتج خارج مجلد التصدير مع أدلة الإصدار الخاصة. قارنه بعد نسخ الحزمة لاكتشاف التغير في هذين الملفين. البصمة تفيد عند مقارنتها بقيمة سابقة موثوقة؛ ليست توقيعًا رقميًا ولا فحصًا لمعنى الترجمة. وهذا الفحص لملفين ليس بيان سلامة شاملًا لكل الحزمة.

فُحص السكربت محليًا بملفات افتراضية مبسطة: أنتج وجود الملفين غير الفارغين سجلين، وفشل عند فراغ ملف الترجمة أو غيابه. هذه الملفات ليست صادرات APEX صالحة، فلا تثبت الاختبارات سلوك الاستيراد في Oracle. لم يُستخدم أي اتصال Oracle.

## اختبارات قبول لا تعوضها بصمات الملفات

في مساحة عمل اختبار خاضعة للمراجعة، راجع هوية التطبيق المستهدف ومالكه وحزمة الإصدار قبل الاستيراد. ثم نفذ خطوات نشر الترجمة المدعومة حسب حالة التطبيق وشغله بكل لغة مستهدفة.

في المثال الافتراضي، تحقق أن العنوان والزر بالإنجليزية هما “Release review” و“Approve”، وأن العربية تعرض “مراجعة الإصدار” و“اعتماد”. افحص الاتجاه وموضع الزر ورسالة تحقق كملاحظات منفصلة. اختبر لغة مختارة صراحة، ولا تعتمد فقط على تفضيلات لغة المتصفح.

كرر التجربة لمسارين: تثبيت تطبيق جديد، واستبدال تطبيق الاختبار الموجود. سجّل هوية الهدف والإصدارات ومرجع الحزمة والنصوص التي ظهرت. رسالة نجاح الاستيراد وحدها لا تثبت أن المستخدم يرى اللغة المطلوبة.

لو ظهر نص قديم، ارجع عبر الأدلة: هل روجعت ترجمته قبل التصدير؟ وهل انتقلت الملفات المطلوبة؟ وهل استُوردت الحزمة المقصودة؟ وهل التشغيل يختار اللغة الصحيحة؟ احتفظ بالملفات المولّدة كما هي أثناء تشخيص السبب.

## افصل النقل عن تأليف الترجمة

اختر هذا المسار عندما يتضمن الإصدار تطبيقًا متعدد اللغات بطريقة Application-Based، وتدعم الأدوات صيغة التصدير الموثقة. أبق مراجعة XLIFF ونشر الترجمة ضمن تجهيز المحتوى، واستخدم حزمة التصدير وسجل القبول لضبط انتقاله بين البيئات.

الجزء المفيد من الإصدار ليس مجرد ملف يحتوي العربية، بل حزمة تطبيق مُراجَعة ودليل على أن اللغة المقصودة تعمل في الوجهة.

## المراجع

- [Oracle: APEX 26.2 platform enhancements](https://blogs.oracle.com/apex/oracle-apex-26-2-additional-platform-enhancements)
- [Oracle: changed behavior in APEX 26.2](https://docs.oracle.com/en/database/oracle/apex/26.2/htmrn/changed-behavior.html)
- [Oracle: exporting an application](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/exporting-an-application.html)
- [Oracle: application translation and globalization](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/understanding-application-translation-and-globalization-support.html)
