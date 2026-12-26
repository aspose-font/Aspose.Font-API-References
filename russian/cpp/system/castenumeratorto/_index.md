---
title: "Метод System::CastEnumeratorTo"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font для C++"
description: "Метод System::CastEnumeratorTo. Выполняет приведение типа перечислителя, явно приводя тип каждого элемента, по которому итератор-источник проходит, в C++."
type: docs
weight: 17100
url: /ru/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


Выполняет приведение типа перечислителя, явно приводя тип каждого элемента, по которому итератор-источник проходит.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| Параметр | Описание |
| --- | --- |
| From | Типовой аргумент перечислителя для приведения |
| To | Типовой аргумент получаемого перечислителя |

| Параметр | Тип | Описание |
| --- | --- | --- |
| перечислитель | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | Перечислитель для приведения типов |

## См. также

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
