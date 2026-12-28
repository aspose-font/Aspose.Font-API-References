---
title: "System::TestPredicates::TypeTraits::AnyOfDecimal typedef"
linktitle: "AnyOfDecimal"
second_title: "Aspose.Font C++ için"
description: "System::TestPredicates::TypeTraits::AnyOfDecimal typedef. Tip argümanlarından en az birinin System::Decimal olup olmadığını kontrol eder. Eğer öyleyse, değer üyesi true olarak ayarlanır, aksi takdirde C++'ta false olur."
type: docs
weight: 100
url: /tr/cpp/system.testpredicates.typetraits/anyofdecimal/
---
## AnyOfDecimal typedef


Tip argümanlarından en az birinin [System::Decimal](../../system/decimal/) olup olmadığını kontrol eder. Eğer öyleyse, değer üyesi true olarak ayarlanır, aksi takdirde false olur.

```cpp
using System::TestPredicates::TypeTraits::AnyOfDecimal = std::integral_constant<bool, std::is_same<T1, System::Decimal>::value || std::is_same<T2, System::Decimal>::value>
```


## Ayrıca Bakınız

* Namespace [System::TestPredicates::TypeTraits](../)
* Library [Aspose.Font for C++](../../)
