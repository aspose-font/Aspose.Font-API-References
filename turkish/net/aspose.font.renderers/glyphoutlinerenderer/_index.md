---
title: "Sınıf GlyphOutlineRenderer"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Renderers.GlyphOutlineRenderer sınıfı. Glif kontur işleyicisini temsil eder"
type: docs
weight: 610
url: /tr/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Glif kontur renderleyicisini temsil eder.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Yeni `GlyphOutlineRenderer` nesnesini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Bağımsız bir glif yolu kullanarak glifi işler. RenderGlyph() işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır. |

### Ayrıca Bakınız

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


