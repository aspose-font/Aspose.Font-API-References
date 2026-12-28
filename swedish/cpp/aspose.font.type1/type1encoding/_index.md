---
title: "Aspose::Font::Type1::Type1Encoding klass"
linktitle: "Type1Encoding"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Type1::Type1Encoding klass. Representerar Type1Font-kodning i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.type1/type1encoding/
---
## Type1Encoding class


Representerar [Type1](../)[Font](../../aspose.font/font/) kodning.

```cpp
class Type1Encoding : public Aspose::Font::IFontEncoding,
                      public Aspose::Font::ISupportsNameAddressing
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | Avkodar Gid till unicode. Glyph-id är ett unikt nummer för en glyf, vilket beror på typsnittstypen. Till exempel: [Type1](../)s id är ett glyfnamn, en instans av ([GlyphStringId](../)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../)) klass. |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Parametriserad avkodningsmetod. Stöds inte för [Type1](../)[Font](../../aspose.font/font/) typ. |
| [Encode](./encode/)(uint32_t, uint32_t) override | Kodar glyfen. För TTF-typsnitt är teckenkoden unicode. Stöds inte för [Type1](../)[Font](../../aspose.font/font/) typer. |
| [GetNameToCharCodeIndex](./getnametocharcodeindex/)() override | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i [Font](../../aspose.font/font/) kodning "tabell". |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Avkodar Gid till Unicode. Glyph-id är ett unikt nummer för en glyf, vilket beror på typsnittstypen. Till exempel: [Type1](../)s id är ett glyfnamn, en instans av ([GlyphStringId](../)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../)) klass. |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Returnerar GlyphId för unicode. Eller notdef om typsnittet inte innehåller en glyf för unicode. Glyph-id är ett unikt nummer för en glyf, vilket beror på typsnittstypen. Till exempel: [Type1](../)s id är ett glyfnamn, en instans av ([GlyphStringId](../)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../)) klass. |
## Se även

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Class [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* Namespace [Aspose::Font::Type1](../)
* Library [Aspose.Font for C++](../../)
