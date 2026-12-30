---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath method"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath method. Bağımsız glif yolu kullanarak glifi render eder. RenderGlyph() fonksiyon ailesi render sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacına yol açar. Bu fonksiyon glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu fonksiyonun bu sürümü C++'ta glif önbelleğiyle kullanım için tasarlanmıştır."
type: docs
weight: 200
url: /tr/cpp/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase::RenderIndependentGlyphPath method


Bağımsız glif yolu kullanarak glifi render eder. [RenderGlyph()](../renderglyph/) fonksiyon ailesi render sırasında glif yolunu değiştirir. Bu da glifi tekrar yükleme ihtiyacına yol açar. Bu fonksiyon glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden çok kez yeniden kullanılabilir. Bu fonksiyonun bu sürümü glif önbelleğiyle kullanım için tasarlanmıştır.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yazı tipi | const System::SharedPtr\<IFont\>\& | Glifi içeren yazı tipi. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Render edilecek glif. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Glif koordinatlarına uygulanan matris. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
