---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath метод"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath метод. Отрисовывает глиф, используя независимый путь глифа. Семейство функций RenderGlyph() изменяет путь глифа при отрисовке. Это приводит к необходимости повторно загрузить этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть использован многократно. Эта версия функции предназначена для использования с кэшем глифов в C++."
type: docs
weight: 200
url: /ru/cpp/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase::RenderIndependentGlyphPath method


Отрисовывает глиф, используя независимый путь глифа. Семейство функций [RenderGlyph()](../renderglyph/) изменяет путь глифа при отрисовке. Это приводит к необходимости повторно загрузить этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть использован многократно. Эта версия функции предназначена для использования с кэшем глифов.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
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
