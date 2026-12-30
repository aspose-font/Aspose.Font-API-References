---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode-Methode"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font für C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode-Methode. Findet den Index des ersten UTF-16‑Zeichens, das in C++ escaped werden muss."
type: docs
weight: 400
url: /de/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Findet den Index des ersten UTF-16-Zeichens, das escaped werden muss.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | const char16_t * | Der zu durchsuchende UTF-16‑Text. |
| textLength | int32_t | Die Anzahl der Zeichen in **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## Siehe auch

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
