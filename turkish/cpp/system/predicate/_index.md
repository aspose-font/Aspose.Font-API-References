---
title: "System::Predicate typedef"
linktitle: "Predicate"
second_title: "Aspose.Font C++ için"
description: "System::Predicate typedef. Bir predicate'e işaretçi temsil eder - tek bir argüman kabul eden ve C++'ta bool değer döndüren çağrılabilir bir varlık."
type: docs
weight: 13900
url: /tr/cpp/system/predicate/
---
## Predicate typedef


Bir önermeye işaret eden göstericiyi temsil eder - tek bir argüman kabul edip bool değer döndüren çağrılabilir bir varlık.

```cpp
using System::Predicate = MulticastDelegate<bool(T)>
```

## Açıklamalar



```cpp
#include "system/array.h"
#include "system/predicate.h"
#include <iostream>

int main()
{
  // Diziyi doldurun.
  auto arr = System::MakeArray<int>({-1, -123, 5, 3, 7});

  // 3'ten büyük bir dizi öğesi döndüren predicate'i oluşturun.
  const auto predicate = static_cast<System::Predicate<int>>([](int a) -> bool
  {
      return a > 3;
  });

  // Oluşturulan predicate'i kullanarak dizinin ilk öğesini bulun ve yazdırın.
  int firstItem = System::Array<int>::Find(arr, predicate);
  std::cout << firstItem << std::endl;

  return 0;
}
/*
This code example produces the following output:
5
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
