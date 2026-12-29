---
title: "System::String::IndexOf метод"
linktitle: "IndexOf"
second_title: "Aspose.Font для C++"
description: "System::String::IndexOf метод. Поиск символа вперёд в подстроке в C++."
type: docs
weight: 1500
url: /ru/cpp/system/string/indexof/
---
## String::IndexOf(char_t, int, int) const method


Прямой поиск символа в подстроке.

```cpp
int System::String::IndexOf(char_t c, int startIndex, int count) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| c | char_t | Символ для поиска. |
| startIndex | int | [Index](../../index/) для начала поиска с. |
| count | int | Количество символов для просмотра. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(char_t, int) const method


Прямой поиск символа.

```cpp
int System::String::IndexOf(char_t c, int startIndex=0) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| c | char_t | Символ для поиска. |
| startIndex | int | [Index](../../index/) для начала поиска с. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int) const method


Прямой поиск подстроки.

```cpp
int System::String::IndexOf(const String &str, int startIndex, int count) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| str | const String\& | Подстрока для поиска. |
| startIndex | int | Позиция в исходной строке, с которой начинается поиск. |
| count | int | Количество символов для просмотра. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, System::StringComparison) const method


Прямой поиск подстроки.

```cpp
int System::String::IndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| str | const String\& | Подстрока для поиска. |
| startIndex | int | Позиция в исходной строке, с которой начинается поиск. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) режим. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## См. также

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int) const method


Прямой поиск подстроки.

```cpp
int System::String::IndexOf(const String &str, int startIndex=0) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| str | const String\& | Подстрока для поиска. |
| startIndex | int | Позиция в исходной строке, с которой начинается поиск. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## См. также

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, System::StringComparison) const method


Прямой поиск подстроки.

```cpp
int System::String::IndexOf(const String &str, System::StringComparison comparison_type) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| str | const String\& | Подстрока для поиска. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) режим. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns 0.

## См. также

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int, System::StringComparison) const method


Прямой поиск подстроки.

```cpp
int System::String::IndexOf(const String &value, int startIndex, int count, System::StringComparison comparisonType) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| value | const String\& | Подстрока для поиска. |
| startIndex | int | Позиция в исходной строке, с которой начинается поиск. |
| count | int | Количество символов для просмотра. |
| comparisonType | System::StringComparison | [Comparison](../../comparison/) режим. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## См. также

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
