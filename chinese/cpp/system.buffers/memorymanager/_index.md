---
title: "System::Buffers::MemoryManager 类"
linktitle: "MemoryManager"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::MemoryManager 类。提供用于在 C++ 中管理内存块的抽象。"
type: docs
weight: 600
url: /zh/cpp/system.buffers/memorymanager/
---
## MemoryManager class


提供用于管理内存块的抽象。

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| 参数 | 描述 |
| --- | --- |
| T | 内存中元素的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Dispose](./dispose/)() override | 释放内存管理器并释放其持有的任何资源。 |
| virtual [get_Memory](./get_memory/)() | 返回一个 [Memory<T>](../../system/memory/)。 |
| virtual [GetSpan](./getspan/)() | 返回一个包装底层内存的 span。 |
| virtual [Pin](./pin/)(int32_t) | 返回一个已固定的内存句柄，以便可以获取其地址。 |
| virtual [Unpin](./unpin/)() | 指示内存可以再次移动；取消固定先前固定的内存。 |

## 另请参阅

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
