---
title: "Clase GlyphRendererBase"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Renderers.GlyphRendererBase. Representa la clase base para los renderizadores de glifos"
type: docs
weight: 620
url: /es/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Representa la clase base para los renderizadores de glifos.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo, un objetivo de esta versión sobrecargada: ser usado con caché para glifos. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph() cambia la ruta del glifo durante el renderizado. Esto lleva a la necesidad de volver a cargar este glifo. Esta función utiliza una copia de la ruta del glifo y no modifica la ruta original, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos. |

### Ver también

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


