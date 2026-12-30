---
title: "Méthode Encode de System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "Encode"
second_title: "Aspose.Font pour C++"
description: "Méthode Encode de System::Text::Encodings::Web::JavaScriptEncoder. Échappe un segment d'entrée UTF-16 vers un segment de destination UTF-16 en C++."
type: docs
weight: 200
url: /fr/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Échappe une plage d'entrée UTF-16 vers une plage de destination UTF-16.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| text | ReadOnlySpan\<char16_t\> | Le texte source UTF-16. |
| destination | Span\<char16_t\> | Le tampon de destination pour la sortie échappée. |
| charsConsumed | int32_t\& | Le nombre de caractères source consommés. |
| charsWritten | int32_t\& | Le nombre de caractères de destination écrits. |
| isFinalBlock | bool | Indique s'il s'agit du dernier bloc d'entrée. |

### ReturnValue

L'état de l'opération.

## Voir aussi

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
