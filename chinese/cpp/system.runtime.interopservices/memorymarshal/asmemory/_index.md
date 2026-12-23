---
title: "System::Runtime::InteropServices::MemoryMarshal::AsMemory method"
linktitle: "AsMemory"
second_title: "Aspose.Font 适用于 C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsMemory 方法。将 ReadOnlyMemory 转换为 C++ 中可变的 Memory。"
type: docs
weight: 200
url: /zh/cpp/system.runtime.interopservices/memorymarshal/asmemory/
---
## MemoryMarshal::AsMemory method


将 [ReadOnlyMemory](../../../system/readonlymemory/) 转换为可变的 [Memory](../../../system/memory/)。

```cpp
template<typename T> static Memory<T> System::Runtime::InteropServices::MemoryMarshal::AsMemory(const ReadOnlyMemory<T> &memory)
```


| 参数 | 描述 |
| --- | --- |
| T | [ReadOnlyMemory](../../../system/readonlymemory/) 中元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| memory | const ReadOnlyMemory\<T\>\& | 要转换的 [ReadOnlyMemory](../../../system/readonlymemory/)。 |

### ReturnValue

一个表示与 [ReadOnlyMemory](../../../system/readonlymemory/) 相同内存的 [Memory](../../../system/memory/) 对象。

## 另请参阅

* Class [Memory](../../../system/memory/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
