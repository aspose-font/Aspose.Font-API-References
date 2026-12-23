---
title: "System::Memory 类"
linktitle: "Memory"
second_title: "Aspose.Font 适用于 C++"
description: "System::Memory 类。表示一个由数组支持的可变内存段，在 C++ 中使用。"
type: docs
weight: 5000
url: /zh/cpp/system/memory/
---
## Memory class


表示由数组支持的可变内存段。

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | 将此内存的内容复制到目标内存。 |
| static [get_Empty](./get_empty/)() | 获取一个空的 [Memory](./) 实例。 |
| [get_Span](./get_span/)() const | 获取表示当前内存的 span。 |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | 隐式将 [Memory](./) 转换为 [ReadOnlyMemory](../readonlymemory/)。 |
| [Slice](./slice/)(int32_t, int32_t) const | 创建当前内存的切片。 |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | 从指定的数组创建一个 [Memory](./) 实例。 |
| [ToString](./tostring/)() const | 将字符内存转换为字符串表示。 |
| [ToString](./tostring/)() const | 将普通内存转换为字符串表示形式。 |
| [TryCopyTo](./trycopyto/)(const Memory\&) | 尝试将此内存的内容复制到目标内存。 |
## 备注


公开数组区域的跨度，并支持切片和复制。
## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
