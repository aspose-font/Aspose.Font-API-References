---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode méthode"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font pour C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode méthode. Trouve l'index du premier caractère UTF-16 qui doit être échappé en C++."
type: docs
weight: 400
url: /fr/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Trouve l'index du premier caractère UTF-16 qui doit être échappé.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| text | const char16_t * | Le texte UTF-16 à analyser. |
| textLength | int32_t | Le nombre de caractères dans **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## Voir aussi

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
