---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode طريقة"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode method. يجد فهرس أول حرف UTF-16 يحتاج إلى الهروب في C++."
type: docs
weight: 400
url: /ar/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


يبحث عن فهرس أول حرف UTF-16 يحتاج إلى الهروب.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| نص | const char16_t * | نص UTF-16 للمسح. |
| textLength | int32_t | عدد الأحرف في **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## انظر أيضًا

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
