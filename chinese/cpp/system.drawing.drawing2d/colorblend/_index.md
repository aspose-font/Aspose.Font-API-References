---
title: "System::Drawing::Drawing2D::ColorBlend 类"
linktitle: "ColorBlend"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Drawing2D::ColorBlend 类。包含用于在多色渐变中插值颜色混合的颜色数组和位置数组。此类的对象应仅使用 System::MakeObject() 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 函数。"
type: docs
weight: 300
url: /zh/cpp/system.drawing.drawing2d/colorblend/
---
## ColorBlend class


包含用于在多色渐变中插值颜色混合的颜色数组和位置数组。此类的对象应仅使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 new 运算符创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class ColorBlend : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [ColorBlend](./colorblend/)() | 构造一个新的 [ColorBlend](./) 类实例。 |
| [ColorBlend](./colorblend/)(int) | 构造一个新的 [Blend](../blend/) 类实例。 |
| [get_Colors](./get_colors/)() | 返回沿渐变对应位置使用的颜色数组。 |
| [get_Positions](./get_positions/)() | 返回沿渐变的混合位置数组。 |
| [set_Colors](./set_colors/)(const ArrayPtr\<Color\>\&) | 设置沿渐变对应位置使用的颜色数组。 |
| [set_Positions](./set_positions/)(const ArrayPtr\<float\>\&) | 设置沿渐变的混合位置数组。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Drawing2D](../)
* Library [Aspose.Font for C++](../../)
