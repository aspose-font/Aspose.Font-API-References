---
title: "Aspose::Font::Glyphs::IGlyphAccessor-klass"
linktitle: "IGlyphAccessor"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor-klass. Definierar funktionalitet för att hämta angivna glyph‑identifierare och glyphs i C++."
type: docs
weight: 1000
url: /sv/cpp/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor class


Definierar funktionalitet för att hämta angivna glyfid och glyfer.

```cpp
class IGlyphAccessor : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | [Glyph](../glyph/) id-typspecifikation. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Returnerar alla glyph‑id:n, tillgängliga i [Font](../../aspose.font/font/). [Glyph](../glyph/) id är ett unikt nummer för en glyph, som är typsnittsberoende. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../glyphstringid/)) klass. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../glyphuint32id/)) klass. |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<GlyphId\>\&) | Returnerar glyph efter glyph‑id. [Glyph](../glyph/) id är ett unikt nummer för en glyph, som är typsnittsberoende. [GlyphId](../glyphid/) – avledd objekt. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../glyphstringid/)) klass. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../glyphuint32id/)) klass. |
| virtual [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) | Hämta teckenrepresentation för text. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
