---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph metodo"
linktitle: "RenderGlyph"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph metodo. Renderizza il glifo in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Renderizza il glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il [Font](../../../aspose.font/font/) che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno di [Font](../../../aspose.font/font/). Nota che questo non è un unicode. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo, un obiettivo di questa versione sovraccaricata - da utilizzare con la cache per i glifi.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il font che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno di [Font](../../../aspose.font/font/). Nota che questo non è un unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Glifo da renderizzare. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il [Font](../../../aspose.font/font/) che contiene il glifo. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Indice fisico del glifo all'interno di [Font](../../../aspose.font/font/). Nota che questo non è un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Renderizza il glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il [Font](../../../aspose.font/font/) che contiene il glifo. |
| glyphIndex | uint32_t | Indice fisico del glifo all'interno di [Font](../../../aspose.font/font/). Nota che questo non è un unicode. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderizza il glifo.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Il [Font](../../../aspose.font/font/) che contiene il glifo. |
| glyphIndex | uint32_t | Indice fisico del glifo all'interno di [Font](../../../aspose.font/font/). Nota che questo non è un unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matrice applicata alle coordinate del glifo. |

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
