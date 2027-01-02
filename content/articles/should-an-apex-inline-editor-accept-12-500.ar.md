## التحقق من المبلغ قبل حفظه داخل تقرير Oracle APEX

عدّل مستخدم سعرًا داخل تقرير تفاعلي وضغط حفظ. وصلت إلى الخادم القيمة 12.500. هل تقبلها؟ الإجابة تعتمد على ما إذا كان الشرط يتعلق بالقيمة أم بعدد الخانات التي كتبها المستخدم. بعد التحويل إلى رقم لن تستطيع التمييز بين 12.500 و12.50.

## حدّد صيغة المبلغ المرسل

في هذا المثال يقبل الخادم من خانة إلى ست خانات بالأرقام من 0 إلى 9، ويمكن إضافة نقطة بعدها خانة أو خانتان. الصفر مقبول. نرفض الإشارات والمسافات وفواصل الآلاف والخانة العشرية الثالثة. احتفظ بالنص الأصلي إذا كان عدد الخانات المكتوبة مهمًا. تحويل النص إلى رقم في JavaScript قبل الإرسال قد يحذف الأصفار الأخيرة.

شغّل الاستعلام التالي للقراءة فقط في SQL Commands داخل SQL Workshop على Oracle Database 19c. كل صف يمثل مبلغًا واردًا ولا تحتاج إلى جداول تطبيق.

```sql
with samples (id, txt) as (
  select 1, '12.50' from dual union all
  select 2, '12,50' from dual union all
  select 3, '12.505' from dual union all
  select 4, '0' from dual union all
  select 5, '12.500' from dual union all
  select 6, cast(null as varchar2(20)) from dual
), parsed as (
  select id, txt,
    case when regexp_like(txt,
      '^[0123456789]{1,6}([.][0123456789]{1,2})?$', 'c')
    then to_number(txt default null on conversion error,
      '999999D99', 'NLS_NUMERIC_CHARACTERS=''.,''')
    end as amount
  from samples
)
select id, txt, amount,
  case when txt is null then 'MISSING'
       when amount is null then 'INVALID'
       else 'OK' end as verdict
from parsed
order by id
```

## افهم أسباب الرفض

المتوقع أن يعرض الصفان 1 و4 الحالة OK بالقيمتين 12.5 وصفر. قد تعرض الأداة فاصلة عشرية مختلفة أو تحذف الأصفار الأخيرة. الصفوف 2 و3 و5 متوقع أن تعرض INVALID، والصف 6 يعرض MISSING. غيّر العينة الخامسة إلى 12.5 فتوقّع قبولها. القيمة العددية لم تتغير، لكن شكل النص اختلف.

يحدّد النمط شكل النص المقبول. يستخدم الحرف D في نموذج التحويل العلامة العشرية المحددة في المعامل الثالث، فيستقل التحويل عن إعداد الجلسة. تعالج عبارة DEFAULT NULL ON CONVERSION ERROR أخطاء التحويل فقط. استخدام الصفر بدلًا من NULL سيحوّل فشل التحويل إلى سعر مسموح به.

## اربط الفحص بزر الحفظ

في عملية Ajax Callback تستقبل المبلغ في x01، استبدل صفوف العينات داخل الجزء الأول من WITH باستعلام واحد هو SELECT 1, apex_application.g_x01 FROM dual. اقرأ الحالة والمبلغ في متغيرين داخل PL/SQL قبل التحديث. أظهر خطأ عند الحقل إذا كانت النتيجة MISSING أو INVALID. عند الحصول على OK تحقّق أيضًا من صلاحية المستخدم على الصف ومن رقم نسخته قبل الكتابة. الاستعلام نفسه لا يحفظ أي بيانات.

إذا كانت واجهة الإدخال تدعم تنسيقات محلية، حدّد كيف تحوّل الصيغة المحلية إلى صيغة الطلب المتفق عليها. استبدال كل فاصلة بنقطة قد يحوّل فاصل الآلاف إلى علامة عشرية. إذا كان المطلوب دقة القيمة فقط، اقبل الصيغ المتكافئة وافحص الرقم قبل التقريب. في الإصدارات السابقة لـ 12.2 لا تتوفر عبارة DEFAULT المستخدمة هنا، لذلك عالج استثناءات التحويل صراحة في PL/SQL.

[TO_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_NUMBER.html) · [REGEXP_LIKE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Pattern-matching-Conditions.html) · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7470361980529332224/)