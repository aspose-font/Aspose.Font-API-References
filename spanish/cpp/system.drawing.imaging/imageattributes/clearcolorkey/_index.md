---
title: "System::Drawing::Imaging::ImageAttributes::ClearColorKey método"
linktitle: "ClearColorKey"
second_title: "Aspose.Font para C++"
description: "System::Drawing::Imaging::ImageAttributes::ClearColorKey método. Borra la clave de color para la categoría especificada en C++."
type: docs
weight: 300
url: /es/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Borra la clave de color para la categoría especificada.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tipo | ColorAdjustType | La categoría para la que se borra la clave de color. |
## Observaciones



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Ver también

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
