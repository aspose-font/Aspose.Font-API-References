---
title: "Klasse GlyphOutlineRenderer"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Renderers.GlyphOutlineRenderer Klasse. Stellt einen Glyph-Umriss-Renderer dar"
type: docs
weight: 610
url: /de/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Stellt einen Glyphen-Umriss-Renderer dar.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Initialisiert ein neues `GlyphOutlineRenderer`-Objekt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Rendert Glyph, ein Ziel dieser überladenen Version – zur Verwendung mit einem Glyph-Cache. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Rendert Glyph unter Verwendung eines unabhängigen Glyph-Pfads. Die RenderGlyph()-Funktionsfamilie ändert den Glyph-Pfad beim Rendern. Das führt dazu, dass das Glyph erneut geladen werden muss. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den ursprünglichen Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach wiederverwendet werden kann. Diese Funktionsversion ist für die Verwendung mit einem Glyph-Cache vorgesehen. |

### Siehe auch

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


