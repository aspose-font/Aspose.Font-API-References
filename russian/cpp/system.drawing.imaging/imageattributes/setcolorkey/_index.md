---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey метод"
linktitle: "SetColorKey"
second_title: "Aspose.Font для C++"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey метод. Устанавливает диапазон цветов, который становится прозрачным при рендеринге в C++."
type: docs
weight: 1500
url: /ru/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Устанавливает диапазон цветов, который становится прозрачным во время рендеринга.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| colorLow | Цвет | Самое низкое значение цветового ключа. |
| colorHigh | Цвет | Самое высокое значение цветового ключа. |
| тип | ColorAdjustType | Категория, для которой установлен цветовой ключ. |
## Примечания



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## См. также

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
