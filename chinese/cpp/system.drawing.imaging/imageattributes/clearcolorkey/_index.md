---
title: "System::Drawing::Imaging::ImageAttributes::ClearColorKey method"
linktitle: "ClearColorKey"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Imaging::ImageAttributes::ClearColorKey 方法。清除 C++ 中指定类别的颜色键。"
type: docs
weight: 300
url: /zh/cpp/system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey method


清除指定类别的颜色键。

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 类型 | ColorAdjustType | 要清除颜色键的类别。 |
## 备注



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## 另请参阅

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Font for C++](../../../)
