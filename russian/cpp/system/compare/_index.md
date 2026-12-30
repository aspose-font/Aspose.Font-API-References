---
title: "Метод System::Compare"
linktitle: "Compare"
second_title: "Aspose.Font для C++"
description: "Метод System::Compare. Сравнивает два числа с плавающей точкой в C++."
type: docs
weight: 17300
url: /ru/cpp/system/compare/
---
## System::Compare(const TA\&, const TB\&) method


Сравнивает два числа с плавающей точкой.

```cpp
template<typename TA,typename TB> std::enable_if_t<std::is_floating_point<TA>::value &&std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| Параметр | Описание |
| --- | --- |
| TA | Тип первого сравниваемого |
| TB | Тип второго сравниваемого |

| Параметр | Тип | Описание |
| --- | --- | --- |
| a | const TA\& | Первый сравниваемый операнд |
| b | const TB\& | Второй сравниваемый операнд |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Compare(const TA\&, const TB\&) method


Сравнивает два значения.

```cpp
template<typename TA,typename TB> std::enable_if_t<!std::is_floating_point<TA>::value &&!std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| Параметр | Описание |
| --- | --- |
| TA | Тип первого сравниваемого |
| TB | Тип второго сравниваемого |

| Параметр | Тип | Описание |
| --- | --- | --- |
| a | const TA\& | Первый сравниваемый операнд |
| b | const TB\& | Второй сравниваемый операнд |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
