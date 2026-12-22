---
title: "طريقة System::Drawing::Imaging::ImageAttributes::ClearColorKey"
linktitle: "ClearColorKey"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Drawing::Imaging::ImageAttributes::ClearColorKey. تُزيل مفتاح اللون للفئة المحددة في C++."
type: docs
weight: 300
url: /ar/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


يمسح مفتاح اللون للفئة المحددة.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| نوع | ColorAdjustType | الفئة التي يُزال منها مفتاح اللون. |
## ملاحظات



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## انظر أيضًا

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
