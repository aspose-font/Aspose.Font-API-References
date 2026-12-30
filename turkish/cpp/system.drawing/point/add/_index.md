---
title: "System::Drawing::Point::Add method"
linktitle: "Add"
second_title: "Aspose.Font C++ için"
description: "System::Drawing::Point::Add yöntemi. Belirtilen Size nesnesinin genişlik ve yükseklik değerlerini, belirtilen Point nesnesinin X ve Y koordinat değerlerine C++'da karşılık gelen şekilde ekler."
type: docs
weight: 1500
url: /tr/cpp/system.drawing/point/add/
---
## Point::Add method


Belirtilen [Size](../../size/) nesnesinin genişlik ve yükseklik değerlerini, belirtilen [Point](../) nesnesinin X ve Y koordinat değerlerine karşılık olarak ekler.

```cpp
static Point System::Drawing::Point::Add(const Point &point, const Size &size)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nokta | const Point\& | Çevrilecek nokta |
| size | const Size\& | [Size](../../size/) nesnesi, **point** koordinat değerlerine eklenecek değerleri belirtir |

### ReturnValue

Yeni bir [Point](../) nesnesi; X koordinat değeri **point**'in X koordinat değerinin ve **size**'in genişlik değerinin toplamına, Y koordinat değeri ise **point**'in Y koordinat değerinin ve **size**'in yükseklik değerinin toplamına eşittir.

## Ayrıca Bakınız

* Class [Size](../../size/)
* Class [Point](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
