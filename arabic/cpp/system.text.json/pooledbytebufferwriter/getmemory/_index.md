---
title: "System::Text::Json::PooledByteBufferWriter::GetMemory طريقة"
linktitle: "GetMemory"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Json::PooledByteBufferWriter::GetMemory طريقة. تُرجع Memory يمكن الكتابة إليه، وتضمن أن تحتوي على الأقل على sizeHint عنصرًا في C++."
type: docs
weight: 1100
url: /ar/cpp/system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory method


تُرجع [Memory](../../../system/memory/) يمكن الكتابة إليه، وتضمن أن يحتوي على الأقل **sizeHint** من العناصر.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| sizeHint | int32_t | الحد الأدنى لعدد العناصر التي يجب أن تكون متاحة. |

### ReturnValue

ذاكرة [Memory](../../../system/memory/) يمكن الكتابة إليها.

## انظر أيضًا

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
