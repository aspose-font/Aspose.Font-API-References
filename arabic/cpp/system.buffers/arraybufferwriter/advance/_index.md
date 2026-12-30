---
title: "طريقة System::Buffers::ArrayBufferWriter::Advance"
linktitle: "Advance"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::ArrayBufferWriter::Advance. تُخبر الكاتب بأن عددًا من البيانات تم كتابتها إلى Span/Memory الناتج في C++."
type: docs
weight: 200
url: /ar/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


يُخطر الكاتب بأن **count** من البيانات تم كتابتها إلى Span/Memory الناتج.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| عدد | int32_t | عدد العناصر التي تم كتابتها. |
## ملاحظات



يجب عليك طلب مخزن مؤقت جديد بعد استدعاء Advance لمتابعة كتابة المزيد من البيانات ولا يمكنك الكتابة إلى مخزن تم الحصول عليه مسبقًا.

## انظر أيضًا

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
