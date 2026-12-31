## قاعدة واحدة للكميات في نماذج APEX والاستيراد

رفض نموذج الطلب في APEX كمية ١٣ صندوقًا، وقبل ملف الاستيراد الطلب نفسه. لو ارتفع الحد إلى ١٥، كام مكان هتحتاج تعدّله؟

## اتفق على معنى النتيجة

نفترض أن كل بند يقبل من صندوق واحد إلى ١٢ صندوقًا كاملًا. تحتاج الصفحة رسالة بلغة المستخدم، ويحتاج الاستيراد سببًا لكل صف. ترجع الدالة رمزًا يفهمه المساران. تعلن مواصفات الحزمة واجهة الاستدعاء ويحتوي جسمها على منطق القرار.

## اختبر ست حالات عند الحدود

شغّل السكربت في SQLcl على مخطط تجريبي جديد في Oracle Database 19c بصلاحية CREATE PROCEDURE وتأكد أن اسم DEMO_QTY_29 متاح. استخدم جلسة مستقلة لأن أوامر تعريف الكائنات تثبّت المعاملات. الاستعلام يتضمن كل بيانات المثال.

```sql
create package demo_qty_29 as
  function verdict(q number) return varchar2;
end demo_qty_29;
/
create package body demo_qty_29 as
  function verdict(q number) return varchar2 is
  begin
    if q is null then return 'MISSING'; end if;
    if q <> trunc(q) then return 'FRACTION'; end if;
    if q < 1 or q > 12 then return 'RANGE'; end if;
    return 'OK';
  end;
end demo_qty_29;
/
with samples (id, qty, expected) as (
  select 1, cast(null as number), 'MISSING' from dual union all
  select 2, 0, 'RANGE' from dual union all
  select 3, 1, 'OK' from dual union all
  select 4, 1.5, 'FRACTION' from dual union all
  select 5, 12, 'OK' from dual union all
  select 6, 13, 'RANGE' from dual
)
select id, qty, expected, demo_qty_29.verdict(qty) actual,
       case when demo_qty_29.verdict(qty) = expected
            then 'PASS' else 'FAIL' end result
from samples order by id;
```

المتوقع ظهور PASS في الصفوف الستة وظهور OK مرتين فقط للصفين ٣ و٥. للتحقق من قدرة الاختبار على كشف الخطأ، غيّر مقارنة الحد الأعلى إلى >= في نسخة تجريبية منفصلة. المفترض أن يفشل الصف الخامس لأن الشرط الجديد يرفض ١٢.

## اربط المسارين

بعد تحويل المدخل إلى رقم وفق إعدادات اللغة والفاصل العشري، مرّره إلى demo_qty_29.verdict في عملية إرسال صفحة APEX قبل الحفظ. اربط MISSING برسالة تطلب إدخال الكمية وأوقف الحفظ لأي نتيجة غير OK. في استعلام الاستيراد استبدل بيانات samples بصفوف الجدول المرحلي واحتفظ بمعرّف كل صف ونتيجته للمراجعة. أعد الفحص داخل إجراء الكتابة المشترك لتطبيق القاعدة حتى لو تجاوز المستدعي النموذج.

القيمة الفارغة تحتاج فرعًا مستقلًا لأن المقارنة مع NULL تعطي نتيجة مجهولة. عند إدخال ١٢٫٥ يظهر FRACTION أولًا لأننا نفحص الكسر قبل النطاق. التقريب أثناء التحويل قد يخفي الخطأ، فاحتفظ بالدقة الأصلية حتى انتهاء الفحص. إذا أتحت الكتابة المباشرة في الجدول فاستخدم أيضًا NOT NULL وقيد CHECK لحماية البيانات، فالحزمة تغطي فقط المسارات التي تستدعيها.

[Oracle 19c PL/SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/database-pl-sql-language-reference.pdf#page=422) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7486276513961553920/)