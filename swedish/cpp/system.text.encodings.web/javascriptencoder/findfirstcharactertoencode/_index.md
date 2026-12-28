---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode‑metod"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font för C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode‑metod. Hittar indexet för det första UTF-16-tecknet som måste kodas om i C++."
type: docs
weight: 400
url: /sv/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Hittar indexet för det första UTF-16-tecknet som måste escapas.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | const char16_t * | UTF-16‑texten att skanna. |
| textLength | int32_t | Antalet tecken i **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## Se även

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
