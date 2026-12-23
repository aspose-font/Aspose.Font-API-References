---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath 方法"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath 方法。使用独立的字形路径渲染字形。RenderGlyph() 函数族在渲染时会更改字形路径，这会导致需要再次重新加载该字形。此函数使用字形路径的副本且不更改原始字形路径，因此同一字形可以多次重复使用。此函数版本旨在与 C++ 中的字形缓存一起使用。"
type: docs
weight: 200
url: /zh/cpp/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase::RenderIndependentGlyphPath method


使用独立的字形路径渲染字形。[RenderGlyph()](../renderglyph/) 函数族在渲染时会更改字形路径，这会导致需要再次重新加载该字形。此函数使用字形路径的副本且不更改原始字形路径，因此同一字形可以多次重复使用。此函数版本旨在与字形缓存一起使用。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 字体 | const System::SharedPtr\<IFont\>\& | 包含该字形的字体。 |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) 中的物理字形索引。请注意，这不是 Unicode。 |
| 字形 | const System::SharedPtr\<Glyphs::Glyph\>\& | 要渲染的字形。 |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | 应用于字形坐标的矩阵。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
