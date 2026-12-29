---
title: "System::Is метод"
linktitle: "Is"
second_title: "Aspose.Font для C++"
description: "System::Is метод. Функция сопоставления верхнего уровня. Применяет шаблон к значению в C++."
type: docs
weight: 23700
url: /ru/cpp/system/is/
---
## System::Is(const E\&, const A\&) method


Функция сопоставления верхнего уровня. Применяет шаблон к значению.

```cpp
template<typename A,typename E> std::enable_if_t<std::is_base_of<Details::Pattern, A>::value, bool> System::Is(const E &e, const A &a)
```


| Параметр | Описание |
| --- | --- |
| A | Тип шаблона (должен наследоваться от Details::Pattern). |
| E | Тип значения для сопоставления. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| e | const E\& | Значение для сопоставления. |
| a | const A\& | Шаблон для применения. |

### ReturnValue

true, если шаблон совпадает со значением.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, const ConstantT\&) method


Реализует 'is' перевод константного шаблона.

```cpp
template<class ExpressionT,class ConstantT> std::enable_if_t<!std::is_base_of<Details::Pattern, ConstantT>::value, bool> System::Is(const ExpressionT &left, const ConstantT &constant)
```


| Параметр | Описание |
| --- | --- |
| ExpressionT | тип левого выражения. |
| ConstantT | тип константного выражения. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| левый | const ExpressionT\& | выражение, которое будет проверено. |
| константа | const ConstantT\& | выражение, которое будет сравниваться с левым. |

### ReturnValue

true, если проверка типа прошла успешно, иначе false.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Is(const ExpressionT\&, ResultT\&) method


Реализует 'is' перевод шаблона объявления.

```cpp
template<class PatternT,class ExpressionT,class ResultT> bool System::Is(const ExpressionT &left, ResultT &result)
```


| Параметр | Описание |
| --- | --- |
| PatternT | тип для проверки. |
| ExpressionT | тип левого выражения. |
| ResultT | тип выражения результата. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| левый | const ExpressionT\& | выражение, которое будет проверено. |
| result | ResultT\& | переменная, которая будет присвоена проверенному типу. |

### ReturnValue

true, если проверка типа прошла успешно, иначе false.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
