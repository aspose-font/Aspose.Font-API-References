---
title: "Метод System::Nullable::operator!="
linktitle: "operator!="
second_title: "Aspose.Font для C++"
description: "Метод System::Nullable::operator!=. Определяет, не равно ли значение, представленное текущим объектом, значению, представленному указанным объектом Nullable, в C++."
type: docs
weight: 1000
url: /ru/cpp/system/nullable/operator!=/
---
## Nullable::operator!=(const Nullable\<T1\>\&) const method


Определяет, не равно ли значение, представленное текущим объектом, значению, представленному указанным объектом [Nullable](../).

```cpp
template<typename T1> bool System::Nullable<T>::operator!=(const Nullable<T1> &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Базовый тип объекта [Nullable](../), с которым сравнивают |

| Параметр | Тип | Описание |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Константная ссылка на объект [Nullable](../), с которым сравнивают |

### ReturnValue

Истина, если значение, представленное текущим объектом, не равно значению, представленному указанным объектом [Nullable](../), иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator!=(const T1\&) const method


Определяет, не равно ли значение, представляемое текущим объектом, указанному значению.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator!=(const T1 &other) const
```


| Параметр | Описание |
| --- | --- |
| T1 | Тип значения для сравнения |

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | const T1\& | Константная ссылка на значение для сравнения |

### ReturnValue

Истина, если значение, представленное текущим объектом, не равно указанному значению, иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator!=(std::nullptr_t) const method


Определяет, не является ли значение, представляемое текущим объектом, null.

```cpp
bool System::Nullable<T>::operator!=(std::nullptr_t) const
```


### ReturnValue

Истина, если значение, представленное текущим объектом, не равно null, иначе - ложь

## См. также

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
