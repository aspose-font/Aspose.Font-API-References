---
title: "Método System::Memory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font para C++"
description: "Método System::Memory::ToString. Convierte la memoria ordinaria a una representación de cadena en C++."
type: docs
weight: 500
url: /es/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Convierte la memoria ordinaria a una representación de cadena.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Una cadena que representa la memoria.

## Ver también

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Convierte la memoria de caracteres a una representación de cadena.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Una cadena que representa la memoria.

## Ver también

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
