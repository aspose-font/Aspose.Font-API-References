---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method. Рисует глиф в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font.renderers/iglyphrenderer/renderglyph/
---
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Отрисовывает глиф.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф, цель этой перегруженной версии — использовать кэш для глифов.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Глиф для отрисовки. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Отрисовывает глиф.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphIndex | uint32_t | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphIndex | uint32_t | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
