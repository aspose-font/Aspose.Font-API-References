---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey método"
linktitle: "SetColorKey"
second_title: "Aspose.Font para C++"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey método. Establece el rango de colores que se vuelve transparente durante el renderizado en C++."
type: docs
weight: 1500
url: /es/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Establece el rango de colores que se vuelve transparente durante el renderizado.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| colorLow | Color | El valor más bajo de la clave de color. |
| colorHigh | Color | El valor más alto de la clave de color. |
| tipo | ColorAdjustType | La categoría para la cual se establece la clave de color. |
## Observaciones



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Ver también

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
