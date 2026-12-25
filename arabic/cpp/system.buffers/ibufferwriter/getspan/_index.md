---
title: "System::Buffers::IBufferWriter::GetSpan طريقة"
linktitle: "GetSpan"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::IBufferWriter::GetSpan طريقة. تُرجع Span يمكن الكتابة إليه، وتضمن أن يحتوي على الأقل sizeHint من العناصر في C++."
type: docs
weight: 300
url: /ar/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


تُرجع [Span](../../../system/span/) يمكن الكتابة إليه، وتضمن أن يحتوي على الأقل **sizeHint** من العناصر.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| sizeHint | int32_t | الحد الأدنى لعدد العناصر التي يجب أن تكون متاحة. |

### ReturnValue

واحد من [Span](../../../system/span/) يمكن الكتابة إليه.

## انظر أيضًا

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
