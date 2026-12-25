---
title: "System::Drawing::Imaging::ImageAttributes::ClearColorKey Methode"
linktitle: "ClearColorKey"
second_title: "Aspose.Font für C++"
description: "System::Drawing::Imaging::ImageAttributes::ClearColorKey Methode. Löscht den Farbenschlüssel für die angegebene Kategorie in C++."
type: docs
weight: 300
url: /de/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Löscht den Farbwert für die angegebene Kategorie.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Typ | ColorAdjustType | Die Kategorie, für die der Farbenschlüssel gelöscht wird. |
## Hinweise



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Siehe auch

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
