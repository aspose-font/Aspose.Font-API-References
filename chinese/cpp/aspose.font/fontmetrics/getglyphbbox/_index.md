---
title: "Aspose::Font::FontMetrics::GetGlyphBBox 方法"
linktitle: "GetGlyphBBox"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::FontMetrics::GetGlyphBBox 方法。返回 glyph 的 BBox。如果 glyph 未定义 BBox，则返回 FontBBox。可能在 C++ 中被特定字体编码的继承者覆盖。"
type: docs
weight: 1300
url: /zh/cpp/aspose.font/fontmetrics/getglyphbbox/
---
## FontMetrics::GetGlyphBBox method


返回 glyph 的 BBox。如果 glyph 未定义 BBox，则返回 [FontBBox](../../fontbbox/)。可能被特定字体编码的继承者覆盖。

```cpp
System::SharedPtr<Aspose::Font::FontBBox> Aspose::Font::FontMetrics::GetGlyphBBox(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | 字形标识符。 |

### ReturnValue

Glyph BBox。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontBBox](../../fontbbox/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
