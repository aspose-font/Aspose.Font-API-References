---
title: "مساحة الأسماء System::Buffers"
linktitle: "System::Buffers"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام مساحة الأسماء System::Buffers في C++."
type: docs
weight: 2800
url: /ar/cpp/system.buffers/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | يمثل مستودع إخراج قائم على الذاكرة المؤقتة ومبني على مصفوفة يمكن كتابة البيانات فيه. |
| [ArrayPool](./arraypool/) | يوفر مجمعًا آمنًا للخطوط المتعددة لإعادة استخدام حالات المصفوفة المدارة ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | يوفر طرق مساعدة على نمط الامتداد للعمل مع المخازن المؤقتة. |
| [IBufferWriter](./ibufferwriter/) | يمثل مستودعًا للبيانات يمكن للمستهلك كتابة البيانات فيه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [MemoryHandle](./memoryhandle/) | يمثل مقبضًا لكتلة من الذاكرة. |
| [MemoryManager](./memorymanager/) | يوفر تجريدًا لإدارة كتل الذاكرة. |
| [ReadOnlySequence](./readonlysequence/) | يمثل تسلسلًا من العناصر يمكن أن يكون مدعومًا إما بكتلة ذاكرة متصلة واحدة أو بقائمة مرتبطة من قطاعات الذاكرة المتصلة. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | يمثل عقدة قائمة مرتبطة تحتفظ بقطاع ذاكرة متصل واحد يشارك في [ReadOnlySequence<T>](./readonlysequence/) متعدد القطاعات. |
| [SearchValues](./searchvalues/) | يوفر مجموعة غير قابلة للتغيير، للقراءة فقط من القيم مُحسّنة للبحث الفعال. تُخزن القيم في مجموعة تجزئة، لذا فإن [Contains()](./searchvalues/contains/) تُجري بحثًا متوسطًا O(1). |
| [StandardFormat](./standardformat/) | يمثل محدد تنسيق قياسي بدقة اختيارية. يضم رمز تنسيق (حرف واحد، مثل 'D' أو 'X' أو 'O' أو "\0" للتنسيق الافتراضي) ودقة اختيارية في النطاق [0, 99]. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](../system/smartptr/) لإدارة كائنات هذا النوع. |
## Enums

| تعداد | الوصف |
| --- | --- |
| [OperationStatus](./operationstatus/) | يمثل حالة عملية تعالج مخزنًا مؤقتًا. |
