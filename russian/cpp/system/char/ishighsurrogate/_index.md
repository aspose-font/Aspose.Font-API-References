---
title: "System::Char::IsHighSurrogate метод"
linktitle: "IsHighSurrogate"
second_title: "Aspose.Font для C++"
description: "Метод System::Char::IsHighSurrogate. Определяет, является ли указанный символ высокосуррогатом в C++."
type: docs
weight: 800
url: /ru/cpp/system/char/ishighsurrogate/
---
## Char::IsHighSurrogate(char_t) method


Определяет, является ли указанный символ high surrogate.

```cpp
static bool System::Char::IsHighSurrogate(char_t c)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| c | char_t | Символ для проверки |

### ReturnValue

True, если указанный символ является высокосуррогатом, иначе — false

## См. также

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::IsHighSurrogate(const char_t *, int) method


Определяет, является ли символ в указанном индексе заданного буфера символов high surrogate.

```cpp
static bool System::Char::IsHighSurrogate(const char_t *str, int idx)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| str | const char_t * | Указатель на начало буфера символов |
| idx | int | Нулевой индекс в указанном буфере символа для проверки |

### ReturnValue

True, если символ по указанному индексу является высокосуррогатом, иначе — false

## См. также

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::IsHighSurrogate(const String\&, int) method


Определяет, является ли символ в указанном индексе заданной строки кодовой единицей UTF-16 high surrogate.

```cpp
static bool System::Char::IsHighSurrogate(const String &s, int index)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| s | const String\& | Строка |
| индекс | int | Индекс в указанной строке символа для проверки |

### ReturnValue

True, если символ по указанному индексу является кодовой единицей UTF-16 высокого суррогата, иначе — false

## См. также

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
