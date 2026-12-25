---
title: "System::Buffers::MemoryManager class"
linktitle: "MemoryManager"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::MemoryManager class. يوفر تجريدًا لإدارة كتل الذاكرة في C++."
type: docs
weight: 600
url: /ar/cpp/system.buffers/memorymanager/
---
## MemoryManager class


يوفر تجريدًا لإدارة كتل الذاكرة.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في الذاكرة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Dispose](./dispose/)() override | يقوم بتحرير مدير الذاكرة وإصدار أي موارد يحتفظ بها. |
| virtual [get_Memory](./get_memory/)() | يرجع [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | يرجع نطاقًا يلتف حول الذاكرة الأساسية. |
| virtual [Pin](./pin/)(int32_t) | يرجع مقبضًا للذاكرة التي تم تثبيتها بحيث يمكن أخذ عنوانها. |
| virtual [Unpin](./unpin/)() | يشير إلى أن الذاكرة يمكن نقلها مرة أخرى؛ يزيل تثبيت الذاكرة المثبتة مسبقًا. |

## انظر أيضًا

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
