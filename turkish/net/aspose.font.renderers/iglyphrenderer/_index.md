---
title: "Arayüz IGlyphRenderer"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Renderers.IGlyphRenderer arayüzü. Glifleri işlemek için kullanılan arayüz"
type: docs
weight: 630
url: /tr/net/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer interface

Glifleri renderlemek için kullanılan arayüz.

```csharp
public interface IGlyphRenderer
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph)(IFont, GlyphId) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_3)(IFont, uint) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Glifi işler. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Bağımsız bir glif yolu kullanarak glifi işler. RenderGlyph() işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır. |

### Ayrıca Bakınız

* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


