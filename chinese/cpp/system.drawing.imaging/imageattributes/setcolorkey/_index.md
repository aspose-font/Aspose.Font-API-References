---
title: "System::Drawing::Imaging::ImageAttributes::SetColorKey 方法"
linktitle: "SetColorKey"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Imaging::ImageAttributes::SetColorKey 方法。设置在 C++ 中渲染时被设为透明的颜色范围。"
type: docs
weight: 1500
url: /zh/cpp/system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey method


设置在渲染期间被设为透明的颜色范围。

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| colorLow | 颜色 | 最低的 color-key 值。 |
| colorHigh | 颜色 | 最高的 color-key 值。 |
| 类型 | ColorAdjustType | 设置 color key 的类别。 |
## 备注



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## 另请参阅

* Class [Color](../../../system.drawing/color/)
* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
