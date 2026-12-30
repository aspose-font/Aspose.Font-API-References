---
title: "System::Buffers::ArrayBufferWriter::GetSpan طريقة"
linktitle: "GetSpan"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan طريقة. تُرجع Span للكتابة إليه يكون على الأقل بطول الطلب (المحدد بـ sizeHint). إذا لم يتم توفير sizeHint (أو كان يساوي 0)، يتم إرجاع مخزن مؤقت غير فارغ في C++."
type: docs
weight: 1000
url: /ar/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


تُرجع [Span](../../../system/span/) للكتابة إليه يكون على الأقل بطول الطلب (المحدد بـ **sizeHint**). إذا لم يتم توفير **sizeHint** (أو كان يساوي 0)، يتم إرجاع مخزن مؤقت غير فارغ.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| sizeHint | int32_t | الحد الأدنى لعدد العناصر التي يجب أن تكون متاحة. |

### ReturnValue

واحد من [Span](../../../system/span/) يمكن الكتابة إليه.
## ملاحظات



هذا لن يُعيد أبداً [Span](../../../system/span/) فارغاً.

لا يوجد ضمان بأن الاستدعاءات المتتالية ستعيد نفس المخزن المؤقت أو مخزن مؤقت بنفس الحجم.

يجب عليك طلب مخزن مؤقت جديد بعد استدعاء Advance لمتابعة كتابة المزيد من البيانات ولا يمكنك الكتابة إلى مخزن تم الحصول عليه مسبقًا.

## انظر أيضًا

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
