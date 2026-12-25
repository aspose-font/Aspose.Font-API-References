---
title: "طريقة System::Buffers::ArrayBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::ArrayBufferWriter::GetMemory. تُرجع Memory للكتابة إليه بحيث يكون على الأقل بطول الطلب (المحدد بـsizeHint). إذا لم يتم توفير sizeHint (أو كان يساوي 0)، يتم إرجاع مخزن غير فارغ في C++."
type: docs
weight: 900
url: /ar/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


تُرجع [Memory](../../../system/memory/) للكتابة إليه بحيث يكون على الأقل بطول الطلب (المحدد بـ**sizeHint**). إذا لم يتم توفير **sizeHint** (أو كان يساوي 0)، يتم إرجاع مخزن غير فارغ.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| sizeHint | int32_t | الحد الأدنى لعدد العناصر التي يجب أن تكون متاحة. |

### ReturnValue

ذاكرة [Memory](../../../system/memory/) يمكن الكتابة إليها.
## ملاحظات



هذا لن يُعيد أبداً [Memory](../../../system/memory/) فارغاً.

لا يوجد ضمان بأن الاستدعاءات المتتالية ستعيد نفس المخزن المؤقت أو مخزن مؤقت بنفس الحجم.

يجب عليك طلب مخزن مؤقت جديد بعد استدعاء Advance لمتابعة كتابة المزيد من البيانات ولا يمكنك الكتابة إلى مخزن تم الحصول عليه مسبقًا.

## انظر أيضًا

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
