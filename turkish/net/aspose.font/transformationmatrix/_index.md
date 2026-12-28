---
title: "Sınıf TransformationMatrix"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TransformationMatrix sınıfı. 3x3 dönüşüm matrisini temsil eder  A B 0   C D 0   TX TY 1 . Koordinatları aşağıdaki şekilde dönüştürür x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /tr/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

3x3 dönüşüm matrisini temsil eder &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Koordinatları şu şekilde dönüştürür: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Standart 1'e 1 dönüşüm matrisini oluşturur: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Aşağıdaki dizi temsiliyle bir dönüşüm matrisi kabul eder: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | [ A B C D TX TY ] dönüşüm matrisini oluşturur |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | A dönüşüm matrisi değerini alır veya ayarlar. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | B dönüşüm matrisi değerini alır veya ayarlar. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | C dönüşüm matrisi değerini alır veya ayarlar. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | D dönüşüm matrisi değerini alır veya ayarlar. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Temel diziye erişim sağlar. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | TX dönüşüm matrisi değerini alır veya ayarlar. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | TY dönüşüm matrisi değerini alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Başka bir dönüşüm matrisiyle çarpar. Orijinal dönüşüm matrisini değiştirmez, yeni bir TransformationMatrix nesnesi döndürür. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Dönüşüm matrisiyle x ve y'yi ölçeklendirir: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Yeni bir dizi ayırır, dönüşüm matrisini kopyalar ve döndürür. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Dönüşüm matrisiyle x ve y'yi dönüştürür: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | x1 ve y1'i geri ölçeklendirir ve dönüşüm matrisinden önceki x ve y'yi döndürür. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | x1 ve y1'i geri dönüştürür ve dönüşüm matrisinden önceki x ve y'yi döndürür. |

### Ayrıca Bakınız

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


