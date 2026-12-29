---
title: "Aspose::Font::Renderers::IGlyphRenderer sınıfı"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Renderers::IGlyphRenderer sınıfı. C++'ta glifleri renderlemek için kullanılan arayüz."
type: docs
weight: 300
url: /tr/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


Glifleri renderlemek için kullanılan arayüz.

```cpp
class IGlyphRenderer : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | Glifi işler. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | Glifi işler. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Glifi işler. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Glifi işler. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere. |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Bağımsız bir glif yolu kullanarak glifi işler. [RenderGlyph()](./renderglyph/) işlev ailesi, işleme sırasında glif yolunu değiştirir. Bu da glifi yeniden yükleme ihtiyacını doğurur. Bu işlev, glif yolunun bir kopyasını kullanır ve orijinal glif yolunu değiştirmez, böylece aynı glif birden fazla kez yeniden kullanılabilir. Bu işlev sürümü, glif önbelleğiyle kullanılmak üzere tasarlanmıştır. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
