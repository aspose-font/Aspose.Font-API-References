---
title: "System::Drawing::Drawing2D::GraphicsPath::Widen 方法"
linktitle: "Widen"
second_title: "Aspose.Font 适用于 C++"
description: "System::Drawing::Drawing2D::GraphicsPath::Widen 方法。用原始路径周围的轮廓替换此路径（C++）。"
type: docs
weight: 3800
url: /zh/cpp/system.drawing.drawing2d/graphicspath/widen/
---
## GraphicsPath::Widen(const SharedPtr\<Pen\>\&) method


用原始路径的轮廓替换此路径。

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pen | const SharedPtr\<Pen\>\& | 一个 [Pen](../../../system.drawing/pen/) 对象，指定原始轮廓和新轮廓之间的宽度 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Pen](../../../system.drawing/pen/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
## GraphicsPath::Widen(const SharedPtr\<Pen\>\&, const MatrixPtr\&) method


先用原始路径的轮廓替换此路径，然后对其应用指定的变换矩阵。

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen, const MatrixPtr &matrix)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pen | const SharedPtr\<Pen\>\& | 一个 [Pen](../../../system.drawing/pen/) 对象，指定原始轮廓和新轮廓之间的宽度 |
| matrix | const MatrixPtr\& | 在加宽后要应用于路径的变换矩阵；如果为 null，则不应用任何变换 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Pen](../../../system.drawing/pen/)
* Typedef [MatrixPtr](../../matrixptr/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
