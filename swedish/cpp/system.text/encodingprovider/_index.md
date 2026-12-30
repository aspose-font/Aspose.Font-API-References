---
title: "System::Text::EncodingProvider-klass"
linktitle: "EncodingProvider"
second_title: "Aspose.Font för C++"
description: "System::Text::EncodingProvider-klass. Representerar en basklass för kodningsleverantörer som tillhandahåller teckenkodningsinformation i C++."
type: docs
weight: 2100
url: /sv/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Representerar en basklass för kodningsleverantörer som tillhandahåller teckenkodningsinformation.

```cpp
class EncodingProvider : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Hämtar kodningen som är associerad med det angivna namnet. |
| virtual [GetEncoding](./getencoding/)(int) | Hämtar kodningen som är associerad med den angivna kodsidens identifierare. |
## Anmärkningar


Deriverade klasser åsidosätter GetEncoding‑metoderna för att tillhandahålla stöd för specifika teckenkodningar eller för att åsidosätta systemets standardbeteende för kodningsupplösning.
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
