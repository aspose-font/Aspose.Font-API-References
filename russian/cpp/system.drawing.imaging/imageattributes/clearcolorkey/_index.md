---
title: "Метод System::Drawing::Imaging::ImageAttributes::ClearColorKey"
linktitle: "ClearColorKey"
second_title: "Aspose.Font для C++"
description: "Метод System::Drawing::Imaging::ImageAttributes::ClearColorKey. Очищает цветовой ключ для указанной категории в C++."
type: docs
weight: 300
url: /ru/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Очищает цветовой ключ для указанной категории.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| тип | ColorAdjustType | Категория, для которой очищается цветовой ключ. |
## Примечания



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## См. также

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
