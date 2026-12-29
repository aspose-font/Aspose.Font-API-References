---
title: "Класс GlyphRendererBase"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Renderers.GlyphRendererBase. Представляет базовый класс для рендереров глифов"
type: docs
weight: 620
url: /ru/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Представляет базовый класс для рендереров глифов.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Методы

| Имя | Описание |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, цель этой перегруженной версии — использовать кэш для глифов. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, используя независимый путь глифа. Семейство функций RenderGlyph() изменяет путь глифа при рендеринге. Это приводит к необходимости повторно загружать этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть переиспользован несколько раз. Эта версия функции предназначена для использования с кэшем глифов. |

### См. также

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


