---
title: "Aspose::Font::Renderers::GlyphRendererBase sınıfı"
linktitle: "GlyphRendererBase"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Renderers::GlyphRendererBase sınıfı. C++'ta glif işleyicileri için temel sınıfı temsil eder."
type: docs
weight: 200
url: /tr/cpp/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class


Glif renderleyicileri için temel sınıfı temsil eder.

```cpp
class GlyphRendererBase : public Aspose::Font::Renderers::IGlyphRenderer
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) override | Glifi işler. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) override | Glifi işler. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Glifi işler. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Glifi işler. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere. |
| [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Bağımsız bir glif yolu kullanarak glifi işler. [RenderGlyph()](./renderglyph/) işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi yeniden yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden fazla kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır. |
## Ayrıca Bakınız

* Class [IGlyphRenderer](../iglyphrenderer/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
