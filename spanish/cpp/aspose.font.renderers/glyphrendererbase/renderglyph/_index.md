---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph método"
linktitle: "RenderGlyph"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph método. Renderiza glifo en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Renderiza glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | El [Font](../../../aspose.font/font/) que contiene el glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Índice físico del glifo dentro del [Font](../../../aspose.font/font/). Tenga en cuenta que esto no es un unicode. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderiza glifo, un objetivo de esta versión sobrecargada - para ser usado con caché de glifos.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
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
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderiza glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | El [Font](../../../aspose.font/font/) que contiene el glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Índice físico del glifo dentro del [Font](../../../aspose.font/font/). Tenga en cuenta que esto no es un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matriz que se aplica a las coordenadas del glifo. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Renderiza glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | El [Font](../../../aspose.font/font/) que contiene el glifo. |
| glyphIndex | uint32_t | Índice físico del glifo dentro del [Font](../../../aspose.font/font/). Tenga en cuenta que esto no es un unicode. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderiza glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | El [Font](../../../aspose.font/font/) que contiene el glifo. |
| glyphIndex | uint32_t | Índice físico del glifo dentro del [Font](../../../aspose.font/font/). Tenga en cuenta que esto no es un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matriz que se aplica a las coordenadas del glifo. |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
