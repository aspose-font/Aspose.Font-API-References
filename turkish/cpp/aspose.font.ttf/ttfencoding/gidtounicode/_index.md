---
title: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode metodu"
linktitle: "GidToUnicode"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode yöntemi. Glif kimliğini unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, (GlyphStringId) sınıfının bir örneğidir. TTF'in kimliği bir int dizinidir, C++'ta (GlyphUInt32Id) sınıfının bir örneğidir."
type: docs
weight: 400
url: /tr/cpp/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding::GidToUnicode method


Glif kimliğini unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: [Type1](../../../aspose.font.type1/)'in kimliği bir glif adıdır, ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'in kimliği bir int dizinidir, ([GlyphUInt32Id](../)) sınıfının bir örneğidir.

```cpp
uint32_t Aspose::Font::Ttf::TtfEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Çözülecek sembolün glif tanımlayıcısı. |

### ReturnValue

Geçilen glif kimliğiyle ilişkili Unicode değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
