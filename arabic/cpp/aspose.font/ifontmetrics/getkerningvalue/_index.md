---
title: "Aspose::Font::IFontMetrics::GetKerningValue طريقة"
linktitle: "GetKerningValue"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::IFontMetrics::GetKerningValue طريقة. يرجع قيمة التتبع لزوج الرموز في C++."
type: docs
weight: 1500
url: /ar/cpp/aspose.font/ifontmetrics/getkerningvalue/
---
## IFontMetrics::GetKerningValue method


يرجع قيمة kerning للزوج من glyphs.

```cpp
virtual double Aspose::Font::IFontMetrics::GetKerningValue(const System::SharedPtr<Glyphs::GlyphId> &prevGlyphId, const System::SharedPtr<Glyphs::GlyphId> &nextGlyphId)=0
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
* Class [IFontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
