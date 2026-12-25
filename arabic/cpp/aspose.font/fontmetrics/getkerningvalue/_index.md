---
title: "Aspose::Font::FontMetrics::GetKerningValue طريقة"
linktitle: "GetKerningValue"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::FontMetrics::GetKerningValue طريقة. تُرجع قيمة التباعد للزوج من الرموز في C++."
type: docs
weight: 1500
url: /ar/cpp/aspose.font/fontmetrics/getkerningvalue/
---
## FontMetrics::GetKerningValue method


يرجع قيمة kerning للزوج من glyphs.

```cpp
double Aspose::Font::FontMetrics::GetKerningValue(const System::SharedPtr<Glyphs::GlyphId> &prevGlyphId, const System::SharedPtr<Glyphs::GlyphId> &nextGlyphId) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prevGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | الرمز الأول في الزوج. |
| nextGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../font/) حجم. |

### ReturnValue

قيمة التباعد.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
