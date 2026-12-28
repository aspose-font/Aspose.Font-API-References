---
title: "Aspose::Font::IFontEncoding-klass"
linktitle: "IFontEncoding"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontEncoding-klass. Definierar ett gränssnitt för Font-kodning i C++."
type: docs
weight: 1400
url: /sv/cpp/aspose.font/ifontencoding/
---
## IFontEncoding class


Definierar ett gränssnitt för [Font](../font/) kodning.

```cpp
class IFontEncoding : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [DecodeToGid](./decodetogid/)(uint32_t) | Avkodar en teckenkod och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyph, som är beroende av typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyph-namn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). Obs: teckenkod är inte nödvändigtvis unicode. Teckenkod är ett teckenindex i [Font](../font/) kodningens "tabell". |
| virtual [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) | Parametriserad avkodningsmetod. |
| virtual [Encode](./encode/)(uint32_t, uint32_t) | Kodar glyphen. För TTF-typsnitt är charCode unicode. |
| virtual [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Avkodar Gid till unicode. Glyph-id är ett unikt nummer för ett glyph, som är beroende av typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyph-namn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
| virtual [UnicodeToGid](./unicodetogid/)(uint32_t) | Avkodar en unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyph, som är beroende av typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyph-namn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
