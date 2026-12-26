---
title: "Метод System::Drawing::PointF::Subtract"
linktitle: "Вычесть"
second_title: "Aspose.Font для C++"
description: "Метод System::Drawing::PointF::Subtract. Вычитает значения ширины и высоты указанного объекта Size из координат X и Y указанного объекта PointF соответственно в C++."
type: docs
weight: 1300
url: /ru/cpp/system.drawing/pointf/subtract/
---
## PointF::Subtract(const PointF\&, const Size\&) method


Вычитает значения ширины и высоты указанного объекта [Size](../../size/) из координат X и Y указанного объекта [PointF](../) соответственно.

```cpp
static PointF System::Drawing::PointF::Subtract(const PointF &point, const Size &size)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| точка | const PointF\& | Точка для преобразования |
| size | const Size\& | Объект [Size](../../size/) который задает значения для вычитания из координатных значений **point** |

### ReturnValue

Новый объект [PointF](../), значение координаты X которого равно результату вычитания значения ширины **size** из значения координаты X **point**, а значение координаты Y равно результату вычитания значения высоты **size** из значения координаты Y **point**.

## См. также

* Class [Size](../../size/)
* Class [PointF](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## PointF::Subtract(const PointF\&, const SizeF\&) method


Вычитает значения ширины и высоты указанного объекта [SizeF](../../sizef/) из значений координат X и Y указанного объекта [PointF](../) соответственно.

```cpp
static PointF System::Drawing::PointF::Subtract(const PointF &point, const SizeF &size)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| точка | const PointF\& | Точка для преобразования |
| size | const SizeF\& | Объект [SizeF](../../sizef/), который задает значения для вычитания из значений координат **point**. |

### ReturnValue

Новый объект [PointF](../), значение координаты X которого равно результату вычитания значения ширины **size** из значения координаты X **point**, а значение координаты Y равно результату вычитания значения высоты **size** из значения координаты Y **point**.

## См. также

* Class [SizeF](../../sizef/)
* Class [PointF](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
