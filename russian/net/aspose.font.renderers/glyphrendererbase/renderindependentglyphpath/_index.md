---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод GlyphRendererBase. Рендерит глиф, используя независимый путь глифа. Семейство функций RenderGlyph изменяет путь глифа при рендеринге. Это приводит к необходимости повторной загрузки этого глифа. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть использован несколько раз. Эта версия функции предназначена для использования с кэшем глифов."
type: docs
weight: 20
url: /ru/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

Рендерит глиф, используя независимый путь глифа. Семейство функций RenderGlyph() изменяет путь глифа при рендеринге. Это приводит к необходимости повторно загружать этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть переиспользован несколько раз. Эта версия функции предназначена для использования с кэшем глифов.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| font | IFont | Шрифт, содержащий глиф. |
| glyphId | GlyphId | Физический индекс глифа внутри шрифта. Обратите внимание, что это не юникод. |
| glyph | Глиф | Глиф для рендеринга. |
| glyphPlacementMatrix | TransformationMatrix | Матрица, применяемая к координатам глифов. |

### См. также

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


