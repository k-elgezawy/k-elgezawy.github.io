قد تختفي عملية موافقة بطيئة داخل متوسط يبدو مقبولًا. لكن إضافة مؤشر P95 لا تجعل لوحة المتابعة موثوقة تلقائيًا: يجب أولًا تحديد ما يمثله كل رصد، والقياسات الناقصة، والنقطة التي تنتهي عندها العملية المقاسة.

يوسّع هذا الدليل [بوستي الأصلي عن زمن الموافقات](https://www.linkedin.com/feed/update/urn:li:activity:7510589893044154369/) إلى درس SQL يمكن إعادة تطبيقه. كل الأرقام التالية افتراضية. أكواد Oracle توضيحية ولم تُنفذ على قاعدة بيانات؛ جرى فحص الحسابات المتوقعة بصورة منفصلة.

## عرّف القياس قبل اختيار الرسم

اكتب التطبيق والعملية والفترة ووحدة الزمن والكيان الذي تعدّه. حدث مسجّل لصفحة لا يساوي بالضرورة طلب أعمال تمت الموافقة عليه، ولا موظفًا مختلفًا، ولا Workflow كاملًا. قد تنتج إعادة المحاولة عدة أحداث لعملية واحدة، وقد تستمر مهمة خلفية بعد انتهاء الرد المباشر.

زمن سجل APEX لا يثبت أيضًا مدة الانتظار من الضغط في المتصفح إلى ظهور النتيجة. افصل زمن نشاط السيرفر عن قياس المتصفح وعن اكتمال عملية الأعمال، واربطها بمعرّف تتبع مناسب عندما يكون متاحًا. يمكن أن يصل الرد سريعًا بينما تبقى العملية التالية بطيئة.

## مثال كامل فيه طلب بطيء وقياس مفقود

شغّل العبارة التالية في محرر SQL لبيئة Oracle تطوير. لا تنشئ جدولًا ولا تقرأ بيانات تطبيقات. لدينا ثمانية عشر حدثًا بمدة ثانية، وحدث بخمس ثوانٍ، وآخر بإحدى وعشرين ثانية، وحدث مدته غير معروفة.

```sql
with sample_events (event_no, elapsed_sec) as (
    select level,
           case when level <= 18 then 1
                when level = 19 then 5
                when level = 20 then 21
                else cast(null as number)
           end
      from dual
    connect by level <= 21
)
select count(*) as logged_events,
       count(elapsed_sec) as timed_events,
       count(*) - count(elapsed_sec) as missing_timings,
       round(avg(elapsed_sec), 2) as avg_sec,
       round(percentile_cont(0.95)
             within group (order by elapsed_sec), 2) as p95_cont_sec,
       percentile_disc(0.95)
             within group (order by elapsed_sec) as p95_disc_sec,
       max(elapsed_sec) as max_sec,
       count(case when elapsed_sec > 5 then 1 end) as over_5_sec,
       round(100 * count(case when elapsed_sec > 5 then 1 end)
             / nullif(count(elapsed_sec), 0), 2) as over_5_pct
  from sample_events;
```

الناتج المتوقع:

| LOGGED_EVENTS | TIMED_EVENTS | MISSING_TIMINGS | AVG_SEC | P95_CONT_SEC | P95_DISC_SEC | MAX_SEC | OVER_5_SEC | OVER_5_PCT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 21 | 20 | 1 | 2.2 | 5.8 | 5 | 21 | 1 | 5 |

يوضح [توثيق PERCENTILE_CONT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_CONT.html) طريقة الاستيفاء. الرتبة هنا `1 + 0.95 * (20 - 1) = 19.05`: نتحرك بنسبة خمسة بالمئة من المسافة بين 5 و21 فنحصل على 5.8. لا يوجد حدث استغرق 5.8 ثانية فعلًا. أما [PERCENTILE_DISC](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_DISC.html) فيعيد قيمة مرصودة فعلًا، وهي 5 في هذه العينة. اذكر التعريف المستخدم في لوحتك.

أطول مدة 21 رغم أن المتوسط 2.2. سؤال «كم قياسًا معروفًا تجاوز خمس ثوانٍ؟» له جواب مباشر: واحد من عشرين. اعرض هذا العدد بجوار النسبة المئينية؛ فهي لا تستبدل حد الخدمة المطلوب أو معدل الأخطاء.

## لا تحوّل المدة غير المعروفة إلى صفر

[COUNT(*) تعد الصفوف، بينما COUNT(expression) تعد القيم غير الفارغة](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COUNT.html). وتتجاهل دوال النسب المئينية القيم الفارغة؛ لذلك مقام النسبة 20 وليس 21. القياس المفقود مجهول، وليس تنفيذًا ناجحًا مدته صفر.

جرّب ثلاثة فحوص: استبدل `> 5` بـ`>= 5` فتتوقع حدثين و10%؛ غيّر مدة الحدث 20 من 21 إلى 5 فتتوقع متوسطًا 1.4 والقيمتين المئينيتين 5؛ واجعل كل المدد null فتتوقع 21 قياسًا ناقصًا ومتوسطًا ونسبًا مئينية ونسبة تجاوز فارغة. تمنع `NULLIF` القسمة على صفر، لكن لوحة العرض تحتاج توضيح «لا توجد أحداث لها قياس زمني» بدل تفسير القيمة الفارغة بأنها صفر بالمئة.

## انتقل إلى سجل APEX موثق دون خلط الأعمدة

يستخدم البوست الأصلي `APEX_WORKSPACE_ACTIVITY_LOG`. أما مثال التقرير التالي فيستخدم العرض الموثق بصورة منفصلة `APEX_ACTIVITY_LOG`: العمود `FLOW_ID` للتطبيق، و`STEP_ID` للصفحة، و`TIME_STAMP` لوقت التسجيل عند نهاية عرض الصفحة، و`ELAP` للمدة بالثواني. هذه الأسماء ليست بدائل تلقائية لأعمدة العرض الآخر. [مرجع أعمدة Oracle](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-custom-activity-reports-using-apex_activity_log.html).

داخل مساحة عمل تطوير صحيحة، استبدل رقم التطبيق الافتراضي 9000 والتواريخ بقيم معملك. شغّل SELECT في SQL Workshop أو استخدمه مصدرًا لتقرير. يجب أن يكون التسجيل مفعّلًا وأن تكون بيانات الفترة ما زالت محفوظة. يجمع الاستعلام كل الأحداث المتاحة لكل صفحة، ولا يدّعي أنها عمليات Approve.

```sql
with parameters as (
    select 9000 as app_id,
           date '2026-12-01' as from_date,
           date '2026-12-02' as to_date
      from dual
)
select l.step_id as page_id,
       count(*) as logged_events,
       count(l.elap) as timed_events,
       count(*) - count(l.elap) as missing_timings,
       round(avg(l.elap), 2) as avg_sec,
       round(percentile_cont(0.95)
             within group (order by l.elap), 2) as p95_cont_sec,
       max(l.elap) as max_sec,
       count(case when l.elap > 5 then 1 end) as over_5_sec,
       round(100 * count(case when l.elap > 5 then 1 end)
             / nullif(count(l.elap), 0), 2) as over_5_pct
  from apex_activity_log l
 cross join parameters p
 where l.flow_id = p.app_id
   and l.time_stamp >= p.from_date
   and l.time_stamp < p.to_date
 group by l.step_id
 order by p95_cont_sec desc nulls last, page_id;
```

يشمل المجال نصف المفتوح يوم 1 ديسمبر ويستبعد 2 ديسمبر، فيمنع تكرار الحد الفاصل بين فترتين متجاورتين. القيم هنا من نوع Oracle DATE ولا تحمل منطقة زمنية؛ حدد مرجعية توقيت التسجيل قبل تسمية الفترة يوم عمل محليًا. عند المقارنة ثبّت الصفحة والعملية والإصدار وطبيعة الحمل. إذا جمعت الصفحة أحداث العرض والإرسال والتحديث الجزئي فقد تحتاج فصلها حتى تجيب النسبة عن سؤال محدد.

لعمل تقرير خاص بعملية من `APEX_WORKSPACE_ACTIVITY_LOG`، افحص أعمدة الإصدار المثبت في APEX Views وأعد العملية في المعمل لتعرف قيمة الطلب ونوع الحدث المسجلين فعلًا. فلتر مثل `REQUEST_VALUE = 'APPROVE'` مناسب فقط إذا كان هذا هو العقد المسجل لذلك المسار. نص الزر ليس دليلًا على أن السجل يحتفظ بنفس القيمة. افصل عدد أحداث السجل عن عدد معرفات الأعمال وعدد المستخدمين.

## فلتر ثلاثين يومًا لا يسترجع قياسات انتهى الاحتفاظ بها

يوثق APEX 24.2 فترة احتفاظ افتراضية أربعة عشر يومًا، مع إعدادات يتحكم فيها المسؤول. راجع الإعداد الفعلي وتغطية البيانات قبل إعلان مقارنة كاملة لثلاثين يومًا. غياب الصفوف قد يعني توقف التسجيل أو اختلاف النطاق أو انتهاء الاحتفاظ؛ لا يعني أن الأداء سريع. وقد لا يحتفظ الأرشيف الملخص بالتوزيع اللازم لإعادة حساب النسب الدقيقة. عند حفظ القياسات لفترة أطول، صمم النطاق والصلاحيات بعناية، ولا تعرض معرفات المستخدمين أو عناوين IP أو ملفات السجل الخام في تقارير عامة. [دليل Oracle للاحتفاظ](https://docs.oracle.com/en/database/oracle/apex/24.2/aeadm/configuring-and-deleting-logs-and-log-entries.html).

## استخدم المؤشر لاختيار الفحص التالي

لنفترض أن صفحة في معمل التطوير بطيئة. توضح Oracle استخراج `DEBUG_PAGE_VIEW_ID` من `APEX_WORKSPACE_ACTIVITY_LOG`. الأرقام التالية بدائل توضيحية للمعمل؛ لا يغيّر أي استعلام إعدادات Debug.

```sql
select view_timestamp,
       application_id,
       page_id,
       debug_page_view_id
  from apex_workspace_activity_log
 where application_id = 9000
   and page_id = 10
 order by view_timestamp desc;
```

اختر السجل المطابق للوقت والعملية المقصودين، لا أحدث حدث تلقائيًا. اربط معرّف Debug غير الفارغ باسم `P_DEBUG_PAGE_VIEW_ID` في محرر يدعم المتغيرات المرتبطة، أو استبدله بالرقم الفعلي من معملك:

```sql
select message_timestamp,
       message
  from apex_debug_messages
 where page_view_id = :P_DEBUG_PAGE_VIEW_ID
 order by message_timestamp;
```

لا توجد رسائل Debug إلا إذا جرى التقاطها وما زالت محفوظة. راجع خطوات المعالجة الأبطأ، ثم افحص SQL أو الانتظار أو الاتصال الخارجي المرتبط بها. النسبة المئينية وحدها لا تشخّص السبب. تميز Oracle بين سجلات العرض والمعالجة وAJAX عند اختيار الحدث، وتحذر من أثر التسجيل التفصيلي على الأداء. [إرشادات Debug](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/viewing-debug-messages.html).

في مقارنة الإصدارات، احفظ حجم العينة وعدد القياسات الناقصة وعدد مرات تجاوز الحد وتعريف النسبة والفترة مع كل نتيجة. لا تحسب متوسط P95 اليومي لتسميه P95 الشهري؛ أعد الحساب من مجموعة القياسات الأصلية. ضع حجم العينة بجوار النتيجة خصوصًا عندما يكون صغيرًا. وإذا احتجت تطابقًا حسابيًا دقيقًا، تحقق هل يستبدل إعداد `APPROX_FOR_PERCENTILE` الحساب بنسخة تقريبية؛ لا تعدّل إعدادات المثيل لأجل مثال لوحة. [مرجع الإعداد](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/APPROX_FOR_PERCENTILE.html).

## المراجع

- [Oracle APEX 24.2: APEX_ACTIVITY_LOG columns and application logging](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-custom-activity-reports-using-apex_activity_log.html)
- [Oracle Database 19c: PERCENTILE_CONT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_CONT.html)
- [Oracle Database 19c: PERCENTILE_DISC](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_DISC.html)
- [Oracle Database 19c: COUNT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COUNT.html)
- [Oracle APEX 24.2: Viewing Debug Messages](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/viewing-debug-messages.html)
- [Oracle APEX 24.2: Managing log intervals and retention](https://docs.oracle.com/en/database/oracle/apex/24.2/aeadm/configuring-and-deleting-logs-and-log-entries.html)
- [Oracle Database 19c: APPROX_FOR_PERCENTILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/APPROX_FOR_PERCENTILE.html)
- [Original LinkedIn post by Karim El-Gezawy](https://www.linkedin.com/feed/update/urn:li:activity:7510589893044154369/)
