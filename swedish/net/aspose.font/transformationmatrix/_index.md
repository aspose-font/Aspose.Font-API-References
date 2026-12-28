---
title: "Klass TransformationMatrix"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TransformationMatrix-klass. Representerar en 3x3 transformationsmatris  A B 0   C D 0   TX TY 1 . Transformerar koordinater på följande sätt x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /sv/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Representerar 3x3‑transformationsmatris &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Transformerar koordinater på följande sätt: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Skapar standard 1 till 1 transformationsmatris: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Accepterar en transformationsmatris med följande arrayrepresentation: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Skapar transformationsmatris [ A B C D TX TY ] |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Hämtar eller anger värdet A i transformationsmatrisen. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Hämtar eller anger värdet B i transformationsmatrisen. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Hämtar eller anger värdet C i transformationsmatrisen. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Hämtar eller anger värdet för D-transformationmatrisen. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Tillhandahåller åtkomst till underliggande array. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Hämtar eller anger värdet för TX-transformationmatrisen. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Hämtar eller anger värdet för TY-transformationmatrisen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Multiplicerar med en annan transformationmatris. Ändrar inte den ursprungliga transformationmatrisen, returnerar ett nytt TransformationMatrix-objekt. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Skalar x och y med transformationmatrisen: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Allokerar en ny array, kopierar transformationmatrisen och returnerar den. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Transformerar x och y med transformationmatrisen: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Skalar tillbaka x1 och y1 och returnerar x och y före transformationmatrisen. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Transformerar tillbaka x1 och y1 och returnerar x och y före transformationmatrisen. |

### Se även

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


