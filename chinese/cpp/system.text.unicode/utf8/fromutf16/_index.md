---
title: "System::Text::Unicode::Utf8::FromUtf16 方法"
linktitle: "FromUtf16"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Unicode::Utf8::FromUtf16 方法。将 UTF-16 字符的 span 转换为 UTF-8 字节的 span（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


将 UTF-16 字符序列转换为 UTF-8 字节序列。

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | ReadOnlySpan\<char16_t\> | UTF-16 源字符。 |
| destination | Span\<uint8_t\> | UTF-8 字节的目标缓冲区。 |
| charsRead | int32_t\& | 已消耗的源字符数。 |
| bytesWritten | int32_t\& | 已写入的目标字节数。 |
| replaceInvalidSequences | bool | 是否使用替换字符替换无效序列。 |
| isFinalBlock | bool | 这是否是输入的最后一个块。 |

### ReturnValue

操作状态。

## 另请参阅

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
