---
title: "فئة System::Buffers::IBufferWriter"
linktitle: "IBufferWriter"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Buffers::IBufferWriter. تمثل مستقبِل للبيانات يمكن للمستهلك كتابة البيانات فيه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 400
url: /ar/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


تمثل مستقبِل للبيانات يمكن للمستهلك كتابة البيانات فيه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر المحتفظ به بواسطة الكاتب. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | يُخطر تنفيذ [IBufferWriter](./) بأن **count** عنصرًا قد كُتِبَت إلى المخرج. |
| virtual [GetMemory](./getmemory/)(int32_t) | يرجع كائن [Memory](../../system/memory/) يمكن الكتابة إليه، ويضمن أن يحتوي على الأقل على **sizeHint** عنصر. |
| virtual [GetSpan](./getspan/)(int32_t) | يرجع كائن [Span](../../system/span/) يمكن الكتابة إليه، ويضمن أن يحتوي على الأقل على **sizeHint** عنصر. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
