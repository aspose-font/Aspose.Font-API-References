---
title: "System::Memory::ToString‑metod"
linktitle: "ToString"
second_title: "Aspose.Font för C++"
description: "System::Memory::ToString‑metod. Konverterar det vanliga minnet till en strängrepresentation i C++."
type: docs
weight: 500
url: /sv/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Konverterar det vanliga minnet till en strängrepresentation.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

En sträng som representerar minnet.

## Se även

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Konverterar teckenminnet till en strängrepresentation.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

En sträng som representerar minnet.

## Se även

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
