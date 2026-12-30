---
title: "الفئة System::Buffers::ArrayBufferWriter"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Buffers::ArrayBufferWriter. تمثل مخرجًا قائمًا على كومة ومبنيًا على مصفوفة يمكن كتابة البيانات إليه في C++."
type: docs
weight: 100
url: /ar/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


يمثل مستودع إخراج قائم على الذاكرة المؤقتة ومبني على مصفوفة يمكن كتابة البيانات فيه.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر التي يحتفظ بها الكاتب. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Advance](./advance/)(int32_t) override | يُخطر الكاتب بأن **count** من البيانات تم كتابتها إلى Span/Memory الناتج. |
| [ArrayBufferWriter](./arraybufferwriter/)() | ينشئ مثلاً من [ArrayBufferWriter](./)، يمكن كتابة البيانات إليه، بسعة أولية افتراضية. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | ينشئ مثلاً من [ArrayBufferWriter](./)، يمكن كتابة البيانات إليه، بسعة أولية محددة. |
| [Clear](./clear/)() | يمسح البيانات المكتوبة إلى المخزن الأساسي. |
| [get_Capacity](./get_capacity/)() const | يعيد إجمالي مساحة المخزن الأساسي. |
| [get_FreeCapacity](./get_freecapacity/)() const | يعيد مقدار المساحة المتاحة التي لا يزال يمكن الكتابة فيها دون إجبار المخزن الأساسي على النمو. |
| [get_WrittenCount](./get_writtencount/)() const | يعيد مقدار البيانات المكتوبة إلى المخزن الأساسي حتى الآن. |
| [get_WrittenMemory](./get_writtenmemory/)() const | يعيد البيانات المكتوبة إلى المخزن الأساسي حتى الآن، كـ [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | يعيد البيانات المكتوبة إلى المخزن الأساسي حتى الآن، كـ [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | يعيد [Memory](../../system/memory/) للكتابة يكون على الأقل بطول الطلب (المحدد بـ **sizeHint**). إذا لم يُحدد **sizeHint** (أو كان يساوي 0)، يتم إرجاع مخزن غير فارغ. |
| [GetSpan](./getspan/)(int32_t) override | يعيد [Span](../../system/span/) للكتابة يكون على الأقل بطول الطلب (المحدد بـ **sizeHint**). إذا لم يُحدد **sizeHint** (أو كان يساوي 0)، يتم إرجاع مخزن غير فارغ. |
| [ResetWrittenCount](./resetwrittencount/)() | يعيد ضبط البيانات المكتوبة إلى المخزن الأساسي دون تصفير محتواه. |

## انظر أيضًا

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
