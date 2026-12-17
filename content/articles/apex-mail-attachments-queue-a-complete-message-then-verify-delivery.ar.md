قد تحصل على رقم رسالة صحيح، ومع ذلك لا يصل البريد إلى صندوق الوارد. وقد تنجح عملية إنشاء الرسالة رغم غياب المرفق المطلوب. التنفيذ الواضح يميز بين **تجهيز الرسالة، ووضعها في الطابور، وتسليمها إلى بوابة SMTP، ووصولها إلى المستلم**.

هذا امتداد [لبوستي الأصلي عن مرفقات البريد في APEX](https://www.linkedin.com/feed/update/urn:li:activity:7459482488831365120/) بمثال صغير يمكن فحصه. نعتمد **واجهة Oracle APEX 26.2** وبيانات CSV افتراضية. **لم يُنفذ PL/SQL أو إرسال البريد على Oracle**؛ جرت مراجعة محتوى ملف CSV المتوقع بصورة مستقلة محليًا.

## جهّز بيئة بريد تجريبية

استخدم Workspace منفصلة باسم `MAIL_LAB`، واربط بها الـParsing Schema التي ستشغّل السكربت. يجهز المسؤول خدمة البريد على مستوى الـInstance والوصول الشبكي اللازم. اختر مرسلًا مسموحًا وصندوق استقبال تتحكم فيه. استبدل عنواني `example.com` قبل التشغيل؛ هما قيمتان توضيحيتان وليسا اختبار توصيل. راجع [إعداد البريد في توثيق Oracle](https://docs.oracle.com/en/database/oracle/apex/26.2/htmdb/sending-email-from-an-application.html).

إذا كان التطبيق على Autonomous Database ويستخدم OCI Email Delivery، اتبع [دليل البيئة المخصص](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-send-email.html)، بما يشمل المرسلين المعتمدين وحدود الخدمة. لا تنسخ بيانات SMTP السرية إلى كود التطبيق، وحافظ على إعدادات الأمان وحدود الإرسال.

شغّل المثال **كسكربت SQLcl داخل الـSchema المعزولة المرتبطة بالـWorkspace**، دون أعمال أخرى غير مثبتة في الجلسة. خارج طلب APEX، تضبط `APEX_UTIL.SET_WORKSPACE` سياق الـWorkspace. المثال ليس Process في Page Designer: عند نقله إلى صفحة، احذف أوامر SQLcl واترك قرار الـCommit لسياسة معاملات التطبيق. توضح Oracle [شروط الاستدعاء خارج التطبيق](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/APEX_MAIL.html).

## رسالة كاملة ومرفق يتم توليده

تعريف المتغير كنوع `CLOB` يختار النسخة الخاصة بالمرفقات النصية. ملف CSV الصغير لا يحتاج ملفًا مرفوعًا أو جدول تطبيق أو Template أو إدارة Temporary LOB يدويًا. نستخدم `l_mail_id` نفسه لربط المرفق بالرسالة. راجع [دالة SEND](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/SEND-Function-Signature-1.html) و[نسخة ADD_ATTACHMENT للنصوص](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/ADD_ATTACHMENT-Procedure-Signature-2.html).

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

الـCommit هنا يأتي **بعد** تجهيز الرسالة وإضافة المرفق. هو جزء من تجربة مستقلة مخصصة للبريد؛ وضعه داخل Package أعمال مشتركة قد يثبت أيضًا تغييرات أخرى تخص المستدعي. عند نجاح التشغيل نتوقع ظهور `QUEUED_MAIL_ID=` ثم رقم الرسالة الناتج، وقيمته الفعلية تختلف حسب البيئة.

## تحقق من ثلاث نتائج مختلفة

أولًا، افحص الرسالة في Mail Queue أو Mail Log بسياق الـWorkspace أو الإدارة الصحيح. ابحث عن عنوان التجربة والمستلم، واحتفظ بالرقم الناتج لربط الأدلة. قد تكون مهمة الإرسال الخلفية عالجتها بالفعل؛ غيابها من الطابور وحده لا يعني الفشل. يثبت APEX المهمة الخلفية `ORACLE_APEX_MAIL_QUEUE`؛ راجع [APEX_MAIL](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/APEX_MAIL.html).

ثانيًا، افحص التسليم إلى SMTP بصورة مستقلة. يسجل `APEX_MAIL_LOG` الرسائل التي تم تقديمها بنجاح. هذا دليل على تقديمها إلى البوابة، وليس إثباتًا أن شخصًا استلمها أو قرأها. إذا كان ذلك معتمدًا في بيئة التجربة المعزولة، يمكن لمسؤول البريد طلب معالجة الطابور بهذا البلوك المستقل في SQLcl:

```sql
begin
  apex_mail.push_queue;
end;
/
```

تعالج `PUSH_QUEUE` البريد المنتظر، **ولا تقتصر على رقم رسالة المثال**. وسيطا اسم الخادم والمنفذ القديمان لا يحددان البوابة؛ إعدادات الـInstance هي المرجع. لذلك لا تجعل الاستدعاء ضمانًا لوصول البريد بعد كل ضغطة زر. راجع [توثيق PUSH_QUEUE](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/PUSH_QUEUE-Procedure.html).

ثالثًا، راجع صندوق الاستقبال الذي تتحكم فيه، بما يشمل الرسائل غير المرغوبة، وافتح `items.csv`. محتواه المنطقي المتوقع:

```text
item_id,qty
101,2
102,3
```

يجب أن يحتوي عنوان أعمدة واحدًا وصفّي بيانات، بالمعرفين 101 و102، ومجموع كميات يساوي 5. يستخدم المثال نهاية سطر CRLF بعد كل صف، بما فيه الأخير. قارن المحتوى المستلم، وليس اسم الملف فقط. هذا يفحص العينة الصغيرة المكونة من ASCII؛ ولا يثبت سلوك الترميز لكل مجموعة حروف أو برنامج بريد.

## أخطاء تستحق الاختبار قبل التسليم

- **تمرير ملف ثنائي كنص:** استخدم متغير `BLOB` لبايتات PDF والصور و[نسخة المرفقات الثنائية](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/ADD_ATTACHMENT-Procedure-Signature-1.html). تغيير MIME Type وحده لا يحول CSV إلى ملف Excel أصلي. إذا قرأت ملفًا موجودًا، حدد الملف المقصود بدقة وافحص صلاحية الوصول قبل تجهيز الرسالة. لا تسمح بأن يصبح عدم رجوع صفوف من حلقة المرفقات معناه إرسال رسالة بلا مستند مطلوب.
- **تحول جسم الرسالة إلى سطر طويل:** تفرض ملاحظات SEND حد 1,000 حرف للسطر. أضف فواصل مناسبة في النص وHTML؛ جسم رسالة المثال قصير عمدًا. وإذا استخدمت `p_body` و`p_body_html` معًا، اجعل نوعيهما متوافقين. راجع [ملاحظات SEND](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/SEND-Function-Signature-1.html).
- **نجاح اختبار الاتصال مع غياب الرسالة:** إجراء المسؤول [VALIDATE_EMAIL_CONFIG](https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/VALIDATE_EMAIL_CONFIG-Procedure.html) يفحص الاتصال ويرفع أخطاء مرتبطة بالإعدادات؛ لا يفحص CSV أو صلاحية المستلم أو مكان وصول البريد. اختبر كل نقطة بصورة مستقلة.
- **إعادة المحاولة بعد Timeout:** استدعاء `SEND` مرة أخرى ينشئ رسالة أخرى. احتفظ بنتيجة المحاولة الأولى وافحصها قبل إعادة الإرسال. في إشعارات الأعمال، صمم سجل Notification أو Outbox منفصلًا، مربوطًا بحدث العمل والمستلم، وحدد قواعد إعادة المحاولة ومنع التكرار. المثال لا يطبق ضمان التوصيل مرة واحدة فقط.

الاستخدام الفعلي يحتاج أيضًا صلاحيات للمستلمين، وسياسة لحجم المرفقات، ومراقبة تشغيلية، وإعادة محاولات منضبطة. ابدأ بالعينة الصغيرة وافحص حدود كل مرحلة، ثم استبدلها بمصدر مستندات مسموح. رقم الرسالة هو بداية سلسلة التحقق.
