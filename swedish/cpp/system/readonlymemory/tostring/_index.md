---
title: "System::ReadOnlyMemory::ToString metod"
linktitle: "ToString"
second_title: "Aspose.Font för C++"
description: "System::ReadOnlyMemory::ToString metod. Konverterar den vanliga skrivskyddade minnet till en strängrepresentation i C++."
type: docs
weight: 300
url: /sv/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Konverterar det vanliga skrivskyddade minnet till en strängrepresentation.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

En sträng som representerar minnet.

## Se även

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Konverterar den tecken‑skrivskyddade minnet till en strängrepresentation.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

En sträng som representerar minnet.

## Se även

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
