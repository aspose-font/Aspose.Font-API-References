---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "Aspose.Font für .NET API-Referenz"
description: "GlyphRendererBase-Methode. Rendert das Glyph mithilfe eines unabhängigen Glyph-Pfads. Die RenderGlyph-Funktionsfamilie ändert den Glyph-Pfad beim Rendern. Das führt dazu, dass das Glyph erneut geladen werden muss. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den Original-Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach verwendet werden kann. Diese Version der Funktion ist für die Verwendung mit einem Glyph-Cache vorgesehen."
type: docs
weight: 20
url: /de/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

Rendert Glyph unter Verwendung eines unabhängigen Glyph-Pfads. Die RenderGlyph()-Funktionsfamilie ändert den Glyph-Pfad beim Rendern. Das führt dazu, dass das Glyph erneut geladen werden muss. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den ursprünglichen Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach wiederverwendet werden kann. Diese Funktionsversion ist für die Verwendung mit einem Glyph-Cache vorgesehen.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font | IFont | Der Font, der das Glyph enthält. |
| glyphId | GlyphId | Physikalischer Glyph-Index innerhalb des Fonts. Hinweis: Dies ist kein Unicode. |
| Glyph | Glyph | Glyph zum Rendern. |
| glyphPlacementMatrix | TransformationMatrix | Matrix, die auf Glyph-Koordinaten angewendet wird. |

### Siehe auch

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


