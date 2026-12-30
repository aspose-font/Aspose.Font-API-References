---
title: "System::Func sınıfı"
linktitle: "Func"
second_title: "Aspose.Font C++ için"
description: "System::Func sınıfı. Fonksiyon temsilcisi. Bu tür, yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 3000
url: /tr/cpp/system/func/
---
## Func class


Fonksiyon temsilcisi. Bu tür, yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
template<typename...>class Func : public System::MulticastDelegate<::System::Detail::FuncArgsReorderer<void(), Args...>::type>
```


| Parametre | Açıklama |
| --- | --- |
| Argümanlar | Argümanları çağır, ardından zorunlu dönüş tipi. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Func](./func/)() | null-Func oluşturan varsayılan yapıcı. |
| [Func](./func/)(T\&&) | [Func](./) nesnesini oluşturan ve ona değer (gerçek geri çağırma ya da nullptr) atayan yapıcı. |
| [Func](./func/)(const Func\&) | Kopya yapıcı. |
| [Func](./func/)(Func\&&) | Taşıma yapıcı. |
| [operator=](./operator=/)(const Func\&) | Kopya atama. |
| [operator=](./operator=/)(Func\&&) | Taşıma atama. |
| [~Func](./~func/)() | Yıkıcı. |
## Açıklamalar



```cpp
#include "system/func.h"
#include <iostream>

// Bu işlev, parametre olarak System::Func temsilcisinin bir örneğini kabul eder.
void Print(int x, const System::Func<int, int> &func)
{
  std::cout << func(x) << std::endl;
}

int main()
{
  // System::Func temsilcisinin bir örneğini oluştur.
  auto func = static_cast<System::Func<int, int>>([](int x) -> int
  {
    return x * x;
  });

  // Oluşturulan örneği bir işlev argümanı olarak geç.
  Print(1, func);
  Print(2, func);
  Print(3, func);

  return 0;
}
/*
This code example produces the following output:
1
4
9
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
