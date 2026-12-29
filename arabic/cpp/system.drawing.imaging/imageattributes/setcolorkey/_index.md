---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey طريقة"
linktitle: "SetColorKey"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Drawing::Imaging::ImageAttributes::SetColorKey. تحدد نطاق اللون الذي يصبح شفافًا أثناء العرض في C++."
type: docs
weight: 1500
url: /ar/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


يضبط نطاق اللون الذي يصبح شفافًا أثناء العرض.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| colorLow | اللون | أدنى قيمة لمفتاح اللون. |
| colorHigh | اللون | أعلى قيمة لمفتاح اللون. |
| نوع | ColorAdjustType | الفئة التي يتم تعيين مفتاح اللون لها. |
## ملاحظات



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## انظر أيضًا

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
