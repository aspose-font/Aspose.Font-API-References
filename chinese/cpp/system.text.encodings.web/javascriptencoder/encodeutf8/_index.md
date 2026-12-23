---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 方法"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 方法。在 C++ 中将 UTF-8 输入跨度转义为 UTF-8 目标跨度。"
type: docs
weight: 300
url: /zh/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


将 UTF-8 输入跨度转义为 UTF-8 目标跨度。

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | 源 UTF-8 文本。 |
| destination | Span\<uint8_t\> | 转义输出的目标缓冲区。 |
| bytesConsumed | int32_t\& | 已消耗的源字节数。 |
| bytesWritten | int32_t\& | 已写入的目标字节数。 |
| isFinalBlock | bool | 这是否是输入的最后一个块。 |

### ReturnValue

操作状态。

## 另请参阅

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
