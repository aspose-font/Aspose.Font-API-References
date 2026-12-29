---
title: "Класс GlyphOutlineRenderer"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Renderers.GlyphOutlineRenderer. Представляет рендерер контуров глифов"
type: docs
weight: 610
url: /ru/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Представляет рендерер контура глифа.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Инициализирует новый объект `GlyphOutlineRenderer`. |

## Методы

| Имя | Описание |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, цель этой перегруженной версии — использовать кэш для глифов. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, используя независимый путь глифа. Семейство функций RenderGlyph() изменяет путь глифа при рендеринге. Это приводит к необходимости повторно загружать этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть переиспользован несколько раз. Эта версия функции предназначена для использования с кэшем глифов. |

### См. также

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


