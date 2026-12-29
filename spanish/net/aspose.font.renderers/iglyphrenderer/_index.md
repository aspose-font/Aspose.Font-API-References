---
title: "Interfaz IGlyphRenderer"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Interfaz Aspose.Font.Renderers.IGlyphRenderer. Interfaz utilizada para renderizar glifos"
type: docs
weight: 630
url: /es/net/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer interface

Interfaz utilizada para renderizar glifos.

```csharp
public interface IGlyphRenderer
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph)(IFont, GlyphId) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_3)(IFont, uint) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Renderiza glifo. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo, un objetivo de esta versión sobrecargada: ser usado con caché para glifos. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderiza glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph() cambia la ruta del glifo durante el renderizado. Esto lleva a la necesidad de volver a cargar este glifo. Esta función utiliza una copia de la ruta del glifo y no modifica la ruta original, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos. |

### Ver también

* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


