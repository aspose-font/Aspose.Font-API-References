---
title: "System::Buffers::IBufferWriter::GetMemory طريقة"
linktitle: "GetMemory"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::IBufferWriter::GetMemory طريقة. تُرجع كائن Memory يمكن الكتابة إليه، وتضمن أن يحتوي على الأقل sizeHint من العناصر في C++."
type: docs
weight: 200
url: /ar/cpp/system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory method


تُرجع [Memory](../../../system/memory/) يمكن الكتابة إليه، وتضمن أن يحتوي على الأقل **sizeHint** من العناصر.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| sizeHint | int32_t | الحد الأدنى لعدد العناصر التي يجب أن تكون متاحة. |

### ReturnValue

ذاكرة [Memory](../../../system/memory/) يمكن الكتابة إليها.

## انظر أيضًا

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
