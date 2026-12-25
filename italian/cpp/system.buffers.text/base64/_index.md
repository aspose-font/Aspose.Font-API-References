---
title: "System::Buffers::Text::Base64 class"
linktitle: "Base64"
second_title: "Aspose.Font per C++"
description: "System::Buffers::Text::Base64 class. Fornisce metodi per la conversione tra dati binari e testo codificato UTF-8 in formato base-64 in C++."
type: docs
weight: 100
url: /it/cpp/system.buffers.text/base64/
---
## Base64 class


Fornisce metodi per convertire dati binari in testo codificato UTF-8 in formato base-64.

```cpp
class Base64
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Decodifica testo base-64 codificato UTF-8 in uno span di byte. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Decodifica testo base-64 codificato UTF-8 in loco. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Codifica lo span di byte in testo base-64 codificato UTF-8. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Restituisce il numero massimo di byte prodotti decodificando il numero specificato di byte base-64 UTF-8. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Restituisce il numero massimo di byte UTF-8 prodotti codificando il numero specificato di byte. |
## Vedi anche

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
