---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode 方法"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode 方法。查找在 C++ 中需要转义的第一个 UTF-16 字符的索引。"
type: docs
weight: 400
url: /zh/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


查找需要转义的第一个 UTF-16 字符的索引。

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文本 | const char16_t * | 要扫描的 UTF-16 文本。 |
| textLength | int32_t | **text** 中的字符数。 |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## 另请参阅

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
