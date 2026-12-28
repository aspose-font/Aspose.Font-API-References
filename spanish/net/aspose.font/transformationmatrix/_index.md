---
title: "Clase TransformationMatrix"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TransformationMatrix. Representa una matriz de transformación 3x3  A B 0   C D 0   TX TY 1 . Transforma coordenadas de la siguiente manera x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /es/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Representa la matriz de transformación 3x3 &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Transforma las coordenadas de la siguiente manera: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Crea una matriz de transformación estándar 1 a 1: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Acepta una matriz de transformación con la siguiente representación de matriz: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Crea una matriz de transformación [ A B C D TX TY ] |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Obtiene o establece el valor de la matriz de transformación A. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Obtiene o establece el valor de la matriz de transformación B. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Obtiene o establece el valor de la matriz de transformación C. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Obtiene o establece el valor de la matriz de transformación D. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Proporciona acceso a la matriz subyacente. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Obtiene o establece el valor de la matriz de transformación TX. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Obtiene o establece el valor de la matriz de transformación TY. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Multiplica con otra matriz de transformación. No cambia la matriz de transformación original, devuelve un nuevo objeto TransformationMatrix. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Escala x e y con la matriz de transformación: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Reserva una nueva matriz, copia la matriz de transformación y la devuelve. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Transforma x e y con la matriz de transformación: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Escala de vuelta x1 e y1 y devuelve x e y antes de la matriz de transformación. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Transforma de vuelta x1 e y1 y devuelve x e y antes de la matriz de transformación. |

### Ver también

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


