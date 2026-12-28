---
title: "Aspose::Font::Type1::Type1Encoding::GidToUnicode yöntemi"
linktitle: "GidToUnicode"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Type1::Type1Encoding::GidToUnicode yöntemi. Gid'i Unicode'a çözer. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, (GlyphStringId) sınıfının bir örneğidir. TTF'in kimliği bir int dizinidir, C++'ta (GlyphUInt32Id) sınıfının bir örneğidir."
type: docs
weight: 500
url: /tr/cpp/aspose.font.type1/type1encoding/gidtounicode/
---
## Type1Encoding::GidToUnicode method


Gid'i Unicode'a çözer. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: [Type1](../../) kimliği bir glif adıdır, ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'in kimliği bir int dizinidir, ([GlyphUInt32Id](../)) sınıfının bir örneğidir.

```cpp
uint32_t Aspose::Font::Type1::Type1Encoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Çözülecek sembolün glif tanımlayıcısı. |

### ReturnValue

Geçilen glif kimliğiyle ilişkili Unicode değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
