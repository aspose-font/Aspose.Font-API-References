---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph метод"
linktitle: "RenderGlyph"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph метод. Отрисовывает глиф в C++."
type: docs
weight: 100
url: /ru/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Отрисовывает глиф.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Шрифт [Font](../../../aspose.font/font/) содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри [Font](../../../aspose.font/font/). Обратите внимание, что это не Unicode. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф, цель этой перегруженной версии — использовать кэш для глифов.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| шрифт | const System::SharedPtr\<IFont\>\& | Шрифт, который содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри [Font](../../../aspose.font/font/). Обратите внимание, что это не Unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Глиф для отрисовки. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Шрифт [Font](../../../aspose.font/font/) содержит глиф. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Физический индекс глифа внутри [Font](../../../aspose.font/font/). Обратите внимание, что это не Unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Отрисовывает глиф.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Шрифт [Font](../../../aspose.font/font/) содержит глиф. |
| glyphIndex | uint32_t | Физический индекс глифа внутри [Font](../../../aspose.font/font/). Обратите внимание, что это не Unicode. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Отрисовывает глиф.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Шрифт [Font](../../../aspose.font/font/) содержит глиф. |
| glyphIndex | uint32_t | Физический индекс глифа внутри [Font](../../../aspose.font/font/). Обратите внимание, что это не Unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Матрица, применяемая к координатам глифа. |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
