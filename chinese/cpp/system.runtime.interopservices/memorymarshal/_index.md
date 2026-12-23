---
title: "System::Runtime::InteropServices::MemoryMarshal 类"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font 适用于 C++"
description: "System::Runtime::InteropServices::MemoryMarshal 类。提供内存编组实现。仅用于与已翻译代码的兼容性，因为 C++ 端不支持托管代码。这是一个没有实例服务的静态类型。您绝不应以任何方式在 C++ 中创建其实例。"
type: docs
weight: 200
url: /zh/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


提供内存编组实现。仅用于与已翻译代码的兼容性，因为 C++ 端不支持托管代码。这是一个没有实例服务的静态类型。无论何种方式都不应创建其实例。

```cpp
class MemoryMarshal
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | 将一种原始类型 T 的 [Span](../../system/span/) 强制转换为字节的 [Span](../../system/span/)。 |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | 将 [ReadOnlyMemory](../../system/readonlymemory/) 强制转换为可变的 [Memory](../../system/memory/)。 |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | 将一种原始类型 TFrom 的 [Span](../../system/span/) 强制转换为另一种原始类型 TTo 的 [Span](../../system/span/)。 |
| static [GetReference](./getreference/)(const Span\<T\>\&) | 获取指定 span 的第一个元素的引用。 |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | 获取指定只读 span 的第一个元素的引用。 |
## 另请参阅

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
