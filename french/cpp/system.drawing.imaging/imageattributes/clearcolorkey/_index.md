---
title: "System::Drawing::Imaging::ImageAttributes::ClearColorKey méthode"
linktitle: "ClearColorKey"
second_title: "Aspose.Font pour C++"
description: "System::Drawing::Imaging::ImageAttributes::ClearColorKey méthode. Efface la clé de couleur pour la catégorie spécifiée en C++."
type: docs
weight: 300
url: /fr/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


Efface la clé de couleur pour la catégorie spécifiée.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| type | ColorAdjustType | La catégorie pour laquelle la clé de couleur est effacée. |
## Remarques



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Voir aussi

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
