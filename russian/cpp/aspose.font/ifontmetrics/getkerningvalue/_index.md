---
title: "Aspose::Font::IFontMetrics::GetKerningValue метод"
linktitle: "GetKerningValue"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::IFontMetrics::GetKerningValue method. Возвращает значение кернинга для пары глифов в C++."
type: docs
weight: 1500
url: /ru/cpp/aspose.font/ifontmetrics/getkerningvalue/
---
## IFontMetrics::GetKerningValue method


Возвращает значение кернинга для пары глифов.

```cpp
virtual double Aspose::Font::IFontMetrics::GetKerningValue(const System::SharedPtr<Glyphs::GlyphId> &prevGlyphId, const System::SharedPtr<Glyphs::GlyphId> &nextGlyphId)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| prevGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Первый глиф в паре. |
| nextGlyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Размер [Font](../../font/). |

### ReturnValue

Значение кернинга.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
