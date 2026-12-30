---
title: "System::Buffers::Text::Base64 class"
linktitle: "Base64"
second_title: "Aspose.Font pour C++"
description: "System::Buffers::Text::Base64 class. Fournit des méthodes pour convertir entre des données binaires et du texte encodé en UTF-8 au format base-64 en C++."
type: docs
weight: 100
url: /fr/cpp/system.buffers.text/base64/
---
## Base64 class


Fournit des méthodes pour convertir entre des données binaires et du texte encodé en UTF-8 au format base-64.

```cpp
class Base64
```

## Méthodes

| Méthode | Description |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Décode le texte base-64 encodé en UTF-8 en une tranche d'octets. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Décode le texte base-64 encodé en UTF-8 sur place. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Encode la tranche d'octets en texte base-64 encodé en UTF-8. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Obtient le nombre maximal d'octets produits par le décodage du nombre spécifié d'octets base-64 en UTF-8. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Obtient le nombre maximal d'octets UTF-8 produits par l'encodage du nombre spécifié d'octets. |
## Voir aussi

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
