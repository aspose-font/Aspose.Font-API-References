---
title: "System::String::Split метод"
linktitle: "Разделить"
second_title: "Aspose.Font для C++"
description: "System::String::Split метод. Делит строку по символу в C++."
type: docs
weight: 4400
url: /ru/cpp/system/string/split/
---
## String::Split(char_t, int32_t, StringSplitOptions) const method


Разбивает строку по символу.

```cpp
ArrayPtr<String> System::String::Split(char_t separator, int32_t count, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separator | char_t | Символ, по которому делится строка. |
| count | int32_t | Максимальное количество подстрок для возврата. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(char_t, StringSplitOptions) const method


Разбивает строку по символу.

```cpp
ArrayPtr<String> System::String::Split(char_t separator=u' ', StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separator | char_t | Символ, по которому делится строка. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(char_t, char_t, StringSplitOptions) const method


Разбивает строку по одному из двух символов.

```cpp
ArrayPtr<String> System::String::Split(char_t separatorA, char_t separatorB, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separatorA | char_t | Первый символ, по которому делится строка. |
| separatorB | char_t | Второй символ, по которому делится строка. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const ArrayPtr\<char_t\>\&, int32_t, StringSplitOptions) const method


Разбивает строку по одному из указанных символов.

```cpp
ArrayPtr<String> System::String::Split(const ArrayPtr<char_t> &separators, int32_t count, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separators | const ArrayPtr\<char_t\>\& | [Array](../../array/) символов‑разделителей. Если пусто, любой пробельный символ считается разделителем. |
| count | int32_t | Максимальное количество подстрок для возврата. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const ArrayPtr\<char_t\>\&, StringSplitOptions) const method


Разбивает строку по одному из указанных символов.

```cpp
ArrayPtr<String> System::String::Split(const ArrayPtr<char_t> &separators, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separators | const ArrayPtr\<char_t\>\& | [Array](../../array/) символов‑разделителей. Если пусто, любой пробельный символ считается разделителем. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const ArrayPtr\<String\>\&, int, StringSplitOptions) const method


Разбивает строку по подстроке. В настоящее время поддерживается массив разделителей из нуля или одного элемента.

```cpp
ArrayPtr<String> System::String::Split(const ArrayPtr<String> &separators, int count, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separators | const ArrayPtr\<String\>\& | [Array](../../array/) строк‑разделителей. Если пусто, разделение не выполняется. |
| count | int | Максимальное количество элементов в массиве разделений. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const ArrayPtr\<String\>\&, StringSplitOptions) const method


Разбивает строку по подстроке.

```cpp
ArrayPtr<String> System::String::Split(const ArrayPtr<String> &separators, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separators | const ArrayPtr\<String\>\& | [Array](../../array/) строк‑разделителей. Если пусто, разделение не выполняется. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const String\&, int, StringSplitOptions) const method


Разбивает строку по подстроке.

```cpp
ArrayPtr<String> System::String::Split(const String &separator, int count, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separator | const String\& | Подстрока, выступающая в роли разделителя. Если пусто, пробельный символ выступает разделителем. |
| count | int | Максимальное количество элементов в массиве разделений. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Split(const String\&, StringSplitOptions) const method


Разбивает строку по подстроке.

```cpp
ArrayPtr<String> System::String::Split(const String &separator, StringSplitOptions opt=StringSplitOptions::None) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| separator | const String\& | Подстрока, выступающая в роли разделителя. Если пусто, пробельный символ выступает разделителем. |
| opt | StringSplitOptions | Параметры разделения. |

### ReturnValue

[Array](../../array/) of substrings.

## См. также

* Typedef [ArrayPtr](../../arrayptr/)
* Enum [StringSplitOptions](../../stringsplitoptions/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
