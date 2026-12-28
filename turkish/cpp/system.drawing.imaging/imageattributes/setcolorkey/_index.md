---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey yöntemi"
linktitle: "SetColorKey"
second_title: "Aspose.Font C++ için"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey yöntemi. C++'ta renderleme sırasında şeffaf yapılan renk aralığını ayarlar."
type: docs
weight: 1500
url: /tr/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


İşleme sırasında şeffaf yapılan renk aralığını ayarlar.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| colorLow | Color | En düşük renk anahtarı değeri. |
| colorHigh | Color | En yüksek renk anahtarı değeri. |
| tip | ColorAdjustType | Renk anahtarının ayarlandığı kategori. |
## Açıklamalar



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Ayrıca Bakınız

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
