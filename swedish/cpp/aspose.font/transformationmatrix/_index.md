---
title: "Aspose::Font::TransformationMatrix klass"
linktitle: "TransformationMatrix"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TransformationMatrix klass. Representerar 3x3-transformationsmatris | A B 0 | | C D 0 | | TX TY 1 | i C++."
type: docs
weight: 3000
url: /sv/cpp/aspose.font/transformationmatrix/
---
## TransformationMatrix class


Representerar 3x3-transformationsmatris | A B 0 | | C D 0 | | TX TY 1 |.

```cpp
class TransformationMatrix : public System::ICloneable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_A](./get_a/)() const | Hämtar A-värdet i transformationsmatrisen. |
| [get_B](./get_b/)() const | Hämtar B-värdet i transformationsmatrisen. |
| [get_C](./get_c/)() const | Hämtar C-värdet i transformationsmatrisen. |
| [get_D](./get_d/)() const | Hämtar D-värdet i transformationsmatrisen. |
| [get_TX](./get_tx/)() const | Hämtar TX-värdet i transformationsmatrisen. |
| [get_TY](./get_ty/)() const | Hämtar TY-värdet i transformationsmatrisen. |
| [idx_get](./idx_get/)(int32_t) | Tillhandahåller åtkomst till underliggande array. |
| [Multiply](./multiply/)(const System::SharedPtr\<TransformationMatrix\>\&) | Multiplicerar med en annan transformationsmatris. Ändrar inte den ursprungliga transformationsmatrisen, returnerar ett nytt [TransformationMatrix](./) objekt. |
| [Scale](./scale/)(double, double, double\&, double\&) | Skalar x och y med transformationsmatrisen: x1 = A*x + C*y; y1 = B*x + D*y. |
| [set_A](./set_a/)(double) | Sätter A-värdet i transformationsmatrisen. |
| [set_B](./set_b/)(double) | Sätter B-värdet i transformationsmatrisen. |
| [set_C](./set_c/)(double) | Sätter C-värdet i transformationsmatrisen. |
| [set_D](./set_d/)(double) | Sätter D-transformationens matrisvärde. |
| [set_TX](./set_tx/)(double) | Sätter TX-transformationens matrisvärde. |
| [set_TY](./set_ty/)(double) | Sätter TY-transformationens matrisvärde. |
| [ToArray](./toarray/)() | Allokerar en ny array, kopierar transformationsmatrisen och returnerar den. |
| [Transform](./transform/)(double, double, double\&, double\&) | Transformerar x och y med transformationsmatrisen: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [TransformationMatrix](./transformationmatrix/)() | Skapar standard 1 till 1 transformationsmatris: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](./transformationmatrix/)(const System::ArrayPtr\<double\>\&) | Accepterar en transformationsmatris med följande arrayrepresentation: [ A B C D TX TY ]. |
| [TransformationMatrix](./transformationmatrix/)(double, double, double, double, double, double) | Skapar transformationsmatris [ A B C D TX TY ]. |
| [UnScale](./unscale/)(double, double, double\&, double\&) | Skalar tillbaka x1 och y1 och returnerar x och y före transformationsmatrisen. |
| [UnTransform](./untransform/)(double, double, double\&, double\&) | Transformerar tillbaka x1 och y1 och returnerar x och y före transformationsmatrisen. |
## Anmärkningar


Transformerar koordinater på följande sätt: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.
## Se även

* Class [ICloneable](../../system/icloneable/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
