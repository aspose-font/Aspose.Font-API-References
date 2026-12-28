---
title: "IGlyphRenderer.RenderIndependentGlyphPath"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IGlyphRenderer. Renderiza un glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph cambia la ruta del glifo durante el renderizado. Esto lleva a la necesidad de recargar este glifo nuevamente. Esta función usa una copia de la ruta del glifo y no modifica la ruta original, de modo que el mismo glifo pueda reutilizarse varias veces. Esta versión de la función está destinada a usarse con una caché de glifos."
type: docs
weight: 20
url: /es/net/aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/
---
## IGlyphRenderer.RenderIndependentGlyphPath method

Renderiza glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph() cambia la ruta del glifo durante el renderizado. Esto lleva a la necesidad de volver a cargar este glifo. Esta función utiliza una copia de la ruta del glifo y no modifica la ruta original, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fuente | IFont | La fuente que contiene el glifo. |
| glyphId | GlyphId | Índice de glifo físico dentro de la fuente. Tenga en cuenta que esto no es un unicode. |
| glifo | Glifo | Glifo a renderizar. |
| glyphPlacementMatrix | TransformationMatrix | Matriz que se aplica a las coordenadas del glifo. |

### Ver también

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


