---
title: "Sınıf GlyphRendererBase"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Renderers.GlyphRendererBase sınıfı. Glif işleyicileri için temel sınıfı temsil eder"
type: docs
weight: 620
url: /tr/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Glif renderleyicileri için temel sınıfı temsil eder.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Bağımsız bir glif yolu kullanarak glifi işler. RenderGlyph() işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır. |

### Ayrıca Bakınız

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


