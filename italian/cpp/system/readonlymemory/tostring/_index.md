---
title: "System::ReadOnlyMemory::ToString metodo"
linktitle: "ToString"
second_title: "Aspose.Font per C++"
description: "System::ReadOnlyMemory::ToString metodo. Converte la memoria di sola lettura ordinaria in una rappresentazione stringa in C++."
type: docs
weight: 300
url: /it/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Converte la normale memoria di sola lettura in una rappresentazione stringa.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Una stringa che rappresenta la memoria.

## Vedi anche

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Converte la memoria di sola lettura di caratteri in una rappresentazione stringa.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Una stringa che rappresenta la memoria.

## Vedi anche

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
