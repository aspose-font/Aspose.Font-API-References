---
title: "Aspose::Font::FontMetrics::GetGlyphBBox metodu"
linktitle: "GetGlyphBBox"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::FontMetrics::GetGlyphBBox metodu. Glif BBox'ını döndürür. Glif için BBox tanımlı değilse FontBBox'ı döndürür. C++'da belirli yazı tipi kodlaması miras alanları tarafından geçersiz kılınabilir."
type: docs
weight: 1300
url: /tr/cpp/aspose.font/fontmetrics/getglyphbbox/
---
## FontMetrics::GetGlyphBBox method


Glif BBox'ını döndürür. Glif için BBox tanımlı değilse [FontBBox](../../fontbbox/) döndürür. Belirli yazı tipi kodlaması miras alanları tarafından geçersiz kılınabilir.

```cpp
System::SharedPtr<Aspose::Font::FontBBox> Aspose::Font::FontMetrics::GetGlyphBBox(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glif tanımlayıcısı. |

### ReturnValue

Glif BBox.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontBBox](../../fontbbox/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
