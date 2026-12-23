---
title: "Aspose::Font::Renderers::GlyphRendererBase 类"
linktitle: "GlyphRendererBase"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Renderers::GlyphRendererBase 类. 在 C++ 中，表示字形渲染器的基类。"
type: docs
weight: 200
url: /zh/cpp/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class


表示字形渲染器的基类。

```cpp
class GlyphRendererBase : public Aspose::Font::Renderers::IGlyphRenderer
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) override | 渲染字形。 |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) override | 渲染字形。 |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | 渲染字形。 |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | 渲染字形。 |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | 渲染字形，此重载版本的目标是用于字形缓存。 |
| [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | 使用独立的字形路径渲染字形。 [RenderGlyph()](./renderglyph/) 函数族在渲染时会更改字形路径。这会导致需要再次重新加载该字形。此函数使用字形路径的副本，不会更改原始字形路径，因此同一字形可以多次重复使用。此函数版本旨在与字形缓存一起使用。 |
## 另请参阅

* Class [IGlyphRenderer](../iglyphrenderer/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
