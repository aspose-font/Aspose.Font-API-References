---
title: "System::Buffers::Text::Base64::DecodeFromUtf8 method"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8 方法。将 UTF-8 编码的 base-64 文本解码为 C++ 中的字节跨度。"
type: docs
weight: 100
url: /zh/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


将 UTF-8 编码的 base-64 文本解码为字节跨度。

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | 要解码的 UTF-8 base-64 文本跨度。 |
| destination | Span\<uint8_t\> | 已解码字节的目标跨度。 |
| consumed | int32_t\& | 已消耗的源字节数。 |
| written | int32_t\& | 写入目标的字节数。 |

### ReturnValue

操作的状态。

## 另请参阅

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
