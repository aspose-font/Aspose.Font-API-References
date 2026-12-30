---
title: "System::DateTime::SpecifyKind metodu"
linktitle: "SpecifyKind"
second_title: "Aspose.Font C++ için"
description: "System::DateTime::SpecifyKind metodu. Belirtilen DateTime nesnesiyle aynı sayıda tik'i temsil eden ve argüman kind tarafından belirtilen şekilde yerel zaman, UTC zamanı ya da hiçbirini temsil etmeyen yeni bir DateTime nesnesi oluşturur (C++)."
type: docs
weight: 6800
url: /tr/cpp/system/datetime/specifykind/
---
## DateTime::SpecifyKind method


Belirtilen [DateTime](../) nesnesiyle aynı sayıda tik'i temsil eden ve argüman **kind** tarafından belirtilen şekilde yerel zaman, UTC zamanı ya da hiçbirini temsil etmeyen yeni bir [DateTime](../) nesnesi oluşturur.

```cpp
static DateTime System::DateTime::SpecifyKind(DateTime value, DateTimeKind kind)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | DateTime | Tik sayısını kopyalanacak [DateTime](../) nesnesi |
| tür | DateTimeKind | Yeni nesnenin yerel zamanı, UTC zamanını veya hiçbirini temsil edip etmeyeceğini belirtir. |

### ReturnValue

Yeni bir [DateTime](../) nesnesi, **value** ile aynı sayıda tik'i ve **kind** tarafından belirtilen [DateTimeKind](../../datetimekind/) değerini temsil eder.

## Ayrıca Bakınız

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
