---
title: "Метод System::ReadOnlyMemory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font для C++"
description: "Метод System::ReadOnlyMemory::ToString. Преобразует обычную только‑для‑чтения память в строковое представление в C++."
type: docs
weight: 300
url: /ru/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Преобразует обычную память только для чтения в строковое представление.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Строка, представляющая память.

## См. также

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Преобразует память только для чтения символов в строковое представление.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Строка, представляющая память.

## См. также

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
