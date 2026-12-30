---
title: "Aspose::Font::Glyphs::IGlyphAccessor class"
linktitle: "IGlyphAccessor"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Glyphs::IGlyphAccessor sınıfı. C++'ta belirtilen glif kimliklerini ve glifleri almak için işlevselliği tanımlar."
type: docs
weight: 1000
url: /tr/cpp/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor class


Belirtilen glif tanımlayıcılarını ve glifleri almak için işlevselliği tanımlar.

```cpp
class IGlyphAccessor : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | [Glyph](../glyph/) kimlik türü belirtimi. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Mevcut olan tüm glif kimliklerini, [Font](../../aspose.font/font/) içinde döndürür. [Glyph](../glyph/) kimliği, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../glyphuint32id/)) sınıfının bir örneğidir. |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<GlyphId\>\&) | Glif kimliğine göre glifi döndürür. [Glyph](../glyph/) kimliği, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. [GlyphId](../glyphid/) - türetilmiş nesnedir. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../glyphuint32id/)) sınıfının bir örneğidir. |
| virtual [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) | Metin için glif temsillerini al. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
