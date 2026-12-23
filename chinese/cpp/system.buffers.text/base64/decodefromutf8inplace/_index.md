---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace 方法"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace 方法。在 C++ 中原位解码 UTF-8 编码的 Base64 文本。"
type: docs
weight: 200
url: /zh/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


在原位解码 UTF-8 编码的 base-64 文本。

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | Span\<uint8_t\> | 包含 UTF-8 Base64 文本的缓冲区；成功时包含已解码的字节。 |
| bytesWritten | int32_t\& | 解码后写入的字节数。 |

### ReturnValue

操作的状态。

## 另请参阅

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
