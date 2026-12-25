---
title: "Metodo System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8. Trova l'indice del primo byte UTF-8 che deve essere escapato in C++."
type: docs
weight: 500
url: /it/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Trova l'indice del primo byte UTF-8 che deve essere escapato.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Il testo UTF-8 da analizzare. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Vedi anche

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
