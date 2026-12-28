---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath metod"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath metod. Renderar glyf med en oberoende glyfväg. RenderGlyph() funktionsfamilj ändrar glyfvägen vid rendering. Detta leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache av glyfer i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase::RenderIndependentGlyphPath method


Renderar glyf med en oberoende glyfväg. [RenderGlyph()](../renderglyph/) funktionsfamilj ändrar glyfvägen vid rendering. Detta leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache av glyfer.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | const System::SharedPtr\<IFont\>\& | Fonten som innehåller glyphen. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Glyph att rendera. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matris som tillämpas på glyfkoordinater. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
