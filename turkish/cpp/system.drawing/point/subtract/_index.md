---
title: "System::Drawing::Point::Subtract yöntemi"
linktitle: "Çıkar"
second_title: "Aspose.Font C++ için"
description: "System::Drawing::Point::Subtract yöntemi. Belirtilen Size nesnesinin genişlik ve yükseklik değerlerini, belirtilen Point nesnesinin X ve Y koordinat değerlerinden C++'da karşılık olarak çıkarır."
type: docs
weight: 1800
url: /tr/cpp/system.drawing/point/subtract/
---
## Point::Subtract method


Belirtilen [Size](../../size/) nesnesinin genişlik ve yükseklik değerlerini, belirtilen [Point](../) nesnesinin X ve Y koordinat değerlerinden karşılık olarak çıkarır.

```cpp
static Point System::Drawing::Point::Subtract(const Point &point, const Size &size)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nokta | const Point\& | Çevrilecek nokta |
| size | const Size\& | [Size](../../size/) nesnesi, **point** koordinat değerlerinden çıkarılacak değerleri belirtir |

### ReturnValue

Yeni bir [Point](../) nesnesi; X koordinat değeri **point**'in X koordinat değerinden **size**'in genişlik değerinin çıkarılması sonucuna, Y koordinat değeri ise **point**'in Y koordinat değerinden **size**'in yükseklik değerinin çıkarılması sonucuna eşittir.

## Ayrıca Bakınız

* Class [Size](../../size/)
* Class [Point](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
