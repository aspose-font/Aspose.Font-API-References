---
title: "Méthode System::Buffers::Text::Base64::EncodeToUtf8"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::Text::Base64::EncodeToUtf8. Encode la plage d'octets en texte base-64 encodé en UTF-8 en C++."
type: docs
weight: 300
url: /fr/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Encode la tranche d'octets en texte base-64 encodé en UTF-8.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | La plage d'octets à encoder. |
| destination | Span\<uint8_t\> | La plage de destination pour le texte encodé. |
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
