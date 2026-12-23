---
title: "System::Text::DecoderFallbackBuffer::Fallback 方法"
linktitle: "回退"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::DecoderFallbackBuffer::Fallback 方法。实现 C++ 中的实际回退过程。"
type: docs
weight: 100
url: /zh/cpp/system.text/decoderfallbackbuffer/fallback/
---
## DecoderFallbackBuffer::Fallback method


实现实际的回退过程。

```cpp
virtual bool System::Text::DecoderFallbackBuffer::Fallback(ArrayPtr<uint8_t> bytesUnknown, int index)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| bytesUnknown | ArrayPtr\<uint8_t\> | [Array](../../../system/array/) 包含解码器无法解码的字节。 |
| index | int | [Index](../../../system/index/) 触发错误的字节的索引。 |

### ReturnValue

如果缓冲区处理未知字节则为 true，否则如果忽略它们则为 false。

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DecoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
