---
title: "System::Decimal::Round yöntemi"
linktitle: "Yuvarla"
second_title: "Aspose.Font C++ için"
description: "System::Decimal::Round yöntemi. Belirtilen değeri, belirtilen sayıdaki kesirli basamağa sahip en yakın değere yuvarlar. Bir parametre, belirtilen değer iki en yakın sayıya eşit uzaklıkta olduğunda fonksiyonun davranışını C++'ta belirtir."
type: docs
weight: 4400
url: /tr/cpp/system/decimal/round/
---
## Decimal::Round(const Decimal\&, int, MidpointRounding) method


Belirtilen değer, belirtilen kesirli basamak sayısına sahip en yakın değere yuvarlanır. Bir parametre, belirtilen değer iki en yakın sayıya eşit uzaklıkta olduğunda işlevin davranışını belirtir.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, int digits, MidpointRounding mode=MidpointRounding::ToEven)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| d | const Decimal\& | Yuvarlanacak değer |
| basamaklar | int | Yuvarlanmış değerdeki kesirli basamak sayısı |
| mod | MidpointRounding | **value** iki en yakın sayıya eşit uzaklıkta olduğunda yuvarlamanın nasıl yapılacağını belirtir. |

### ReturnValue

**value**'e en yakın, belirtilen basamak sayısına sahip sayı

## Ayrıca Bakınız

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Decimal::Round(const Decimal\&, MidpointRounding) method


Belirtilen değer en yakın tam sayıya yuvarlanır. Bir parametre, belirtilen değer iki en yakın sayıya eşit uzaklıkta olduğunda işlevin davranışını belirtir.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, MidpointRounding mode=MidpointRounding::ToEven)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| d | const Decimal\& | Yuvarlanacak değer |
| mod | MidpointRounding | **value** iki en yakın sayıya eşit uzaklıkta olduğunda yuvarlamanın nasıl yapılacağını belirtir. |

### ReturnValue

**d** rounded to the nearest integral value

## Ayrıca Bakınız

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
