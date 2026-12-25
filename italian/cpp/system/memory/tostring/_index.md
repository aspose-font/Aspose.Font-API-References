---
title: "System::Memory::ToString metodo"
linktitle: "ToString"
second_title: "Aspose.Font per C++"
description: "System::Memory::ToString metodo. Converte la memoria ordinaria in una rappresentazione stringa in C++."
type: docs
weight: 500
url: /it/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Converte la memoria ordinaria in una rappresentazione stringa.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Una stringa che rappresenta la memoria.

## Vedi anche

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Converte la memoria di caratteri in una rappresentazione stringa.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Una stringa che rappresenta la memoria.

## Vedi anche

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
