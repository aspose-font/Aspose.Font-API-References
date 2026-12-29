---
title: "Méthode System::Drawing::Imaging::ImageAttributes::SetColorKey"
linktitle: "SetColorKey"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Drawing::Imaging::ImageAttributes::SetColorKey. Définit la plage de couleurs qui devient transparente pendant le rendu en C++."
type: docs
weight: 1500
url: /fr/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


Définit la plage de couleurs rendue transparente pendant le rendu.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| colorLow | Couleur | La valeur la plus basse de la clé de couleur. |
| colorHigh | Couleur | La valeur la plus élevée de la clé de couleur. |
| type | ColorAdjustType | La catégorie pour laquelle la clé de couleur est définie. |
## Remarques



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## Voir aussi

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
