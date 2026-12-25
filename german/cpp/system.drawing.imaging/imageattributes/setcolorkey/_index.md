---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey-Methode"
linktitle: "SetColorKey"
second_title: "Aspose.Font für C++"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey-Methode. Legt den Farbbereich fest, der während des Renderns in C++ transparent gemacht wird."
type: docs
weight: 1500
url: /de/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Setzt den Farbbereich, der während des Renderns transparent gemacht wird.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| colorLow | Farbe | Der niedrigste Farb-Schlüsselwert. |
| colorHigh | Farbe | Der höchste Farb-Schlüsselwert. |
| Typ | ColorAdjustType | Die Kategorie, für die der Farbenschlüssel festgelegt wird. |
## Hinweise



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Siehe auch

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
