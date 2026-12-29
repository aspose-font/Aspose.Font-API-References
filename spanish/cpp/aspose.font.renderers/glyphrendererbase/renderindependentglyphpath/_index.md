---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath método"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath método. Renderiza el glifo usando una ruta de glifo independiente. La familia de funciones RenderGlyph() cambia la ruta del glifo al renderizar. Esto conduce a la necesidad de volver a cargar este glifo. Esta función usa una copia de la ruta del glifo y no cambia la ruta original del glifo, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos en C++."
type: docs
weight: 200
url: /es/cpp/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase::RenderIndependentGlyphPath method


Renderiza el glifo usando una ruta de glifo independiente. La familia de funciones [RenderGlyph()](../renderglyph/) cambia la ruta del glifo al renderizar. Esto conduce a la necesidad de volver a cargar este glifo. Esta función usa una copia de la ruta del glifo y no cambia la ruta original del glifo, por lo que el mismo glifo puede reutilizarse varias veces. Esta versión de la función está destinada al uso con caché de glifos.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fuente | const System::SharedPtr\<IFont\>\& | La fuente que contiene el glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Índice físico del glifo dentro del [Font](../../../aspose.font/font/). Tenga en cuenta que esto no es un unicode. |
| glifo | const System::SharedPtr\<Glyphs::Glyph\>\& | Glifo a renderizar. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matriz que se aplica a las coordenadas del glifo. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
