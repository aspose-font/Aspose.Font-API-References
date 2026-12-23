---
title: "System::Text::Json::JsonMemoryMarshal 类"
linktitle: "JsonMemoryMarshal"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::JsonMemoryMarshal 类。用于 C++ 中 JSON 读取器/写入器实现的字节跨度编组助手。"
type: docs
weight: 1100
url: /zh/cpp/system.text.json/jsonmemorymarshal/
---
## JsonMemoryMarshal class


JSON 读取器/写入器实现使用的字节跨度封送辅助工具。

```cpp
class JsonMemoryMarshal
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [Cast](./cast/)(const ReadOnlySpan\<TFrom\>\&) | 将只读跨度的原始类型 TFrom 转换为另一种原始类型 TTo。 |
| static [Read](./read/)(const ReadOnlySpan\<uint8_t\>\&) | 从指定字节跨度的起始位置读取类型为 T 的值。 |
| static [Read](./read/)(const Span\<uint8_t\>\&) | 从指定字节跨度的起始位置读取类型为 T 的值。 |
| static [Write](./write/)(const Span\<uint8_t\>\&, T\&) | 将类型为 T 的值写入指定字节跨度的起始位置。 |
## 另请参阅

* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
