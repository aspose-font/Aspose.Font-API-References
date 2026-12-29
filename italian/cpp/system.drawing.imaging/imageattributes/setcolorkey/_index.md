---
title: "Metodo System::Drawing::Imaging::ImageAttributes::SetColorKey"
linktitle: "SetColorKey"
second_title: "Aspose.Font per C++"
description: "Metodo System::Drawing::Imaging::ImageAttributes::SetColorKey. Imposta l'intervallo di colore che viene reso trasparente durante il rendering in C++."
type: docs
weight: 1500
url: /it/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Imposta l'intervallo di colore che viene reso trasparente durante il rendering.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| colorLow | Colore | Il valore più basso della chiave di colore. |
| colorHigh | Colore | Il valore più alto della chiave di colore. |
| tipo | ColorAdjustType | La categoria per la quale è impostata la chiave di colore. |
## Osservazioni



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Vedi anche

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
