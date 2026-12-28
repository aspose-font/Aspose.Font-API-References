---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 metodu"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font C++ için"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 metodu. C++'da kaçınılması gereken ilk UTF-8 baytının dizinini bulur."
type: docs
weight: 500
url: /tr/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Kaçırılması gereken ilk UTF-8 baytının dizinini bulur.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Tarama için UTF-8 metni. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Ayrıca Bakınız

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
