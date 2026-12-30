---
title: "Klasse GlyphRendererBase"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Renderers.GlyphRendererBase Klasse. Stellt die Basisklasse für Glyph-Renderer dar"
type: docs
weight: 620
url: /de/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Stellt die Basisklasse für Glyphen-Renderer dar.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Rendert Glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Rendert Glyph, ein Ziel dieser überladenen Version – zur Verwendung mit einem Glyph-Cache. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Rendert Glyph unter Verwendung eines unabhängigen Glyph-Pfads. Die RenderGlyph()-Funktionsfamilie ändert den Glyph-Pfad beim Rendern. Das führt dazu, dass das Glyph erneut geladen werden muss. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den ursprünglichen Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach wiederverwendet werden kann. Diese Funktionsversion ist für die Verwendung mit einem Glyph-Cache vorgesehen. |

### Siehe auch

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


