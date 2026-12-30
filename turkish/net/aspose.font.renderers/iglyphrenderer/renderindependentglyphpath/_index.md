---
title: "IGlyphRenderer.RenderIndependentGlyphPath"
second_title: "Aspose.Font for .NET API Referansı"
description: "IGlyphRenderer yöntemi. Bağımsız glif yolu kullanarak glifi render eder. RenderGlyph işlevi ailesi, render sırasında glif yolunu değiştirir. Bu da bu glifin tekrar yüklenmesi gerekliliğine yol açar. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır."
type: docs
weight: 20
url: /tr/net/aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/
---
## IGlyphRenderer.RenderIndependentGlyphPath method

Bağımsız bir glif yolu kullanarak glifi işler. RenderGlyph() işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | IFont | Glifi içeren yazı tipi. |
| glyphId | GlyphId | Font içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |
| glyph | Glyph | Render edilecek glif. |
| glyphPlacementMatrix | TransformationMatrix | Glif koordinatlarına uygulanan matris. |

### Ayrıca Bakınız

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


