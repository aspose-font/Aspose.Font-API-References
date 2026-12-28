---
title: "Clase GlyphOutlineRenderer"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Renderers.GlyphOutlineRenderer. Representa el renderizador de contorno de glifos"
type: docs
weight: 610
url: /es/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Representa el renderizador de contorno de glifo.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Inicializa un nuevo objeto `GlyphOutlineRenderer`. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo, un objetivo de esta versión sobrecargada: ser usado con caché para glifos. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph() cambia la ruta del glifo durante el renderizado. Esto lleva a la necesidad de volver a cargar este glifo. Esta función utiliza una copia de la ruta del glifo y no modifica la ruta original, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos. |

### Ver también

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


