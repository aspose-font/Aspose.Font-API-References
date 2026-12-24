---
title: "System::Memory::ToString-Methode"
linktitle: "ToString"
second_title: "Aspose.Font für C++"
description: "System::Memory::ToString-Methode. Konvertiert den normalen Speicher in eine Zeichenkettenrepräsentation in C++."
type: docs
weight: 500
url: /de/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Konvertiert den normalen Speicher in eine String-Darstellung.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Eine Zeichenkette, die den Speicher darstellt.

## Siehe auch

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Konvertiert den Zeichenspeicher in eine String-Darstellung.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Eine Zeichenkette, die den Speicher darstellt.

## Siehe auch

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
