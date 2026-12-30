---
title: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById metodu"
linktitle: "GetGlyphById"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById metodu. Glif kimliğine göre glifi döndürür. Glif kimliği, font tipine bağlı olarak değişen benzersiz bir sayıdır. GlyphId - türetilmiş nesnedir. Örneğin: Type1'in kimliği bir glif adıdır ve (GlyphStringId) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve (GlyphUInt32Id) sınıfının bir örneğidir C++'de."
type: docs
weight: 300
url: /tr/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


Glif kimliğine göre glifi döndürür. [Glyph](../../glyph/) kimliği, font tipine bağlı olarak değişen benzersiz bir sayıdır. [GlyphId](../../glyphid/) - türetilmiş nesnedir. Örneğin: [Type1](../../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../../glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../../glyphuint32id/)) sınıfının bir örneğidir.

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const System::SharedPtr\<GlyphId\>\& | glif kimliği. |

### ReturnValue

[Glyph](../../glyph/)

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
