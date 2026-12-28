---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath method"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath method. Renderar glyph med en oberoende glyph-sökväg. RenderGlyph()-funktionsfamiljen ändrar glyph-sökvägen vid rendering. Detta leder till att glyphen måste laddas om igen. Denna funktion använder en kopia av glyph-sökvägen och ändrar inte den ursprungliga glyph-sökvägen, så samma glyph kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache av glyphs i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/
---
## IGlyphRenderer::RenderIndependentGlyphPath method


Renderar glyf med en oberoende glyfväg. [RenderGlyph()](../renderglyph/) funktionsfamilj ändrar glyfvägen vid rendering. Detta leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache av glyfer.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | const System::SharedPtr\<IFont\>\& | Fonten som innehåller glyphen. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Fysisk glyph-index i teckensnittet. Observera att detta inte är en Unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Glyph att rendera. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matris som tillämpas på glyfkoordinater. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
