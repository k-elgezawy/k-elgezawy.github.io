قد يعمل «تسجيل الدخول بحساب Google» بنجاح كامل، بينما يربط التطبيق الشخص بحساب محلي خاطئ. الخطوة الخطرة كثيرًا ما تكون الربط بعد المصادقة: التعامل مع بريد قابل للتغيير كمفتاح دائم، أو السماح لكل من نجح تسجيل دخوله بالوصول.

هذا توسع في منشوري الأصلي على LinkedIn عن Google Authentication داخل Oracle APEX. التركيز هنا على تصميم قابل للمراجعة ومثال SQL كامل ببيانات افتراضية. لا يسجل المقال تطبيقًا لدى Google ولا يغير نظام دخول فعليًا ولا يدّعي تنفيذ اختبار دخول مكتمل.

## ابدأ بالتكامل المدعوم

في معمل APEX 26.2 انتقل إلى Shared Components → Authentication Schemes → Create → Social Sign-In، واختر Google ومخزن بيانات العميل وسره. استخدم Scope بقيمة `email,profile` عند الحاجة؛ يضيف APEX قيمة `openid`. من تعبيرات Username الموثقة `#sub# (#APEX_AUTH_NAME#)`، مع الحفاظ على الحالة. سجل رابط callback العام المطابق لدى المزود. مثال Oracle هو `https://www.example.com/apex/apex_authentication.callback`، ويوجد بديل موثق `callback2`. تحقق من مسار بيئتك قبل نسخه. [مرجع الإعداد](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/social-sign-in.html)

احتفظ بالسر على الخادم، وافصل تسجيلات التطوير عن الإنتاج، وراجع متطلبات موافقة المستخدم وحسابات الاختبار الحالية لدى المزود. نجاح التحويل فحص قبول واحد فقط. هذا المسار الجاهز بديل لتنفيذ المسار المخصص المذكور في منشوري الأصلي.

## اختر مفتاح هوية ثابتًا

توثق Google قيمة `sub` كمعرف الحساب الثابت؛ يمكن تغيير البريد ولا يصلح مفتاحًا لربط الحساب. كما أن لاحقة نطاق البريد ليست اختبار عضوية Google Workspace؛ توثق Google استخدام `hd` لهذا الغرض. [دليل هوية Google](https://developers.google.com/identity/openid-connect/openid-connect)

وعند تعدد المزودين، احتفظ بالمصدر issuer مع subject كمفتاح للهوية. يعرّف OpenID Connect هذا الزوج كمعرف ثابت، بينما لا يضمن ذلك للبريد أو اسم المستخدم المفضل. حافظ على subject كما ورد تمامًا. [ثبات claims في OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)

اختر معرف مزود داخليًا موثوقًا عند حد التكامل الذي تحقق من الهوية. توثق Google صيغتين للـissuer؛ وأي تحويل إلى قيمة موحدة يجب أن يكون صريحًا وخاصًا بهذا المزود. لا تحول روابط issuer عشوائية إلى اسم مزود مقبول، ولا تقبل issuer أو subject أو أدوارًا من عنصر صفحة كدليل هوية.

## مثال كامل لربط الحسابات

شغل الاستعلام الواحد التالي في محرر SQL تطوير على Oracle Database 19c أو أحدث. يقرأ صفوفًا افتراضية من `DUAL`، ولا ينشئ جداول ولا يغير بيانات العمل. قيم `demo-sub-*` معرفات مخترعة، وليست حسابات Google أو توكنات حقيقية.

تمثل العينات صفات هوية **بعد** أن تحقق منها مكون مصادقة موثوق. الاستعلام نفسه لا يفحص ID Token ولا يتصل بـGoogle ولا ينشئ جلسة APEX.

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

الصفوف المتوقعة حسب `CASE_ID`:

- 1: البريد `old@example.test`، والمستخدم المحلي 101، والقرار `ALLOW`.
- 2: البريد `new@example.test`، والمستخدم المحلي 101، والقرار `ALLOW`.
- 3: البريد `new@example.test`، والمستخدم المحلي 202، والقرار `DENY`.
- 4: البريد `new@example.test`، والمستخدم المحلي null، والقرار `DENY`.
- 5: البريد `new@example.test`، والمستخدم المحلي null، والقرار `DENY`.

تمثل الحالتان 1 و2 الهوية نفسها قبل تغيير البريد وبعده. وتحمل الحالة 3 البريد نفسه للحالة 2، لكن مع هوية أخرى وحساب محلي موقوف. تغير الحالة 4 المصدر عمدًا مع الاحتفاظ بنص subject نفسه، وتستخدم الحالة 5 subject غير مسجل. يجب ألا تستعير أي منها صلاحية شخص آخر بسبب تطابق البريد.

يبقي `LEFT JOIN` الهويات غير المعروفة ظاهرة لاتخاذ قرار الرفض. نقل `m.enabled = 'Y'` إلى شرط WHERE يخفي الحالات المرفوضة بدل عرض النتائج كاملة. [مرجع Oracle للربط](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html)

## راجع النتائج واختبر شرط الربط

تحقق من رجوع خمسة صفوف: حالتان `ALLOW` وثلاث `DENY`، وارتباط عنواني البريد في الحالتين الأولى والثانية بالمستخدم 101. في نسخة تجريبية من الاستعلام، احذف شرط issuer وحده؛ يفترض أن ترتبط الحالة 4 خطأً بالمستخدم 101 وتصبح `ALLOW`. هذا العيب المتعمد يوضح سبب إدراج المزود ضمن المفتاح. أعد الشرط بعد التجربة.

رُوجعت الصفوف المتوقعة ونتيجة الربط المعيب بصورة منفصلة باستخدام SQLite في الذاكرة مع بديل `DUAL` من صف واحد. **لم يُنفذ** SQL على Oracle أو تسجيل الدخول عبر APEX وGoogle. فحص العلاقات المحلي ليس اختبار توافق Oracle أو اختبار مصادقة.

## صِل النموذج بصلاحيات التطبيق

تعني `ALLOW` هنا فقط «هذه الهوية مرتبطة بحساب محلي مفعّل». لا تعني السماح بعرض كل السجلات أو الموافقة على طلب أو إدارة التطبيق. طبق الصلاحيات على الخادم عند مكونات التطبيق وعمليات العمل ذات الصلة، وافحص الوصول إلى السجل بصورة مستقلة.

في السجل الفعلي، افرض تفرد زوج المزود وsubject وعدم كونهما null، مع مرجع صحيح للمستخدم المحلي. اختر قواعد مقارنة تحافظ على حالة المعرف، واختبر collation الأعمدة الفعلية. افصل بيانات الملف الشخصي عن مفاتيح الهوية. يمكن تصميم ربط أكثر من هوية خارجية بحساب محلي واحد، لكن ذلك يحتاج مسار ربط مضبوطًا ومتحققًا منه؛ تطابق البريد وحده لا يكفي.

لأن اسم المستخدم في المثال يتضمن اسم الـscheme، راجع ربط الحسابات قبل إعادة تسميتها.

## حالات قبول تتجاوز السيناريو السليم

اختبر حسابًا معتمدًا، وآخر غير معروف، وحسابًا موقوفًا محليًا، وحسابًا تغير بريده. واختبر عدم تطابق callback وإلغاء الموافقة وانتهاء جلسة التطبيق وسلوك تسجيل الخروج. تأكد من رفض فتح الصفحة المحمية وتنفيذ العملية مباشرة عند فشل الصلاحية المحلية.

استخدم مكون المصادقة المدعوم للتحقق من البروتوكول؛ فك محتوى JWT ليس تحققًا منه. والخروج من APEX والخروج من مزود الهوية سلوكان منفصلان يحتاجان تحققًا. اطلب صفات الملف الشخصي التي يحتاجها التطبيق فقط، وأبعد التوكنات والأسرار عن كود المتصفح والصور والسجلات التشخيصية. التكامل الموثوق يجعل مصادقة المزود وربط الحساب المحلي وصلاحيات العمل قابلة للاختبار كلًا على حدة.

## المراجع

- [Oracle APEX 26.2: Social Sign-In](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/social-sign-in.html)
- [Google: OpenID Connect and identity claims](https://developers.google.com/identity/openid-connect/openid-connect)
- [OpenID Connect Core: claim stability](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)
- [Oracle Database 19c: joins](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html)
- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7473134843032289281/)
