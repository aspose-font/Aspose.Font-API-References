---
title: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById method"
linktitle: "GetGlyphById"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById method. 返回字形通过字形 id。字形 id 是字形的唯一编号，取决于字体类型。GlyphId - 派生对象。例如：Type1 的 id 是字形名称，(GlyphStringId) 类的实例。TTF 的 id 是整数索引，(GlyphUInt32Id) 类的实例（C++）。"
type: docs
weight: 300
url: /zh/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


返回字形通过字形 id。 [Glyph](../../glyph/) id 是字形的唯一编号，取决于字体类型。[GlyphId](../../glyphid/) - 派生对象。例如： [Type1](../../../aspose.font.type1/) 的 id 是字形名称，([GlyphStringId](../../glyphstringid/)) 类的实例。TTF 的 id 是整数索引，([GlyphUInt32Id](../../glyphuint32id/)) 类的实例。

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const System::SharedPtr\<GlyphId\>\& | 字形 ID。 |

### ReturnValue

[Glyph](../../glyph/)

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
