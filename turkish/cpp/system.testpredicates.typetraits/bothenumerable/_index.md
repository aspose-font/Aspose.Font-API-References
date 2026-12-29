---
title: "System::TestPredicates::TypeTraits::BothEnumerable typedef"
linktitle: "BothEnumerable"
second_title: "Aspose.Font C++ için"
description: "System::TestPredicates::TypeTraits::BothEnumerable typedef. İki tip argümanının da IEnumerable olup olmadığını kontrol eder. Eğer öyleyse, değer üyesi true olarak ayarlanır, aksi takdirde C++'ta false olur."
type: docs
weight: 400
url: /tr/cpp/system.testpredicates.typetraits/bothenumerable/
---
## BothEnumerable typedef


Her iki tip argümanının da IEnumerable olup olmadığını kontrol eder. Eğer öyleyse, value üyesi true olarak ayarlanır, aksi takdirde false olarak ayarlanır.

```cpp
using System::TestPredicates::TypeTraits::BothEnumerable = std::integral_constant<bool, IsEnumerable<T1>::value && IsEnumerable<T2>::value>
```


## Ayrıca Bakınız

* Namespace [System::TestPredicates::TypeTraits](../)
* Library [Aspose.Font for C++](../../)
