---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 méthode"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font pour C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 méthode. Échappe une tranche d'entrée UTF-8 dans une tranche de destination UTF-8 en C++."
type: docs
weight: 300
url: /fr/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Échappe une plage d'entrée UTF-8 vers une plage de destination UTF-8.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Le texte source UTF-8. |
| destination | Span\<uint8_t\> | Le tampon de destination pour la sortie échappée. |
| bytesConsumed | int32_t\& | Le nombre d'octets source consommés. |
| bytesWritten | int32_t\& | Le nombre d'octets de destination écrits. |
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
