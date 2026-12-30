---
title: "System::Memory::ToString метод"
linktitle: "ToString"
second_title: "Aspose.Font для C++"
description: "System::Memory::ToString метод. Преобразует обычную память в строковое представление в C++."
type: docs
weight: 500
url: /ru/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Преобразует обычную память в строковое представление.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Строка, представляющая память.

## См. также

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Преобразует память символов в строковое представление.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Строка, представляющая память.

## См. также

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
