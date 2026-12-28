---
title: "System::Text::CodePagesEncodingProvider klass"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font för C++"
description: "System::Text::CodePagesEncodingProvider klass. Representerar en kodningsleverantör som tillhandahåller kodningar för specifika kodsidor i C++."
type: docs
weight: 200
url: /sv/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Representerar en kodningsleverantör som tillhandahåller kodningar för specifika kodsidor.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [get_Instance](./get_instance/)() | Hämtar singleton‑instansen av [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Hämtar kodningen som är associerad med det angivna namnet. |
| [GetEncoding](./getencoding/)(int) override | Hämtar kodningen som är associerad med den angivna kodsidens identifierare. |
## Anmärkningar


Denna klass används vanligtvis för att registrera och hämta kodningar för [Windows](../../system.windows/) kodsidor (t.ex. Windows-1252, ISO-8859-1) som inte stöds som standard i den vanliga [Encoding](../encoding/) klassen och som annars endast är tillgängliga i skrivbordsversionen av .NET Framework.
## Se även

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
