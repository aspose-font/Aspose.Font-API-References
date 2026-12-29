---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 méthode"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font pour C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 méthode. Trouve l'index du premier octet UTF-8 qui doit être échappé en C++."
type: docs
weight: 500
url: /fr/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Trouve l'index du premier octet UTF-8 qui doit être échappé.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Le texte UTF-8 à analyser. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Voir aussi

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
