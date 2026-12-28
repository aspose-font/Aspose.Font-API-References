---
title: "Интерфейс IGlyphRenderer"
second_title: "Справочник API Aspose.Font для .NET"
description: "Интерфейс Aspose.Font.Renderers.IGlyphRenderer. Интерфейс используется для рендеринга глифов"
type: docs
weight: 630
url: /ru/net/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer interface

Интерфейс, используемый для рендеринга глифов.

```csharp
public interface IGlyphRenderer
```

## Методы

| Имя | Описание |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph)(IFont, GlyphId) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_3)(IFont, uint) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Рендерит глиф. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, цель этой перегруженной версии — использовать кэш для глифов. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Рендерит глиф, используя независимый путь глифа. Семейство функций RenderGlyph() изменяет путь глифа при рендеринге. Это приводит к необходимости повторно загружать этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть переиспользован несколько раз. Эта версия функции предназначена для использования с кэшем глифов. |

### См. также

* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


