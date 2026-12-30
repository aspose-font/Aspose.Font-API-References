---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method. يجد فهرس أول بايت UTF-8 يحتاج إلى الهروب في C++."
type: docs
weight: 500
url: /ar/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


يبحث عن فهرس أول بايت UTF-8 يحتاج إلى الهروب.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | نص UTF-8 للمسح. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## انظر أيضًا

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
