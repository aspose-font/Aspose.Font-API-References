---
title: "Метод System::Drawing::Drawing2D::GraphicsPath::Flatten"
linktitle: "Flatten"
second_title: "Aspose.Font для C++"
description: "Метод System::Drawing::Drawing2D::GraphicsPath::Flatten. Приводит каждую кривую в пути к серии соединённых линий, преобразуя их. В C++ используется значение flatness, равное 0.25."
type: docs
weight: 2100
url: /ru/cpp/system.drawing.drawing2d/graphicspath/flatten/
---
## GraphicsPath::Flatten() method


Выравнивает каждую кривую в пути, преобразуя её в последовательность соединённых линий. Используется значение плоскостности 0.25.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Flatten()
```

## См. также

* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
## GraphicsPath::Flatten(const MatrixPtr\&) method


Выравнивает каждую кривую в пути, преобразуя её в последовательность соединённых линий. Используется значение плоскостности 0.25.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Flatten(const MatrixPtr &matrix)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | const MatrixPtr\& | Матрица преобразования, применяемая к пути перед сглаживанием |

## См. также

* Typedef [MatrixPtr](../../matrixptr/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
## GraphicsPath::Flatten(const MatrixPtr\&, float) method


Выравнивает каждую кривую в пути, преобразуя её в последовательность соединённых линий.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Flatten(const MatrixPtr &matrix, float flatness)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | const MatrixPtr\& | Матрица преобразования, применяемая к пути перед сглаживанием |
| flatness | float | Указывает максимальную допустимую ошибку между кривой и её уплощённым приближением |

## См. также

* Typedef [MatrixPtr](../../matrixptr/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
