---
title: "System::Drawing::SizeF 类"
linktitle: "SizeF"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::SizeF 类。表示一对单精度浮点值，用于表示图像的宽度和高度。此类型应在栈上分配，并通过值或引用传递给函数。切勿在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 2300
url: /zh/cpp/system.drawing/sizef/
---
## SizeF class


表示一对单精度浮点值，用于表示图像的宽度和高度。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../../system/smartptr/) 类来管理此类型的对象。

```cpp
class SizeF
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [Add](./add/)(const SizeF\&, const SizeF\&) | 返回一个新的 [SizeF](./) 对象，它是指定的 [SizeF](./) 对象的和，即其宽度值等于指定对象宽度值的总和，高度值等于指定对象高度值的总和。 |
| [Equals](./equals/)(const SizeF\&) const | 确定当前对象与指定对象是否相等，即它们是否表示相同的一对宽度和高度值。 |
| [get_Height](./get_height/)() const | 返回当前对象表示的高度值。 |
| [get_IsEmpty](./get_isempty/)() const | 确定宽度和高度值是否均为 0。 |
| [get_Width](./get_width/)() const | 返回当前对象所表示的宽度值。 |
| [GetHashCode](./gethashcode/)() const | 返回当前对象的哈希代码。 |
| [operator PointF](./operatorpointf/)() const | 通过将当前对象的宽度和高度值分别初始化为 X 和 Y 坐标，将当前对象转换为一个 [Point](../point/) 实例。 |
| [operator+=](./operator+=/)(const SizeF\&) | 将指定的 [SizeF](./) 对象的宽度和高度值分别加到当前 [SizeF](./) 对象的宽度和高度值上。 |
| [set_Height](./set_height/)(float) | 设置当前对象所表示的高度值。 |
| [set_Width](./set_width/)(float) | 设置当前对象所表示的宽度值。 |
| [SizeF](./sizef/)() | 构造一个新的 [SizeF](./) 对象，并将其宽度和高度值初始化为 0。 |
| [SizeF](./sizef/)(const PointF\&) | 构造一个新的 [SizeF](./) 对象，并相应地将其宽度和高度值初始化为指定点的 X 和 Y 坐标值。 |
| [SizeF](./sizef/)(float, float) | 构造一个新的 [SizeF](./) 对象，并使用指定的值进行初始化。 |
| static [Subtract](./subtract/)(const SizeF\&, const SizeF\&) | 返回一个新的 [SizeF](./) 对象，该对象是 **size2** 从 **size1** 的减法结果，即其宽度值是 **size1** 的宽度值减去 **size2** 的宽度值的结果，且高度值是 **size1** 的高度值减去 **size2** 的高度值的结果。 |
| [ToPointF](./topointf/)() const | 通过将当前对象的宽度和高度值分别初始化为 X 和 Y 坐标，将当前对象转换为一个 [Point](../point/) 实例。 |
| [ToSize](./tosize/)() const | 通过将当前 [SizeF](./) 对象的宽度和高度值截断为下一个更低的整数值，构造一个来自当前 [SizeF](./) 对象的 [Size](../size/) 对象。 |
| [ToString](./tostring/)() const | 返回当前对象所表示的宽度和高度值对的字符串表示。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| static [Empty](./empty/) | 一个空的 [SizeF](./) 类实例，其宽度和高度值为 0。 |
## 另请参阅

* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
