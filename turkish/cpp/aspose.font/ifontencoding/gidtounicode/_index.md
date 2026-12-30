---
title: "Aspose::Font::IFontEncoding::GidToUnicode yöntemi"
linktitle: "GidToUnicode"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::IFontEncoding::GidToUnicode yöntemi. Gid'yi unicode'a çözer. Glif kimliği, yazı tipi türüne bağlı olarak benzersiz bir sayıdır. Örneğin: Type1''in kimliği bir glif adıdır ve (GlyphStringId) sınıfının bir örneğidir. TTF''nin kimliği bir int indeksidir ve (GlyphUInt32Id) sınıfının bir örneğidir C++'ta."
type: docs
weight: 400
url: /tr/cpp/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding::GidToUnicode method


Gid'yi unicode'a çözer. Glif kimliği, yazı tipi türüne bağlı olarak benzersiz bir sayıdır. Örneğin: [Type1](../../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir.

```cpp
virtual uint32_t Aspose::Font::IFontEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Çözülecek sembolün glif tanımlayıcısı. |

### ReturnValue

Geçilen glif kimliğiyle ilişkili Unicode değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
