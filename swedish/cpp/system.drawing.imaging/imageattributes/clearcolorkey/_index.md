---
title: "System::Drawing::Imaging::ImageAttributes::ClearColorKey metod"
linktitle: "ClearColorKey"
second_title: "Aspose.Font för C++"
description: "System::Drawing::Imaging::ImageAttributes::ClearColorKey metod. Rensar färgnyckeln för den angivna kategorin i C++."
type: docs
weight: 300
url: /sv/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Rensar färgnyckeln för den angivna kategorin.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| typ | ColorAdjustType | Kategorin för vilken färgnyckeln rensas. |
## Anmärkningar



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Se även

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
