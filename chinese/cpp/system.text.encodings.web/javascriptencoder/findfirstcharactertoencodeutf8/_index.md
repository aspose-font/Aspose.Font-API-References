---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 方法"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 方法。查找在 C++ 中需要转义的第一个 UTF-8 字节的索引。"
type: docs
weight: 500
url: /zh/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


查找需要转义的第一个 UTF-8 字节的索引。

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | 要扫描的 UTF-8 文本。 |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## 另请参阅

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
