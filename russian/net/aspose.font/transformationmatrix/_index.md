---
title: "Класс TransformationMatrix"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.TransformationMatrix класс. Представляет 3x3 матрицу преобразования  A B 0   C D 0   TX TY 1 . Преобразует координаты следующим образом x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /ru/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Представляет 3x3 матрицу преобразования &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Преобразует координаты следующим образом: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Создает стандартную матрицу преобразования 1 к 1: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Принимает матрицу преобразования со следующим представлением массива: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Создает матрицу преобразования [ A B C D TX TY ] |

## Свойства

| Имя | Описание |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Получает или задает значение A матрицы преобразования. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Получает или задает значение B матрицы преобразования. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Получает или задает значение C матрицы преобразования. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Получает или задает значение D матрицы преобразования. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Обеспечивает доступ к базовому массиву. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Получает или задает значение TX матрицы преобразования. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Получает или задает значение TY матрицы преобразования. |

## Методы

| Имя | Описание |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Умножает на другую матрицу преобразования. Не изменяет исходную матрицу преобразования, возвращает новый объект TransformationMatrix. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Масштабирует x и y с помощью матрицы преобразования: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Выделяет новый массив, копирует матрицу преобразования и возвращает его. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Преобразует x и y с помощью матрицы преобразования: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Обратно масштабирует x1 и y1 и возвращает x и y до применения матрицы преобразования. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Обратно преобразует x1 и y1 и возвращает x и y до применения матрицы преобразования. |

### См. также

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


