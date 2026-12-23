---
title: "System::Buffers::MemoryHandle class"
linktitle: "MemoryHandle"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::MemoryHandle 类。表示 C++ 中内存块的句柄。"
type: docs
weight: 500
url: /zh/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


表示对内存块的句柄。

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | 释放内存句柄持有的资源。 |
| [get_Pointer](./get_pointer/)() const | 获取与此句柄关联的原始内存指针。 |
| [MemoryHandle](./memoryhandle/)(void *) | 初始化 [MemoryHandle](./) 类型的新实例。 |
## 备注


此值类型封装原始内存指针并提供一次性句柄抽象。它用于在缓冲区相关的 API 中表示对内存区域的所有权。实际的内存管理（分配和释放）并非由此类型执行。所有对象在 C++ 中都是不可移动的，因此它仅持有指向内存块的指针。
## 另请参阅

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
