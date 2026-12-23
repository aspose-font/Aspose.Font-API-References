---
title: "Aspose::Font::Font::GetGlyphById 方法"
linktitle: "GetGlyphById"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Font::GetGlyphById 方法。根据字形 id 返回字形。字形 id 是字形的唯一编号，取决于字体类型。GlyphId - 派生对象。例如：Type1''的 id 是字形名称，是 (GlyphStringId) 类的实例。TTF''的 id 是整数索引，是 (GlyphUInt32Id) 类的实例，在 C++ 中。"
type: docs
weight: 1700
url: /zh/cpp/aspose.font/font/getglyphbyid/
---
## Font::GetGlyphById method


根据字形 id 返回字形。字形 id 是字形的唯一编号，取决于字体类型。GlyphId - 派生对象。例如： [Type1](../../../aspose.font.type1/)'的 id 是字形名称，是 ([GlyphStringId](../)) 类的实例。TTF 的 id 是整数索引，是 ([GlyphUInt32Id](../)) 类的实例。

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Font::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | 字形 id。 |

### ReturnValue

字形。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
