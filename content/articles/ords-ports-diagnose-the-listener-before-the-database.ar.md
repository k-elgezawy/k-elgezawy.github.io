قد يحل نقل ORDS من المنفذ 8080 إلى 9090 تعارضًا محليًا، ومع ذلك يظل المتصفح عاجزًا عن الوصول للتطبيق. المنفذ جزء واحد من المسار؛ يجب أن تتوافق معه واجهة الاستماع والبروتوكول ومسار الخدمة وأي Reverse Proxy موجود.

يوسّع هذا الدليل [بوستي الأصلي عن منافذ ORDS](https://www.linkedin.com/feed/update/urn:li:activity:7506284018951192576/) إلى معمل تشخيص صغير. أوامر ORDS والشبكة أمثلة لم تُنفذ على بيئة Oracle لهذا المقال. أما تمرين تحليل الروابط الأخير فنُفذ محليًا دون أي اتصال شبكي.

## افصل بين ثلاثة اتصالات

في تصميم افتراضي، يتصل المتصفح بـ`https://app.example/ords/` على المنفذ 443. قد يمرر Reverse Proxy الطلب إلى مستمع HTTP الخاص بـORDS على 9090. ثم يستخدم ORDS اتصال قاعدة بيانات مستقل الإعداد، ربما على 1521. هذه ثلاثة اتصالات، وليست ثلاثة أسماء لنفس المنفذ.

البروتوكول مهم: الرابط `http://app.example/ords/` يفترض المنفذ 80، ولا يتحول إلى HTTPS لمجرد أن السيرفر للإنتاج. والجزء `/ords/` مسار وليس منفذ TCP. تغيير مستمع HTTP لا يتطلب تغيير مستمع قاعدة البيانات.

## ابدأ بإعداد Standalone معزول

يستخدم المثال التالي Windows PowerShell وإعدادات CLI الموثقة في ORDS 26.3. يفترض وجود ORDS في PATH وتهيئة معمل محلي مستقلة تتصل بالفعل بقاعدة تطوير تخصك ويمكن الاستغناء عنها. ليس سكربت تثبيت. افصل التهيئة عن أي مثيل مشترك أو إنتاجي، واحفظ إعداداتها السابقة قبل تعديلها.

استخدم معملًا مجهزًا بـHTTP فقط لهذا التمرين؛ إعدادات HTTPS وProxy الموجودة تحتاج مراجعة مستقلة. أوقف عملية ORDS السابقة الخاصة بالمعمل بطريقة الإيقاف المعتادة قبل تغيير المستمع. ثم نفّذ:

```powershell
$ordsLabConfig = 'C:\labs\ords-ports\config'
if (-not (Test-Path -LiteralPath $ordsLabConfig -PathType Container)) {
    throw 'Use an existing, separately provisioned local lab configuration.'
}
ords --config $ordsLabConfig config set standalone.binds 127.0.0.1
if ($LASTEXITCODE -ne 0) { throw 'Bind configuration failed.' }
ords --config $ordsLabConfig config set standalone.http.port 9090
if ($LASTEXITCODE -ne 0) { throw 'Port configuration failed.' }
ords --config $ordsLabConfig config set standalone.context.path /ords
if ($LASTEXITCODE -ne 0) { throw 'Context configuration failed.' }
ords --config $ordsLabConfig config list
if ($LASTEXITCODE -ne 0) { throw 'Configuration review failed.' }
ords --config $ordsLabConfig serve
```

الهدف هو الاستماع على `127.0.0.1:9090` بمسار `/ords`. تبقى نافذة الطرفية مشغولة أثناء التشغيل. راجع مخرجات بدء الخدمة بجوار قائمة الإعدادات. الخصائص `standalone.binds` و`standalone.http.port` و`standalone.context.path` عامة لهذه التهيئة، وليست خاصة بتطبيق APEX واحد. [مرجع إعدادات Oracle](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html).

توثق Oracle عنوان استماع افتراضيًا `0.0.0.0` يغطي كل واجهات IPv4؛ اخترنا loopback عمدًا للمعمل. لا يستطيع جهاز آخر الوصول لهذا السيرفر باستعمال `127.0.0.1` الخاص به. وبالمثل، loopback داخل حاوية يشير لتلك الحاوية، ولا يشير تلقائيًا للجهاز المضيف.

إعدادات المستمع الخاصة بـStandalone لا تضبط Connectors في Tomcat أو WebLogic. حدد طريقة النشر قبل تعديل الإعداد. [دليل نشر Oracle](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/deploying-and-monitoring-oracle-rest-data-services.html).

## تحقق من المستمع قبل اختبار التطبيق

في نافذة PowerShell ثانية على جهاز المعمل نفسه:

```powershell
Get-NetTCPConnection -LocalPort 9090 -State Listen |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

ابحث عن العنوان والمنفذ المتوقعين وحالة `Listen`. يحدد `OwningProcess` العملية التي تراجعها؛ ليس كل مستمع على 9090 هو ORDS. إذا لم يظهر كائن مطابق، افحص أخطاء البدء والعنوان والمنفذ الفعليين. خطأ الصلاحيات أو غياب الأمر نفسه نتيجة مختلفة عن عدم وجود مستمع. [مرجع Microsoft](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection?view=windowsserver2025-ps).

إذا احتل برنامج آخر العنوان والمنفذ، اختر منفذًا غير مستخدم للمعمل أو أوقف فقط عملية المعمل التي تعرف هويتها. تغيير بيانات دخول قاعدة البيانات أو تكبير Connection Pool أو إعادة بناء صفحة APEX لن يحل تعارض Socket الاستماع.

## افحص رد HTTP بعد ذلك

على Windows استخدم `curl.exe` صراحةً حتى لا يختار Windows PowerShell أمرًا مختلفًا بسبب الاسم المستعار `curl`:

```powershell
curl.exe --noproxy "*" --connect-timeout 3 --max-time 10 --silent --show-error --dump-header - --output NUL http://127.0.0.1:9090/ords/
```

يرسل الأمر GET إلى المعمل المحلي فقط، ويعرض ترويسات الرد ويتجاهل محتواه مع مهلات محدودة. يمنع `--noproxy "*"` هذا الفحص المحلي من المرور عبر Proxy محدد في متغيرات البيئة، دون تعديل إعداد Proxy للنظام. لا يتبع الأمر التحويلات عمدًا؛ راجع `Location` إن ظهر. [مرجع خيارات curl](https://curl.se/docs/manpage.html).

قد يكون 301 أو302 تحويلًا لمدخل التطبيق؛ وقد يشير 404 لمسار خدمة أو مورد غير صحيح، و503 إلى جهة خلفية غير متاحة. الرد يثبت أن خادم HTTP أجاب، ولا يثبت أنه مثيل ORDS المقصود أو أن التطبيق وقاعدة البيانات سليمَان. طابقه مع العملية المالكة للمستمع وسجلات بدء ORDS والوصول، ثم اختبر مسار تطبيق معلوم في المعمل. فشل اتصال TCP يقع قبل قرارات HTTP هذه.

إذا ظهرت صفحة دخول APEX دون التنسيق المتوقع، افحص الملفات الثابتة بصورة مستقلة. توثق Oracle الخاصية `standalone.static.path` لمجلد صور إصدار APEX المطابق، ومسارًا مستقلًا للملفات الثابتة يكون عادة `/i`. الوصول إلى `/ords/` لا يثبت وصول طلبات JavaScript وCSS إلى الملفات الصحيحة.

## تمرين كامل بلا شبكة: ما المنفذ الفعلي في الرابط؟

لا تقسّم الرابط عند كل نقطتين؛ البروتوكول وعناوين IPv6 يحتويان نقطتين أيضًا. احفظ المثال باسم `ports.cjs` وشغّل `node ports.cjs`. يستخدم محلل WHATWG URL ودوال تحقق مدمجة في Node، ولا يتصل بأي عنوان مذكور.

```javascript
const assert = require('node:assert/strict');
const { URL } = require('node:url');

const cases = [
  ['http://localhost:9090/ords/', 9090],
  ['http://localhost/ords/', 80],
  ['https://app.example/ords/', 443],
  ['https://app.example:443/ords/', 443],
  ['http://[::1]:9090/ords/', 9090]
];

const rows = cases.map(([input, expectedPort]) => {
  const u = new URL(input);
  const defaults = { 'http:': 80, 'https:': 443 };
  if (!(u.protocol in defaults)) throw new Error('HTTP(S) only');
  const effectivePort = u.port ? Number(u.port) : defaults[u.protocol];
  assert.equal(effectivePort, expectedPort);
  return {
    input,
    hostname: u.hostname,
    effectivePort,
    path: u.pathname,
    origin: u.origin
  };
});

assert.equal(rows[2].origin, rows[3].origin);
assert.notEqual(rows[0].origin, rows[1].origin);
console.table(rows);
console.log('5 port checks and 2 origin checks passed; no network requests.');
```

المنافذ المتوقعة بالترتيب: 9090 و80 و443 و443 و9090. الرابطان الثالث والرابع لهما نفس origin؛ يُطبّع منفذ HTTPS الافتراضي المكتوب صراحة إلى القيمة الافتراضية. أما أول رابطين فلهما origin مختلف رغم تطابق اسم المضيف. ينتهي التنفيذ برسالة نجاح الفحوص السبعة الموجودة في الكود. [مرجع URL في Node](https://nodejs.org/api/url.html#urlport).

لا يخبرك المحلل بعنوان DNS الفعلي، أو وجود Socket يعمل بـIPv4 أوIPv6، أو نجاح تمرير Proxy للطلب. صحة صياغة الرابط وقابلية الوصول الشبكي فحصان منفصلان.

## افصل المسار العام عن المستمع الداخلي

عند استخدام Reverse Proxy، يتطلب تغيير منفذ الجهة الخلفية مراجعة عنوان upstream وقابلية الوصول ومسار Health Check. افحص التحويلات بحثًا عن اسم مضيف أو منفذ أو بروتوكول داخلي ظهر للمستخدم دون قصد. إذا كان Proxy وORDS على جهازين مختلفين، فلن يصل Proxy إلى مستمع loopback على جهاز ORDS؛ استخدم تصميم شبكة مقيدًا ومدروسًا بدل نسخ إعداد المعمل المحلي كما هو.

تحتاج هذه الحدود أيضًا إلى التعامل الصحيح مع TLS وبيانات التمرير الموثوقة. ترويسة forwarded يرسلها عميل عشوائي ليست دليلًا على أن الطلب الأصلي جاء عبر HTTPS. إعداد Proxy إنتاجي كامل يعتمد على حدود الثقة الخاصة بتلك البيئة، ويتجاوز هذا المعمل المحلي.

ترتيب التشخيص العملي: الرابط والبروتوكول، ثم العملية المستمعة، ثم رد HTTP، وأخيرًا سلوك التطبيق وقاعدة البيانات. سجّل إصدار ORDS ومجلد التهيئة وأمر البدء مع النتيجة؛ صحة ملف إعداد لا تثبت أن العملية العاملة استخدمته. نقل المنفذ تعديل توجيه، وليس بديلًا عن المصادقة أو الصلاحيات أو حماية الاتصال.

## المراجع

- [Oracle ORDS 26.3: standalone settings and their scope](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html)
- [Oracle ORDS 26.3: serve commands and deployment models](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/deploying-and-monitoring-oracle-rest-data-services.html)
- [Microsoft: Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection?view=windowsserver2025-ps)
- [curl: command-line options](https://curl.se/docs/manpage.html)
- [Node.js: URL port and origin](https://nodejs.org/api/url.html#urlport)
- [Original LinkedIn post by Karim El-Gezawy](https://www.linkedin.com/feed/update/urn:li:activity:7506284018951192576/)
