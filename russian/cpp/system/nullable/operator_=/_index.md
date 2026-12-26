---
title: "System::Nullable::operator<= метод"
linktitle: "operator<="
second_title: "Aspose.Font для C++"
description: "System::Nullable::operator<= метод. Определяет, меньше ли или равно значение, представленное текущим объектом, значению, представленному указанным объектом Nullable, путем применения operator<=() к этим значениям в C++."
type: docs
weight: 1700
url: /ru/cpp/system/nullable/operator_=/
---
## Nullable::operator<=(const Nullable\<T1\>\&) const method


Определяет, меньше ли или равно значение, представленное текущим объектом, значению, представленному указанным объектом [Nullable](../), путем применения [operator<=()](./) к этим значениям.

```cpp
template<typename T1> bool System::Nullable<T>::operator<=(const Nullable<T1> &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Базовый тип объекта [Nullable](../), с которым сравнивают |

| Параметр | Тип | Описание |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Константная ссылка на объект [Nullable](../), с которым сравнивают |

### ReturnValue

Истина, если значение, представленное текущим объектом, меньше или равно значению, представленному указанным объектом [Nullable](../), иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(const T1\&) const method


Определяет, меньше ли или равно значение, представленное текущим объектом, указанному значению, путем применения [operator<=()](./) к этим значениям.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator<=(const T1 &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Тип значения для сравнения |

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | const T1\& | Константная ссылка на значение для сравнения |

### ReturnValue

Истина, если значение, представленное текущим объектом, меньше или равно указанному значению, иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(std::nullptr_t) const method


Всегда возвращает false.

```cpp
bool System::Nullable<T>::operator<=(std::nullptr_t) const
```

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
title: System::Nullable::operator>= метод
текст ссылки: operator>=
второй_заголовок: Aspose.Font для C++
description: 'System::Nullable::operator>= метод. Определяет, больше ли или равно значение, представленное текущим объектом, значению, представленному указанным объектом Nullable, путем применения operator>=() к этим значениям в C++.'
тип: документы
вес: 2100
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator>=(const Nullable\<T1\>\&) const method


Определяет, больше ли или равно значение, представленное текущим объектом, значению, представленному указанным объектом [Nullable](../), путем применения [operator>=()](./) к этим значениям.

```cpp
template<typename T1> bool System::Nullable<T>::operator>=(const Nullable<T1> &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Базовый тип объекта [Nullable](../), с которым сравнивают |

| Параметр | Тип | Описание |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Константная ссылка на объект [Nullable](../), с которым сравнивают |

### ReturnValue

Истина, если значение, представленное текущим объектом, больше или равно значению, представленному указанным объектом [Nullable](../), иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(const T1\&) const method


Определяет, больше ли или равно значение, представленное текущим объектом, значению, представленному указанным объектом, путем применения [operator>=()](./) к этим значениям.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator>=(const T1 &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Базовый тип значения, с которым сравнивается значение, представленное текущим объектом |

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | const T1\& | Постоянная ссылка на объект, с которым сравнивается текущий объект |

### ReturnValue

Истина, если значение, представленное текущим объектом, больше или равно значению, представленному указанным объектом, иначе — ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(std::nullptr_t) const method


Всегда возвращает false.

```cpp
bool System::Nullable<T>::operator>=(std::nullptr_t) const
```


### ReturnValue

Всегда — ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
заголовок: System::Nullable::operator|= method
заголовок ссылки: operator|=
второй_заголовок: Aspose.Font для C++
описание: 'System::Nullable::operator|= method. Применяет operator|=() к значению, представленному текущим объектом, используя указанное значение в качестве правого аргумента в C++.'
тип: документы
вес: 2200
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator|= method


Применяет [operator|=()](./) к значению, представленному текущим объектом, используя указанное значение в качестве правого аргумента.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator|=(bool other)
```


| Параметр | Описание |
| --- | --- |
| T1 | Параметр шаблона, позволяющий SFINAE работать. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | bool | Булево значение, которое используется в качестве правого аргумента [operator | =()](./) применяемый к значению, представленному текущим объектом. |

### ReturnValue

Ссылка на себя.

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
