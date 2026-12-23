---
title: "System::ReadOnlyMemory 类"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font 适用于 C++"
description: "System::ReadOnlyMemory 类。表示一个由数组支持的只读内存段，使用 C++ 实现。"
type: docs
weight: 6000
url: /zh/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


表示由数组支持的只读内存段。

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [get_Empty](./get_empty/)() | 获取一个空的 [ReadOnlyMemory](./) 实例。 |
| [get_Span](./get_span/)() const | 获取一个只读 span，表示当前内存。 |
| [Slice](./slice/)(int32_t, int32_t) const | 创建当前只读内存的切片。 |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | 从指定的数组创建一个 [ReadOnlyMemory](./) 实例。 |
| [ToString](./tostring/)() const | 将字符只读内存转换为字符串表示。 |
| [ToString](./tostring/)() const | 将普通只读内存转换为字符串表示。 |
## 备注


在数组区域上公开只读 span，并支持切片。
## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
