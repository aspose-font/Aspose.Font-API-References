---
title: "System::Buffers::Text::Base64-klass"
linktitle: "Base64"
second_title: "Aspose.Font för C++"
description: "System::Buffers::Text::Base64-klass. Tillhandahåller metoder för att konvertera mellan binär data och UTF-8-kodad text i base-64-format i C++."
type: docs
weight: 100
url: /sv/cpp/system.buffers.text/base64/
---
## Base64 class


Tillhandahåller metoder för att konvertera mellan binär data och UTF-8-kodad text i base-64-format.

```cpp
class Base64
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Avkodar UTF-8-kodad base-64-text till ett spann av byte. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Avkodar UTF-8-kodad base-64-text på plats. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Kodar spannet av byte till UTF-8-kodad base-64-text. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Hämtar det maximala antalet byte som produceras vid avkodning av det angivna antalet UTF-8 base-64-byte. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Hämtar det maximala antalet UTF-8-byte som produceras vid kodning av det angivna antalet byte. |
## Se även

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
