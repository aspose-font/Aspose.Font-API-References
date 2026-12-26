---
title: "System::String::Compare метод"
linktitle: "Compare"
second_title: "Aspose.Font для C++"
description: "System::String::Compare метод. Сравнивает две строки в C++ и возвращает меньше, равно или больше."
type: docs
weight: 6300
url: /ru/cpp/system/string/compare/
---
## String::Compare(const String\&, const String\&, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) method


Сравнивает две строки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, const String &strB, bool ignoreCase, const SharedPtr<System::Globalization::CultureInfo> &ci)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| strB | const String\& | Вторая строка для сравнения. |
| ignoreCase | bool | Указывает, является ли сравнение нечувствительным к регистру. |
| ci | const SharedPtr\<System::Globalization::CultureInfo\>\& | Культура, используемая для сравнения. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, const String\&, bool) method


Сравнивает две строки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, const String &strB, bool ignoreCase=false)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| strB | const String\& | Вторая строка для сравнения. |
| ignoreCase | bool | Указывает, является ли сравнение нечувствительным к регистру. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, const String\&, System::StringComparison) method


Сравнивает две строки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, const String &strB, System::StringComparison comparison_type)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| strB | const String\& | Вторая строка для сравнения. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) режим. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) method


Сравнивает две подстроки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, bool ignoreCase, const SharedPtr<System::Globalization::CultureInfo> &ci)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| indexA | int | Начало первой подстроки строки. |
| strB | const String\& | Вторая строка для сравнения. |
| indexB | int | Начало второй подстроки строки. |
| длина | int | Количество символов для сравнения. |
| ignoreCase | bool | Указывает, является ли сравнение нечувствительным к регистру. |
| ci | const SharedPtr\<System::Globalization::CultureInfo\>\& | Культура, используемая для сравнения. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, bool) method


Сравнивает две подстроки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, bool ignoreCase=false)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| indexA | int | Начало первой подстроки строки. |
| strB | const String\& | Вторая строка для сравнения. |
| indexB | int | Начало второй подстроки строки. |
| длина | int | Количество символов для сравнения. |
| ignoreCase | bool | Указывает, является ли сравнение нечувствительным к регистру. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, System::StringComparison) method


Сравнивает две строки в стиле less-equal-greater.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, System::StringComparison comparison_type)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| strA | const String\& | Первая строка для сравнения. |
| indexA | int | Начало первой подстроки строки. |
| strB | const String\& | Вторая строка для сравнения. |
| indexB | int | Начало второй подстроки строки. |
| длина | int | Количество символов для сравнения. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) режим. |

### ReturnValue

Отрицательное значение, если первая подстрока меньше второй, ноль, если они совпадают, положительное значение в остальных случаях.

## См. также

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
