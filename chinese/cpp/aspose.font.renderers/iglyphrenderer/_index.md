---
title: "Aspose::Font::Renderers::IGlyphRenderer 类"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Renderers::IGlyphRenderer 类. 在 C++ 中用于渲染字形的接口。"
type: docs
weight: 300
url: /zh/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


用于渲染字形的接口。

```cpp
class IGlyphRenderer : public virtual System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | 渲染字形。 |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | 渲染字形。 |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | 渲染字形。 |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | 渲染字形。 |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | 渲染字形，此重载版本的目标是用于字形缓存。 |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | 使用独立的字形路径渲染字形。 [RenderGlyph()](./renderglyph/) 函数族在渲染时会更改字形路径。这会导致需要再次重新加载该字形。此函数使用字形路径的副本，不会更改原始字形路径，因此同一字形可以多次重复使用。此函数版本旨在与字形缓存一起使用。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
