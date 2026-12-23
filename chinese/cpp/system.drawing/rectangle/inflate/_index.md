---
title: "System::Drawing::Rectangle::Inflate 方法"
linktitle: "Inflate"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Rectangle::Inflate 方法。增加当前对象表示的矩形的宽度和高度，同时保持矩形几何中心的位置不变。宽度和高度分别在两个方向上按指定 Size 对象的宽度和高度值所指定的量相应地增加（在 C++ 中）。"
type: docs
weight: 1600
url: /zh/cpp/system.drawing/rectangle/inflate/
---
## Rectangle::Inflate(const Size\&) method


在保持矩形几何中心位置不变的情况下，增加由当前对象表示的矩形的宽度和高度。宽度和高度分别按指定尺寸对象的宽度和值所对应的量在两个方向上增加。

```cpp
void System::Drawing::Rectangle::Inflate(const Size &size)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| size | const Size\& | 用于指定矩形宽度和高度增加量的 [Size](../../size/) 对象 |

## 另请参阅

* Class [Size](../../size/)
* Class [Rectangle](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Rectangle::Inflate(int, int) method


在保持矩形几何中心位置不变的情况下，增加由当前对象表示的矩形的宽度和高度。宽度和高度在两个方向上均按指定的量增加。

```cpp
void System::Drawing::Rectangle::Inflate(int width, int height)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 宽度 | int | 矩形宽度在两个方向上要增加的量 |
| 高度 | int | 矩形高度在两个方向上要增加的量 |

## 另请参阅

* Class [Rectangle](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## Rectangle::Inflate(const Rectangle\&, int, int) method


在保持矩形几何中心位置不变的情况下，增加由指定对象表示的矩形的宽度和高度。宽度和高度在两个方向上均按指定的量增加。

```cpp
static Rectangle System::Drawing::Rectangle::Inflate(const Rectangle &rect, int x, int y)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rect | const Rectangle\& | 要膨胀的矩形 |
| x | int | 矩形宽度在两个方向上要增加的量 |
| y | int | 矩形高度在两个方向上要增加的量 |

### ReturnValue

表示放大后矩形的 [Rectangle](../) 对象

## 另请参阅

* Class [Rectangle](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
