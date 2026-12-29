---
title: "Klass GlyphOutlineRenderer"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Renderers.GlyphOutlineRenderer-klass. Representerar en glyfkontur‑renderare"
type: docs
weight: 610
url: /sv/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Representerar renderare för glyfkontur.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Initierar ett nytt `GlyphOutlineRenderer`-objekt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderar glyf med en oberoende glyfväg. RenderGlyph()-funktionsfamiljen ändrar glyfvägen vid rendering. Det leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache för glyfer. |

### Se även

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


