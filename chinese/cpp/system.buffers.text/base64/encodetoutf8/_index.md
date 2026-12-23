---
title: "System::Buffers::Text::Base64::EncodeToUtf8 方法"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::Text::Base64::EncodeToUtf8 方法。将字节跨度编码为 C++ 中的 UTF-8 编码的 Base64 文本。"
type: docs
weight: 300
url: /zh/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


将字节跨度编码为 UTF-8 编码的 Base64 文本。

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | 要编码的字节跨度。 |
| destination | Span\<uint8_t\> | 已编码文本的目标跨度。 |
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
