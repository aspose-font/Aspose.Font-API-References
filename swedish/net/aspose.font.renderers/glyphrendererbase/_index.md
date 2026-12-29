---
title: "Klass GlyphRendererBase"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Renderers.GlyphRendererBase-klass. Representerar basklass för glyf‑renderare"
type: docs
weight: 620
url: /sv/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Representerar basklass för glyfrenderare.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Renderar glyf. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderar glyf med en oberoende glyfväg. RenderGlyph()-funktionsfamiljen ändrar glyfvägen vid rendering. Det leder till att glyfen måste laddas om igen. Denna funktion använder en kopia av glyfvägen och ändrar inte den ursprungliga glyfvägen, så samma glyf kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med cache för glyfer. |

### Se även

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


