---
title: "Метод System::setter_wrap"
linktitle: "setter_wrap"
second_title: "Aspose.Font для C++"
description: "Метод System::setter_wrap. Перегрузка для функций‑установщиков экземпляров с преобразованием типов в C++."
type: docs
weight: 40300
url: /ru/cpp/system/setter_wrap/
---
## System::setter_wrap(Host *const, void(HostSet::*)(T2), T) method


Перегрузка для функций‑установщиков экземпляров с преобразованием типов.

```cpp
template<typename T,typename T2,typename Host,typename HostSet> std::enable_if<std::is_base_of<HostSet, Host>::value, T>::type System::setter_wrap(Host *const host, void(HostSet::*pSetter)(T2), T value)
```


| Параметр | Описание |
| --- | --- |
| T | Тип значения. |
| T2 | Тип, ожидаемый функцией‑установщиком. |
| Host | Тип экземпляра. |
| HostSet | - Сам хост или его базовый тип, где определён сеттер свойства. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| host | Host *const | [Object](../object/) для вызова функции‑установщика. |
| pSetter | void(HostSet::*)(T2) | Ссылка на функцию‑установщик. |
| value | T | Значение для установки. |

### ReturnValue

установить значение.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_wrap(void(*)(T2), T) method


Перегрузка для статических функций‑установщиков с преобразованием типов.

```cpp
template<typename T,typename T2> T System::setter_wrap(void(*pSetter)(T2), T value)
```


| Параметр | Описание |
| --- | --- |
| T | Тип значения. |
| T2 | Тип, ожидаемый функцией‑установщиком. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| pSetter | void(*)(T2) | Ссылка на статическую функцию‑установщик. |
| value | T | Значение для установки. |

### ReturnValue

установить значение.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
