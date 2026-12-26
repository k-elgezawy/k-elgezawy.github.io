## طلب واحد ونسختان من سير العمل في Oracle APEX

فتح المدير الطلب ٤٢ فوجد الموافقة، بينما وجده فريق التشغيل قيد الانتظار. قد تقرأ الشاشتان صفّين صحيحين. أي نسخة من سير العمل اختارتها كل شاشة؟

## احفظ المعرّفين معًا

داخل نشاط سير العمل في APEX 26.2 استخدم `:APEX$WORKFLOW_DETAIL_PK` لمفتاح سجل الطلب المرتبط، و`:APEX$WORKFLOW_ID` لمعرّف نسخة التنفيذ. إذا بدأ تقديم الطلب مجددًا نسخة جديدة فاحتفظ بالربط مع النسختين. أما إعادة محاولة خطوة داخل النسخة نفسها فقد تحتفظ بالمعرّف نفسه.

## أعد تكوين المشكلة

شغّل الاستعلام التالي في SQL Developer على Oracle Database 19c. تمثل البيانات الافتراضية صفًا واحدًا لكل نسخة، والحالات تسميات اخترناها للمثال. نفترض مسارًا واحدًا لكل طلب ونتعمّد تساوي وقت البدء.

```sql
with runs (request_id, instance_id, started_at, outcome) as (
  select 42, 901, timestamp '2026-12-01 09:00:00', 'APPROVED' from dual union all
  select 42, 902, timestamp '2026-12-01 09:00:00', 'WAITING' from dual union all
  select 43, 903, timestamp '2026-12-02 10:00:00', 'REJECTED' from dual
), ranked as (
  select r.*,
         count(*) over (partition by request_id) as attempts,
         row_number() over (
           partition by request_id
           order by started_at desc, instance_id desc
         ) as rn
  from runs r
)
select request_id, instance_id, attempts, outcome
from ranked
where rn = 1
order by request_id;
```

النتيجة المتوقعة للطلب ٤٢ هي النسخة ٩٠٢ ومحاولتان وحالة WAITING، وللطلب ٤٣ النسخة ٩٠٣ ومحاولة واحدة وحالة REJECTED. مجموع المحاولات يطابق صفوف الإدخال الثلاثة. هذه نتائج متوقعة للمثال التوضيحي.

## اختبر القاعدة قبل بناء لوحة المتابعة

لو وضعت شرط WAITING داخل الاستعلام ranked فسيظهر الطلب ٤٢ بمحاولة واحدة فقط. طبّق الشرط بجانب rn = 1 للحفاظ على العدد الكامل. غيّر وقت بدء النسخة ٩٠١ إلى 09:01، والمفترض أن يختفي الطلب ٤٢ من النتائج المفلترة.

اختيار المعرّف الأكبر يحسم التعادل بطريقة ثابتة. لمعرفة النسخة المعتمدة عند تداخل الطلبات، احفظ معرّفها على سجل الطلب واستخدمه في اتخاذ القرار. اربط النسخة المعروضة بسجلّها في التقرير وميّز الطلبات متعددة المحاولات للمراجعة. إذا كان المصدر سجل أحداث فاختزل كل نسخة إلى صف واحد أولًا حتى لا تحسب الأحداث كمحاولات.

[Oracle APEX 26.2](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/workflow-substitution-strings.html) · [ROW_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROW_NUMBER.html) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7459376690423574528/)