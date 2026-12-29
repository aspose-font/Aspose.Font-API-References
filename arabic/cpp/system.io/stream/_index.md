---
title: "الفئة System::IO::Stream"
linktitle: "Stream"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::IO::Stream. فئة أساسية لمجموعة متنوعة من تطبيقات التدفق. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2100
url: /ar/cpp/system.io/stream/
---
## Stream class


فئة أساسية لمجموعة متنوعة من تطبيقات التدفق. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Stream : public System::IDisposable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [BeginRead](./beginread/)(System::ArrayPtr\<uint8_t\>, int, int, System::AsyncCallback, System::SharedPtr\<System::Object\>) | يبدأ عملية قراءة غير متزامنة. |
| virtual [BeginWrite](./beginwrite/)(System::ArrayPtr\<uint8_t\>, int, int, System::AsyncCallback, System::SharedPtr\<System::Object\>) | يبدأ عملية كتابة غير متزامنة. |
| virtual [Close](./close/)() | يغلق التدفق. |
| [CopyTo](./copyto/)(const SharedPtr\<Stream\>\&) | ينسخ البايتات إلى التدفق المحدد. |
| [CopyTo](./copyto/)(const SharedPtr\<Stream\>\&, int32_t) | ينسخ البايتات إلى التدفق المحدد، باستخدام حجم المخزن المؤقت المحدد. |
| [Dispose](./dispose/)() override | يطلق جميع الموارد المستخدمة من قبل الكائن الحالي ويغلق التدفق. |
| virtual [EndRead](./endread/)(System::SharedPtr\<System::IAsyncResult\>) | ينتظر حتى تكتمل عملية القراءة غير المتزامنة المحددة. |
| virtual [EndWrite](./endwrite/)(System::SharedPtr\<System::IAsyncResult\>) | ينهي عملية كتابة غير متزامنة. ينتظر حتى تكتمل عملية الكتابة غير المتزامنة المحددة. |
| virtual [Flush](./flush/)() | يمسح مخازن هذا التدفق ويكتب جميع البيانات المخزنة مؤقتًا إلى التخزين الأساسي. |
| virtual [FlushAsync](./flushasync/)(const Threading::CancellationToken\&) | يمسح جميع المخازن المؤقتة لهذا التدفق بشكل غير متزامن، مما يؤدي إلى كتابة أي بيانات مخزنة مؤقتًا إلى الجهاز الأساسي، ويراقب طلبات الإلغاء. |
| [FlushAsync](./flushasync/)() | يمسح جميع المخازن المؤقتة لهذا التدفق بشكل غير متزامن، مما يؤدي إلى كتابة أي بيانات مخزنة مؤقتًا إلى الجهاز الأساسي، ويراقب طلبات الإلغاء. |
| virtual [get_CanRead](./get_canread/)() const | يحدد ما إذا كان التدفق قابلًا للقراءة. |
| virtual [get_CanSeek](./get_canseek/)() const | يحدد ما إذا كان التدفق يدعم التحريك. |
| virtual [get_CanTimeout](./get_cantimeout/)() const | يحصل على قيمة تحدد ما إذا كان يمكن أن ينتهي مهلة التدفق الحالي. |
| virtual [get_CanWrite](./get_canwrite/)() const | يحدد ما إذا كان التدفق قابلًا للكتابة. |
| virtual [get_Length](./get_length/)() const | يعيد طول التدفق بالبايت. |
| virtual [get_Position](./get_position/)() const | يعيد الموضع الحالي للتدفق. |
| virtual [get_ReadTimeout](./get_readtimeout/)() const | يحصل على قيمة، بالمللي ثانية، تحدد المدة التي سيحاول فيها التدفق القراءة قبل انتهاء المهلة. |
| virtual [get_WriteTimeout](./get_writetimeout/)() const | يحصل على قيمة، بالمللي ثانية، تحدد المدة التي سيحاول فيها التدفق الكتابة قبل انتهاء المهلة. |
| virtual [Read](./read/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يقرأ عدد البايتات المحدد من التدفق ويكتبها إلى مصفوفة البايتات المحددة. |
| virtual [Read](./read/)(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) | يقرأ عدد البايتات المحدد من التدفق ويكتبها إلى مصفوفة البايتات المحددة. |
| [Read](./read/)(const System::Details::StackArray\<uint8_t, N\>\&, int32_t, int32_t) | يقرأ عدد البايتات المحدد من التدفق ويكتبها إلى مصفوفة البايتات المحددة. |
| virtual [Read](./read/)(const System::Span\<uint8_t\>\&) | يقرأ العدد المحدد من البايتات من الدفق ويكتبها إلى النطاق البايت المحدد. |
| virtual [ReadAsync](./readasync/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t, const Threading::CancellationToken\&) | يقرأ بشكل غير متزامن تسلسلًا من البايتات من الدفق الحالي، ويُحَرّك الموضع داخل الدفق بعدد البايتات المقروءة، ويراقب طلبات الإلغاء. |
| [ReadAsync](./readasync/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يقرأ بشكل غير متزامن تسلسلًا من البايتات من الدفق الحالي، ويُحَرّك الموضع داخل الدفق بعدد البايتات المقروءة، ويراقب طلبات الإلغاء. |
| virtual [ReadByte](./readbyte/)() | يقرأ بايتًا واحدًا من الدفق ويعيد قيمة عدد صحيح 32 بت مكافئة لقيمة البايت المقروء. |
| virtual [Seek](./seek/)(int64_t, SeekOrigin) | يضبط موضع التدفق الممثل بالكائن الحالي. |
| virtual [set_Position](./set_position/)(int64_t) | يضبط موضع التدفق. |
| virtual [set_ReadTimeout](./set_readtimeout/)(int) | يضبط قيمة تحدد ما إذا كان يمكن أن ينتهي مهلة التدفق الحالي. |
| virtual [set_WriteTimeout](./set_writetimeout/)(int) | يضبط قيمة، بالمللي ثانية، تحدد المدة التي سيحاول فيها التدفق القراءة قبل انتهاء المهلة. |
| virtual [SetLength](./setlength/)(int64_t) | يضبط طول التدفق الممثل بالكائن الحالي. |
| virtual [Write](./write/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يكتب النطاق الفرعي المحدد من البايتات من مصفوفة البايتات المحددة إلى الدفق. |
| virtual [Write](./write/)(const System::Details::ArrayView\<uint8_t\>\&, int32_t, int32_t) | يكتب النطاق الفرعي المحدد من البايتات من مصفوفة البايتات المحددة إلى الدفق. |
| [Write](./write/)(const System::Details::StackArray\<uint8_t, N\>\&, int32_t, int32_t) | يكتب النطاق الفرعي المحدد من البايتات من مصفوفة البايتات المحددة إلى الدفق. |
| virtual [Write](./write/)(const System::ReadOnlySpan\<uint8_t\>\&) | يكتب النطاق الفرعي المحدد من البايتات من النطاق البايت المحدد إلى الدفق. |
| virtual [WriteAsync](./writeasync/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t, const Threading::CancellationToken\&) | يكتب بشكل غير متزامن تسلسلًا من البايتات إلى الدفق الحالي، ويُحَرّك الموضع الحالي داخل هذا الدفق بعدد البايتات المكتوبة، ويراقب طلبات الإلغاء. |
| [WriteAsync](./writeasync/)(const ArrayPtr\<uint8_t\>\&, int32_t, int32_t) | يكتب بشكل غير متزامن تسلسلًا من البايتات إلى الدفق الحالي، ويُحَرّك الموضع الحالي داخل هذا الدفق بعدد البايتات المكتوبة، ويراقب طلبات الإلغاء. |
| virtual [WriteByte](./writebyte/)(uint8_t) | يكتب القيمة غير الموقعة 8‑بت المحددة إلى الدفق. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Null](./null/) | دفق بدون تخزين أساسي. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Ptr](./ptr/) | اسم مستعار لمؤشر مشترك إلى هذه الفئة. |
## انظر أيضًا

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
