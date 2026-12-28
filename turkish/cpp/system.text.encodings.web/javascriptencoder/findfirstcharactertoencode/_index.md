---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode metodu"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font C++ için"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode metodu. C++'da kaçınılması gereken ilk UTF-16 karakterinin indeksini bulur."
type: docs
weight: 400
url: /tr/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Kaçırılması gereken ilk UTF-16 karakterinin dizinini bulur.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| text | const char16_t * | Tarama için UTF-16 metni. |
| textLength | int32_t | **text** içindeki karakter sayısı. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## Ayrıca Bakınız

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
