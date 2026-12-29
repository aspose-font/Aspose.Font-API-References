---
title: "Aspose::Font::Font::GetGlyphById method"
linktitle: "GetGlyphById"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Font::GetGlyphById method. Returnerar glyf enligt glyfid. Glyfid är ett unikt nummer för en glyf, som är teckensnittstypsberoende. GlyphId - härlett objekt. Till exempel: Type1:s id är ett glyfnamn, en instans av (GlyphStringId) klass. TTF:s id är ett heltalsindex, en instans av (GlyphUInt32Id) klass i C++."
type: docs
weight: 1700
url: /sv/cpp/aspose.font/font/getglyphbyid/
---
## Font::GetGlyphById method


Returnerar glyf enligt glyfid. Glyfid är ett unikt nummer för en glyf, som är teckensnittstypsberoende. GlyphId - härlett objekt. Till exempel: [Type1](../../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../)) klass.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Font::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyfid. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
