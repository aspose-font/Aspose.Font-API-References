---
title: "System::Action typedef"
linktitle: "Action"
second_title: "Aspose.Font C++ için"
description: "System::Action typedef. C++'ta dönüş değeri olmayan yöntemlere referans veren bir temsilci türüdür."
type: docs
weight: 10400
url: /tr/cpp/system/action/
---
## Action typedef


Geri dönüş değeri olmayan yöntemlere referans veren temsilci türü.

```cpp
using System::Action = MulticastDelegate<void(Args...)>
```

## Açıklamalar



```cpp
#include <system/action.h>

using namespace System;

// Verilen dizeyi yazdıran fonksiyon.
void PrintString(const String &string)
{
  using namespace std;
  cout << string << endl;
}

int main()
{
  // Action örneği oluştur.
  auto action = Action<String>(std::bind(&PrintString, std::placeholders::_1));

  // Eylemi çağır.
  action(u"Hello, world!");

  return 0;
}
/*
This code example produces the following output:
Hello, world!
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
