---
title: "System::Buffers::Text::Base64 sınıfı"
linktitle: "Base64"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::Text::Base64 sınıfı. C++'da ikili veri ile base-64 biçiminde UTF-8 kodlu metin arasında dönüşüm sağlayan yöntemler sunar."
type: docs
weight: 100
url: /tr/cpp/system.buffers.text/base64/
---
## Base64 class


Base-64 formatında ikili veri ile UTF-8 kodlu metin arasında dönüştürme için yöntemler sağlar.

```cpp
class Base64
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | UTF-8 kodlu base-64 metni bir bayt aralığına çözer. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | UTF-8 kodlu base-64 metni yerinde çözer. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Bayt aralığını UTF-8 kodlu base-64 metne kodlar. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Belirtilen sayıda UTF-8 base-64 baytının çözülmesiyle üretilen azami bayt sayısını alır. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Belirtilen sayıda baytın kodlanmasıyla üretilen azami UTF-8 bayt sayısını alır. |
## Ayrıca Bakınız

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
