---
title: "Aspose::Font::FontMetrics::GetGlyphBBox طريقة"
linktitle: "GetGlyphBBox"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::FontMetrics::GetGlyphBBox طريقة. يرجع BBox للرمز. يرجع FontBBox إذا لم يتم تعريف BBox للرمز. قد يتم تجاوزها بواسطة الوراثة الخاصة بترميز الخط في C++."
type: docs
weight: 1300
url: /ar/cpp/aspose.font/fontmetrics/getglyphbbox/
---
## FontMetrics::GetGlyphBBox method


يرجع BBox للرمز. يرجع [FontBBox](../../fontbbox/) إذا لم يتم تعريف BBox للرمز. قد يتم تجاوزها بواسطة الوراثة الخاصة بترميز الخط.

```cpp
System::SharedPtr<Aspose::Font::FontBBox> Aspose::Font::FontMetrics::GetGlyphBBox(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف الرمز. |

### ReturnValue

BBox للرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontBBox](../../fontbbox/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
