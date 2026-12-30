---
title: "Método System::ReadOnlyMemory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font para C++"
description: "Método System::ReadOnlyMemory::ToString. Convierte la memoria de solo lectura ordinaria a una representación de cadena en C++."
type: docs
weight: 300
url: /es/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Convierte la memoria de solo lectura ordinaria a una representación de cadena.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Una cadena que representa la memoria.

## Ver también

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Convierte la memoria de solo lectura de caracteres a una representación de cadena.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Una cadena que representa la memoria.

## Ver también

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
