---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey-metoden"
linktitle: "SetColorKey"
second_title: "Aspose.Font för C++"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey-metoden. Anger färgområdet som görs transparent under rendering i C++."
type: docs
weight: 1500
url: /sv/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Ställer in färgområdet som görs transparent under rendering.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| colorLow | Färg | Det lägsta färgnyckelvärdet. |
| colorHigh | Färg | Det högsta färgnyckelvärdet. |
| typ | ColorAdjustType | Den kategori för vilken färgnyckeln är inställd. |
## Anmärkningar



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Se även

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
