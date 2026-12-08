قد يحصل التكامل على Access Token بنجاح، ثم ترفضه الـAPI. وقد يقبل تكامل آخر صفحة تسجيل دخول HTML كأنها استجابة إصدار توكن. هذان فشلان مختلفان، وتسميتهما معًا «مشكلة OAuth» تصعّب التشخيص.

استخدمت في منشوري الأصلي على LinkedIn تشبيه كارت الفندق لشرح التوكن. هنا نحول الفكرة إلى خطوة محددة: بناء عقد البروتوكول عند العميل وفحصه قبل إرسال بيانات دخول حقيقية. المثال يستخدم قيمًا افتراضية ولا يرسل أي طلب شبكة، ولا ينشئ عميل ORDS أو يضبط صلاحيات الخادم.

## اختر الهوية قبل كتابة الكود

توثق Oracle استخدام Client Credentials لتطبيق خادم يستطيع حماية السر. هذه هوية التطبيق، وليست هوية الشخص الذي يفتح صفحة APEX. أما المتصفح والتطبيق الأصلي فيحتاجان تصميمًا آخر؛ وتوثق Oracle Authorization Code مع PKCE للعملاء العامين. [دليل اختيار المسار](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)

في هذا المسار نرسل POST ببيانات form-encoded وبمصادقة Basic الخاصة بالعميل. ثم يستخدم طلب الـAPI التوكن الراجع بصيغة Bearer. وترميز Basic ليس تشفيرًا. [مصادقة عميل OAuth](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)

وفي ORDS يكون `oauth/token` مسارًا نسبيًا إلى جذر الـschema المفعلة لـREST. تأكد من ربط الـschema والمسار العام الفعلي؛ لا تفترض أن اسم مستخدم قاعدة البيانات يساوي اسم المسار. [توثيق نقطة إصدار التوكن](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)

## مثال كامل يعمل دون شبكة

المتطلبات: Node.js 22 أو أحدث، بلا باكدجات إضافية. احفظ التالي باسم `ords-token-contract.cjs`. العنوان المنتهي بـ`.test` توضيحي، وبيانات العميل والتوكن في الاستجابة افتراضية بالكامل.

```javascript
const assert = require('node:assert/strict');

function tokenRequest(schemaRoot, clientId, clientSecret) {
  const root = new URL(schemaRoot);
  if (root.protocol !== 'https:' || root.username || root.password ||
      root.search || root.hash || !root.pathname.endsWith('/')) {
    throw new Error('Use a trusted HTTPS schema root ending in /');
  }
  for (const value of [clientId, clientSecret]) {
    if (typeof value !== 'string' || !value) throw new Error('Missing credential');
  }
  const form = value => new URLSearchParams({ v: value }).toString().slice(2);
  const basic = Buffer.from(`${form(clientId)}:${form(clientSecret)}`, 'utf8')
    .toString('base64');
  return {
    url: new URL('oauth/token', root).href,
    method: 'POST',
    headers: {
      Authorization: `Basic ${basic}`,
      'Content-Type': 'application/x-www-form-urlencoded',
      Accept: 'application/json'
    },
    body: new URLSearchParams({ grant_type: 'client_credentials' }).toString()
  };
}

function tokenResponse(status, contentType, text) {
  if (status !== 200) throw new Error(`Token HTTP ${status}`);
  if (contentType.split(';')[0].trim().toLowerCase() !== 'application/json') {
    throw new Error('Expected JSON token response');
  }
  let value;
  try { value = JSON.parse(text); }
  catch { throw new Error('Invalid token JSON'); }
  if (!value || Array.isArray(value) || typeof value !== 'object' ||
      typeof value.access_token !== 'string' ||
      !/^[A-Za-z0-9._~+/-]+=*$/.test(value.access_token) || /\s/.test(value.access_token) ||
      typeof value.token_type !== 'string' ||
      value.token_type.toLowerCase() !== 'bearer' ||
      !Number.isSafeInteger(value.expires_in) || value.expires_in <= 0) {
    throw new Error('Unexpected token contract');
  }
  return { authorization: `Bearer ${value.access_token}`, ttlSeconds: value.expires_in };
}

const root = 'https://api.example.test/ords/lab/';
const request = tokenRequest(root, 'demo:client', 'demo secret+');
assert.equal(request.url, root + 'oauth/token');
assert.equal(request.method, 'POST');
assert.equal(request.body, 'grant_type=client_credentials');
assert.equal(Buffer.from(request.headers.Authorization.slice(6), 'base64').toString(),
  'demo%3Aclient:demo+secret%2B');
assert.throws(() => tokenRequest('http://api.example.test/ords/lab/', 'id', 'secret'));
assert.throws(() => tokenRequest(root.slice(0, -1), 'id', 'secret'));

const fixture = { access_token: 'opaque_demo-token..', token_type: 'bearer', expires_in: 60 };
const parse = value => tokenResponse(200, 'application/json; charset=utf-8', JSON.stringify(value));
assert.deepEqual(parse(fixture), { authorization: 'Bearer opaque_demo-token..', ttlSeconds: 60 });
assert.throws(() => parse({ ...fixture, expires_in: 0 }));
assert.throws(() => parse({ ...fixture, token_type: 'mac' }));
assert.throws(() => parse({ ...fixture, access_token: 'bad' + String.fromCharCode(10) }));
assert.throws(() => parse({ ...fixture, access_token: 'bad\r\nheader' }));
assert.throws(() => tokenResponse(200, 'text/html', '<h1>Login</h1>'));
assert.throws(() => tokenResponse(200, 'application/json', '{'));
assert.throws(() => tokenResponse(401, 'application/json', 'private diagnostic'),
  { message: 'Token HTTP 401' });
console.log('14 assertions passed; no network requests made.');
console.log('POST ' + request.url);
console.log('Authorization: [redacted]; expected fixture lifetime: 60 seconds.');
```

شغّله من مجلد الملف:

```shell
node ords-token-contract.cjs
```

المتوقع: نجاح أربعة عشر فحصًا، ثم عنوان نقطة الإصدار الافتراضية، ثم ملخص يحجب قيمة Authorization ويذكر أن مدة توكن المثال 60 ثانية. نجحت الفحوص الأربعة عشر محليًا؛ لم تُفتح جلسة Oracle ولم يحدث تبادل توكن أو طلب HTTP.

## افهم حدود كل فحص

ترفض فحوص العنوان HTTP وبيانات الدخول داخل الرابط ووجود query أو fragment وغياب الشرطة المائلة الأخيرة. الشرط الأخير مهم لأن حل مسار نسبي بالنسبة لرابط بلا شرطة أخيرة يستبدل آخر جزء من المسار. هذه قواعد إدخال أضيق اخترناها للمثال، وليست سياسة روابط كاملة ولا ادعاء بأن جميع نقاط OAuth تمنع query. في التكامل الفعلي يجب أن تأتي الوجهة المعتمدة من إعداد خادم موثوق؛ HTTPS وحده لا يجعل أي مضيف موثوقًا.

يتضمن فحص Basic نقطتين رأسيتين داخل اسم العميل الافتراضي، ومسافة وعلامة زائد داخل السر الافتراضي. يُرمز كل منهما form-encoding قبل جمعهما وترميز الناتج بـBase64، حسب قواعد مصادقة OAuth بكلمة مرور العميل. يقارن الاختبار الناتج المفكوك محليًا؛ لا تطبع هيدر حقيقي لتشخيص الترميز. [القسم 2.3.1 من RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)

يرفض محلل الاستجابة حالة غير 200 قبل قراءة محتواها، ويقبل JSON مع معامل charset، ويفحص الحقول المستخدمة فعليًا. يشترط `expires_in` عددًا صحيحًا آمنًا موجبًا. هذا عقد محلي ضيق يناسب الاستجابة الافتراضية، وليس ادعاء بأن كل مزود OAuth ملزم بإرجاع هذا الحقل بهذه الصورة. أي عقد آخر مدعوم يحتاج adapter صريحًا، بدل افتراض مدة ساعة من عندنا.

يعامل الكود التوكن كقيمة معتمة: لا يفك JWT، ولا يفترض وجود claims تفصلها نقاط، ولا يستخرج مستخدم APEX. يقبل فحص الصيغة محارف Bearer ويرفض المسافات وفواصل الأسطر قبل إنشاء الهيدر. لكنه لا يثبت أصالة التوكن أو صلاحيته الزمنية أو صلاحياته؛ هذه مهمة خادم المورد. [صيغة Bearer](https://datatracker.ietf.org/doc/html/rfc6750#section-2.1)

## الحصول على التوكن ليس اختبار صلاحية

في ORDS 26.3 توجد واجهات إدارة العميل ضمن `ORDS_SECURITY` أو نظيرتها الإدارية. أُهملت الباكدجتان `OAUTH` و`OAUTH_ADMIN` بدءًا من 24.3 وانتهى دعمهما من 25.3؛ لا تنسخ سكربت تسجيل قديمًا كما هو. [تنبيه دورة الدعم](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/OAUTH-reference.html)

راجع حماية المورد والأدوار المطلوبة مستقلة عن نجاح إصدار التوكن. يوثق المرجع الحالي `ORDS_SECURITY.GRANT_CLIENT_ROLE`؛ والأدوار الممنوحة مباشرة و`p_privilege_names` يخدمان مسارين مختلفين للصلاحيات. خلو قائمة أسماء الامتيازات وحده لا يثبت رفض الوصول. [مرجع ORDS_SECURITY](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/ords_security-pl-sql-package-reference.html)

قبل الاختبار الفعلي، يجهز المسؤول schema معملية مستقلة وendpoint محمية للقراءة فقط ببيانات افتراضية، وعميلًا سريًا بأقل صلاحيات، باستخدام الواجهات المدعومة للإصدار المثبت. احفظ السر في مخزن أسرار على الخادم. هذا المقال لا يثبت شيئًا على قاعدة البيانات ولا يعدلها ولا يمنح وصولًا إليها.

## انتقل من المثال إلى اختبار قبول

في المعمل المجهز بصورة مستقلة، اختبر المورد بلا توكن، ثم بتوكن غير صالح أو منتهي، ثم بعميل صالح تنقصه الصلاحية، ثم بالعميل المقصود. افحص حالة الرد والوصول الفعلي للمورد، لا مجرد إصدار التوكن. وسجّل المنظومة والـproxy المستخدمين لتتمكن من إعادة إنتاج الرد الذي لاحظته.

ما زال adapter HTTP الفعلي يحتاج تحقق شهادة TLS ومهلًا محدودة وسياسة redirect مضبوطة وحدًا لحجم الاستجابة وتشخيصًا يحجب الأسرار. لا تمرر Basic أو Bearer تلقائيًا إلى وجهة تحويل. واحصل على توكن جديد وفق سياسة الانتهاء بدل إعادة إرسال التوكن المرفوض بلا نهاية. ولا تفترض أن هذا المسار يوفر Refresh Token.

إذا أضفت cache، اترك هامشًا للانتهاء ونسق محاولات التجديد المتزامنة؛ ولا تضع التوكن في URL أو تخزين المتصفح لتكامل خادم سري. وتغييرات الأدوار والأسرار تحتاج اختبارات دورة حياة مستقلة. الفحوص الأربعة عشر هنا تثبت بناء الطلب وتحليل الاستجابة بصورة حتمية فقط؛ إنها طبقة أولى مفيدة ذات حدود واضحة.

## المراجع

- [Oracle ORDS 26.3: OAuth flows and token endpoint](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)
- [Oracle ORDS 26.3: ORDS_SECURITY package](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/ords_security-pl-sql-package-reference.html)
- [Oracle: legacy OAUTH package lifecycle](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/OAUTH-reference.html)
- [RFC 6749: client authentication](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)
- [RFC 6750: Bearer header syntax and error semantics](https://datatracker.ietf.org/doc/html/rfc6750)
- [Node.js: assertions](https://nodejs.org/api/assert.html)
- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7506290089006915584/)
