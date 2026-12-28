---
title: "Klasse TransformationMatrix"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TransformationMatrix Klasse. Stellt eine 3x3-Transformationsmatrix dar  A B 0   C D 0   TX TY 1 . Transformiert Koordinaten wie folgt x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /de/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Stellt die 3x3-Transformationsmatrix &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C; dar. Transformiert Koordinaten wie folgt: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Erstellt eine standardmäßige 1-zu-1-Transformationsmatrix: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Akzeptiert eine Transformationsmatrix mit folgender Array-Darstellung: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Erstellt Transformationsmatrix [ A B C D TX TY ] |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Liest oder setzt den A-Wert der Transformationsmatrix. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Liest oder setzt den B-Wert der Transformationsmatrix. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Liest oder setzt den C-Wert der Transformationsmatrix. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Liest oder setzt den D-Wert der Transformationsmatrix. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Stellt Zugriff auf das zugrunde liegende Array bereit. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Liest oder setzt den TX-Wert der Transformationsmatrix. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Liest oder setzt den TY-Wert der Transformationsmatrix. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Multipliziert mit einer anderen Transformationsmatrix. Ändert die ursprüngliche Transformationsmatrix nicht und gibt ein neues TransformationMatrix-Objekt zurück. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Skaliert x und y mit der Transformationsmatrix: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Allokiert ein neues Array, kopiert die Transformationsmatrix und gibt es zurück. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Transformiert x und y mit der Transformationsmatrix: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Skaliert x1 und y1 zurück und gibt x und y vor der Transformationsmatrix zurück. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Transformiert x1 und y1 zurück und gibt x und y vor der Transformationsmatrix zurück. |

### Siehe auch

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


