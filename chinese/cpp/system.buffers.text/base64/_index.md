---
title: "System::Buffers::Text::Base64 类"
linktitle: "Base64"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::Text::Base64 类。提供在 C++ 中在二进制数据和 UTF-8 编码的 base-64 格式文本之间转换的方法。"
type: docs
weight: 100
url: /zh/cpp/system.buffers.text/base64/
---
## Base64 class


提供在二进制数据和 UTF-8 编码文本之间进行 Base-64 格式转换的方法。

```cpp
class Base64
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | 将 UTF-8 编码的 base-64 文本解码为字节跨度。 |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | 在原位解码 UTF-8 编码的 base-64 文本。 |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | 将字节跨度编码为 UTF-8 编码的 Base64 文本。 |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | 获取解码指定数量的 UTF-8 Base64 字节后产生的最大字节数。 |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | 获取对指定数量的字节进行编码后产生的最大 UTF-8 字节数。 |
## 另请参阅

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
