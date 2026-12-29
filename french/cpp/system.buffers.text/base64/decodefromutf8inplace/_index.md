---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace méthode"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font pour C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace méthode. Décode le texte base-64 encodé en UTF-8 sur place en C++."
type: docs
weight: 200
url: /fr/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Décode le texte base-64 encodé en UTF-8 sur place.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| tampon | Span\<uint8_t\> | Le tampon contenant le texte base-64 UTF-8 ; en cas de succès, il contient les octets décodés. |
| bytesWritten | int32_t\& | Le nombre d'octets écrits après le décodage. |

### ReturnValue

L'état de l'opération.

## Voir aussi

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
