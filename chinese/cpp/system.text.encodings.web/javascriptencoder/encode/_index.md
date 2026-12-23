---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode 方法"
linktitle: "Encode"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode 方法。将 UTF-16 输入跨度转义为 C++ 中的 UTF-16 目标跨度。"
type: docs
weight: 200
url: /zh/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


将 UTF-16 输入跨度转义为 UTF-16 目标跨度。

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文本 | ReadOnlySpan\<char16_t\> | 源 UTF-16 文本。 |
| destination | Span\<char16_t\> | 转义输出的目标缓冲区。 |
| charsConsumed | int32_t\& | 已消耗的源字符数。 |
| charsWritten | int32_t\& | 已写入的目标字符数。 |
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
