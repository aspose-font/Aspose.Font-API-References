---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method. Renderizza il glifo in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font.renderers/iglyphrenderer/renderglyph/
---
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Renderizza il glifo.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno del font. Nota che questo non è un unicode. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo, un obiettivo di questa versione sovraccaricata - da utilizzare con la cache per i glifi.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno del font. Nota che questo non è un unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Glifo da renderizzare. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno del font. Nota che questo non è un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Renderizza il glifo.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphIndex | uint32_t | Indice fisico del glifo all'interno del font. Nota che questo non è un unicode. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphIndex | uint32_t | Indice fisico del glifo all'interno del font. Nota che questo non è un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
