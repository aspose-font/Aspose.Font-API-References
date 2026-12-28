---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "Aspose.Font för .NET API-referens"
description: "GlyphRendererBase metod. Renderar glyf med en oberoende glyfväg. RenderGlyph-funktionsfamiljen ändrar glyfvägen vid rendering. Det leder sedan till att detta glyf måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen så att samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache av glyfer."
type: docs
weight: 20
url: /sv/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

Renderar glyf med en oberoende glyfväg. RenderGlyph()-funktionsfamiljen ändrar glyfvägen vid rendering. Det leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache för glyfer.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphId | GlyphId | Fysisk glyfindex i Font. Observera att detta inte är en Unicode. |
| glyf | Glyph | Glyf att rendera. |
| glyphPlacementMatrix | TransformationMatrix | Matris som tillämpas på glyfkoordinater. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


