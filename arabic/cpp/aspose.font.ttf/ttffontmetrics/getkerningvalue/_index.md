---
title: "طريقة Aspose::Font::Ttf::TtfFontMetrics::GetKerningValue"
linktitle: "GetKerningValue"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Ttf::TtfFontMetrics::GetKerningValue. تُرجِع قيمة التباعد للزوج من الرموز في C++."
type: docs
weight: 1100
url: /ar/cpp/aspose.font.ttf/ttffontmetrics/getkerningvalue/
---
## TtfFontMetrics::GetKerningValue method


يرجع قيمة kerning للزوج من glyphs.

```cpp
double Aspose::Font::Ttf::TtfFontMetrics::GetKerningValue(const System::SharedPtr<Glyphs::GlyphId> &prevGlyphId, const System::SharedPtr<Glyphs::GlyphId> &nextGlyphId) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prevGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | الرمز الأول في الزوج. |
| nextGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) الحجم. |

### ReturnValue

قيمة التباعد.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFontMetrics](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
