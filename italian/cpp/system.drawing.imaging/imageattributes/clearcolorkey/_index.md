---
title: "Metodo System::Drawing::Imaging::ImageAttributes::ClearColorKey"
linktitle: "ClearColorKey"
second_title: "Aspose.Font per C++"
description: "Metodo System::Drawing::Imaging::ImageAttributes::ClearColorKey. Cancella la chiave di colore per la categoria specificata in C++."
type: docs
weight: 300
url: /it/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Cancella la chiave di colore per la categoria specificata.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tipo | ColorAdjustType | La categoria per la quale la chiave di colore viene cancellata. |
## Osservazioni



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Vedi anche

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
