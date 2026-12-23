---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph 方法"
linktitle: "RenderGlyph"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph 方法。在 C++ 中渲染字形。"
type: docs
weight: 100
url: /zh/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


渲染字形。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | 包含该字形的 [Font](../../../aspose.font/font/)。 |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) 中的物理字形索引。请注意，这不是 Unicode。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


渲染字形，此重载版本的目标是用于字形缓存。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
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
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


渲染字形。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | 包含该字形的 [Font](../../../aspose.font/font/)。 |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) 中的物理字形索引。请注意，这不是 Unicode。 |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | 应用于字形坐标的矩阵。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


渲染字形。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | 包含该字形的 [Font](../../../aspose.font/font/)。 |
| glyphIndex | uint32_t | [Font](../../../aspose.font/font/) 中的物理字形索引。请注意，这不是 Unicode。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


渲染字形。

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | 包含该字形的 [Font](../../../aspose.font/font/)。 |
| glyphIndex | uint32_t | [Font](../../../aspose.font/font/) 中的物理字形索引。请注意，这不是 Unicode。 |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | 应用于字形坐标的矩阵。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
