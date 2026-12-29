---
title: "Méthode System::Buffers::Text::Base64::DecodeFromUtf8"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::Text::Base64::DecodeFromUtf8. Décode le texte base-64 encodé en UTF-8 en une plage d'octets en C++."
type: docs
weight: 100
url: /fr/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Décode le texte base-64 encodé en UTF-8 en une tranche d'octets.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | La plage de texte base-64 UTF-8 à décoder. |
| destination | Span\<uint8_t\> | La plage de destination pour les octets décodés. |
| consommés | int32_t\& | Le nombre d'octets source consommés. |
| écrits | int32_t\& | Le nombre d'octets écrits dans la destination. |

### ReturnValue

L'état de l'opération.

## Voir aussi

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
