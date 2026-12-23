---
title: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode 方法"
linktitle: "GidToUnicode"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode 方法。解码 glyph id 为 unicode。glyph id 是字形的唯一编号，取决于字体类型。例如：Type1''s id 是字形名称，instance of (GlyphStringId) class。TTF''s id 是 int index，instance of (GlyphUInt32Id) class 在 C++ 中。"
type: docs
weight: 400
url: /zh/cpp/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding::GidToUnicode method


解码 glyph id 为 unicode。glyph id 是字形的唯一编号，取决于字体类型。例如：[Type1](../../../aspose.font.type1/)'s id 是字形名称，instance of ([GlyphStringId](../)) 类。TTF 的 id 是 int index，instance of ([GlyphUInt32Id](../)) 类。

```cpp
uint32_t Aspose::Font::Ttf::TtfEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | 要解码的符号的 glyph 标识符。 |

### ReturnValue

与传入的 glyph id 相关的 Unicode 值。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
