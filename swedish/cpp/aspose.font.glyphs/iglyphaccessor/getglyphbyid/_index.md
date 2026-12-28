---
title: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById‑metod"
linktitle: "GetGlyphById"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById‑metod. Returnerar glyph enligt glyph‑id. Glyph‑id är ett unikt nummer för en glyph, som beror på teckensnittstyp. GlyphId – avledd objekt. Till exempel: Type1:s id är ett glyph‑namn, en instans av (GlyphStringId)-klassen. TTF:s id är ett heltalsindex, en instans av (GlyphUInt32Id)-klassen i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


Returnerar glyph enligt glyph id. [Glyph](../../glyph/) id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. [GlyphId](../../glyphid/) – avledd objekt. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyph namn, en instans av ([GlyphStringId](../../glyphstringid/)) klass. TTF's id är ett heltalsindex, en instans av ([GlyphUInt32Id](../../glyphuint32id/)) klass.

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const System::SharedPtr\<GlyphId\>\& | glyph‑ID. |

### ReturnValue

[Glyph](../../glyph/)

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
