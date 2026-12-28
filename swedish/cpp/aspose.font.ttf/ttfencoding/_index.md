---
title: "Aspose::Font::Ttf::TtfEncoding klass"
linktitle: "TtfEncoding"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfEncoding klass. Representerar TTF‑typsnittskodning i C++."
type: docs
weight: 400
url: /sv/cpp/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class


Representerar TTF [Font](../../aspose.font/font/) kodning.

```cpp
class TtfEncoding : public Aspose::Font::IFontEncoding
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | TTF [Font](../../aspose.font/font/)'s DecodeToGlyphId‑implementation hittar unicode‑tabellen och returnerar tecken‑id för en unicode‑tecken. Tecken‑id är ett unikt nummer för ett tecken, som beror på typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett teckennamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Parametriserad version tillåter att använda en specifik CMap‑tabell (inte unicode). |
| [Encode](./encode/)(uint32_t, uint32_t) override | Kodar tecknet. För TTF‑typsnitt är teckenkoden unicode. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Avkodar tecken‑id till unicode. Tecken‑id är ett unikt nummer för ett tecken, som beror på typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett teckennamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Avkodar en unicode och returnerar tecken‑id. |
## Se även

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
