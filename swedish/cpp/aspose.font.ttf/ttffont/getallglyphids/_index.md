---
title: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds metod"
linktitle: "GetAllGlyphIds"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds metod. Returnerar en array med alla glyph-id:n, tillgängliga i teckensnittet. Glyph-id är ett unikt nummer för en glyph, som är beroende av teckensnittstypen. TTF-teckensnittsglyph-id kan vara en instans av klassen (GlyphStringId) eller klassen (GlyphUInt32Id). Namn (string)-glyph-adressering stöds för TTF-teckensnitt via Post-tabellmappning. Om ett CFF-teckensnitt finns inuti, används CFF-strukturer för att adressera glyphs efter namn i C++."
type: docs
weight: 1700
url: /sv/cpp/aspose.font.ttf/ttffont/getallglyphids/
---
## TtfFont::GetAllGlyphIds method


Returnerar en array med alla glyph-id:n, tillgängliga i [Font](../../../aspose.font/font/). Glyph-id är ett unikt nummer för en glyph, som är beroende av teckensnittstypen. TTF-[Font](../../../aspose.font/font/) glyph-id kan vara en instans av ([GlyphStringId](../)) klass eller ([GlyphUInt32Id](../)) klass. Namn (string)-glyph-adressering stöds för TTF-teckensnitt via Post-tabellmappning. Om ett CFF-[Font](../../../aspose.font/font/) finns inuti, används CFF-strukturer för att adressera glyphs efter namn.

```cpp
System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::Ttf::TtfFont::GetAllGlyphIds() override
```


### ReturnValue

Glyph-identifierare.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
