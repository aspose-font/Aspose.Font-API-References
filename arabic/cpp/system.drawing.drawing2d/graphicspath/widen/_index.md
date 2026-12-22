---
title: "طريقة System::Drawing::Drawing2D::GraphicsPath::Widen"
linktitle: "Widen"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Drawing::Drawing2D::GraphicsPath::Widen. تستبدل هذا المسار بخط خارجي حول المسار الأصلي في C++."
type: docs
weight: 3800
url: /ar/cpp/system.drawing.drawing2d/graphicspath/widen/
---
## GraphicsPath::Widen(const SharedPtr\<Pen\>\&) method


يستبدل هذا المسار بخط خارجي حول المسار الأصلي.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| pen | const SharedPtr\<Pen\>\& | كائن [Pen](../../../system.drawing/pen/) يحدد العرض بين الخط الخارجي الأصلي والجديد |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Pen](../../../system.drawing/pen/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
## GraphicsPath::Widen(const SharedPtr\<Pen\>\&, const MatrixPtr\&) method


يستبدل هذا المسار بخط خارجي حول المسار الأصلي ثم يطبق مصفوفة التحويل المحددة عليه.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen, const MatrixPtr &matrix)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| pen | const SharedPtr\<Pen\>\& | كائن [Pen](../../../system.drawing/pen/) يحدد العرض بين الخط الخارجي الأصلي والجديد |
| المصفوفة | const MatrixPtr\& | مصفوفة التحويل التي تُطبق على المسار بعد توسيعه؛ إذا كانت null، لا يتم تطبيق أي تحويل |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Pen](../../../system.drawing/pen/)
* Typedef [MatrixPtr](../../matrixptr/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
